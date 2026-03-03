# ESP32 3D Pin Configurator & Web Server

<div align="center">
  <h3>An immersive, real-time 3D IoT interface powered by ESP32, WebSockets, and Three.js</h3>
</div>

## 🌟 Overview

This project showcases a full-stack IoT application that bridges the gap between hardware and a modern, interactive web interface. The core of the system is an ESP32 microcontroller running an asynchronous web server, serving a Vite + Three.js frontend directly from its SPIFFS memory. Users can interact with a 3D model of the ESP32 in their browser to visualize and configure GPIO pins in real-time.

## ✨ Features

- **Asynchronous Web Server**: High-performance HTTP and WebSocket handling on the ESP32 using `ESPAsyncWebServer`.
- **Real-Time 3D Visualization**: An interactive 3D model of the ESP32 DevKit V1 rendered in the browser with **Three.js**, allowing users to select and configure pins seamlessly.
- **Modern Frontend**: The client interface is built with **Vite**, **Tailwind CSS**, and modern JavaScript standards.
- **Persistent Storage**: Frontend assets and 3D models are stored in the ESP32's **SPIFFS** (SPI Flash File System).
- **Real-Time Communication**: Instant updates between the web client and the ESP32 hardware via **WebSockets**.

## 🛠️ Technology Stack

**Hardware & Firmware:**
- ESP32 (DevKit V1)
- C++ (Arduino Framework)
- FreeRTOS / AsyncWebServer
- SPIFFS

**Frontend:**
- JavaScript (ES6+ Modules)
- Three.js (WebGL 3D Rendering)
- Vite (Build Tool)
- Tailwind CSS (Styling)
- WebSockets API

**3D Modeling:**
- Blender / FreeCAD (for ESP32 model preparation)

## 📁 Project Structure

```text
├── ESP32_DevKitV1/      # 3D source files and models (FreeCAD, STEP, OBJ)
├── esp32 proj/          # Vite + Three.js Frontend Source Code
│   ├── src/             # JavaScript modules and Three.js code
│   ├── index.html       # Entry point for the modern web UI
│   └── style.css        # Tailwind configurations and UI styling
└── webserver/
    └── sketch_aug22a/   # Arduino C++ Firmware
        ├── data/        # SPIFFS upload output featuring the minified frontend
        └── sketch_aug22a.ino # Main ESP32 application logic
```

## 🚀 Getting Started

### Prerequisites
- [Arduino IDE](https://www.arduino.cc/en/software) with ESP32 board support installed.
- Required Arduino Libraries: `WiFi`, `ESPAsyncWebServer`, `AsyncTCP`, `ArduinoJson`.
- [Node.js](https://nodejs.org/) (for modifying the Vite frontend).

### 1. Build the Frontend
Navigate to the frontend directory to customize the UI or build it for production:
```bash
cd "esp32 proj"
npm install
npm run build
```
The output files will be generated and need to be copied into the Arduino `data` folder.

### 2. Upload SPIFFS Data
Place the built frontend files (`index.html`, CSS, JS, and 3D models) into the `webserver/sketch_aug22a/data/` directory.

Use the **ESP32 Sketch Data Upload** tool in the Arduino IDE to format and upload this directory to the ESP32's SPI flash memory.

### 3. Flash the Firmware
Open `webserver/sketch_aug22a/sketch_aug22a.ino` in the Arduino IDE.
- Update your Wi-Fi credentials (`ssid` and `password`).
- Connect the ESP32 via USB.
- Select your specific ESP32 board model and correct COM port.
- Compile and upload the sketch.

### 4. Connect
Open the Serial Monitor (115200 baud) to find the local IP address of your ESP32. Navigate to that IP address in any modern web browser to interact with the 3D pin configurator!

---

*This project was developed to demonstrate full-stack engineering capabilities, incorporating embedded systems, real-time networking, and advanced web graphics.*
