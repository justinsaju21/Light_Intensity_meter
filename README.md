# Light Intensity Meter (IoT Dashboard)

This project implements a web-based Light Intensity Meter using an ESP32 microcontroller. It serves a responsive dashboard that displays real-time light sensor data from an LDR (Light Dependent Resistor).

## Features

- **Real-time Monitoring**: Visualizes light intensity as a percentage (0-100%) and categorizes it (Dark, Medium, Bright).
- **Web Dashboard**: Host a clean, responsive web interface directly on the ESP32.
- **RESTful API**: Provides JSON endpoints for sensor data and control.
  - `GET /sensorData`: Returns light percentage and device status.
  - `GET /powerToggle`: Toggles the logical power state of the monitor.
- **Interactive UI**:
  - **Dark/Light Mode**: User-toggleable themes.
  - **Power Control**: Soft "power" button to enable/disable data updates.
  - **Dynamic Elements**: Animated gauge arrow and status icons.
- **mDNS Support**: Accessible via `http://esp32.local` (network dependent).

## Hardware Requirements

- **ESP32 Development Board** (e.g., ESP32 DevKit V1)
- **LDR (Light Dependent Resistor)** (Photoresistor)
- **10kΩ Resistor** (for voltage divider, if using a raw LDR)
- Jumper wires and Breadboard

### Pinout

| Component | ESP32 Pin |
|-----------|-----------|
| LDR (Analog Out) | GPIO 34 |

*Note: Ensure your LDR is connected in a voltage divider configuration if using a bare sensor.*

## Software Requirements

- **Arduino IDE** (with ESP32 board manager installed)
- **Libraries**:
  - `WiFi` (Built-in)
  - `WebServer` (Built-in)
  - `ESPmDNS` (Built-in)
  - `ArduinoJson` (Install via Library Manager)

## Setup & Usage

1. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   ```

2. **Configuration**:
   - Open `Light_Intensity_Meter.ino`.
   - Update the WiFi credentials at the top of the file:
     ```cpp
     const char* ssid = "YOUR_SSID_HERE";
     const char* password = "YOUR_PASSWORD_HERE";
     ```

3. **Upload**:
   - Select your ESP32 board and port in Arduino IDE.
   - Click **Upload**.

4. **Run**:
   - Open the Serial Monitor (115200 baud).
   - Wait for the connection message:
     ```
     Connected to <SSID>
     IP address: 192.168.1.X
     ```
   - Open your web browser and navigate to the IP address shown or `http://esp32.local`.

## API Documentation

### Get Sensor Data
**Endpoint:** `/sensorData`
- **Method:** `GET`
- **Response:**
  ```json
  {
    "lightPercent": 75
  }
  ```
  *(Returns 503 if "power" is off, or 500 on sensor error)*

### Toggle Power
**Endpoint:** `/powerToggle`
- **Method:** `GET`
- **Response:**
  ```json
  {
    "power": true
  }
  ```

## License

This project is open-source. Feel free to modify and use it for your own IoT projects.
