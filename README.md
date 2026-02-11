# Tweaklogic Drone Lab HIL Test

## Hardware-In-the-Loop (HIL) Testing

Hardware-In-Loop (HIL) testing is a simulation technique used to validate complex real-time embedded systems. In HIL testing, the physical hardware, DJI drone in our case is connected to a simulation environment that mimics the real-world conditions the device would operate in. This allows developers to test the system's behaviour, safety features, and performance safely and repeatedly without the risks and costs associated with actual field testing such as crashing a real drone or taking permission for various civil aviation authorities.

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

Publicly available datasets are taken from Huggingface and Kaggle to train computer vision Neural Networks.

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

* Inference time: It shows the amount of time required to process a single video frame for inference.

* CPU usage: It shows the ARM Cortex CPU usage for the SoC. It is a bit high for this experiment setup but for production hardened code, it will be significant lower.

* RAM: The board has 4GB of RAM, our AI objection detection program just consumes 400 MB of memory, a production hardened code will approximately use one forth of the memory.

* Power: This is the main highlight. There are lots of Object detection demos available on the internet, no one can run AI object detection under 2 Watts of power.

* Temperature: This shows the overall CPU temperature.

#### Controls

There is a Python Flask REST API gateway running on the Command and Control server. The buttons in this section controls all the output video streams to the website and input video streams from either the webcam or the DJI drone camera.

* `Start Stream`: This starts the JANUS web streaming client and shows two views - *Lab View* and *NN inference view*.

    * Lab View: This is the camera which shows the entire lab setup and remains ON all the time.

    * NN inference feed: This is the output feed from STM32MP257-DK kit. Bounding boxes are overlaid on the output stream with label and confidence percentage by the SoC.

* `TV On`: This turns On the Smart TV and the Video streaming Raspberry Pi.

* `TV Off`: This turns Off the TV and Raspberry Pi.

* `Webcam`: This forward the webcam video stream to the STM32MP257F-DK board which is used by the object detection application to run inference on models we deploy remotely.

* `Dronecam`: If the DJI Mini 2 drone is switched On, this button switches the video stream which is coming from the drone.

#### AI model

This section controls the object detection application on the STM32MP257F-DK board with the selected model. 

* `Stop`: This kills the application and stops the *NN inference feed*.

* `Generic`: This is *SSD Mobilenet V2 FPN* model trained on *COCO* image dataset. This was downloaded from STM32 AI model zoo github. Pressing this button starts the object detection application with this model.

* `Agriculture`: This runs a on-prem trained *SSD Mobilenet V2 FPN* model with publicly available fruits dataset from Huggingface which can only detect eight types of fruits.

* `Military`: This again runs an on-prem trained *SSD Mobilenet V2 FPN* model with publicly available military dataset from Huggingface. It can supposedly detect 10 different field artillery, generic planes and helicopters.

* `Miltary Aircrafts`: This again runs an on-prem trained *SSD Mobilenet V2 FPN* model with publicly available fighter-jet dataset from Huggingface. It can detect 5 different types of fighter jets.

#### Test video

This section plays royalty free and AI generated test videos for the above section. Users can play separate video, mix and match, and play around.

#### Drone controls:

This was the most difficult to automate! Here we are showing, we can effectively use a DJI drone's video stream for running inference.

![Drone setup](resources/drone_setup.png)

The drone power sequencing board is used to control the drone's power through web interface.
DJI Fly App is controlled through Android Debug Bridge (ADB) interface.

#### Command and Control

The command and control server is the web facing server which hosts all the services.

![Drone setup](resources/command_and_control_server.png)
