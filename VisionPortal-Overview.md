# VisionPortal Overview

<i>v02 7-8-2023 first draft for Tech Team review, posted at ftc_sdk</i>

<!-- 
Any text here will not appear at the published wiki.

-->

## Introduction

**<i>FIRST</i> Tech Challenge** introduces **VisionPortal**, a  comprehensive new interface for FTC vision processing.

- For **FTC Blocks and Java** teams, VisionPortal offers key capabilities of **AprilTag** and **EasyOpenCV**, along with **TensorFlow Object Detection (TFOD)** -- at the same time!

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/VisionPortal/020-dual-detection.png]]</p>

- **AprilTag** detections include ID code and **pose**: tag location and orientation, relative to the camera.

- **Camera Controls**, which can improve AprilTag and TFOD performance for webcam, are now fully available to **FTC Blocks** users.

- **Multiple cameras** can operate at the same time -- phone camera and/or webcam.

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/VisionPortal/030-CH-preview-2-webcams.png]]</p>

- **Sample OpModes** and new tools are available to operate and customize these features, including the **Builder pattern**.

- For heavy video processing, many options are available to manage **CPU resources** and **USB bandwidth**.

- The DS preview can be **BIG**!

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/VisionPortal/100-DH-DS-CS-BIG-TFOD.png]]</p>

Many other new and improved FTC features [**await your discovery**](https://github.com/FIRST-Tech-Challenge/FtcRobotController#release-information) in VisionPortal and beyond.

## AprilTag

In preparation for the 2023-2024 CENTERSTAGE season, the new FTC Software Development Kit (SDK) **VisionPortal** includes **built-in support for AprilTag technology**.  Previously, FTC teams needed to download and incorporate external libraries, complicating the programming effort.

AprilTag is a popular vision technology for detecting a simple black-and-white tag, used to estimate **position and orientation**.  In the 2022-2023 POWERPLAY game, many FTC teams enjoyed AprilTag's reliable Autonomous performance for Signal Sleeve recognition.

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/VisionPortal/005-AprilTag-Worlds.png]]
<i>photo credit: Mike Silversides</i>
</p>

**All sections of this Guide assume prior reading of the [AprilTag Introduction](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Introduction).**

The FTC SDK describes AprilTag pose **relative to the camera**, by default.  This computing process is called **pose estimation**, a term that emphasizes this is an estimate only, based on many factors including **camera calibration**.  You must determine AprilTag's best use for reaching your FTC goals.

## VisionPortal Guide - Page Links

* [01 VisionPortal Overview](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-Overview) - this page
* [02 AprilTag Introduction](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Introduction)
* [03 Processor Initialization](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/Processor-Initialization)
* [04 VisionPortal Initialization](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-Initialization)
* [05 VisionPortal Previews](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-Previews)
* [06 AprilTag ID Code](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-ID-Code)
* [07 AprilTag Metadata](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Metadata)
* [08 Reference Frame](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Reference-Frame)
* [09 Camera Calibration](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Camera-Calibration)
* [10 AprilTag Pose](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Pose)
* [11 AprilTag Library](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-Library)
* [12 Managing CPU and Bandwidth](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-CPU-and-Bandwidth)
* [13 Camera Controls](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-Camera-Controls)
* [14 MultiPortal](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/Vision-MultiPortal)
* [15 Advanced Use](https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/AprilTag-advanced-Use)

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/VisionPortal-Overview]]</i><p>

============

Much credit to EasyOpenCV developer [**@Windwoes**](https://github.com/Windwoes), FTC Blocks developer [**@lizlooney**](https://github.com/lizlooney), FTC navigation expert [**@gearsincorg**](https://github.com/gearsincorg), and the smart people at [**UMich/AprilTag**](https://april.eecs.umich.edu/software/apriltag).

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

.
<!-- 
This text does not appear at the published wiki.

-->