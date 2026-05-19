# The Ultimate Hardware & IoT Project Masterlist

This is your master roadmap for the next 9 months. It contains projects ranging from absolute beginner to world-class IoT systems, all achievable with your ESP32 kit. 

**Status Legend:**
*   🔴 Not Started
*   🟡 In Progress
*   🟢 Completed

---

## Level 1: The Basics (Learning Pins & Code)
*Get comfortable with the breadboard, writing code, and basic electronics.*

*   [ ] **1. "Hello World" Blink:** Make a Red LED flash every second. (ESP32, LED)
*   [ ] **2. Morse Code SOS Flasher:** Program an LED and Buzzer to output the S-O-S pattern. (LED, Buzzer)
*   [ ] **3. Push-Button Logic:** Turn an LED on only while holding a button. (Button, LED)
*   [ ] **4. The Clapper:** Clap your hands to toggle an LED on/off. (Sound Sensor, LED)
*   [ ] **5. Touch Lamp:** Touch a wire/sensor to turn on a light. (Touch Sensor, LED)
*   [ ] **6. Magnetic Door Sensor:** LED turns on when a magnet moves away. (Reed Switch/Hall Sensor, Magnet)
*   [ ] **7. Automatic Night Light:** White LED turns on automatically in the dark. (Photoresistor, LED)
*   [ ] **8. The "Tape Measure":** Measure distance to wall and print to computer. (HC-SR04)
*   [ ] **9. Fire Alarm Prototype:** Buzzer screams when a flame is detected. (Flame Sensor, Buzzer)
*   [ ] **10. First Screen Output:** Print "Hello Nepal" and a smiley face. (OLED Display)
*   [ ] **11. LED Breathing Effect:** Make an LED slowly fade in and out like a sleeping MacBook. Learn PWM. (ESP32, LED)
*   [ ] **12. RGB Mood Lamp:** Cycle through rainbow colors smoothly on the RGB LED. (RGB LED)
*   [ ] **13. Knock Detector:** Detect a knock on the desk using the vibration/shock sensor and flash an LED. (Shock Sensor, LED)

---

## Level 2: Intermediate Gadgets (Games & Displays)
*Combine multiple sensors to make standalone gadgets.*

*   [ ] **14. Reaction Time Game:** Wait for the Green LED, press the button as fast as you can. OLED shows your time in milliseconds. (LEDs, Button, OLED)
*   [ ] **15. Digital Dice:** Press a button, OLED rolls a random number 1-6 with animation. (Button, OLED)
*   [ ] **16. Laser Tripwire Alarm:** If someone breaks the laser beam, trigger the buzzer. (Laser Emitter, Photoresistor, Buzzer)
*   [ ] **17. Digital Spirit Level:** Tilt the breadboard, and a "bubble" moves on the OLED screen. (MPU92/65 Gyro, OLED)
*   [ ] **18. Color Mixing Studio:** Use buttons to mix Red, Green, and Blue light values on the RGB module. (Buttons, RGB LED)
*   [ ] **19. Heartbeat Visualizer:** Put your finger on the sensor, watch a heart icon pulse on the screen. (Heartbeat Sensor, OLED)
*   [ ] **20. Smart Fan Controller:** If room temp goes above 30°C, spin a DC motor. (DHT11, DC Motor, L298N)
*   [ ] **21. Password Relay Lock:** Enter a 3-button secret code to "click" the relay. (3x Buttons, Relay)
*   [ ] **22. Tilt-Controlled "Pong" Game:** Play a basic game on the OLED by tilting the whole breadboard left and right. (MPU92/65, OLED)
*   [ ] **23. "Simon Says" Memory Game:** LEDs flash a random pattern. You repeat it with buttons. Each round adds one more step. High score on OLED. (4x LEDs, 4x Buttons, OLED, Buzzer)
*   [ ] **24. Musical Instrument (Theremin):** Wave your hand closer or farther from the ultrasonic sensor to change the pitch of the passive buzzer — like playing air guitar. (HC-SR04, Passive Buzzer)
*   [ ] **25. Gesture-Controlled LED Bar:** Tilt your hand left = LEDs light up left-to-right. Tilt right = the opposite. Like a magic wand. (MPU92/65, 4x LEDs)
*   [ ] **26. Digital Compass:** Show a live compass needle on the OLED that always points North. Walk around the room and watch it move. (MPU92/65, OLED)
*   [ ] **27. Lie Detector (Galvanic Skin Response):** Measure the resistance of someone's sweaty fingers using two wires and the ADC pin. Display "LYING!" or "TRUTH" on the OLED. Fun party trick! (ESP32 ADC, OLED, Wires)
*   [ ] **28. Pomodoro Timer:** A physical study timer. 25 min work (Green LED), 5 min break (Red LED). Buzzer rings at each transition. OLED shows countdown. (OLED, LEDs, Buzzer, Button)

---

## Level 3: Robotics (Movement & Autonomy)
*Assemble the cardboard chassis and bring it to life.*

*   [ ] **29. Basic Motor Driver Test:** Wheels spin forward, pause, spin backward. (L298N, 2x Motors)
*   [ ] **30. The Line Follower:** Car autonomously follows a black tape track on the floor. (Tracking Sensors, Car Kit)
*   [ ] **31. Edge-Avoiding Robot:** Car drives on a table and stops/reverses before falling off the edge. (Tracking Sensors looking down)
*   [ ] **32. Light-Seeking Robot:** Car steers towards the brightest light source in the room using two light sensors. (2x Photoresistors, Car Kit)
*   [ ] **33. Obstacle Avoider:** Car drives until it sees a wall, stops, looks left/right, picks the clear path, and continues. (HC-SR04 on a Servo, Car Kit)
*   [ ] **34. "Follow Me" Robot:** Car uses ultrasonic sensors to maintain exactly 20cm distance from your hand as you walk backward. (HC-SR04, Car Kit)
*   [ ] **35. Servo Radar Scanner:** Mount the ultrasonic on the servo. As it sweeps 180°, it prints a text-based "radar map" on your OLED. (Servo, HC-SR04, OLED)
*   [ ] **36. Maze Solver (Wall-Follower Algorithm):** Car enters a cardboard maze and finds the exit by always keeping its right side touching the wall. A real algorithm challenge! (HC-SR04, Car Kit)
*   [ ] **37. Speed-Controlled Car:** Use the rotary encoder as a physical "throttle knob." Turn it clockwise = car goes faster. Turn it counter-clockwise = car slows down. (Rotary Encoder, Car Kit)
*   [ ] **38. Self-Balancing Platform:** Mount the gyroscope on a servo. As you tilt the base, the servo compensates to keep a ball perfectly level on a small platform. Like a waiter carrying a tray! (MPU92/65, Servo)
*   [ ] **39. Gesture-Controlled Car:** Hold the gyroscope board in your hand. Tilt forward = car moves forward. Tilt left = car turns left. No buttons needed — pure magic! (MPU92/65, Car Kit, WiFi)

---

## Level 4: Internet of Things (IoT) & Web Dev
*Connect your hardware to the world. Build real web dashboards.*

*   [ ] **40. Wi-Fi Mobile Switch:** Turn a breadboard LED on/off from your phone's browser. (ESP32 WiFi)
*   [ ] **41. NTP Atomic Clock:** Fetch exact global time from the internet and display a ticking clock on the OLED. (ESP32 WiFi, OLED)
*   [ ] **42. Cloud Weather Logger:** Read room temp every 10 mins and send it to a Google Sheet automatically. Graph your room's temperature over a month! (DHT11, WiFi)
*   [ ] **43. Telegram Bot Smart Home:** Send a message ("Turn on fan") to a Telegram Bot on your phone, and the ESP32 triggers the Relay. (WiFi, Relay, Telegram API)
*   [ ] **44. YouTube/Insta Live Counter:** Fetch your live subscriber/follower count from the internet and show it on the OLED. (WiFi, OLED, APIs)
*   [ ] **45. Wi-Fi Remote Control Car:** Drive your car using a custom web dashboard with a virtual joystick on your phone. (Car Kit, WiFi Web Server)
*   [ ] **46. Commercial Water Tank Controller:** The sellable product. Monitor tank level, auto-trigger pump, beautiful web dashboard for the homeowner. (HC-SR04, Relay, WiFi)
*   [ ] **47. OTA (Over-The-Air) Update:** Upload new code to your ESP32 wirelessly over WiFi, without plugging in the USB cable ever again. (Advanced ESP32 feature)
*   [ ] **48. "Who's Home?" Presence Detector:** ESP32 scans WiFi for your family's phone MAC addresses. OLED shows "Dad: Home ✅, Mom: Away ❌". No app needed on their phones! (ESP32 WiFi scan)
*   [ ] **49. Earthquake Early Warning Display:** Fetch live earthquake data from the USGS API. If a quake above 5.0 hits anywhere near Nepal, the buzzer sounds and the OLED shows distance and magnitude. (WiFi, OLED, Buzzer, API)
*   [ ] **50. Crypto/Stock Price Ticker:** Fetch live Bitcoin or NEPSE stock prices and scroll them across the OLED like a stock exchange ticker board. (WiFi, OLED, API)
*   [ ] **51. Prayer/Adhan/Alarm Clock:** Fetch sunrise/sunset times from the internet for your city. Buzzer rings at specific prayer or alarm times. OLED shows the next upcoming event. (WiFi, OLED, Buzzer)
*   [ ] **52. ESP-NOW Walkie-Talkie Mesh:** Use both your ESP32 DevKit and ESP32-CAM as two separate nodes. Press a button on one to flash an LED on the other — wirelessly with no WiFi router needed. (2x ESP32s, ESP-NOW protocol)
*   [ ] **53. Electricity Bill Estimator:** Clamp a light sensor around your electricity meter's blinking LED. Count the blinks per hour and calculate real-time power usage in Watts. Display on OLED. (Photoresistor, OLED, WiFi)
*   [ ] **54. Personal Server Status Monitor:** Ping your portfolio website or any server every 30 seconds. OLED shows "🟢 ONLINE" or "🔴 DOWN!" with response time. Get a Telegram alert if it goes down. (WiFi, OLED, Telegram API)

---

## Level 5: Real-World Sellable Products
*Products that solve actual problems in Nepal. Build one, sell many.*

*   [ ] **55. Smart Poultry Egg Incubator:** Maintain exactly 37.5°C inside a thermocol box using DHT11 + Relay + Lightbulb. OLED shows temp/humidity. Auto-turns eggs using the servo every 4 hours. (DHT11, Relay, Servo, OLED)
*   [ ] **56. Retrofit 4-Channel Smart Home Hub:** Wire into existing switchboard. Control 4 appliances (lights, fans) from a custom phone web app. No need to replace wall switches. (ESP32, 4-Ch Relay, WiFi)
*   [ ] **57. Baby Cry / Glass Break Detector:** Use the sound sensor to detect loud, sustained noise. Send a Telegram alert to parents' phones. Could also be adapted as a security glass-break alarm. (Sound Sensor, WiFi, Telegram)
*   [ ] **58. Shop Customer Counter:** Mount HC-SR04 at a shop doorway. Count how many people enter and exit each day. Display daily totals on OLED. Send nightly report via Telegram. (HC-SR04, OLED, Telegram)

---

## Level 6: A.I. & Computer Vision (ESP32-CAM Required)
*Push the limits of what a tiny microcontroller can do.*

*   [ ] **59. Web Security Camera*:** Host a webpage that streams live video of your room. Access it from any device on your WiFi. *(ESP32-CAM)*
*   [ ] **60. FPV Spy Rover*:** Mount the camera on the car. Drive from your phone while watching the live video feed. Add "headlight" control for the built-in flash LED. *(ESP32-CAM)*
*   [ ] **61. Time-Lapse Nature Cam*:** Save a photo to the MicroSD card every hour. Watch a plant grow, clouds move, or a construction site progress over weeks. *(ESP32-CAM + MicroSD Card)*
*   [ ] **62. Telegram Photo Bot*:** Send "snap" to your Telegram bot, and the camera takes a photo and sends it back to your phone instantly. *(ESP32-CAM)*
*   [ ] **63. QR Code Scanner Lock*:** Show a specific QR code to the camera to trigger the door relay. Wrong QR = buzzer alarm. *(ESP32-CAM)*
*   [ ] **64. Color Tracking Robot*:** Program the camera to recognize the color "Red." The car autonomously steers to follow a red ball rolling on the floor. *(ESP32-CAM)*
*   [ ] **65. Facial Recognition Security*:** The camera detects a face. If it's you, it says "Welcome" on OLED and opens the relay. If unknown, it triggers an alarm and sends a photo to Telegram. *(ESP32-CAM)*
*   [ ] **66. Doorbell with Photo Log*:** When someone presses the button at your door, the camera takes a photo, saves it to the SD card with a timestamp, and sends a Telegram notification with the photo. *(ESP32-CAM)*
*   [ ] **67. Attendance System*:** Students show their face to the camera. The ESP32 recognizes them and logs their name and time to a Google Sheet. No ID cards needed. *(ESP32-CAM)*

---

## Level 7: "Mad Scientist" Experiments (Creative & Unique)
*The weird, wonderful, and genuinely impressive projects that make people say "Wait, you built THAT?!"*

*   [ ] **71. Air Drum Kit:** Attach the gyroscope to your hand. Swing your hand down = ESP32 detects the sharp acceleration and plays a drum sound through the buzzer. Different angles = different drums. (MPU92/65, Buzzer)
*   [ ] **72. Invisible Piano:** Line up 8 ultrasonic measurements across a table (by sweeping the servo). Each "zone" plays a different note on the passive buzzer when your hand is above it. (HC-SR04, Servo, Passive Buzzer)
*   [ ] **73. "Jarvis" Desk Assistant:** OLED displays a scrolling dashboard: current time (from NTP), room temperature, WiFi signal strength, and a motivational quote fetched from an API. All updating live. (OLED, DHT11, WiFi, APIs)
*   [ ] **74. Posture Corrector:** Tape the gyroscope to your back. If you slouch beyond 30° for more than 10 seconds, the buzzer gently vibrates to remind you to sit up straight. Track your posture score over the day. (MPU92/65, Buzzer)
*   [ ] **75. Anti-Theft Backpack Alarm:** Hide the ESP32 + gyroscope inside your bag. If someone picks it up or moves it while you're away (detected by sudden acceleration), a piercing buzzer alarm goes off. Disarm with a secret button combo. (MPU92/65, Buzzer, Buttons)
*   [ ] **76. Desk Pet / Tamagotchi:** Code a virtual pet on the OLED screen. Feed it by pressing a button. If you neglect it, it gets sad. The temperature sensor affects its mood (too hot = angry face). Tilt the board to make it "walk." (OLED, Button, DHT11, MPU92/65)
*   [ ] **77. Laser Harp:** Mount the laser emitter pointing at the photoresistor across a gap. Break the beam with your finger = play a note. Set up multiple "strings" using different analog thresholds. (Laser, Photoresistor, Passive Buzzer)
*   [ ] **78. "The Floor is Lava" Game:** OLED shows a side-scrolling game. Your character jumps when you physically slam the desk (detected by the shock/tilt sensor). Survive as long as possible. Score on screen. (Shock Sensor, OLED)
*   [ ] **79. Room Mapper:** Put the car in the center of a room. It rotates 360° using its motors while the ultrasonic sensor measures the distance to every wall. It draws a rough "floor plan" of the room on the OLED. (Car Kit, HC-SR04, OLED)
*   [ ] **80. Ghost Detector (Party Trick):** Use the temperature sensor, Hall sensor, and sound sensor together. If it detects a cold spot + magnetic anomaly + silence, the OLED displays "👻 ENTITY DETECTED" with dramatic LED flashing. Perfect for Halloween! (DHT11, Hall Sensor, Sound Sensor, OLED, LEDs)

---

## Level 8: 🎮 Gaming Arcade (The Fun Zone)
*Turn your OLED into a tiny retro gaming console. These are the projects you'll stay up until 3 AM building.*

### Classic Arcade Games (Button-Controlled)
*   [ ] **81. Flappy Bird Clone:** Tap a button to make a tiny bird flap upward on the OLED. Dodge the pipes. Score counter at the top. Buzzer beeps on every flap, screams on death. (OLED, Button, Buzzer)
*   [ ] **82. Snake Game:** Control a growing snake with 4 buttons (Up/Down/Left/Right). Eat the dot, grow longer, don't bite yourself. Classic Nokia vibes on your OLED! (OLED, 4x Buttons)
*   [ ] **83. Space Invaders:** Aliens march down the screen. Move your ship left/right with 2 buttons, shoot with a third. Buzzer plays explosion sounds. (OLED, 3x Buttons, Buzzer)
*   [ ] **84. Breakout / Brick Breaker:** Bounce a ball off a paddle to destroy bricks at the top. Use the rotary encoder as a smooth paddle controller — way better than buttons! (OLED, Rotary Encoder, Buzzer)
*   [ ] **85. Tetris:** The ultimate challenge. Falling blocks, rotate with one button, move with two. Clear lines and survive. If you can code Tetris, you can code anything. (OLED, 4x Buttons, Buzzer)
*   [ ] **86. Dino Runner (Chrome Offline Game):** A dinosaur runs across the OLED. Press a button to jump over cacti. Speed increases over time. Exactly like the Chrome browser offline game, but on real hardware! (OLED, Button, Buzzer)

### Motion-Controlled Games (Gyroscope-Powered)
*   [ ] **87. Tilt Maze / Labyrinth:** A tiny ball on the OLED screen rolls around based on how you tilt the breadboard. Guide it through a maze without falling into holes. Like those wooden marble maze toys! (MPU92/65, OLED)
*   [ ] **88. Racing Game:** A tiny car on the OLED drives forward automatically. Tilt the board left/right to steer and dodge obstacles coming toward you. (MPU92/65, OLED, Buzzer)
*   [ ] **89. Fruit Ninja (Shake Edition):** Fruits fly across the OLED screen. Shake the board sharply (detected by accelerometer) to "slice" them. Don't shake on the bombs! (MPU92/65, OLED, Buzzer)
*   [ ] **90. Gesture-Controlled Shooting Gallery:** Targets pop up randomly on the OLED. Tilt to aim a crosshair, press a button to shoot. Tracks hits, misses, and accuracy %. (MPU92/65, OLED, Button, Buzzer)

### Multiplayer & Physical Games
*   [ ] **91. Buzz Wire Game:** Use a wire bent into a curvy path and a loop handle. If the loop touches the wire, the buzzer screams and the OLED adds a "FAULT." Time yourself to complete the course. Real physical + digital hybrid game! (Buzzer, OLED, DIY wire loop)
*   [ ] **92. 2-Player Reflex Duel:** Both players have a button. A random LED lights up. First person to press their button wins the round. OLED keeps score. Best of 10 wins. Play against your friends! (2x Buttons, LED, OLED, Buzzer)

---

## Level 9: 📡 ESP-NOW & Dual Brain Projects (2nd ESP32 Required)
*Two ESP32s talking to each other wirelessly — no Wi-Fi router, no internet, just pure machine-to-machine telepathy up to 400 meters.*

### Remote Controllers
*   [ ] **93. Physical Joystick RC Car*:** Build a handheld controller with the joystick module from the 37-in-1 kit + 2nd ESP32. Tilt the joystick = car moves in that direction. Physical buttons for horn and headlight. No phone needed! *(2nd ESP32)*
*   [ ] **94. Tilt-Body Remote*:** Hold the 2nd ESP32 + Gyroscope in your hand. Tilt your hand forward = car drives forward. Tilt left = car turns left. You become the controller! *(2nd ESP32)*
*   [ ] **95. Multi-Button Command Center*:** Build a "mission control" desk with 8 buttons and an OLED on the 2nd ESP32. Each button sends a different command to the car. OLED shows live distance readings from the car. *(2nd ESP32)*

### Wireless Sensor Networks
*   [ ] **96. Outdoor Weather Station*:** ESP32 #1 sits outside in a waterproof box with the DHT11 sensor. Every 5 minutes, it beams the temperature and humidity via ESP-NOW to ESP32 #2 on your desk, which displays it on the OLED. No Wi-Fi router needed! *(2nd ESP32)*
*   [ ] **97. Wireless Doorbell System*:** ESP32 #1 sits at your front door with a push button. When pressed, it sends an ESP-NOW signal to ESP32 #2 in your bedroom, which plays a melody on the buzzer. *(2nd ESP32)*
*   [ ] **98. Room-to-Room Intercom*:** Press a button on ESP32 #1 in the kitchen. The buzzer on ESP32 #2 in the bedroom makes a specific beep pattern. Each button = a different coded message. *(2nd ESP32)*
*   [ ] **99. Wireless Fire Alarm Relay*:** Mount ESP32 #1 + Flame sensor in the kitchen. If fire is detected, it sends an ESP-NOW emergency signal to ESP32 #2 on your desk. *(2nd ESP32)*

### Advanced Dual-Brain Systems
*   [ ] **100. Autonomous Car with Live Telemetry Dashboard*:** The car (ESP32 #1) drives autonomously avoiding obstacles. It beams real-time data via ESP-NOW to your desk (ESP32 #2). The desk OLED shows a live dashboard like a NASA mission control screen. *(2nd ESP32)*
*   [ ] **101. Wireless Game Controller for OLED Games*:** Play your Snake/Tetris/Pong games on ESP32 #1's OLED, but use ESP32 #2 as a wireless game controller with buttons. Sit on the couch and play games on your desk screen! *(2nd ESP32)*
*   [ ] **102. "Dead Man's Switch" Safety System*:** Program ESP32 #2 to send a heartbeat signal every 500ms. If the car stops receiving it, it immediately stops all motors. A real safety protocol used in industrial robots! *(2nd ESP32)*
*   [ ] **103. Treasure Hunt Game*:** Hide ESP32 #1 somewhere in your house. ESP32 #2 in your hand shows the signal strength (RSSI) on the OLED. Like a real-life "Hot/Cold" treasure finder! *(2nd ESP32)*

---

## Level 10: 📸 Advanced Camera Projects (ESP32-CAM + 2nd ESP32 Combo)
*When you combine the camera's "eyes" with the 2nd ESP32's "muscles," you unlock projects that normally require a Raspberry Pi.*

*   [ ] **104. Smart Doorbell with Face Log*:** ESP32-CAM at the front door takes a photo when a button is pressed. Telegram notification with the photo. Recognizes your face = unlock relay. Unknown = save photo as evidence. *(ESP32-CAM + 2nd ESP32)*
*   [ ] **105. Pet Feeder with Camera*:** Mount the ESP32-CAM above your pet's food bowl. The servo opens a food container lid at scheduled times. Watch the live video feed from your phone! *(ESP32-CAM)*
*   [ ] **106. Dual-Camera Rover (Front + Rear)*:** Mount the ESP32-CAM on the front. OLED displays rear ultrasonic distance. Your phone shows the front camera view. Drive forward AND reverse safely. *(ESP32-CAM + 2nd ESP32)*
*   [ ] **107. Panoramic Room Scanner*:** Mount the ESP32-CAM on the servo. It rotates in 10° steps, taking a photo at each step. Stitch them together for a panoramic image! *(ESP32-CAM + MicroSD Card)*
*   [ ] **108. Document Scanner*:** Point the ESP32-CAM at a document. Press a button to capture and save. Access all saved images through a web gallery. *(ESP32-CAM + MicroSD Card)*
*   [ ] **109. Speed Gun*:** The ESP32-CAM captures two frames in rapid succession. Compare frames to calculate how many pixels an object moved and estimate real-world speed! *(ESP32-CAM)*
*   [ ] **110. Gesture-Controlled Smart Home*:** Point your hand at the ESP32-CAM and make gestures (open palm = lights on, fist = lights off). No buttons, no phone, just hand gestures! *(ESP32-CAM)*
*   [ ] **111. Live Streaming to YouTube/Twitch*:** Configure the ESP32-CAM to push its video stream to YouTube Live or Twitch. Set up a 24/7 live stream! *(ESP32-CAM)*

---

## Level 11: 🤖 THE BOSS PROJECT (The Transformer Bot)
*The ultimate hybrid machine. You thought of this, now you have to build it. This project alone is equivalent to a university engineering thesis.*

**The Concept:** A robot that drives flat like a rover, but can stand up and balance on two wheels like a Segway. You will evolve this robot through 5 stages of core intelligence:

*   [ ] **Stage 1: The Physics Engine (PID Control)** 
    You must write a complex mathematical loop that reads the **MPU92/65 Gyroscope** 1,000 times a second. If you stand the robot up vertically, the ESP32 must twitch the L298N motors back and forth instantly to defy gravity and stay balanced.
*   [ ] **Stage 2: The "Personality" Upgrade**
    Add the **OLED** to the face. Add the **Ultrasonic Sensor**. If you bring your hand too close to its face while it's balancing, it rolls backward to maintain 15cm of "personal space." Add the **Shock Sensor** so if you tap its head, the OLED eyes open and it wakes up.
*   [ ] **Stage 3: The Telemetry System**
    Use your **2nd ESP32** as a mission control desk. The balancing robot constantly beams its live tilt-angle, wheel speed, and ultrasonic distance via **ESP-NOW** to the desk OLED, giving you a live NASA-style dashboard of the robot's physical state.
*   [ ] **Stage 4: On-Board A.I. (TinyML)**
    Mount the **ESP32-CAM**. Use the built-in Facial Recognition model. When the robot is balancing, it scans the room. If it sees your face, it wiggles its wheels and flashes the **RGB LED** green. If it sees a stranger, it flashes red and sounds the **Buzzer** alarm.
*   [ ] **Stage 5: "Tesla" Autopilot & Universal Target Lock (Python + MediaPipe)**
    The final boss. The ESP32-CAM streams video to your laptop. You write a **Python A.I. script** using OpenCV and Google's MediaPipe. You can command the A.I. to track *anything*. 
    *   **Hand Mode:** It locks onto the 21 joints in your hand. You move your hand left, it drives left. Make a fist, it stops.
    *   **Target Mode:** Click on any object (a person, a pet, a cup) on your laptop screen. The A.I. locks onto it and sends autonomous Wi-Fi steering commands to the balancing robot to relentlessly chase that specific target across the room.

---


