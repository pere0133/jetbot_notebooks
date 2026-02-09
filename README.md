# JetBot Notebooks

This repository contains Jupyter notebooks from NVIDIA's JetBot project for learning AI and robotics with NVIDIA Jetson Nano.

## About JetBot

JetBot is an open-source robot based on NVIDIA Jetson Nano that is:
- **Affordable** - Less than $150 add-on to Jetson Nano
- **Educational** - Tutorials from basic motion to AI based collision avoidance
- **Fun!** - Interactively programmed from your web browser

## Notebooks

### Basic Motion
- **basic_motion.ipynb** - Introduction to controlling JetBot motors and basic movement

### Teleoperation
- **teleoperation.ipynb** - Control JetBot remotely from your browser using gamepad or keyboard

### Collision Avoidance
Learn to use deep learning to build a collision avoidance model:
- **data_collection.ipynb** - Collect training data for collision avoidance
- **train_model.ipynb** - Train a neural network model for collision detection
- **train_model_plot.ipynb** - Train model with visualization
- **train_model_resnet18.ipynb** - Train using ResNet18 architecture
- **live_demo.ipynb** - Run collision avoidance in real-time
- **live_demo_resnet18.ipynb** - Live demo with ResNet18
- **live_demo_resnet18_build_trt.ipynb** - Build TensorRT optimized model
- **live_demo_resnet18_trt.ipynb** - Run optimized TensorRT model

### Object Following
- **live_demo.ipynb** - Follow objects using deep learning

### Road Following
Learn to build an autonomous road following robot:
- **data_collection.ipynb** - Collect training data for road following
- **data_collection_gamepad.ipynb** - Collect data using a gamepad
- **train_model.ipynb** - Train a regression model for road following
- **live_demo.ipynb** - Run autonomous road following
- **live_demo_build_trt.ipynb** - Build TensorRT optimized model
- **live_demo_trt.ipynb** - Run optimized TensorRT model

## Source

These notebooks are from the official NVIDIA JetBot repository:
https://github.com/NVIDIA-AI-IOT/jetbot

## Documentation

For complete JetBot documentation, setup instructions, and hardware requirements, visit:
https://jetbot.org

## License

This project is licensed under the MIT License - see the LICENSE.md file for details.

Copyright (c) 2019, NVIDIA CORPORATION. All rights reserved.