# 16-MOOD-LIGHT
💡 Mood Light – AI-Powered RGB LED Control

📌 Project Overview

Mood Light is an AI-powered IoT project that changes the colour of an RGB LED based on what the camera detects.

The system uses a machine learning model and computer vision to identify two classes. Based on the detected class, the RGB LED changes its colour through MQTT communication.

It also includes a special effect: when both classes appear within 2 seconds of each other, the LED turns white for 2 seconds before returning to the current class colour.

🎯 Objectives

- Detect objects or classes using a trained machine learning model.
- Process live camera input using OpenCV.
- Control an RGB LED based on the detected class.
- Communicate between Python and ESP32 using MQTT.
- Implement a 2-second white-light effect when both classes appear within the required time.

⚙️ Technologies Used

Technology| Purpose
Python| Main application logic
Machine Learning| Image classification
OpenCV| Camera input and image processing
TensorFlow / Keras| Model training and inference, if used
MQTT| Communication between Python and ESP32
ESP32| IoT hardware controller
Wokwi| Circuit simulation
GitHub| Version control and project hosting

🧠 Class Detection and LED Logic

The system uses the first two class folders in alphabetical order from the trained dataset.

Detection| RGB LED Output
Class 1| Red
Class 2| Green
Both classes within 2 seconds| White for 2 seconds
After white effect| Returns to the current class colour

A class is considered detected only after appearing in two consecutive frames.

The system sends an MQTT message only when the output state changes.

🔌 Hardware Connections

RGB LED connections to ESP32:

RGB LED Pin| ESP32 GPIO
Red (R)| GPIO 16
Green (G)| GPIO 17
Blue (B)| GPIO 4
Common pin| GND

Three 220Ω resistors are used in series with the RGB LED colour channels.

📡 MQTT Configuration

MQTT Topic:

"pesnext/w5/<rollno>/cmd"

Message payloads:

- "red"
- "green"
- "white"

The Python application publishes messages, and the ESP32 subscribes to the same MQTT topic.

🏗️ System Architecture

1. Camera captures live images.
2. Machine learning model predicts the class.
3. OpenCV processes the camera frames.
4. Python checks the class detection conditions.
5. MQTT sends the corresponding colour command.
6. ESP32 receives the command.
7. RGB LED displays the required colour.

🚀 How to Run

1. Install Python dependencies

pip install opencv-python paho-mqtt numpy

Install any additional dependencies required by the selected ML framework.

2. Prepare the ML model

Place your exported trained model in the project directory.

3. Configure MQTT

Set the MQTT broker, port and topic consistently in the Python and ESP32 programs.

4. Run the Wokwi simulation

Open the Wokwi project and start the ESP32 simulation.

5. Run the Python application

python main.py

The camera should identify the classes and control the RGB LED through MQTT.

📊 Expected Output

- Class 1 detection → Red LED.
- Class 2 detection → Green LED.
- Both classes detected within 2 seconds → White LED for 2 seconds.
- LED returns to the colour of the current class.

The live camera window displays the detected class and the elapsed seconds since the other class last appeared.

🔗 Project Links

- GitHub Repository: [Add your repository URL]
- Wokwi Simulation: [Add your Wokwi project URL]
- ML Model Accuracy: [Add your actual validation accuracy]

👥 Team Information

- Team Name: [Enter team name]
- Roll Number: [Enter roll number]
- Project: Week 5 – Card 5: Mood Light

📝 Conclusion

Mood Light demonstrates the integration of machine learning, computer vision and IoT. It uses camera-based class recognition and MQTT communication to control an RGB LED dynamically, including a special white-light effect when both classes are detected within the specified time interval.
