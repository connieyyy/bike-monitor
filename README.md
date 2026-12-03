# Bike Monitor

## Hardware Components

The bike monitor uses an ESP32 to detect movement, trigger an alarm, and communicate status updates to the user over Wi-Fi.

| Component | Purpose |
|---|---|
| ESP32 DOIT DevKit V1 | Main microcontroller; processes sensor data and controls the system |
| MPU6050 | Detects acceleration and movement |
| OLED Display | Displays system status and sensor information |
| LED | Provides a visual alert when movement is detected |
| Passive Buzzer | Provides an audible alarm |
| Push Buttons | Allow the user to interact with the system |
| Breadboard and jumper wires | Connect hardware components |
| USB cable | Powers and programs the ESP32 |

## Wiring

Connect the components to the ESP32 according to the following pin assignments.

### Pin Connections

| Component | Component Pin | ESP32 GPIO |
|---|---|---|
| MPU6050 | SDA | GPIO 21 |
| MPU6050 | SCL | GPIO 22 |
| MPU6050 | VCC | 3.3V |
| MPU6050 | GND | GND |
| OLED Display | SDA | GPIO 21 |
| OLED Display | SCL | GPIO 22 |
| OLED Display | VCC | 3.3V (if supported by module) |
| OLED Display | GND | GND |
| LED 1 (Red) | Signal | GPIO 2 |
| LED 2 (Yellow) | Signal | GPIO 4 |
| LED 3 (Green) | Signal | GPIO 15 |
| Passive Buzzer | Signal | GPIO 27 |
| Button 1 | Signal | GPIO 32 |
| Button 2 | Signal | GPIO 33 |

**Additional wiring notes:**
- The MPU6050 and OLED share the ESP32's I2C bus.
- Connect button inputs to GND when pressed. The firmware uses `INPUT_PULLUP`.
- Use an appropriate current-limiting resistor for each external LED.
- Connect all components to a common GND.
- If using the potentiometer or servo, document their connections separately. The potentiometer uses GPIO 34, and the servo signal uses GPIO 13. The servo should use an appropriate external 5V supply with a shared ground.

<img width="584" height="1076" alt="Screenshot 2026-12-03 at 1 24 36 PM" src="https://github.com/user-attachments/assets/bd98bd3a-c220-4a92-8f96-af6e91dc9b7b" />

## Software Requirements

- [Visual Studio Code](https://code.visualstudio.com/)
- [PlatformIO IDE Extension](https://platformio.org/install/ide?install=vscode)
- ESP32 DOIT DevKit V1
- Arduino framework
- Wi-Fi connection for MQTT communication

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/connieyyy/bike-monitor.git
   ```

2. Open the project in Visual Studio Code.

3. Install the PlatformIO IDE extension.

4. Connect the ESP32 to your computer using a USB cable.

5. Verify that the PlatformIO project configuration targets the ESP32 DOIT DevKit V1 and uses the Arduino framework.

6. Build and upload the firmware using PlatformIO.

## Configuration

The bike monitor requires Wi-Fi and MQTT credentials to communicate with the MQTT broker.

1. Configure the Wi-Fi SSID and password.
2. Configure the MQTT broker host and credentials.
3. Provision the credentials to the ESP32 using the project's provisioning procedure.
4. Ensure the appropriate MQTT CA certificate is configured for TLS verification.

**Important:** Do not commit Wi-Fi passwords, MQTT credentials, or other secrets to the repository.

## Running the Project

1. Connect the ESP32 to a power source.
2. Open the PlatformIO Serial Monitor.
3. Wait for the ESP32 to initialize its sensors and connect to Wi-Fi and the MQTT broker.
4. Monitor the OLED display and Serial Monitor for system status.
5. Move the MPU6050 to test motion detection.
6. Verify that movement beyond the configured threshold triggers the LED and buzzer.
7. Verify that telemetry is published to the MQTT broker when connected.

## Troubleshooting

| Issue | Possible Solution |
|---|---|
| ESP32 does not connect to Wi-Fi | Check Wi-Fi credentials and network availability |
| MQTT connection fails | Verify broker credentials, hostname, and CA certificate |
| MPU6050 is not detected | Check SDA, SCL, power, and I2C connections |
| OLED display is blank | Check I2C wiring and display address |
| LED or buzzer does not activate | Verify GPIO connections and component polarity |

## Configuration

PlatformIO loads the cloud credentials from a local `.env` file at build time.
Copy `.env.example` to `.env`, replace the placeholder values, and build or
upload the firmware:

```sh
cp .env.example .env
pio run -t upload
```

The `.env` file is ignored by Git. Values are compiled into the firmware and
used as defaults only when no credentials are already stored in the ESP32's
NVS. Use the `PROVISION` serial command to replace them, or `FORGET` followed by
a restart to make the current build defaults apply again.
