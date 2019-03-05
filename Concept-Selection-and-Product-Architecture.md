## Assigning weightage for the stated finalized Objectives:

|Objectives|Weightage|
|----------|---------|
|Efficient|9|
|Portable|5|
|User Friendly|7|
|Table Setup|6|

## PUGH CHART

|Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|
|----------|---------|-------------|-------------|-------------|-------------|
|Efficient|9|Datum|-|-|-|
|Portable|5|Datum|o|o|o|
|User Friendly|7|Datum|-|o|-|
|Table Setup|6|Datum|+|+|o|
|+ Score|   ||+6|+6|0|
|- Score|   ||-16|-9|-16|
|Total|     ||-10|-3|-16|

## Justification:
 Design 1 is considered as datum due to the standard materials used in its manufacture.
 
|Design Idea No.|Objective|Score given|Justification|
|---------------|---------|-----------|-------------|
|2|Efficient|-9|Because if lighter damage is caused to the product,there is a possibility of fluid leakage.|
| |Portable|0|The device and the datum are almost of the same size and weight.|
| |User friendly|-7|The device is not user friendly as the fluid in the device may fail functioning anytime.|
| |Table setup|+6|The  device architecture is different than the datum itself. Hence it can be easily mounted on a table.|
|3|Efficient|-9|It runs on a small motor, the efficiency would decrease.|
| |Portable|0|The datum and this device both use motors as a powering unit and hence would be almost of same sizes.|
| |User friendly|0|User friendly like the datum as motors are used in both the cases and the devices work compatibly the same.|
| |Table Setup|+6|As this device consists of small motors and of different architecture than that of datum and other designs.|
|4|Efficient|-9|As it uses the conveyer belt that is powered by a single motor,it is less efficient than the datum. It also uses an extra link that has to clip in to keep the pins intact.|
| |Portable|0|Due to the conveyer belt it becomes quite large and is not easy for portability.|
| |User Friendly|-7|To go to the next line always it has to be reset.|
| |Table Setup|0|As it uses conveyer belt it is easy to place on the table and the bit large setup helps for the stability.|

The Best Concept selected is Design Idea 1.

## Clustering of sub-function and functions 

![](https://github.com/m-division-2018-2019/Team-2/blob/master/Screenshot%20(3).png)

## Identified list of subsystems

 * Input: Keyboard,Data transfer cables,Wireless keyboard
 * Notification: Speaker,LED light
 * Braille generation: Processor,Solenoid motors,Braille pins
 * Indication: Braille pin patterns                      

## Functional tree vs component hierarchy:

![](https://github.com/m-division-2018-2019/Team-2/blob/master/Screenshot%20(19).png)

vs 

![](https://github.com/m-division-2018-2019/Team-2/blob/master/Document1%20-%20Word%2021_02_2019%2015_50_14.png)

## Interaction details between the subsystems.
## Input system.
| | |Notification|Braille generation|Indication|
|-|-|------------|------------------|----------|
|Input system|Material|No|No|No|
| |Energy|Yes|Yes|Yes|
| |Data|Yes|Yes|Yes|
| |Spatial|No|Yes|No|
## Notification system.
| | |Indication|Braille generation|Indication|
|-|-|------------|------------------|----------|
|Notification system|Material|No|No|No|
| |Energy|Yes|No|Yes|
| |Data|Yes|Yes|Yes|
| |Spatial|No|No|Yes|
## Braille generation system.
| | |Input|Notification|Indication|
|-|-|------------|------------------|----------|
|Braille generation system|Material|No|No|No|
| |Energy|Yes|No|Yes|
| |Data|Yes|Yes|Yes|
| |Spatial|Yes|No|Yes|| 
## Indication system.
| | |Input|Notification|Indication|
|-|-|------------|------------------|----------|
|Indication system|Material|No|No|No|
| |Energy|Yes|No|Yes|
| |Data|Yes|No|Yes|
| |Spatial|No|No|No|

|System name|Interaction details|
|-----------|-------------------------|
|Input system|* The input is given by a wired keyboard or a wireless keyboard|
|             |* Data is collected and is transferred to the subsequent subsystems|
|Notification system|* The notifiers used are speakers and LED lights|
|   |* The speaker and the led light are powered by a battery that can also be recharged.|
| |* The beep sound for line notification and the led for switch on are powered when required|
|Braille Generation system|* The processor receives the data that is provided by the cables|
| |* The data would be stored in the registers of the processor in the form of ASCII values|
| |* The ASCII values are further processed by the processor and are converted into braille patterns as programmed by us|
| |* Solenoid motors are used and are connected on the processor board,so as to raise the braille pins to create a pattern|
| |* The message is sensed by the visually impaired on touching the pattern on the board|
|Indication system|* Whenever there is a need of error correction, the backspace is used in the keyboard|
| |* New line, space, special characters also require different braille patterns|
| |* This sends data signals to the processor that form various patterns that indicate special characters,backspace,enter key,space etc.,|
.
.

Finalized Design
![](![whatsapp image 2019-03-05 at 8 40 11 am](https://user-images.githubusercontent.com/47137921/53779487-4e829a80-3f26-11e9-867f-19669a2e5cc2.jpeg))


