# Tweaklogic Drone Lab HIL Test

## Hardware-In-the-Loop (HIL) Testing

Hardware-In-Loop (HIL) testing is a simulation technique used to validate complex real-time embedded systems. In HIL testing, the physical hardware, DJI drone in our case is connected to a simulation environment that mimics the real-world conditions the device would operate in. This allows developers to test the system's behavior, safety features, and performance safely and repeatedly without the risks and costs associated with actual field testing such as crashing a real drone or taking permission for various civil aviation authorities.

Over here we are testing Video Object Detection using AI. The application is running on the target STM32MP257F-DK and the 3

## Youtube Video

[![AI Drone Lab](https://img.youtube.com/vi/rk8UdGVEBDI/maxresdefault.jpg)](https://youtu.be/rk8UdGVEBDI)

## Setup

![Lab Setup](resources/lab_feed.png)

* The lab camera is used for viewing the setup.
* The setup consists the following:
    * Smart TV and Raspberry Pi video streamer
    * A cloth hanger to hang the drone
    * STM32MP257F-DK board
    * Webcam
    * Drone control board
    * Drone controller and mobile phone
    * A command and control server (Not in the picture)

## The big picture

![Big Picture](resources/ai_dronelab_2.png)

STM32MP257F has a unified middleware architecture to support AI inference on NPU, GPU and CPU.
It uses less than 2 Watts of power to run AI inference.

The setup has three parts:
1. On-premise Machine learning pipelines
2. TV video playback with test videos
3. STM32MP257F-DK board with AI inference


### On-premise Machine learning pipeline

![On prem](resources/on-prem_model_training.png)

Publically available datasets are taken from Huggingface and Kaggle to train computer vision Neural Networks.

The trained models are deployed on STM32MP257F-DK board using OTA update services.

### TV video playback with test videos

![Video Streaming](resources/video_streaming_setup.png)

Royalty free or AI generated test videos are served by the Raspberry Pi and triggered through the Command and Control server.

### STM32MP257F-DK board with AI inference

![Power Monitoring](resources/power_monitoring.png)

This is the heart of the the entire setup. The main goal is to run AI inference on the NPU of STM32MP257F-DK board. During the training phase, the models are quantized to run on the NPU.

STM32MP257F has H.264 and VP8 video CODECs for encoding and decoding video streams. Gstreamer pipelines are used for video pipelining through the entire setup. All of this is done under 2 Watts of power. The power is monitored using a TAPO Wi-Fi plug with power meter feature.

## The Web UI

![Web UI](resources/stats.png)

The Web interface has the following features:

#### MPU statistics

This is a backend MQTT service to get the MPU statistics. The MQTT broker itself runs on the Command and Control server. The Web interface is the client subscribing to various MQTT topics.

* Inference time: It shows the amount of time required to process a single video frame for interence.

* CPU usage: It shows the ARM Cortex CPU usage for the SoC. It is a bit high for this experiment setup but for production hardened code, it will be significant lower.

* RAM: The board has 4GB of RAM, our AI objection detection program just comsumes 400 MB of memory, a production hardened code will approximately use one forth of the memory.

* Power: This is the main highlight. There are lots of Object detection demos available on the internet, no one can run AI object detection under 2 Watts of power.

* Temperature: This shows the overall CPU temperature.

#### Controls

There is a Python Flask REST API gateway running on the Command and Control server.
