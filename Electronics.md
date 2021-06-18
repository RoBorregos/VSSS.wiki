# Electronics

## Overview

VSSS consists mainly in three robots that are capable to communicate with a central computer that makes all the processes to generate the actions to take. Robots also need to be capable of moving in every direction along the field, and they need to do it as fast as possible. Since the robots must satisfy the dimensions limit (7.5cm x 7.5cm x 7.5cm) and the weight of the robots is usually a factor related to speed and agility it is very important to keep them as simplest as possible. Only adding the necessary components.

## Actual state

The schematic to develop the PCB of each robot (they are the same) is the following:

<img src='./Images/8eca87b1-f539-4477-a666-51a46f44925e.jpg' width='800' />

<br>
<br>

* An integrated circuit <b>ATMEGA328p</b> was used as microcontroller.

* Also, another IC <b>L293D</b> was used to control the motors of the robot.

* The voltage input was a 3.3V from a LiPo so a step up voltage booster was used to give an output of 5V for the logic and motors needs.

* Several leds to control the internal state of the robot were used.

<hr>

Joining everything from the schematic the final PCB looked as this:

<img src='./Images/cf39509f-c500-4b1c-abd6-58dfd79b3270.jpg' width='800' />

## Additional modifications and improvements

In the physical implementation of the robots the PCB were made manually using a 
phenolic plate, and by this then ocurred some issues and bugs related to difficulties of welding due to the small size constraint.

For the communication the module that was used was an **NRF24L01** using radiofrequency which works pretty well in general cases but more testing especially in a stressing environment may be needed to be sure that works with no issue.

This is very important because the module to communicate a robot with the computer acts as the only endpoint of each robot.

The sensor looks like this:

<img src='./Images/nrf24l01.jpg' width='200'>