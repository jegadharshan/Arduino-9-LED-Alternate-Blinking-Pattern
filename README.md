
#  Arduino 9 LED Alternate Blinking Pattern

##  Project Description
This project demonstrates an alternate blinking pattern using 9 LEDs connected to an Arduino Uno.

The LEDs blink in two alternating groups to create a simple LED lighting effect.

##  Components Required
- Arduino Uno
- 9 LEDs
- 9 × 220Ω Resistors
- Breadboard
- Jumper Wires

##  Pin Configuration

| LED Number | Arduino Digital Pin |
|------------|---------------------|
| LED 1      | Pin 4               |
| LED 2      | Pin 5               |
| LED 3      | Pin 6               |
| LED 4      | Pin 7               |
| LED 5      | Pin 8               |
| LED 6      | Pin 9               |
| LED 7      | Pin 10              |
| LED 8      | Pin 11              |
| LED 9      | Pin 12              |

##  Working Principle

**First Pattern:**
- LEDs connected to pins 4, 6, 8, 10, and 12 turn ON.
- LEDs connected to pins 5, 7, 9, and 11 remain OFF.

**Second Pattern:**
- LEDs connected to pins 5, 7, 9, and 11 turn ON.
- LEDs connected to pins 4, 6, 8, 10, and 12 turn OFF.

The process repeats continuously.

##  Arduino Code

```cpp
void setup() {
  pinMode(4, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
}

void loop() {
  digitalWrite(4, HIGH);
  digitalWrite(5, LOW);
  digitalWrite(6, HIGH);
  digitalWrite(7, LOW);
  digitalWrite(8, HIGH);
  digitalWrite(9, LOW);
  digitalWrite(10, HIGH);
  digitalWrite(11, LOW);
  digitalWrite(12, HIGH);

  delay(900);

  digitalWrite(4, LOW);
  digitalWrite(5, HIGH);
  digitalWrite(6, LOW);
  digitalWrite(7, HIGH);
  digitalWrite(8, LOW);
  digitalWrite(9, HIGH);
  digitalWrite(10, LOW);
  digitalWrite(11, HIGH);
  digitalWrite(12, LOW);

  delay(900);
}
```

##  Timing
- ON Duration: 900 milliseconds
- OFF Duration: 900 milliseconds

##  Learning Outcomes
- Understanding Arduino digital output pins.
- Learning LED interfacing.
- Understanding HIGH and LOW signals.
- Learning basic programming using `digitalWrite()` and `delay()`.

