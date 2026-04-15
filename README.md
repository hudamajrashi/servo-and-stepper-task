# Servo & Stepper Motor Control (Arduino + ESP32)

## Overview

This project demonstrates:

* Controlling **5 Servo Motors** using Arduino
* Controlling a **Stepper Motor** using ESP32 + A4988 driver

---

# Task 1: 5 Servo Motors

## Objective

* Run Sweep motion for **2 seconds**
* Then hold all servos at **90°**

---

## Components

* Arduino Uno
* 5 × Servo Motors (SG90)

---

## Project Images

![5 Servo Moving](./5-servo-moving.png)
![5 Servo](./5-servo.png)

---

## Connections

Each servo:

* Red → 5V
* Brown/Black → GND
* Yellow → Pins (2, 3, 4, 5, 6)

---

## Code

```cpp
#include <Servo.h>

Servo s1, s2, s3, s4, s5;

void setup() {
  s1.attach(2);
  s2.attach(3);
  s3.attach(4);
  s4.attach(5);
  s5.attach(6);
}

void loop() {
  unsigned long start = millis();

  while (millis() - start < 2000) {
    for (int angle = 0; angle <= 180; angle += 5) {
      moveAll(angle);
      delay(20);
    }
    for (int angle = 180; angle >= 0; angle -= 5) {
      moveAll(angle);
      delay(20);
    }
  }

  moveAll(90);

  while (true);
}

void moveAll(int angle) {
  s1.write(angle);
  s2.write(angle);
  s3.write(angle);
  s4.write(angle);
  s5.write(angle);
}
```

---

# Task 2: Stepper Motor (ESP32 + A4988)

## Objective

1. Rotate:

   * 1 revolution clockwise
   * 1 revolution counterclockwise
2. Start slow → increase speed → reach max → stop

---

## Components

* ESP32
* Bipolar Stepper Motor (4-wire)
* A4988 Driver

---

## Project Images

![Stepper 1](./stepper-motor.png)
![Stepper 2](./stepper-motor-200.png)
![Stepper 3](./stepper-motor-250.png)

---

## Connections

### Control:

* STEP → GPIO 18
* DIR → GPIO 19

### Power:

* VDD → 3.3V
* VMOT → 5V
* GND → GND

### Important:

* EN → GND
* RESET + SLEEP → 3.3V

### Motor:

* A+ → 1A
* A- → 1B
* B+ → 2A
* B- → 2B

---

## Code

```cpp
#define STEP_PIN 18
#define DIR_PIN 19

void stepMotor(int steps, int delayTime) {
  for (int i = 0; i < steps; i++) {
    digitalWrite(STEP_PIN, HIGH);
    delayMicroseconds(delayTime);
    digitalWrite(STEP_PIN, LOW);
    delayMicroseconds(delayTime);
  }
}

void setup() {
  pinMode(STEP_PIN, OUTPUT);
  pinMode(DIR_PIN, OUTPUT);
}

void loop() {

  // Clockwise
  digitalWrite(DIR_PIN, HIGH);
  stepMotor(200, 1000);

  delay(500);

  // Counterclockwise
  digitalWrite(DIR_PIN, LOW);
  stepMotor(200, 1000);

  delay(500);

  // Acceleration
  digitalWrite(DIR_PIN, HIGH);
  for (int d = 2000; d > 500; d -= 300) {
    stepMotor(50, d);
  }

  while (true);
}
```

---
