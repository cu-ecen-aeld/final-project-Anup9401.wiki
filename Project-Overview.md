# **Overview**
* **System Monitoring Application** - In this project we will interface LED, switches and DC motor to BeagleBoneBlack. Here switches will control on/off state of the motors and LED gets toggled to indicate it. It is simple application that can provide a start for new users of BBB. Here the goal is to implement the ideas learned in aeld-course to check it in real hardware. AESD socket app will be modified and used to send the status of the motors to client.
![](https://github.com/cu-ecen-aeld/final-project-Anup9401/blob/main/aeld.png)
# Target Build System
* Buildroot
# Hardware Platform
* BeagleBoneBlack rev C3, with referring contents from [AELD-buildroot](https://github.com/cu-ecen-aeld/buildroot-assignments-base/tree/hw-beaglebone-black)
# Open Source Projects Used
* No open source project used, other than buildroot, aeld repositories.
# Previously Discussed Content
* Configure, build and deploy the Linux kernel using buildroot.
* Git concepts used in the course to add packages and files to the system.
* Use System Programming concepts to develop application software for Embedded Devices, including File I/O, Threading, Signals.
* AESDCHAR Device Driver that was build during the assignment is used to store latest system status.
* Books : Linux System Programming (2nd Edition), Mastering Embedded Linux Programming (2nd Edition), Linux Device Drivers
# New Content
* AESD Socket application is used along with the changes to accept a key from client to send the latest status of the system.
* Client application for host PC is developed to connect with the BBB server app.
# Shared Material
* Some of the assignment instructions used in the course.
* Instructions from [hardware link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Beaglebone-Black-Hardware-Support)
# Source Code Organization
* Buildroot Repository will be hosted at [Buildroot Repo Link](https://github.com/cu-ecen-aeld/final-project-Anup9401)
* Application code will be hosted at [Apps Repo Link](https://github.com/Anup9401/bbb_apps)
* AESDCHAR Driver included from [AESDCHAR Repo Link](https://github.com/cu-ecen-aeld/assignments-3-and-later-Anup9401)
# Group Overview
## Team project members: 
* Anup
# Schedule Page
* [Schedule Page Link](https://github.com/users/Anup9401/projects/1/views/1)
* [Project Backlog](https://github.com/cu-ecen-aeld/final-project-Anup9401/wiki/Final-Project-Assignment-Schedule-Page)