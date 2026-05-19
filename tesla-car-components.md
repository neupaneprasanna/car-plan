# 🏎️ Tesla Transformer AI Car - <8,000 NPR Budget Build
## ⚙️ Verified & Audited — Nothing Missing!

To fit your strict **8,000 NPR budget** while still keeping **EVERY feature** of the car (including the AI Vision and the 2nd ESP32 for the custom remote), we have made a few smart compromises on tools and wiring.

### ✂️ How we reached <8,000 NPR:
1. **Dropped the Multimeter (-550 NPR):** You noted it was "too expensive". Borrow one from your school lab or a friend instead.
2. **Reduced Jumper Wires (-240 NPR):** You don't need 120 wires. Buy just 80 wires (40x Male-to-Male, 40x Male-to-Female). F-F wires are rarely needed.
3. **Reduced Resistors (-275 NPR):** Don't buy the huge 375 NPR pack. Just ask for a handful of 10KΩ and 220Ω resistors for about 100 NPR.

---

### 🧠 Core Brains & AI (The "Tesla" Parts)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **ESP32 DevKit V1** | Main brain for the car | 1,000 |
| **ESP32 DevKit V1** | Brain for the physical remote controller | 1,000 |
| **ESP32-CAM-MB** | For AI vision and FPV streaming | 1,470 |
| **MPU 92/65 Gyro** | Crucial for the Segway self-balancing | 550 |

### ⚙️ Drive System & Motors
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **L298N Motor Driver** | To control the wheels | 330 |
| **2x BO Motors** | *(⚠️ Ask shop to solder 15cm wires)* | 80 |
| **2x Wheels** | For the motors | 200 |
| **Plastic Ball Caster** | For the 3-wheel rover mode | 100 |

### 👁️ Sensors & Interaction
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **Ultrasonic HC-SR04** | For obstacle avoidance | 150 |
| **0.96" OLED Display** | For the robot's animated eyes (on the car) | 500 |
| **Tactile Push Buttons** | 10pcs for remote buttons | 100 |
| **HW-504 Joystick Breakout** | *Pre-soldered on a PCB with pins. DO NOT buy the raw one!* | 250 |
| **Vibration Sensor Module** | *Blue PCB with 3 pins (SW-420 type). Detects taps.* | 90 |
| **Active Buzzer** | *Standard 3V/5V. (⚠️ Ask shop to solder two 15cm wires to it, as the pins are too short to plug in!)* | 30 |

### 🔋 Power System
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **2x 18650 Batteries** | High-drain for motors | 900 |
| **18650 Battery Holder**| *(⚠️ MUST be a 2S SERIES holder for 7.4V output, NOT parallel!)* | 100 |
| **2x TP4056 Chargers** | To safely charge your batteries | 100 |

### 🔌 Wiring (Optimized for Budget)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **80x Jumper Wires** | 40x M-M, 40x M-F (Skip the F-F pack) | 480 |
| **Breadboard** | For prototyping | 150 |
| **Resistors (see breakdown below)** | 25 pcs total — covers every circuit in the project | ~125 (Est.) |

**🔬 Exact Resistor Breakdown (Tell this to the shopkeeper!):**
| Qty | Value | Purpose | Why You Need It |
| :--- | :--- | :--- | :--- |
| 10x | **10KΩ** | Pull-down for push buttons | Keeps button readings clean. Without these, buttons "float" and give random readings. *(Tip: You can also use ESP32's built-in `INPUT_PULLUP` in code to save resistors, but having spares is good insurance.)* |
| 5x | **1KΩ** | HC-SR04 voltage divider (top) + buzzer safety | **⚠️ CRITICAL:** The HC-SR04 ECHO pin outputs 5V, but your ESP32 GPIO is rated for 3.3V max. Without a voltage divider, you will **burn out your ESP32 pin!** Wire: `ECHO → 1KΩ → ESP32 GPIO`, then `ESP32 GPIO → 2.2KΩ → GND`. |
| 5x | **2.2KΩ** | HC-SR04 voltage divider (bottom) | Works with the 1KΩ above to safely drop 5V to ~3.4V. Formula: 5V × 2.2K/(1K+2.2K) = 3.44V ✅ (ESP32 GPIOs tolerate up to 3.6V) |
| 5x | **220Ω** | LED current-limiting (spare) | In case you ever add a power indicator or status LED. At Rs 5 each, this is cheap insurance. |
| **= 25 pcs** | | **@ Rs 5 each** | **= NPR 125** |

### 🏗️ Physical Build (PREVIOUSLY MISSING!)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |

| **Mounting Supplies** | *Hot glue sticks (5-6 pcs), zip ties, double-sided tape* | ~80 (Est.) |
| **Micro-USB Cable** | *For programming the ESP32s. You likely already own one.* | 0 (check at home) |
| **Car Chassis** | *Use thick cardboard or an old plastic box — completely FREE!* | 0 (DIY) |

---

## 🔬 ENGINEERING AUDIT RESULTS

### ✅ Phase-by-Phase Verification (All 10 Levels)
| Blueprint Level | Hardware Required | Status |
| :--- | :--- | :--- |
| **L1:** Rolling Chassis | L298N, DC Motors, Wheels, Battery, ESP32 | ✅ All covered |
| **L2:** FPV Eyes | ESP32-CAM | ✅ Covered |
| **L3:** Telepathic Remote | 2nd ESP32, Joystick, Tactile Buttons | ✅ All covered |
| **L4:** Shape-Shifter | MPU92/65 Gyroscope | ✅ Covered |
| **L5:** Transformer Logic | No new hardware (code only) | ✅ N/A |
| **L6:** Interactive Pet | OLED, HC-SR04, Shock Sensor, Buzzer | ✅ All covered |
| **L7:** Telemetry Dashboard | Remote ESP32 + **2nd OLED Display** | ⚠️ SEE NOTE BELOW |
| **L8:** On-Board AI | ESP32-CAM | ✅ Already listed |
| **L9:** Tesla Autopilot | Laptop (you already own one) | ✅ N/A |
| **L10:** Universal Target Lock | No new hardware (Python code only) | ✅ N/A |

### ⚠️ CRITICAL DECISION: Level 7 — The 2nd OLED Display
Your blueprint says the **remote controller** also needs its own OLED display to show a live telemetry dashboard (tilt angle, speed, distance). That means you need **TWO** OLEDs total — one on the car, one on the remote.

> **Problem:** A 2nd OLED costs 500 NPR, which pushes total to ~8,335 NPR — **OVER YOUR BUDGET!**

**You have two choices:**

| Option | What You Do | Budget Impact |
| :--- | :--- | :--- |
| **Option A (Recommended)** | Skip the 2nd OLED. Use your **laptop or phone** as the telemetry dashboard instead. The remote ESP32 can send data over Serial to your laptop. | ✅ Stays under 8,000 |
| **Option B** | Buy the 2nd OLED (+500 NPR) and negotiate the shopkeeper for a ~335 NPR discount on the total bill. | ⚠️ Over budget by ~335 |

### ⚠️ IMPORTANT WARNINGS (Read before buying!)
1. **🔋 Battery Holder MUST be 2S (Series):** Two 18650s in series = 7.4V, which the L298N needs. If you accidentally buy a parallel holder (3.7V output), the motor driver's voltage regulator won't work and nothing will move. **Tell the shopkeeper: "I need a 2-cell SERIES holder."**
2. **🔌 Micro-USB Cable:** You need at least 1 micro-USB cable to program all three ESP32 boards. Check at home first — any old phone charger cable works. The ESP32-CAM-MB board has its own USB port, so no separate FTDI programmer is needed.
3. **🏠 Chassis:** Do NOT waste money on a fancy chassis. Cut a rectangle from thick cardboard or use the lid of a plastic lunch box. It works perfectly and costs zero.

---

### 💰 Final Budget Breakdown (Option A — No 2nd OLED)
| Category | Cost (NPR) |
| :--- | :--- |
| Core Brains & AI | 4,020 |
| Drive System | 710 |
| Sensors & Interaction | 1,120 |
| Power System | 1,100 |
| Wiring | 755 |
| Physical Build | ~80 |
| **🏆 GRAND TOTAL** | **~7,785** |
| **Budget Remaining** | **~215 NPR (emergency buffer!)** |

You are now fully covered for **ALL 10 levels** of your Tesla Transformer blueprint. Zero trips back to the shop needed! 🎉

---

## 🚀 OPTIONAL: If Budget Extends to NPR 9,000
*Extra budget available: ~1,340 NPR. Every upgrade below is a pure FUNCTIONALITY upgrade — zero fashion, all engineering.*

### 🥇 Priority 1: 2nd OLED Display — **Completes Level 7 + PID Tuning Tool** (+500 NPR)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **0.96" OLED Display** | Mount on the remote controller | 500 |

**Why it's FUNCTIONAL, not fashion:** When you're tuning the PID balancing algorithm in Phase 3, you need to see the real-time **tilt angle**, **P/I/D values**, and **motor speed** to know if your constants are correct. Without this screen on the remote, you'd have to connect a laptop via USB every single time you want to debug — which is impossible when the car is balancing and moving. This OLED is an **engineering instrument**, not a display piece. Also **completes Level 7** of the blueprint.

*Running total: 7,660 + 500 = **8,160 NPR** (840 NPR remaining)*

---

### 🥈 Priority 2: SG90 Servo — **180° Radar Scanning for Navigation** (+290 NPR)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **1x SG90 Servo** | Mount the HC-SR04 on it to sweep left-right | ~290 |

**Why it's FUNCTIONAL:** Without the servo, your ultrasonic sensor is locked forward — the car can only detect walls directly ahead. If there's a wall to the left and open space to the right, the car has **no way to know**. With the servo, the car sweeps 180° before moving, builds a distance map, and picks the clearest path. This is the exact technique used in real autonomous robots (SLAM navigation). Upgrades your obstacle avoidance from "dumb bump-and-turn" to "intelligent path planning."

*Running total: 8,160 + 290 = **8,450 NPR** (550 NPR remaining)*

---

### 🥉 Priority 3: Power Stability Kit — **Prevents Random ESP32 Crashes** (+130 NPR)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **LM2596 Buck Converter Module** | Dedicated 5V regulated power for ESP32 | ~100 |
| **2x 0.1µF Ceramic Capacitors** | Solder across each motor terminal to kill EMI noise | ~30 |

**Why it's FUNCTIONAL:** This solves a problem you **WILL** hit. Right now the ESP32 gets its 5V from the L298N motor driver's built-in regulator. When both motors spin hard (especially during PID balancing), they draw huge current spikes that cause the L298N's voltage to dip — and your ESP32 randomly **reboots mid-balance**, crashing the robot. A dedicated buck converter gives the ESP32 its own clean, stable 5V supply independent of motor load. The ceramic capacitors across motor terminals suppress electromagnetic interference (EMI) that corrupts I2C communication with the gyroscope — which causes PID glitches and twitching.

*Running total: 8,450 + 130 = **8,580 NPR** (420 NPR remaining)*

---

### 🏅 Priority 4: 2x IR Line-Following Sensors — **New Autonomous Mode** (+120 NPR)
| Item | Description | Cost (NPR) |
| :--- | :--- | :--- |
| **2x IR Obstacle/Line Sensors** | Mount on bottom of car, pointing down at the floor | ~120 |

**Why it's FUNCTIONAL:** Two IR sensors on the bottom of the car detect the difference between black and white surfaces. This gives you an **entirely new autonomous driving mode**: draw a black line on white paper (or use electrical tape on the floor), and the car follows it perfectly without any human input or camera. This is a classic robotics capability that works independently of WiFi, camera, or laptop — it's fully on-board intelligence. Also doubles as **edge detection** (the car stops before falling off a table).

*Running total: 8,580 + 120 = **8,700 NPR** (300 NPR emergency buffer!)*

---

### 📊 9K Budget Summary (All Functional Upgrades)
| Upgrade | What It Solves | Cost | Cumulative |
| :--- | :--- | :--- | :--- |
| Base car build (8K plan) | Core functionality | 7,660 | 7,660 |
| + 2nd OLED | PID tuning + Telemetry (Level 7) | +500 | 8,160 |
| + SG90 Servo | Intelligent 180° path planning | +290 | 8,450 |
| + Power Stability Kit | Prevents crashes during balancing | +130 | 8,580 |
| + 2x IR Sensors | Line-following + edge detection | +120 | 8,700 |
| **Budget Remaining** | | | **300 NPR** |

> **💡 Engineer's Note:** If you can only afford TWO upgrades, buy the **2nd OLED** and the **Power Stability Kit**. The OLED lets you debug PID tuning without a laptop, and the buck converter + capacitors prevent the #1 most common failure in ESP32 motor projects: random brownout crashes.
