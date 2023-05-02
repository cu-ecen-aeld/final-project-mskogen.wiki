# Overview

The final project I have chosen involves an independent collection system which will be able to record and store camera data to a detachable storage device. These types of systems are very common, especially with their use for security systems. Third party security systems are often expensive for what they provide and are limited by the type of features they can provide as it has to work for thousands of customers. By creating my own, personalized collection system, I have the flexibility to select what devices I want to use and features that I want to add. Storing data to a localized, detachable storage device enhances the security of the system where the data is maintained by myself and doesn't need to be offloaded to external servers that could be susceptible to breaches. My system will not be completely insusceptible to attacks, but maintenance, improvement, and management will all be within my control.

My camera sensor hosts camera data through a HTTP server. Clients can connect to the HTTP stream or make individual GET requests to capture individual images. My middleware application, Snoop, takes advantage of the individual requests to capture image data at a custom rate, 15Hz by default. Image data is collected by the middleware application running on a BeagleBone Black target development board and stores data to a locally mounted storage device which is mounted through a usb-storage connection.

## Motivation

My main motivation for this project is that I am tired of paying security providers, like ADT, for home security support and storage. Personal storage devices have become increasingly less expensive over the years and there are many cloud providers that also provide cheap data storage. With my experience using embedded systems it seems much cheaper and safer to manage data and devices on my own, and I have the freedom to add extra features and tools to my security system that we not available through my previous security provider.

## Goals

* Create a standalone system that can run autonomously after startup
* Enhance experience building custom target images through Buildroot
* Develop a system that effectively captures camera data and stores it for later use or analysis
* Expand knowledge and experience with using the BeagleBone Black development platform

## Block Diagram

![Project Diagram](https://github.com/cu-ecen-aeld/final-project-mskogen/blob/master/Project_Diagram.png)

# Target Build System

For this project I plan to utilize buildroot for building my target image, since I feel most comfortable with using it as a build system.

# Hardware Platform

I have chosen the BeagleBone Black (rev C) as my hardware platform and target for my collection system. It should be able to support the connections I require for the execution of my system and is a fairly user-friendly platform.

# Open Source Projects Used

The camera hardware I am utilizing for this project is an Espressif sensor designed by the company Espressif Systems. I will be utilizing their open-source repository to run the camera system. They have a MIT license associated with their repositories. Multiple of their open-source repositories will be utilized including their documentation, API, and camera component applications.

Camera sensor Documentation (open-source through Espressif) at [espressif/esp-who](https://github.com/espressif/esp-who)

# Previously Discussed Content

My middleware application will utilize the daemon and syslog architecture from our aesdsocket application as the initial design for my Snoop application (middleware application). It will log to a file on the external hard drive much like the writer program works from Assignment 2. I expect to utilize QEMU for initial and incremental testing for the various software components of my project.

# New Content

A large portion of my project will be new content. Efficient external data storage involves the use of block device drivers, which we have briefly covered and are similar to character device drivers but better for performance and copying large amounts of memory. I will do my best to integrate Linux kernel provided drivers before having to implement my own from scratch. I am developing middleware that bridges the connection between the camera sensor and the external storage device. The idea is that my system will require no human interaction for the collection period (other than starting the system) and when collection is complete, I can disconnect the storage device from the target processor and plug it into a machine that can be used for additional data processing.

My camera sensor runs on a separate development board so it will require its own power and software image (provided through open-source Espressif project), meaning that I will have to implement an efficient way to send the image data to my target processor and some way of controlling the camera sensor through some form of communication.

# Shared Material

I don't plan to leverage any code from previous courses, but I plan to utilize a lot of the concepts and tools taught in the Principles of Embedded Software course (ECEN 5813). Particularly the communication protocols related to I2C, SPI, and UART.

# Source Code Organization

### Buildroot Repository Source Code

* Buildroot Repository will be hosted at [cu-ecen-aeld/final-project-mskogen](https://github.com/cu-ecen-aeld/final-project-mskogen)

### Middleware Application Source Code

* Snoop Application containing support scripts and middleware software at [mskogen/snoop](https://github.com/mskogen/snoop)

### Camera Sensor Source Code

* Camera sensor driver (open-source through Espressif) at [espressif/esp32-camera](https://github.com/espressif/esp32-camera)
* ESP Development Framework v4.4.4 (open-source through Espressif) at [espressif/esp-idf](https://github.com/espressif/esp-idf)
* Camera sensor API support (open-source through Espressif) at [mskogen/esp-who](https://github.com/mskogen/esp-who) forked from [espressif/esp-who](https://github.com/espressif/esp-who)
     * Custom application uploaded to ESP32-S3-EYE created under examples/video_stream

# Schedule Page

Shared schedule wiki page located at [mskogen/final-project-assignment-mskogen](https://github.com/users/mskogen/projects/1)

# Student Video Demos

Link to [Matthew's-Final-Project-Video](https://github.com/cu-ecen-aeld/final-project-mskogen/wiki/Matthew's-Final-Project-Video) wiki (see Video Outline for link to video)