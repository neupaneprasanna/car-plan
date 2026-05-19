# 🤖 PROJECT ARES: The "Tesla" Transformer Bot
**Product Vision:** Build a commercial-grade, dual-mode (Rover/Segway), autonomous tracking drone.
**Estimated Commercial Value:** NPR 25,000 - 35,000
**Total Hardware Cost:** ~NPR 5,000

This blueprint outlines the exact engineering progression to turn raw electrical components into a university-level mechatronics system with Tesla-style autonomous A.I. 

---

## 🏎️ Phase 1: The Mechanical Foundation
*Building the physical body and establishing basic motor control.*

### Level 1: The Rolling Chassis
*   **Hardware:** L298N Motor Driver, DC Motors, Wheels, Battery, 1st ESP32.
*   **Goal:** Wire the power distribution safely. Write basic C++ code to make the ESP32 send PWM signals to the L298N to drive forward, reverse, left, and right on command.
*   **Milestone:** You have a "dumb" remote control car driven by pre-programmed code.

### Level 2: The "Eyes" (FPV Integration)
*   **Hardware:** ESP32-CAM.
*   **Goal:** Mount the camera on the car. Code the ESP32-CAM as an independent Web Server (STA Mode) streaming QVGA video directly to your laptop's browser.
*   **Milestone:** You can drive the car from your laptop keyboard while watching the live video feed. It is now a spy rover.

---

## 📡 Phase 2: The Communications Network
*Upgrading from standard Wi-Fi to high-performance radio.*

### Level 3: The "Telepathic" Remote
*   **Hardware:** 2nd ESP32, Joystick Module, Tactile Buttons.
*   **Goal:** Ditch the laptop keyboard. Build a physical handheld remote. Write code to link the Remote ESP32 to the Car ESP32 using the **ESP-NOW** protocol. 
*   **Milestone:** You can drive the car with 0ms latency up to 200 meters away, even if the Wi-Fi video stream drops.

---

## ⚖️ Phase 3: The Physics Engine
*This is where toy cars become advanced robotics.*

### Level 4: The Shape-Shifter (Inverted Pendulum)
*   **Hardware:** MPU92/65 Gyroscope.
*   **Goal:** Stand the car vertically on two wheels. Dedicate **Core 0** of the ESP32 purely to reading the Gyroscope. Write a **PID Controller** mathematical loop to twitch the wheels 1,000 times a second.
*   **Milestone:** The robot balances perfectly on two wheels like a Segway. You can physically push it, and it will catch itself. 

### Level 5: The "Transformer" Logic
*   **Goal:** Write hybrid code. If the Gyro reads 0° (flat), use standard RC car controls. If the Gyro reads 90° (vertical), instantly activate the PID balancing loop.
*   **Milestone:** You can drop the robot flat or stand it up, and its brain automatically knows which physics engine to use.

---

## 🎭 Phase 4: The "Personality" Suite
*Giving the robot a face, a voice, and physical reactions.*

### Level 6: The Interactive Pet
*   **Hardware:** OLED Display, HC-SR04 (Ultrasonic), Shock Sensor, Buzzer.
*   **Goal:** 
    *   Wire all components to **Core 1** of the ESP32 (so the balancing on Core 0 never crashes).
    *   Draw "Eyes" on the OLED that blink.
    *   Code the Ultrasonic sensor: If an object is < 15cm away, the robot rolls backward (Scaredy-cat mode).
    *   Code the Shock sensor: A tap on the head wakes the robot up.
*   **Milestone:** The robot reacts to its environment and feels "alive."

### Level 7: The Telemetry Dashboard
*   **Hardware:** Remote Controller (2nd ESP32) + OLED Display.
*   **Goal:** The balancing robot constantly beams its internal data (Tilt Angle, Speed, Distance to wall) back to your remote controller. The remote's OLED displays a live dashboard.
*   **Milestone:** You have a NASA-style two-way communication system.

---

## 🧠 Phase 5: The Artificial Intelligence (The Final Boss)
*Completely removing the human controller.*

### Level 8: On-Board A.I. (TinyML)
*   **Hardware:** ESP32-CAM.
*   **Goal:** Activate the built-in Facial Recognition model on the ESP32-CAM. Code it to trigger the main ESP32. If it sees you, the robot wiggles happily. If it sees a stranger, the buzzer alarms.
*   **Milestone:** The robot knows who its master is.

### Level 9: "Tesla" Autopilot (Python + OpenCV)
*   **Hardware:** Laptop.
*   **Goal:** Write a Python script on your laptop. Use OpenCV to analyze the live video stream. Code the laptop to recognize a specific color (like a Red Ball), calculate its coordinates, and send Wi-Fi steering commands (`TURN_LEFT`, `DRIVE_FORWARD`) back to the robot.
*   **Milestone:** The robot autonomously hunts and tracks objects across the room.

### Level 10: The Universal Target Lock (MediaPipe)
*   **Goal:** Upgrade the Python script using Google's **MediaPipe**. 
    *   Enable **Hand Tracking:** The robot follows the 21 joints of your hand. 
    *   Enable **Gesture Control:** Making a fist hits the brakes. Pointing left makes it turn left.
*   **THE FINAL MILESTONE:** You have built a fully autonomous, self-balancing, gesture-controlled tracking drone worth NPR 35,000. 
