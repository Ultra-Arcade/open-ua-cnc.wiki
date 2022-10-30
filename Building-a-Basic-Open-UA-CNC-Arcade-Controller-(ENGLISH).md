## Overview

This project's goal is to provide all the necessary data to build your own arcade controller from the ground up.

From regular Arcade Sticks to Hitboxes, your creativity is the limit.

All cases are to be cut by a CNC Router.

## Compatibility

- Playstation 3
- Playstation 4 (LEGACY)
- Nintendo Switch
- PC / MAC / Linux / Android

## Pre-Requisites

### Hardware

     STM32F103C8T6 or similar (Bluepill, 64k flash minimum)
     USB V8 Cable
     Breadboard (400 tie points recommended)
     ST-Link V2 or similar flashing hardware
     Dupont Jumpers
     2.4mm or 4.8mm Faston Terminal Connectors
     AWG 24 Wire or similar
     Arcade Buttons (30mm)
     Sanwa Arcade Stick

### Tools

     Wire Crimper
     Wire Stripper
     Pliers
     Screwdrivers / Electric Screwdriver
     Soldering Iron & Flux
     
### Nuts & Bolts

     x12 M4 Nuts
     x8 M4 Allen Screws
     x8 M4 Flathead Screws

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

This number will vary depending on what style of controller you're building.

Pick up 13 Dupont Jumper cables and trim their female end. 

After that, strip them so that we can add the Faston terminals.



### 2.1 - Signal Cables

![wiki5](https://user-images.githubusercontent.com/11778557/181591942-e404b115-f174-4dad-ba94-b0dce3d90be9.jpg)

Let's finish up all the signal cables for the controller.

Pick up 11 of the previous cables and crimp them. 

In this guide, I'll be using pre-insulated 2.4mm terminals because they're compatible with my wire crimper.

You can also use regular ones and create them by using pliers.

### 2.2 - Ground Cables

![wiki6](https://user-images.githubusercontent.com/11778557/181594675-7c56d5f3-8ac5-4256-8a9c-c06aae270e18.jpg)

Let's create the two sets of ground cables necessary to finish this step.

We'll need to create two daisy chains, one for the buttons on the front and another for the side.

If you don't know what a daisy chain is, I suggest you to [watch this brief explanation](https://www.youtube.com/watch?v=0DkE9upm-qQ) on how to create one.

Pick up your AWG wire and trim it in small pieces, about 10cm should suffice.

One of the sets must have 8 terminals and the other 3 terminals.

![wiki7](https://user-images.githubusercontent.com/11778557/181596858-76347f7e-d2dc-4b4e-b9d6-6535582e86f4.jpg)

The two sets when finished should look like this. 

Reserve them for now and let's build the case next!

## Step 3.0 - Building the Case

![wiki8](https://user-images.githubusercontent.com/11778557/181598064-9a66eb15-6fd1-497e-9429-cd1cb40b5a0d.jpg)

<p>These are the pieces necessary to build our example case, they are made from 6mm black MDF 
and were cut with a CNC Router from the designs presented in this project.

I took the designs to a CNC Router business in my city and these are the results. 
Similar businesses exist all around the world, if you don't own a CNC Router, this is the best way to create these parts.</p>

### 3.1 - Expanding Holes

![wiki9](https://user-images.githubusercontent.com/11778557/181600186-05f83446-05b0-4d2b-baaa-6f859c6cd2a6.jpg)

The first step before assembling the case is to expand the holes where the flathead screws are going to be.

Pick up an electric screwdriver with a drill bit and expand these holes, as shown in these images.

![wiki10](https://user-images.githubusercontent.com/11778557/181600959-b3ccc966-62e2-4420-91c2-cc1de7061932.jpg)

There are four holes for the Sanwa stick frame to fit and four holes on the back of the case.

After finishing up this step, it's time to build the actual case.

### 3.2 - Frame Slots

![wiki11](https://user-images.githubusercontent.com/11778557/181624911-2d1fb683-54a2-4931-a1b2-b77bf0f4b9d8.jpg)

Pick up a corner piece and a flathead screw. Put the screw on the expanded hole and the piece on the order side.

Repeat this process for the other three pieces and your result should be just like the picture.

### 3.3 - Fitting Side Pieces

![wiki12](https://user-images.githubusercontent.com/11778557/181625459-731bf05f-08f3-4e0d-b0d7-eae44070f3f6.jpg)

Grab the bigger pieces and place them on the corner gaps. They should be a tight fit, if you can't place them by hand, I recommend you to use a rubber hammer to put them further down.

These cases are made to be modular, which means its parts are interchangeable and changes can be made easily.

### 3.4 - Holding the Pieces Together

![wiki13](https://user-images.githubusercontent.com/11778557/181626375-ac475cef-1e4f-4053-8d80-ec316149c5c3.jpg)

Pick up a small corner piece alongside two nuts and screws. Place the nut on the slot and screw it from the side of the case.

Repeat this process with the other three pieces to make your case stable and reinforced.

### 3.5 - Placing the Sanwa Stick

![wiki15](https://user-images.githubusercontent.com/11778557/181627377-27240773-db4d-4bd7-ac44-eb1ecf2d85b4.jpg)

Place the Sanwa Stick from underneath the frontal piece. 

Put a flathead screw inside the expanded hole and a nut on the other side to hold the stick firmly through its holes.

Make sure all nuts are tight and the stick properly aligned.

The 5-pin connector from the stick should be facing the buttons, just like the picture above. 

This is not an enforced rule, we'll be doing this to assign directions to the Bluepill more easily on the next step.

### 3.6 - Finishing Up The Case

![wiki14](https://user-images.githubusercontent.com/11778557/181627063-2c468339-d653-455e-a601-ae2ae53b5da9.jpg)

Place the frontal part of the controller at the top of the case followed by your artwork and the acrylic piece.

The buttons should come next and hold everything in place. 

Finish it by putting the stick's dustwasher and screwing the balltop to the shaft.

## Step 4.0 - Connecting the Cables

![wiki16](https://user-images.githubusercontent.com/11778557/181629799-e7cee28f-57bf-4a06-93f8-4a9bc75720b6.jpg)

Now that the case is completed, let's give it life by assigning connections to the buttons.

You will need to put the male part of the cable to the proper female slots on the breadboard by following the diagram presented below.

### 4.1 - Connections Diagram

![wiki17](https://user-images.githubusercontent.com/11778557/181747272-4736763e-3703-415f-8d0a-2e1be3c1cadf.png)

### 4.2 - Connecting and Testing

![wiki19](https://user-images.githubusercontent.com/11778557/181635842-5cf14d64-bbee-42b0-8ec1-4d96e28ac068.jpg)

Place the signal cables into their respective buttons and one GROUND terminal into each button by following the diagram.

As for the stick connections, use regular uncrimped male to female dupont jumpers from the breadboard to the 5 pins.

Remember that the GROUND cables must be at the correct position, otherwise none of the buttons/directions will work.

Most of the breadboards have an adhesive surface on the back that can be peeled of and placed anywhere.

Place it on the bottom of the case to make sure the cables are not hanging by themselves.

Connect the USB V8 cable to your Bluepill and then your computer/console.

I recommend [this website](https://gamepad-tester.com/) to check wether everything's working correctly.

## Step 5.0 - Finalizing the Controller

![wiki20](https://user-images.githubusercontent.com/11778557/181635944-be6378b0-7740-457e-9ec1-4c57bebaa607.jpg)

It's time to wrap things up!

If your controller is working properly, put the 4 last remaining screws and close the lid.

This was a very basic example on how to build a `Open Ultra Arcade CNC - Model 1 (Arcade Stick)` controller. By following this guide you'll be able to build any other design presented in this project. 

I'll be expanding on this project regularly, providing new designs, improving the wiki and answering any issues presented.

Enjoy your brand new controller!