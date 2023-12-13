# Project Overview
The primary aim of this project is to showcase a fundamental AI and computer vision setup on an embedded system using Docker. We have chosen the deepstream-nvdsanalytics-docker repository as our demonstration tool to illustrate the practical implementation of AI and computer vision technologies in a compact and cost-effective manner. 

## Project Goals 
* Building custom Linux images for hardware using Yocto
* Customize the Deepstream configuration file to use the RTSP output sink
* Use a CSI/USB camera to capture video
* Using a deepstream sdk to provide a security-based application alert system.
* Develop a GPIO Device Driver which would be used to interface a buzzer to serve as an alert

## Project Motivation
As AI and computer vision continue to revolutionize various sectors, understanding and implementing these technologies on accessible platforms like the Jetson Nano becomes increasingly important. This project not only serves as a practical introduction to these domains but also demonstrates the feasibility of high-level AI applications on cost-effective hardware.

## Block Diagram
![Final_Project_Block_Diagram](https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur/assets/123521880/042f295b-cd98-452c-b26f-8114ada5728b)

## Keywords 
1. Deepstream - DeepStream is a streaming analytic toolkit to build AI-powered applications. It takes the streaming data as input - from USB/CSI camera, video from file or streams over RTSP, and uses AI and computer vision to generate insights from pixels for better understanding of the environment.
[[1]](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Overview.html)

2. Docker - Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called [containers](https://aws.amazon.com/containers/) that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

# Target Build System
We used Yocto as a Build System. The distro used for our project is based on NVIDIA's TEGRA distribution

# Hardware Platform
We used a Jetson Nano 2GB developer kit as the hardware platform for our project.

We have borrowed 2 of these from the E-store from ECEE department.

A logitech C270 Camera will be used to capture Videos


# Open Source Projects Used

* [Tegra-Demo-Distro](https://github.com/OE4T/tegra-demo-distro) - Reference to the image to flash into our Jetson-Nano Boards.

* [deepstream-nvdsanalytics-docker](https://github.com/cu-ecen-aeld/deepstream-nvdsanalytics-docker) - Demonstrates the use of NVIDIA deepstream nvdsanalytics sample application, modified to build and run via docker.

* [GPIO Device Driver Reference](https://github.com/MaanasMDK/RPI_GPIO_Driver/tree/master/Linux/Device_Driver/GPIO-in-Linux-Device-Driver) - Reference to a GPIO Device Driver we used as a base for our Project.

# Previously Discussed Content
* Custom Linux Image build creation using Yocto (Assignments 6, 7, 8 and 9)

# New Content
* Building a Linux image for the hardware platform [Jetson Nano 2GB]
* AI and computer vision deployment using docker
* Addition of custom layers into Yocto Image
* GPIO Device Driver

# Shared Material
* [NVIDIA-Jetson-Nano-Deepstream---Docker-Example](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/NVIDIA-Jetson-Nano-Deepstream---Docker-Example) - Wiki Page which gives instructions to a starter project that demonstrates a basic AI and computer vision deployment using docker on an embedded device 

# Source Code Organization

Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-aasu8675

Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur

# Group Overview

## Team project members:

Suraj Ajjampur (Embedded Firmware Engineer) (Email: [suraj.ajjampur@colorado.edu](mailto:suraj.ajjampur@colorado.edu))

Aamir Suhail Burhan (Embedded Firmware Engineer) (Email: [aasu8675@colorado.edu](mailto:aasu8675@colorado.edu))


# Schedule Page
The link to the schedule is given [here](https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur/wiki/Project-Schedule)

# Final Project Video
- Link to Suraj's Demo Video Wiki Page: https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur/wiki/Suraj's-Final-Project-Video
- Link to Aamir's Demo Video Wiki Page: https://github.com/cu-ecen-aeld/final-project-aasu8675/wiki/Aamir's-Final-Project-Video

# Future Work
- RTSP output 
- Capturing the camera input within the docker container
- RTSP output sink 