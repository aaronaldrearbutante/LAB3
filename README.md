# LABRT-Spark Real-Time IMU Activity Recognition (MQTT + Random Forest)
An end-to-end embedded IoT and Machine Learning system that collects and processes real-time 6-axis Inertial Measurement Unit (IMU) data using an STM32F407ZG (RT-Spark) microcontroller. The sensor data is transmitted through USB Serial to a Mosquitto MQTT broker, where a Random Forest machine learning model analyzes and classifies human physical activities in real time, achieving 99.03% test accuracy.
System Architecture
[RT-Spark (STM32F407ZG + ICM-20608)]
        │
        │ JSON IMU Telemetry (115200 baud UART @ 5 Hz)
        ▼
[serial_bridge.py (USB Serial COM11)]
        │
        │ Publishes to MQTT topic: rtspark/sensors
        ▼
[Mosquitto MQTT Broker (10.11.39.197:1883)]
        │
        │ Subscribes to: rtspark/sensors
        ▼
[ml_model.py (Random Forest Classifier - 99.03% Accuracy)]
        ├──► Saves timestamped activity predictions to predictions_log.csv
        └──► Publishes detected activity to MQTT topic: rtspark/predictions


Project Information
Project Title: RT-Spark Real-Time IMU Activity Recognition

Technologies Used:
- STM32F407ZG Microcontroller
- ICM-20608 6-Axis IMU Sensor
- Python
- MQTT Protocol
- Mosquitto MQTT Broker
- Random Forest Machine Learning Algorithm
- USB Serial Communication
Main Features:
- Real-time collection of motion sensor data.
- Wireless-ready MQTT-based data communication.
- Machine learning-based human activity classification.
- Automatic logging of activity predictions.
- Real-time publishing of detected activities.
