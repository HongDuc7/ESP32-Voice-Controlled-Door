# ESP32 Voice-Controlled Door

A two-panel door prototype for the **Embedded System Design (CE224)** course at the University of Information Technology, VNU-HCM. Each panel has a servo driven by the ESP32. Google Home sends requests through Arduino Cloud to open or close either panel, set an auto-close timer, or adjust how fast the panels move.

![Two-panel door prototype](Imagine/Physical%20Design/z7293595918712_250c29a15df543586c1e9d0bb8487912.jpg)

## How it works

**Control flow** · Google Assistant or Google Home → Arduino Cloud → ESP32 over Wi-Fi → left and right servos

Arduino Cloud exposes the three controls below as dimmable light variables. The ESP32 reads their switch and brightness fields. Google Home routines can give the controls familiar voice phrases such as “Mở cửa”. [Arduino Cloud integration guide](https://docs.arduino.cc/arduino-cloud/integrations/google-home/)

| Cloud variable | Switch | Brightness |
| --- | --- | --- |
| `leftDoor` | Opens or closes the left panel | Minutes before auto-close. Zero leaves the timer off. |
| `rightDoor` | Opens or closes the right panel | Minutes before auto-close. Zero leaves the timer off. |
| `speedDoor` | Enables speed adjustment | Values 1–99 set the delay between servo steps. The firmware sends the target angle directly when the switch is off or the value is 0 or 100. |

The panels face opposite directions, so their open and closed angles are mirrored. The firmware sends both closed angles at startup and counts down each panel’s timer independently.

## Hardware

| Part | Connection |
| --- | --- |
| DOIT ESP32 DEVKIT V1 | Wi-Fi and the Arduino Cloud sketch. |
| Left servo | PWM signal on GPIO 12. |
| Right servo | PWM signal on GPIO 13. |
| Servo power supply | Use a supply sized for both servos. Connect its ground to ESP32 ground. |

## Getting started

1. In Arduino IDE, install the ESP32 board package and select **DOIT ESP32 DEVKIT V1**. Install **ArduinoIoTCloud**, **Arduino_ConnectionHandler**, and **ESP32Servo**.
2. Add the ESP32 to Arduino Cloud. Create a Thing and add `leftDoor`, `rightDoor`, and `speedDoor` as read/write **Dimmable Light** variables that update on change. [ESP32 setup guide](https://docs.arduino.cc/arduino-cloud/devices/add-esp32-esp8266/)
3. Open [AutomaticDoor.ino](firmware/AutomaticDoor/AutomaticDoor.ino). Copy [arduino_secrets.example.h](firmware/AutomaticDoor/arduino_secrets.example.h) to `arduino_secrets.h` in the sketch folder. Fill in your Wi-Fi details, Arduino Cloud device ID and secret device key.
4. Upload the sketch and open the serial monitor at **9600 baud**. Check each panel’s direction and range on the prototype. Link Arduino in Google Home and add routines for your chosen commands.

## Repository structure

| Path | Contents |
| --- | --- |
| [firmware/AutomaticDoor](firmware/AutomaticDoor) | ESP32 sketch, Cloud property definitions and a local configuration template. |
| [Imagine](Imagine) | Photos of the prototype and screenshots from the Google Home and Arduino Cloud setup. |
| [Driver](Driver) | CP210x USB-to-serial drivers from the original course setup. |
