# smart_car_sys
#include <Wire.h>
#include <Adafruit_MPU6050.h>
#include <Adafruit_Sensor.h>
#include "BluetoothSerial.h"

BluetoothSerial SerialBT;

// Motor pins
const int IN1 = 25; 
const int IN2 = 26;
const int IN3 = 27; 
const int IN4 = 14;

// Sensors
const int trigPin = 5;  
const int echoPin = 18;
const int gasPin = 35;  
const int pirPin = 19;

Adafruit_MPU6050 mpu;
bool mpuFound = false;

unsigned long lastTime = 0;

void setup() {
  Serial.begin(115200);

  // Bluetooth name
  SerialBT.begin("ESP-Car");

  pinMode(IN1, OUTPUT); pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT); pinMode(IN4, OUTPUT);

  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(pirPin, INPUT);

  // MPU6050 init
  if (!mpu.begin()) {
    Serial.println("MPU6050 missing");
    mpuFound = false;
  } else {
    Serial.println("MPU6050 Ready");
    mpuFound = true;
  }
}

float getDistance() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);

  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  long duration = pulseIn(echoPin, HIGH, 25000);

  if (duration == 0) return 400;
  return duration * 0.034 / 2;
}

void loop() {

  // ===== Bluetooth Control =====
  if (SerialBT.available()) {
    char cmd = SerialBT.read();

    if (cmd == 'F') moveForward();
    else if (cmd == 'B') moveBackward();
    else if (cmd == 'L') turnLeft();
    else if (cmd == 'R') turnRight();
    else if (cmd == 'S') stopCar();
  }

  // ===== Safety ultrasonic =====
  float dist = getDistance();
  if (dist < 30 && dist > 2) {
    stopCar();
  }

  // ===== Sensor Output =====
  if (millis() - lastTime > 2000) {

    SerialBT.println("=== Sensors ===");
    SerialBT.print("Distance: "); SerialBT.println(dist);
    SerialBT.print("Gas: "); SerialBT.println(analogRead(gasPin));
    SerialBT.print("PIR: "); SerialBT.println(digitalRead(pirPin));

    if (mpuFound) {
      sensors_event_t a, g, temp;
      mpu.getEvent(&a, &g, &temp);
      SerialBT.print("Accel X: ");
      SerialBT.println(a.acceleration.x);
    } else {
      SerialBT.println("MPU not connected");
    }

    lastTime = millis();
  }
}

// ===== Movement functions =====
void moveForward() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}

void moveBackward() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}

void turnRight() {
  digitalWrite(IN1, HIGH); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, HIGH);
}

void turnLeft() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH); digitalWrite(IN4, LOW);
}

void stopCar() {
  digitalWrite(IN1, LOW); digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW); digitalWrite(IN4, LOW);
}
