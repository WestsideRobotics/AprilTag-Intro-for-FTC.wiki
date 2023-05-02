# AprilTag Intro for FTC

<!-- 
This text does not appear at the published wiki.

<i>v01 5-1-2023 posted first draft, during PR 2853 development</i>

-->

## Introduction

A popular camera-based technology is AprilTag, a scanned image similar to a QR Code. Its effectiveness and quick set-up led to wide adoption by FTC teams last year, especially those programming in Java.

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/010-apriltagrobots.png]]</p>

An [**FTC tutorial**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/AprilTags-for-FTC-Blocks) for POWERPLAY (2022-2023) showed how to use AprilTags with Blocks programming.

In that tutorial, Blocks teams learned how to use three major resources:
- AprilTag: an open-source library for scanning formatted images
- EasyOpenCV: an FTC-optimized version of OpenCV, an image processing library
- myBlocks: custom Blocks created in OnBot Java (OBJ)

Now, these three areas will be **automatically provided** in the new FTC RC and DS apps released July 4, 2023.

Namely, the **AprilTag** and **EasyOpenCV** library functions are part of the FTC Software Development Kit (SDK) for all users, without special downloads.  And AprilTag features are included in the **FTC Blocks** menu (toolbox or palette), without custom myBlocks.

In FTC, AprilTag will be ready for the spotlight!

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki#AprilTag-Intro-for-FTC]]</i><p>

## What is AprilTag?

Developed at the [**University of Michigan**](https://april.eecs.umich.edu/software/apriltag), AprilTag is like a 2D barcode or a simplified QR Code. It contains a numeric ID code and can be used for location and orientation.

AprilTag is a type of **visual fiducial**, or fiducial marker, containing information and designed for easy recognition.

https://raw.githubusercontent.com/wiki/FIRST-Tech-Challenge/FtcRobotController/images/AprilTags-for-FTC-Blocks/010-Sample-Tags.png

These samples represent different formats, or **families**.  A project typically uses a single AprilTag family.

In last year's POWERPLAY game, many FTC teams used a common family called **36h11**. They're very nice people.

Here's a [**PDF file**](https://github.com/FIRST-Tech-Challenge/WikiSupport/blob/master/SampleOpModes/AprilTags-for-FTC-Blocks/AprilTag_0-20_family36h11.pdf) showing the numbers 0 through 20 from the 36h11 family. Each number is the ID code of that tag.

The 36h11 family has a capacity of 587 ID codes.  To see them all, click [**here**](https://github.com/rgov/apriltag-pdfs/tree/main/tag36h11/us_letter/100mm).

The square AprilTag pattern contains smaller black and white squares, each called a **pixel**.  A 36h11 tag contains 10 x 10 pixels, including an outer border of **all white pixels** and an inner border of **all black pixels**.

**Tag size** is measured across the outside edge of the inner border -- the black pixels for 36h11.

Tag-size-42

The above image shows a complete AprilTag with outer white border.  From the 36h11 family, its ID code is 42.

## Pose and Navigation

Beyond ID code, AprilTag can also provide **pose data**, namely position and orientation (rotation) from the **camera's point of view**.  This works best with a **flat AprilTag**, which was not possible with curved FTC POWERPLAY Signal Sleeves.

Pose could be used to simply drive towards the tag, or to a target position and orientation relative to the tag.

Or, If the tag's position and orientation **on the FTC game field** are known in advance, pose data can allow the user's program to calculate the robot's placement on the field.  The robot could then navigate to the desired field location.

This navigation could be done with continuous pose readings from the AprilTag, if it remains within the camera's field of view.  Or other sensors can be used, such as drive motor encoders, IMU data, deadwheel encoders, color/distance sensors, ultrasonic sensors, and more.  It's also possible to evaluate non-AprilTag images from the same webcam and/or a second webcam.  Advanced teams might consider active camera pointing control, to keep certain objects in view.

## AprilTag Axes

https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/images/AprilTags-for-FTC-Blocks/610-DS-Camera-Stream-1-2-3.png

In the FTC preview (RC phone screen or DS Camera Stream), each recognized AprilTag displays colored X-Y-Z axes at the center, with a green-and-blue box projecting from the image.  These **annotations** allow easy visual confirmation of recognition.

The FTC SDK now provides the underlying pose data as follows:
- Position is based on X, Y and Z distance **from the camera lens to the AprilTag**.
- Orientation is based on rotation about those axes, using the right-hand rule.

Here are the axis designations in the new FTC SDK:
- Y axis points straight outward from the camera lens center
- X axis points to the right, perpendicular to the Y axis
- Z axis point upward, perpendicular to Y and X

If the camera is upright and pointing forward on the robot, these axes are consistent with the Robot Coordinate System used for [**IMU navigation**](https://ftc-docs.firstinspires.org/en/latest/programming_resources/imu/imu.html#axes-definition).  

<i>Note: these axes are different than the official AprilTag [**definitions**](https://github.com/AprilRobotics/apriltag/wiki/AprilTag-User-Guide#coordinate-system).</i>

The FTC SDK provides AprilTag **rotation** data as follows:
- **Pitch** is the measure of rotation about the X axis
- **Roll** is the measure of rotation about the Y axis
- Heading, or **Yaw**, is the measure of rotation about the Z axis

Rotation follows the traditional right-hand rule: with the thumb pointing along the positive axis, the fingers curl in the direction of positive rotation.

<i>Note: This article does not discuss the FTC [**Field Coordinate System**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/blob/master/FtcRobotController/src/main/java/org/firstinspires/ftc/robotcontroller/external/samples/FTC_FieldCoordinateSystemDefinition.pdf). Your OpModes might relate robot orientation to the overall field or [**‘global coordinates’**](https://github.com/FIRST-Tech-Challenge/FtcRobotController/wiki/Vuforia-for-Blocks#vuforia-introduction) for navigation, but that’s beyond this AprilTag introduction.</i>

## Advanced Use

The above frame of reference is calculated and provided by default, in the new SDK.  Advanced teams may prefer to perform their own pose calculations, based on raw values from the AprilTag/EasyOpenCV pipeline.  Those values are available to Java programmers:

```java
for (AprilTagDetection detection : aprilTag.getLatestDetections())
{         
    Orientation rot = Orientation.getOrientation(detection.pose.R, AxesReference.INTRINSIC, AxesOrder.XYZ, AngleUnit.DEGREES);
    
    // Original source data
    double poseX = detection.pose.x*INCHES_PER_METER;
    double poseY = detection.pose.y*INCHES_PER_METER;
    double poseZ = detection.pose.z*INCHES_PER_METER;
    
    double poseAX = rot.firstAngle;
    double poseAY = rot.secondAngle;
    double poseAZ = rot.thirdAngle;
}

```

These raw values are converted by the SDK to the default interface, as follows:

```java
// Convert to camera frame of reference
double tagX =  poseX;
double tagY =  poseZ;
double tagZ = -poseY;

double tagPitch = poseAX;
double tagRoll = poseAZ;
double tagYaw = -poseAY;

double tagRange = Math.hypot(tagX, tagY);
double tagBearing = Math.toDegrees(Math.atan2(-tagX, tagY));
double tagElevation = Math.toDegrees(Math.atan2(tagZ, tagY));
```

Further discussion is provided [**here**](https://github.com/FIRST-Tech-Challenge/ftc_sdk/files/11316124/Understanding.AprilTag.detection.values.pdf).

## Summary

AprilTag is a popular camera-based technology, using a scanned image similar to a QR Code.

The new FTC SDK version 9.0 now includes library elements from AprilTag and EasyOpenCV, an FTC-optimized version of OpenCV for image processing.  These methods are packaged for convenient use by Java and Blocks programmers.

The standard interface provides AprilTag **ID code** and calculated **pose** information (position and rotation) for easy navigation.  The source data is also available for advanced teams.

In FTC, AprilTag will be ready to take center stage!
