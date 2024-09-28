
# Processor Initialization

<i>v02 7-8-2023 first draft for Tech Team review, posted at ftc_sdk</i>

<i>v02b 7-9-2023 renamed from AprilTag Initialization to Processor Initialization.  Added TFOD Processor, moved VisionPortal Initialization to its own Page 04.</i>

<!-- 
Any text here will not appear at the published wiki.
-->

## AprilTag Initialization - Overview

Your OpMode must **first prepare** for using AprilTag and/or TensorFlow Object Detection (TFOD) commands, or methods.

In the INIT portion of your Java or Blocks code, before `waitForStart()`, use these steps:

**Step 1. Optional:**  Supplement the default **AprilTag Library** with additional tags.  This task is not shown in the FTC Sample OpModes, and is covered at the **Library** page (not here).

**Step 2. Required:**  Create the **AprilTag Processor** (or the **TFOD Processor**), to analyze frames streaming in from the camera.    "Under the hood", the Apriltag Processor is attached to an EOCV **pipeline**, which performs various steps, in order, to each stream frame.   The stream is the input to the pipeline.  A similar process happens for TFOD.

**Step 3. Required:**  Create the FTC **VisionPortal**, to manage the overall pipeline.  Here you specify that the Portal includes the AprilTag and/or TFOD Processor(s) from Step 2.  The two Processors evaluate camera frames independently.

This page describes Step 2 in more detail, for both Processors.  The following page covers Step 3, **VisionPortal Initialization**.

## AprilTag Initialization - Easy

**Step 2** is creating the **AprilTag Processor**, software that evaluates frames streaming in from the camera.

The SDK provides an "easy" way to create the processor, using only **defaults** and not mentioning a "Builder":

---
**Blocks**

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/Processor-Initialization/020-AT-Processor-easy.png]]</p>

---
**Java**

```java
AprilTagProcessor myAprilTagProcessor;
// Create the AprilTag processor and assign it to a variable.
myAprilTagProcessor = AprilTagProcessor.easyCreateWithDefaults();
```

---

## AprilTag Initialization - Builder

The SDK also provides the "Builder" way to create the processor, allowing **custom settings**.

**Builder** is a Java pattern or structure for adding features or parameters, finalized with the `.build()` command.  Such features are **not** modified later during an FTC OpMode.

<i>Inside the SDK, even the "easy" process uses the Builder pattern to set the default parameters.</i>

---
**Blocks**

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/Processor-Initialization/030-AT-Processor-builder-enabled.png]]</p>

---
**Java**

```java
AprilTagProcessor.Builder myAprilTagProcessorBuilder;
AprilTagProcessor myAprilTagProcessor;

// Create a new AprilTag Processor Builder object.
myAprilTagProcessorBuilder = new AprilTagProcessor.Builder();

// Optional: specify a custom Library of AprilTags.
myAprilTagProcessorBuilder.setTagLibrary(myAprilTagLibrary);   // The OpMode must have already created a Library.

// Optional: set other custom features of the AprilTag Processor (4 are shown here).
myAprilTagProcessorBuilder.setDrawTagID(true);       // Default: true, for all detections.
myAprilTagProcessorBuilder.setDrawTagOutline(true);  // Default: true, when tag size was provided (thus eligible for pose estimation).
myAprilTagProcessorBuilder.setDrawAxes(true);        // Default: false.
myAprilTagProcessorBuilder.setDrawCubeProjection(true);        // Default: false.

// Create an AprilTagProcessor by calling build()
myAprilTagProcessor = myAprilTagProcessorBuilder.build();
```
---

This example shows only 4 AprilTag Processor Builder features; others are available.

As seen above, Step 2 must specify any custom (non-default) Library from the optional Step 1 -- otherwise the Processor will include only the default Library.

## Java Builder Chain - AprilTag

The Builder pattern can be implemented in a streamlined manner, using Java.  The following code is equivalent to the above individual method calls.

Comments are omitted here, to clearly illustrate the chaining.

```java
AprilTagProcessor myAprilTagProcessor;

myAprilTagProcessor = new AprilTagProcessor.Builder()
       .setTagLibrary(myAprilTagLibrary)
       .setDrawTagID(true)
       .setDrawTagOutline(true)
       .setDrawAxes(true)
       .setDrawCubeProjection(true)
       .build();
```

Here the object `myAprilTagProcessorBuilder` was not created; the build was performed directly on `myAprilTagProcessor`.  The Builder pattern allows the "dot" methods to be chained in a single Java statement ending with `.build()`.


## TFOD Initialization - Easy

**Step 2** is similar for creating the **TFOD Processor**, software that evaluates frames streaming in from the camera.

The SDK provides an "easy" way to create the processor, using only **defaults** and not mentioning a "Builder":

---
**Blocks**

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/Processor-Initialization/040-TFOD-Processor-easy.png]]</p>

---
**Java**

```java
TfodProcessor myTfodProcessor;
// Create the TensorFlow Object Detection processor and assign it to a variable.
myTfodProcessor = TfodProcessor.easyCreateWithDefaults();
```

---


## TFOD Initialization - Builder

The SDK also provides the "Builder" way to create the processor, allowing **custom settings**.

**Builder** is a Java pattern or structure for adding features or parameters, finalized with the `.build()` command.  Such features are **not** modified later during an FTC OpMode.

<i>Inside the SDK, even the "easy" process uses the Builder pattern to set the default parameters.</i>

---
**Blocks**

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/Processor-Initialization/050-TFOD-Processor-builder.png]]</p>

---
**Java**

```java
TfodProcessor.Builder myTfodProcessorBuilder;
TfodProcessor myTfodProcessor;

// Create a new TFOD Processor Builder object.
myTfodProcessorBuilder = new TfodProcessor.Builder();

// Optional: set other custom features of the TFOD Processor (4 are shown here).
myTfodProcessorBuilder.setMaxNumRecognitions(10);  // Max. number of recognitions the network will return
myTfodProcessorBuilder.setUseObjectTracker(true);  // Whether to use the object tracker
myTfodProcessorBuilder.setTrackerMaxOverlap((float) 0.2);  // Max. % of box overlapped by another box at recognition time
myTfodProcessorBuilder.setTrackerMinSize(16);  // Min. size of object that the object tracker will track

// Create a TFOD Processor by calling build()
myTfodProcessor = myTfodProcessorBuilder.build();
```

---

This example shows only 4 TFOD Processor Builder features; others are available.  Most others relate to custom TFOD Models, beyond this scope of this VisionPortal Guide.

## Java Builder Chain - TFOD

The Builder pattern can be implemented in a streamlined manner, using Java.  The following code is equivalent to the above individual method calls.

Comments are omitted here, to clearly illustrate the chaining.

```java
TfodProcessor myTfodProcessor;

myTfodProcessor = new TfodProcessor.Builder()
       .setMaxNumRecognitions(10)
       .setUseObjectTracker(true)
       .setTrackerMaxOverlap((float) 0.2)
       .setTrackerMinSize(16)
       .build();
```

Here the object `myTfodProcessorBuilder` was not created; the build was performed directly on `myTfodProcessor`.  The Builder pattern allows the "dot" methods to be chained in a single Java statement ending with `.build()`.




## Enabling and Disabling Processors

For a Processor created here at Step 2, an OpMode does **not need** to enable that Processor at the following Step 3, **VisionPortal Initialization**.

The `setProcessorEnabled()` command is **not** part of the Builder pattern.

Use `setProcessorEnabled(   , true)` only to **re-enable** the processor, after **disabling** (by setting to `false`).  This topic is covered further at the **Managing CPU and Bandwidth** page.

At the following page's Step 3, the `addProcessor()` command **automatically enables** the specified processor.   Thus OpModes **do not initialize** with this, after Step 2:

---
**Blocks:**

<p align="center">[[https://github.com/WestsideRobotics/AprilTag-Intro-for-FTC/wiki/images/Processor-Initialization/060-enable-AT-processor.png]]</p>


Again, use this only to **re-enable** the processor, after **disabling** (by setting to `false`).

---
**Java:**

```java
// Enable or disable the AprilTag processor.
myVisionPortal.setProcessorEnabled(myAprilTagProcessor, true);
```

Again, use this only to **re-enable** the processor, after **disabling** (by setting to `false`).

---

<p align="right"><i>[[Return to Top|https://github.com/FIRST-Tech-Challenge/ftc_sdk/wiki/Processor-Initialization]]</i><p>

============


<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

.
<!-- 
This text does not appear at the published wiki.

-->