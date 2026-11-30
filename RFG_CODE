```cpp
#include <SPI.h>
#include <MFRC522.h>
#include <Servo.h>

// Arduino Uno Pins
const byte RFID_SS_PIN = 10;
const byte RFID_RST_PIN = 9;
const byte SERVO_PIN = 6;
const byte LED_GREEN_PIN = 2;
const byte LED_RED_PIN = 3;

// Servo Angles
const byte SERVO_LOCK_ANGLE = 0;
const byte SERVO_OPEN_ANGLE = 90;

// Timer
const unsigned long OPEN_TIME_MS = 8000UL;

// Authorized UIDs
const byte AUTHORIZED_UIDS[][4] = {
  {0xDE, 0xAD, 0xBE, 0xEF}
};

const byte AUTHORIZED_UID_COUNT =
    sizeof(AUTHORIZED_UIDS) / sizeof(AUTHORIZED_UIDS[0]);

// Objects
MFRC522 rfid(RFID_SS_PIN, RFID_RST_PIN);
Servo gateServo;

// State
bool gateIsOpen = false;
unsigned long gateOpenedAt = 0;

void closeGate() {
  gateServo.write(SERVO_LOCK_ANGLE);
  gateIsOpen = false;

  digitalWrite(LED_GREEN_PIN, LOW);
  digitalWrite(LED_RED_PIN, HIGH);

  Serial.println(F("Gate closed"));
}

void openGate() {
  gateServo.write(SERVO_OPEN_ANGLE);
  gateIsOpen = true;
  gateOpenedAt = millis();

  digitalWrite(LED_GREEN_PIN, HIGH);
  digitalWrite(LED_RED_PIN, LOW);

  Serial.println(F("Access granted - gate open for 8 seconds"));
}

void printCardUID() {
  Serial.print(F("Card UID:"));

  for (byte i = 0; i < rfid.uid.size; i++) {
    Serial.print(' ');
    if (rfid.uid.uidByte[i] < 0x10) {
      Serial.print('0');
    }
    Serial.print(rfid.uid.uidByte[i], HEX);
  }

  Serial.println();
}

bool isAuthorizedCard() {
  if (rfid.uid.size != 4) {
    return false;
  }

  for (byte card = 0; card < AUTHORIZED_UID_COUNT; card++) {
    bool matches = true;

    for (byte i = 0; i < 4; i++) {
      if (rfid.uid.uidByte[i] != AUTHORIZED_UIDS[card][i]) {
        matches = false;
        break;
      }
    }

    if (matches) {
      return true;
    }
  }

  return false;
}

void checkRFID() {
  if (!rfid.PICC_IsNewCardPresent()) {
    return;
  }

  if (!rfid.PICC_ReadCardSerial()) {
    return;
  }

  printCardUID();

  if (isAuthorizedCard()) {
    openGate();
  } else {
    Serial.println(F("Access denied"));

    if (!gateIsOpen) {
      digitalWrite(LED_RED_PIN, HIGH);
      digitalWrite(LED_GREEN_PIN, LOW);
    }
  }

  rfid.PICC_HaltA();
  rfid.PCD_StopCrypto1();
}

void setup() {
  Serial.begin(115200);

  pinMode(LED_GREEN_PIN, OUTPUT);
  pinMode(LED_RED_PIN, OUTPUT);

  gateServo.attach(SERVO_PIN);
  closeGate();

  SPI.begin();
  rfid.PCD_Init();

  Serial.println(F("Smart garage ready. Scan an RFID card."));
}

void loop() {
  checkRFID();

  if (gateIsOpen && millis() - gateOpenedAt >= OPEN_TIME_MS) {
    closeGate();
  }
}

```
