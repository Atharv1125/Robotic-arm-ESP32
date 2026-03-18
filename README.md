# 4-DOF Robotic Arm using ESP32


A Wi-Fi enabled robotic arm controlled via a web-based interface using ESP32. The system supports real-time control of multiple servo motors along with motion recording and playback functionality.
---
## 🎥 Demo Video

[Watch Demo](https://drive.google.com/file/d/1EeTPmgpKG-ZNriyewNt8K1q5Crh4AA-5/view?usp=sharing)
---

##  Features

- 4-DOF robotic arm control (Base, Shoulder, Elbow, Gripper)
- Real-time control using WebSocket communication
- Web-based UI with sliders for each joint
- Motion recording and time-synchronized playback
- Smooth servo transitions for reduced mechanical jerk
- ESP32 Access Point mode (no external Wi-Fi required)

---

##  System Overview

The ESP32 acts as a Wi-Fi access point and hosts a web server. A client device connects to the ESP32 and controls the robotic arm through a browser interface. Commands are transmitted via WebSocket for real-time performance.

---

##  Hardware Components

- ESP32 Development Board  
- 4 Servo Motors  
- External Power Supply  
- Connecting wires  

---

##  Software & Libraries

- Arduino IDE  
- WiFi.h  
- ESPAsyncWebServer  
- AsyncTCP  
- ESP32Servo  

---

## Pin Configuration

 Servo      GPIO Pin 

 Base      27      
 Shoulder  26      
 Elbow     25      
 Gripper   33      

---

## How It Works

1. ESP32 creates a Wi-Fi network (`RobotArm`)
2. User connects to the network via phone/laptop
3. Web interface opens in browser
4. Sliders control servo positions in real-time
5. User can record and replay motion sequences

---

## Key Functionalities

###  Real-Time Control
Uses WebSocket communication for low-latency servo updates.

### Motion Recording
Stores servo movements along with timing information.

### Playback System
Replays recorded sequences with accurate timing.

---

## Applications

- Pick and place operations  
- Robotics learning and prototyping  
- Embedded system projects  
- Automation systems  

---

## Future Improvements

- Inverse kinematics implementation  
- PID-based servo control  
- Integration with sensors (IMU, camera)  
- ROS2 compatibility  
- Mobile app interface  

---

## Author

**Atharva Gadekar**  
Electrical Engineering Student  
COEP Technological University  

---

## Note

Ensure proper power supply for servos. Avoid powering servos directly from ESP32.
