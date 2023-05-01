# Overview

This was a solo project, so all contributions were my own. My contributions included:

* Configuration of Buildroot for target development board (BeagleBone Black rev C).
   * Added fuse driver to default Linux kernel for usb-storage support and mounting of an exFAT filesystem to BeagleBone Black.
   * Added ntp & hwclock support to provide accurate timestamp data from middleware application.
   * Added SSH support for remote access to BeagleBone Black after startup (useful for debugging and testing).
* Configuration and development of camera sensor software and image integration (Espressif ESP32-S3-EYE).
   * Included initial board bringup and experimentation with Espressif custom Integration Development Framework (ESP-IDF) for building and flashing images to the ESP32-S3-EYE development board.
   * Created custom HTTP server image which was flashed to camera sensor development board.
   * Integrated WiFi support for development board so BeagleBone Black or any other computer connected to the same network could receive image data.
* Development of middleware application (Snoop).
   * Created application to run as a daemon and creates nicely timestamped logs and image data captured via HTTP request.
   * Utilizes timers to trigger HTTP request image captures so images were captured at evenly spaced intervals (15Hz).
   * Creation of startup scripts for launching Snoop application after mounting of external storage device during startup.

# Video Outline

Link to video: [TODO Insert here]

The video demonstrates:

* Startup of ESP32-S3-EYE camera sensor and working HTTP server and connection through WiFi network
* Buildroot build and image flashing to microSD card and deployment to BeagleBone Black
* Remote access to BeagleBone Black and proper mounting of USB storage device and middle application startup
* Successful image data collection stored to external SSD which is viewable when removed and attached to Windows 11 computer

## Challenges

My most difficult challenges were:

* Learning the EspressIf Development framework and how to build custom images and flash them to the development board.
* Troubleshooting timing and performance differences between test computer and target computer.
* Limitations due to system design and hardware.

## Lessons Learned

The most important lessons learned from this project are:

* Timing is crucial when it comes to collection and post-processing of image data
* The HTTP protocol is a very useful form of wireless and IoT communication
* Applications can execute quite differently depending on system architecture and toolchain