# Real-Time Gas Monitoring and Ventilation

Arduino Uno firmware for a kitchen ventilation prototype. It uses temperature and humidity to control a DC fan and an MQ-2 analog input to detect sustained gas or smoke readings. A confirmed alarm runs the fan at full speed, displays a warning on the LCD, pulses a buzzer, and attempts to send an SMS and place a call through a SIM800L modem.

## Operating modes

| Mode | Behavior |
| --- | --- |
| Automatic | Uses the higher fan level requested by the DHT22 temperature and humidity readings. A three-second timer gates fan activation and shutoff. |
| Manual | Cycles through low, medium, high, off, and back to automatic using a push button. |
| Alarm | Overrides both normal modes when the MQ-2 reading stays above 300 for at least three seconds. A reading of 300 or lower clears the alarm and allows another notification attempt on the next event. |

The automatic fan levels use the following thresholds. Each threshold must be exceeded, and the highest applicable level wins.

| Fan level | Temperature | Relative humidity | Fan PWM (0–255) |
| --- | ---: | ---: | ---: |
| Low | 30 °C | 77% | 130 |
| Medium | 35 °C | 82% | 190 |
| High | 40 °C | 90% | 255 |

## Hardware and wiring

| Component | Arduino Uno connection |
| --- | --- |
| DHT22 data | D2 |
| MQ-2 analog output | A0 |
| Push button | D3 to ground, using the internal pull-up |
| L298N motor driver | ENA to D9, IN1 to D4, IN2 to D5 |
| Passive buzzer | D10 |
| SIM800L | Arduino RX on D7 to modem TX, Arduino TX on D8 to modem RX |
| 16×2 I²C LCD | SDA and SCL, with address `0x20` configured in the sketch |

Use a shared ground between the Arduino, modules, and external supplies. The prototype uses a 12 V DC fan driven by the L298N and a separate supply for the SIM800L. Check the modem board's power and logic-level requirements before wiring it. SMS and voice calls require a compatible SIM and 2G service.

## Build and upload

1. Install the [Arduino IDE](https://www.arduino.cc/en/software) and the Arduino AVR Boards package.
2. Install **DHT sensor library** by Adafruit, its **Adafruit Unified Sensor** dependency, and a **LiquidCrystal_I2C** library that supports `lcd.init()`. The Arduino AVR core supplies `Wire` and `SoftwareSerial`.
3. Open [`smart_chimney.ino`](code/smart_chimney.ino). If the IDE asks to move the sketch into a folder named `smart_chimney`, use a local copy in a matching folder.
4. Set `phoneNumber` in `sendSMSAndCall()` to your test recipient before running the alarm path. Set the LCD address to match your I²C module if needed.
5. Select **Arduino Uno** and the correct serial port, then upload. Open Serial Monitor at **9600 baud** to view firmware logs.

## Bench checks

- Verify that the LCD displays temperature, humidity, and fan status in automatic mode.
- Use short button presses to check the manual sequence and return to automatic mode.
- After the MQ-2 stabilizes, use a controlled analog test input on A0 to verify alarm timing and output behavior. Confirm SMS receipt and the incoming call on the test phone.

The default gas threshold of 300 is a raw ADC count. Calibrate it against your sensor and operating conditions. The GSM routine pauses sensor polling while it sends commands and does not verify the modem responses. Treat the project as a bench prototype and use a certified detector for safety-critical monitoring.

## Project photos

### Circuit setup

![Circuit setup](images/pic%201.png)

### Hardware setup

![Hardware setup](images/pic%202.png)

### Working prototype

![Working prototype](images/working%20model.png)

## Contributors

- Gandrala Venkata Satya Sreepada - <https://github.com/satyasreepada1101>
- Grandhi Ananya - <https://github.com/GrandhiAnanya>
- Jahnavi S - <https://github.com/JahnaviSatish>
