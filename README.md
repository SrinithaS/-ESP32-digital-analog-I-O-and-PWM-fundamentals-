# ESP32 Digital/Analog I/O and PWM Fundamentals

## Aim
To develop a basic ESP32 application using GPIO, ADC, PWM and serial monitoring.

## Learning Objectives
- Configure ESP32 GPIO as input/output.
- Read an analog voltage with ADC.
- Generate PWM using LEDC/analogWrite according to the installed Arduino-ESP32 core.
- Understand 3.3 V logic and pin restrictions.

## Required Components / Software
- ESP32 DevKit
- LED + 220/330 ohm resistor
- Button
- 10 kOhm potentiometer
- Breadboard
- USB cable

## Theory
ESP32 GPIOs can be configured as inputs or outputs and the Arduino-ESP32 core provides GPIO, ADC and PWM APIs.

Pin availability varies by board, so students should use the exact board pinout.

ESP32 logic is 3.3 V; 5 V sensor outputs must not be connected directly to a GPIO unless properly level shifted.

## Connection / Tag Table

| Point | Connection / Tag | Purpose |
|---|---|---|
| LED | GPIO 2 → resistor → LED → GND | Output; use a safe GPIO for the selected board |
| Button | GPIO 4 → button → GND | INPUT_PULLUP |
| Potentiometer | Wiper → GPIO 34 or another ADC-capable input on the selected classic ESP32 board | Use a 0–3.3 V range |

## Procedure
1. Select the board in Arduino IDE and verify the serial port.
2. Wire the LED, button and potentiometer.
3. Upload the program.
4. Observe ADC values in Serial Monitor.
5. Press the button to enable/disable PWM brightness.
6. If the selected board differs, change GPIO numbers to match its pinout.

## Program / Logic

```cpp

const int LED_PIN = 2;
const int BUTTON_PIN = 4;
const int ADC_PIN = 34;

void setup() {
  pinMode(LED_PIN, OUTPUT);
  pinMode(BUTTON_PIN, INPUT_PULLUP);

  Serial.begin(115200);
}

void loop() {
  int button = digitalRead(BUTTON_PIN);
  int raw = analogRead(ADC_PIN);

  // Convert ADC value (0-4095) into PWM value (0-255)
  int pwm = map(raw, 0, 4095, 0, 255);

  // Button controls LED operation
  if (button == LOW) {
    analogWrite(LED_PIN, pwm);
  } 
  else {
    analogWrite(LED_PIN, 0);
  }

  // Display ADC and PWM readings
  Serial.print("ADC = ");
  Serial.print(raw);
  Serial.print(" | PWM = ");
  Serial.println(button == LOW ? pwm : 0);

  delay(200);
}

```

## Expected Output
- Potentiometer voltage → ADC reading → scaled PWM.
- Button released: LED OFF.
- Button pressed: LED brightness follows ADC.

## Output
Setup

<img width="642" height="463" alt="download" src="https://github.com/user-attachments/assets/efe2c56c-bec0-43ff-8482-bf0e56fa6fd4" />



Output

<img width="1000" height="684" alt="download" src="https://github.com/user-attachments/assets/d7d56388-9b81-4844-819e-b5d560509bde" />


## Result
The student successfully uses ESP32 GPIO, ADC and PWM in a simple control application.
