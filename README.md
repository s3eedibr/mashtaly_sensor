# Mashtaly Sensor

ESP8266 firmware that reads soil moisture and sends it to Firebase, where the [Mashtaly app](https://github.com/s3eedibr/mashtaly_app) picks it up. An RGB LED shows the state of the soil without opening the app.

<!-- Add a photo of the sensor to docs/ and place it here:
<img src="docs/sensor.jpg" width="400" alt="The Mashtaly sensor in a pot">
-->

## How it works

1. On first boot, the board opens its own Wi-Fi hotspot so you can connect it to your network. No code change needed.
2. It gets the ID of the user who paired it from the app, through dweet.io.
3. About every five seconds, it reads the sensor and writes the value to `users/{uid}/measurement` in the Realtime Database.

| LED | Value | Soil |
|:--|:--|:--|
| Green | 25 or less | Wet |
| Yellow | 26 to 75 | Average |
| Red | Above 75 | Dry |

## Wiring

| Part | Pin |
|:--|:--|
| Soil moisture sensor (analog) | A0 |
| LED red | D2 (GPIO 4) |
| LED green | D5 (GPIO 14) |
| LED blue | D6 (GPIO 12) |
| Wi-Fi reset button | D3 (GPIO 0) |

## Set it up

1. Install the ESP8266 board package in the Arduino IDE.
2. Install these libraries: `FirebaseESP8266`, `WiFiManager`, and `ArduinoJson`.
3. In `SensorCode.ino`, fill in your Firebase API key, database URL, and the email and password of a Firebase user made for the sensor. Don't commit them.
4. Upload the sketch, then join the board's hotspot to choose your Wi-Fi.

To move the sensor to another network, press the reset button. It clears the saved Wi-Fi and restarts.

The raw reading is scaled for the sensor we used. Another sensor may need a different formula in `loop()`.

## Related

- [mashtaly_app](https://github.com/s3eedibr/mashtaly_app): the mobile app
- [mashtaly_dashboard](https://github.com/s3eedibr/mashtaly_dashboard): the admin dashboard

Graduation project at The Hashemite University, 2023–2024.
