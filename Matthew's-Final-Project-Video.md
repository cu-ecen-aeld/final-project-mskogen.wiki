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

Link to video [here](https://drive.google.com/file/d/1eZ-lVoWjR9WRHfWUO68eBBzME8bnW5Ok/view?usp=sharing)

The video demonstrates:

* Startup of ESP32-S3-EYE camera sensor and working HTTP server and connection through WiFi network
* Buildroot build and image flashing to microSD card and deployment to BeagleBone Black
* Remote access to BeagleBone Black and proper mounting of USB storage device and middle application startup
* Successful image data collection stored to external SSD which is viewable when removed and attached to Windows 11 computer

## Challenges

My most difficult challenges were:

* Learning the EspressIf Development framework and how to build custom images and flash them to the development board.
   * Very little documentation and framework is not very user friendly. Required playing with a lot of example images and consulting online forums.
* Troubleshooting timing and performance differences between test computer and target computer.
   * Triggering camera sensor over a wireless connection is not ideal for timing and I noticed a lot of dropped frames when trying to trigger at a higher frequency
* Limitations due to system design and hardware.
   * Using a ~$40 camera sensor board and the BeagleBone Black works well enough to get useful data, but more processing power and better sensor hardware would provide huge improvements in image quality, speed, and efficiency.

## Lessons Learned

The most important lessons learned from this project are:

* Timing is crucial when it comes to collection and post-processing of image data
    * Wireless image collection is not ideal. Next time I would like to setup a wired trigger connection and rely on a wired connection to save image data and only utilize wireless transport for post-processing needs. My camera sensor had a very poor network connection which made reliable image collection tough to fine tune.
* The HTTP protocol is a very useful form of wireless and IoT communication
    * I knew nothing useful about the HTTP communication protocol before and now I can appreciate the usefulness of having a customizable network command/response protocol. There is a lot of useful packet data that goes back and forth between server and client to synchronize both ends. 
* Applications can execute quite differently depending on system architecture and toolchain
    * I attempted to get onboard video processing working for parsing image data into useful MP4 video using ffmpeg. It takes a lot to fine tune a tool like that and I had several issues integrating my working video processing onto the BeagleBone Black. Especially due to my application using the `system()` call which was behaving very differently on my development computer than it was on my target computer. I think a next step I would look into if I had more time would be to use gstreamer for video processing on the fly.