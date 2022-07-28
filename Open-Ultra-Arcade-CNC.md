## Overview

This project's goal is to provide all the necessary data to build your own arcade controller from the ground up.

From regular Arcade Sticks to Hitboxes, your creativity is the limit.

All cases are to be made with a laser cut router.

## Pre-Requisites

### Hardware

     STM32F103C8T6 or similar (Bluepill, 64k minimum)
     USB V8 Cable
     Breadboard (400 tie points recommended)
     ST-Link V2 or similar flashing hardware
     Dupont Jumpers
     2.4mm or 4.8mm Faston Terminal Connectors
     AWG 24 Wire or similar
     Arcade Buttons/Stick

### Tools

     Wire Crimper
     Wire Stripper
     Pliers
     Screwdrivers
     Soldering Iron & Flux
     
### Nuts & Bolts

     x12 2mm Nut
     x8 2mm Screw
     x8 4mm Screw

## Step 1.0 - Setting up the Bluepill

![wiki1](https://user-images.githubusercontent.com/11778557/181117829-e4ff4072-2a2a-4406-ad79-729e7ef4393c.jpg)

With all tools in hand, it's time to setup your Bluepill. 

We'll be using the soldering iron & flux first. 

If you have no prior experience in soldering, I highly recommend you to [watch a brief explanation on how to solder and the necessary precautions](https://www.youtube.com/watch?v=Qps9woUGkvI) before attempting the next steps.

### 1.1 - Soldering

![wiki2](https://user-images.githubusercontent.com/11778557/181120282-a8cb4008-8a77-4c9b-9101-1019c7f712b4.jpg)

Begin by placing the two sets of headers that most likely came with your Bluepill on the breadboard on the "C" and "G" columns (if you're using a standard 400 tie points breadboard) with its USB port facing outwards. 

These columns will provide you the space necessary to fit the cables needed later on.

After placing it correctly, begin to solder every point until it's finished.

### 1.2 - Flashing

![wiki3](https://user-images.githubusercontent.com/11778557/181121425-444864b6-0691-42ab-982f-02bb89d8b2ac.jpg)

With all its points soldered, it's time to flash the Open Ultra Arcade CNC's software into the Bluepill.

This software is forked from [jmgao's PassingLink](https://github.com/passinglink/passinglink).

Connect your preferred flashing hardware to the Bluepill and boot up your flashing software.

For the purpose of this documentation, I'll be using a STLink-V2 as the hardware and [STM32 ST-LINK Utility](https://www.st.com/en/development-tools/stsw-link004.html) as the software.

Open ST-LINK Utility, select the firmware inside the `Firmware` folder and flash it to the Bluepill.

If you have no prior experience flashing devices, I recommend you to [watch this brief tutorial](https://www.youtube.com/watch?v=KgR3uM21y7o) on how to do this using this exact hardware/software.

## Step 2.0 - Setting up the Cables

![wiki4](https://user-images.githubusercontent.com/11778557/181589480-bf862d4a-8365-432b-8961-19cbac4aa8f1.jpg)

Let's begin by stripping the wires.
 
In this example, we'll be building a regular 8-button arcade stick with three extra buttons on the side.

Pick up 13 Dupont Jumper cables and trim their female side. 

After that, strip them so that we can add the Faston terminals.



### 2.1 - Signal Cables

![wiki5](https://user-images.githubusercontent.com/11778557/181591942-e404b115-f174-4dad-ba94-b0dce3d90be9.jpg)

Let's finish up all the signal cables for the controller.

Pick up 11 of the previous cables and crimp them.

In this guide, I'll be using pre-insulated 2.4mm terminals because they're compatible with my wire crimper.

You can also use regular ones and create them by using pliers.

### 2.2 - Ground Cables

## Step 3.0 - Building the Case

### 3.1 - Expanding Holes

### 3.2 - Frame Slots

### 3.3 - Fitting Side Pieces

### 3.4 - Holding the Pieces Together

### 3.5 - Finishing Up The Case

## Step 4.0 - Connecting Cables

### 4.1 - Connections Diagram

### 4.2 - Connecting and Testing

## Step 5.0 - Finalizing the Controller