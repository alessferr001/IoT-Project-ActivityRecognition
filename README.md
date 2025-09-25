# 🤖 Smart Museum Activity Recognition - Edge Device Implementation

This project implements a real-time **Human Activity Recognition (HAR)** system for a **Smart Museum**. The system automatically recognizes and categorizes visitor activities (walking, standing, sitting, running) based on wearable sensor data.

The **Edge Device**, a Raspberry Pi 5, plays a crucial role in interfacing with sensors, processing raw data, running the machine learning model inference, and managing the transmission of results.

---

## 🏛️ System Architecture & Data Flow

The architecture is designed to manage the data flow from sensors to the mobile dashboard in real time.

* **Data Source:** Two wearable Shimmer2R platforms (one on the wrist and one on the hip) stream raw accelerometer data (X, Y, Z) via Bluetooth.

* **Edge Device (Raspberry Pi):** Receives the data, executes Python code for preprocessing and ML inference, and computes analytics.

* **Data Integration (Node-RED):** Installed on the Raspberry Pi, Node-RED receives predictions and analytics from the Python code via two persistent local TCP socket connections (e.g., ports 5000 and 5100).

* **Cloud Transmission:** Node-RED forwards the received data (predictions and analytics) to a remote MQTT broker hosted on **AWS IoT Core**. MQTT is chosen for its lightweight and flexible communication, ensuring persistent connections for continuous updates.

* **Mobile Dashboard:** The mobile app subscribes to MQTT topics (`person/activity` and `person/analytics`) to visualize activity and statistics in real time.

📷 Architecture diagram

<img width="1065" height="412" alt="Screenshot 2025-09-25 162438" src="https://github.com/user-attachments/assets/03436f25-5a04-4ea1-8d23-be0dbec579fb" />

---

## 💻 Edge Device Code

### Project Description

This repository contains the source code for the **Edge Device (Raspberry Pi 5)** used in the Smart Museum **Human Activity Recognition (HAR)** project.

The main goal of the Edge Device is to manage the entire local data lifecycle, from acquisition to final prediction transmission.

---

### 1. Data Acquisition & Preprocessing

* Interfaces with wearable **Shimmer2R sensors** (wrist and hip) to stream accelerometer data (X, Y, Z) via Bluetooth.
* **Multithreading:** Manages data streams from two sensors simultaneously with dedicated threads, ensuring synchronization (sampling frequency: 100 Hz).
* **Windowing:** Raw signals are divided into windows of 150 samples (~1.5 seconds) with slight overlap.
* **Feature Extraction:** Statistical features (mean, variance, standard deviation, etc.) are extracted from each window, converting raw data into the required ML-ready format.

### 2. Model Inference (Activity Prediction)

* Loads the pre-trained **K-Nearest Neighbors (KNN)** model along with scaler/encoder for input standardization.
* Performs **real-time predictions**, identifying the visitor’s current activity (e.g., Walking, Sitting, Standing, Running).

### 3. Data Transmission

* **Local Communication:** Sends inference results to a local Node-RED instance via TCP sockets.
* **Cloud Transmission:** Node-RED forwards predictions and analytics to the cloud (**AWS IoT Core**) using MQTT, enabling the mobile app to monitor activity in real time.

---

## 🔎 Further Details

For a comprehensive description of the full architecture (including protocols, synchronization logic, model training details, and mobile app integration), please refer to the **Project Documentation**: [IOT_Project_Activity_Recognition_Report.docx](https://github.com/user-attachments/files/22539122/IOT_Project_Activity_Recognition_Report.docx).


