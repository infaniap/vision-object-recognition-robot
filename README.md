# Vision-Based Object Recognition Navigation

## Overview
Autonomous robot that navigates a maze by identifying objects using a camera and making real-time movement decisions.

## What I Built
- Real-time object recognition using a Teachable Machine (Keras) model  
- Raspberry Pi camera integration for live visual input  
- Distance sensing using an ultrasonic sensor  
- ROS2-based motion and rotation control  
- Decision logic linking object classification to navigation behavior  

## How It Works
The robot captures live images and classifies objects using a trained model. When an object is detected within a threshold distance, the robot stops and identifies it.

Each object is mapped to a predefined turn direction:
- Clockwise or counterclockwise rotation  
- Executed using ROS2 action commands  

If no object is nearby, the robot continues forward.

## Model
This project uses a Teachable Machine–trained model (`keras_model.h5`) to classify objects in real time.

- Input: camera frames  
- Output: object class + confidence  
- Used to determine navigation behavior  

The model and labels are included for reproducibility.


## Key Features
- Vision-based object recognition (Teachable Machine + Keras)  
- Real-time decision-making using sensor + model fusion  
- ROS2 integration for motion control  
- Modular logic allowing quick reconfiguration of behavior mappings  

## Run
```bash
python3 vision_object_navigation.py