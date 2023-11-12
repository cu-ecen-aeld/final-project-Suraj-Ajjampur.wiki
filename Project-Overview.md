# Project Overview
The primary aim of this project is to showcase a fundamental AI and computer vision setup on an embedded system using Docker. We have chosen the deepstream-nvdsanalytics-docker repository as our demonstration tool to illustrate the practical implementation of AI and computer vision technologies in a compact and cost-effective manner. 

## Project Goals 
* Building custom Linux images for hardware using Yocto
* Customize the Deepstream configuration file to use the RTSP output sink
* Use a CSI/USB camera to capture video
* Using a deepstream sdk to provide a security-based application alert system.

## Project Motivation
As AI and computer vision continue to revolutionize various sectors, understanding and implementing these technologies on accessible platforms like the Jetson Nano becomes increasingly important. This project not only serves as a practical introduction to these domains but also demonstrates the feasibility of high-level AI applications on cost-effective hardware.

## Block Diagram
![image](https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur/assets/134313353/66561512-0e3c-4fb5-b93d-4b7bf6c933b3)

## Keywords 
1. Deepstream - DeepStream is a streaming analytic toolkit to build AI-powered applications. It takes the streaming data as input - from USB/CSI camera, video from file or streams over RTSP, and uses AI and computer vision to generate insights from pixels for better understanding of the environment.
[[1]](https://docs.nvidia.com/metropolis/deepstream/dev-guide/text/DS_Overview.html)

2. Docker - Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called [containers](https://aws.amazon.com/containers/) that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

# Target Build System
We plan to use Yocto as the build system for our project.

# Hardware Platform
We plan on using Jetson Nano 2GB developer kit as the hardware platform for our project.

We have borrowed 2 of these from the E-store from ECEE department.

Raspberry Pi Camera to Capture Images.


# Open Source Projects Used

* [Tegra-Demo-Distro](https://github.com/OE4T/tegra-demo-distro) - Reference to the image to flash into our Jetson-Nano Boards.

* [deepstream-nvdsanalytics-docker](https://github.com/cu-ecen-aeld/deepstream-nvdsanalytics-docker) - Demonstrates the use of NVIDIA deepstream nvdsanalytics sample application, modified to build and run via docker.

# Previously Discussed Content
* Custom Linux Image build creation using Yocto (Assignments 6, 7, 8 and 9)

# New Content
* Building a Linux image for the hardware platform [Jetson Nano 2GB]
* AI and computer vision deployment using docker

# Shared Material
* [NVIDIA-Jetson-Nano-Deepstream---Docker-Example](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/NVIDIA-Jetson-Nano-Deepstream---Docker-Example) - Wiki Page which gives intructions to a starter project that demonstrates a basic AI and computer vision deployment using docker on an embedded device 

# Source Code Organization

Yocto Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-aasu8675

Application code will be hosted at https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur

# Group Overview

## Team project members:

Suraj Ajjampur (Embedded Firmware Engineer) (Email: [suraj.ajjampur@colorado.edu](mailto:suraj.ajjampur@colorado.edu))

Aamir Suhail Burhan (Embedded Firmware Engineer) (Email: [aasu8675@colorado.edu](mailto:aasu8675@colorado.edu))


# Schedule Page
The link to the schedule is given [here](https://github.com/cu-ecen-aeld/final-project-Suraj-Ajjampur/wiki/Project-Schedule)