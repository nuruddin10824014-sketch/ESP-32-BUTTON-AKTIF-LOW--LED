//--- Nama Progam : ESP 32 - BUTTON (AKTIF LOW)- LED ---
//--- Author : Muhamad Nuruddin Fahmi ---
//--- Versi : 1 ---
//--- Ownership : pribadi ---
//--- Deskripsi : PENGOPRERASIAN BUTTON (AKTIF LOW) DALAM WOKWI ---
//--- Depedency : ---

#include <WiFi.h>
#include <HTTPClient.h>

// ================= PIN =================
#define PIN_BUTTON 25
#define PIN_LED    14

// ================= WIFI =================
const char* WIFI_SSID     = "Wokwi-GUEST";
const char* WIFI_PASSWORD = "";

// ================= THINGSPEAK =================
const char* TS_SERVER  = "http://api.thingspeak.com/update";
const char* TS_API_KEY = "P0H79ND94F560S45";

// ================= TIMER =================
const unsigned long SEND_INTERVAL = 5000;

// ================= VARIABLE =================
bool ledState = false;

bool buttonState     = HIGH;
bool lastButtonState = HIGH;

unsigned long lastDebounceTime = 0;
unsigned long debounceDelay = 50;

unsigned long lastSendTime = 0;

uint32_t buttonCount = 0;

//======================================================
void setup() {

  Serial.begin(115200);

  pinMode(PIN_BUTTON, INPUT_PULLUP);
  pinMode(PIN_LED, OUTPUT);

  digitalWrite(PIN_LED, LOW);

  Serial.println("=== ESP32 AKTIF LOW ===");

  connectWiFi();
}

//======================================================
void loop() {

  bacaButton();

  unsigned long now = millis();

  if (now - lastSendTime >= SEND_INTERVAL) {
    lastSendTime = now;

    kirimThingSpeak();
  }
}

//======================================================
// BUTTON AKTIF LOW
//======================================================
void bacaButton() {

  int reading = digitalRead(PIN_BUTTON);

  // jika berubah reset debounce
  if (reading != lastButtonState) {
    lastDebounceTime = millis();
  }

  // debounce
  if ((millis() - lastDebounceTime) > debounceDelay) {

    // jika state berubah
    if (reading != buttonState) {

      buttonState = reading;

      // tombol ditekan (LOW)
      if (buttonState == LOW) {

        ledState = !ledState;

        digitalWrite(PIN_LED, ledState);

        buttonCount++;

        Serial.printf(
          "Button ditekan ke-%u | LED %s\n",
          buttonCount,
          ledState ? "ON" : "OFF"
        );
      }
    }
  }

  lastButtonState = reading;
}

//======================================================
// KIRIM DATA KE THINGSPEAK
//======================================================
void kirimThingSpeak() {

  if (WiFi.status() != WL_CONNECTED) {

    Serial.println("WiFi terputus...");
    connectWiFi();
    return;
  }

  unsigned long uptime = millis() / 1000;

  String url = String(TS_SERVER)
               + "?api_key=" + TS_API_KEY
               + "&field1=" + String(ledState ? 1 : 0)
               + "&field2=" + String(buttonCount)
               + "&field3=" + String(uptime);

  Serial.println("Mengirim data ke ThingSpeak...");
  Serial.println(url);

  HTTPClient http;

  http.begin(url);

  int httpCode = http.GET();

  if (httpCode > 0) {

    String response = http.getString();

    Serial.print("Entry ID : ");
    Serial.println(response);

  } else {

    Serial.print("Error HTTP : ");
    Serial.println(httpCode);
  }

  http.end();
}

//======================================================
// WIFI CONNECT
//======================================================
void connectWiFi() {

  Serial.print("Menghubungkan WiFi");

  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);

  while (WiFi.status() != WL_CONNECTED) {

    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWiFi Connected!");
  Serial.println(WiFi.localIP());
}
