# PillsGizmo 
### A robotic caretaker that uses Bluetooth, remote camera, and motors to safely deliver medication on time
***
### Team Members: Samay Chandna, Indraja Chatterjee, Stella Fournier, and Yash Kulkarni 
Here are our presentation and demo videos: <br>
Presentation: https://gtvault-my.sharepoint.com/:p:/g/personal/jgrilo3_gatech_edu/EWdrSyNqlU5Kn1NWyFS63-kB7LX4oJvasPu0lRdXuQyt3w?e=B3HH7f <br>
Demo Video: https://youtu.be/R-49OuNCX0o<br>

![341728404_773142361098259_5411923109834151724_n](https://user-images.githubusercontent.com/55515655/234673809-0aeebb79-d316-4ab3-9f81-45bd38abf38a.jpg)
![343259301_894698871830731_4277116972563582060_n](https://user-images.githubusercontent.com/55515655/234673990-51c2f342-f46d-4954-bacf-b0e1d72f6628.jpg)

### Table of Contents
* [Project Motivation](#Project-Motivation)
* [Project Idea](#Project-Idea)
* [Parts List](#Parts-List)
* [Schematic & Connection Guide](#Schematic-and-Connection-Guide)
* [What's Next for PillsGizmo](#Whats-Next-for-PillsGizmo)

# Project Motivation``
Many of us have elderly relatives to care for. We love them but at times it can get difficult, especially in the fast paced post pandemic world. This brings us stress as we want to make sure they are safe and under good supervision. Our inspiration for this robot was brought by our experiences with our grandparents, particularly their pill taking habits. We noticed that pills are often mixed up, not taken on time, or not taken at all. This impacts our elderly as they suffer from the effects of not taking their medicine and could also put them in danger by taking the wrong amount. As we get busier, we stress out about this more and need to make sure they are taking their medicine correctly and safely. To give everybody peace of mind for our own mental wellness and the wellness of our elderly, we developed a robot that addresses this need. <br>

# Project Idea
PillsGrizmo gives boxes containing daily pills that are put together by the caregiver. This is to ensure that the proper amount of medicine is given every day. At the designated time for taking medication, the caregiver can access the Raspberry Pi camera live stream and navigate the PillsGizmo through Bluetooth on their phone to deliver the pills to the elderly relative. With the simple click of a button on their phone, the caregiver can activate the linear actuator, safely dispensing the pill box from a separate room at the appropriate time. The robotic arm is capable of picking up the box of pills and transporting it to a higher level, making it more accessible for elderly individuals to retrieve with ease. <br>

![4180 final project](https://user-images.githubusercontent.com/55515655/234634205-a5c245eb-9de4-4e45-a6d5-faa4f6c914dc.png)

# Parts List
Electronics: <br>
1. [mBed-LPC1768 ](https://www.sparkfun.com/products/9564) X 1
2. [DC Gearbox Motor](https://www.adafruit.com/product/3777?gclid=CjwKCAjw0ZiiBhBKEiwA4PT9z7Ir9uhRU8_KY2CgU3fgXsuffVirM_ZRbJGQ2tLjo6gGSglhb9hM0hoC_PAQAvD_BwE) X 5
3. [Raspberry-Pi-3](https://www.adafruit.com/product/3055) X 1
4. [Raspberry-Pi-Camera](https://www.adafruit.com/product/5657) X 1 <br>

Non-Electronics: <br>
1. Laser-Cut Robotic Body
2. Laser-Cut Pill Storage Tower
3. [Rubber-Tire-Wheels-Plastic](https://www.sparkfun.com/products/13259) X 4

# Schematic and Connection Guide
![schematic](![image](https://user-images.githubusercontent.com/22991136/235735329-1c72e945-83e8-42c0-b90f-c4fbcd2ed2d7.png)

<table>
<tr><th> Drive H-bridge </th><th> Drive Motors </th></tr>
<tr><td>

| mbed | Drive H-bridge |
| ----------- | ----------- |
| VOut | VCC |
| Battery Power | VMOT/VM |
| VOut | STBY |
| p26 | PWMA |
| p25 | AIN1 |
| p24 | AIN2 |
| p21 | PWMB |
| p14 | BIN1 |
| p23 | BIN2 |

</td><td>

| Drive H-bridge | Drive Motors |
| ----------- | ----------- |
| AO1 | Right Motors Red Wire |
| AO2 | Right Motors Black Wire |
| BO1 | Left Motors Red Wire |
| BO2 | Left Motors Black Wire |

</td></tr> </table>

<table>
<tr><th> Actuator H-bridge </th><th> Actuator Motors </th></tr>
<tr><td>

| mbed | Actuator H-bridge |
| ----------- | ----------- |
| VOut | VCC |
| Battery Power | VMOT/VM |
| VOut | STBY |
| p22 | PWMA |
| p11 | AIN1 |
| p12 | AIN2 |

</td><td>

| Actuator H-bridge | Actuator Motors |
| ----------- | ----------- |
| AO1 | Red Wire |
| AO2 | Black Wire |

</td></tr> </table>

<table>
<tr><th> Bluetooth Module </th><th> Arduino </th></tr>
<tr><td>

| mbed | Bluetooth Module |
| ----------- | ----------- |
| p28 | RXI |
| p27 | TXO |
| GND | GND |
| Battery Power | Vin |
| GND | CTS |

</td><td>

| mbed | Arduino |
| ----------- | ----------- |
| p9 | RX (0) |
| p10 | TX (1) |

| Arduino | Servos |
| ----------- | ----------- |
| Battery Power | Red Wire |
| GND | Brown Wire |
| DIGITAL 6 | Arm Servo 1 |
| DIGITAL 5 | Arm Servo 2 |
| DIGITAL 3 | Arm Servo 3 |

</td></tr> </table>

# What's Next for PillsGizmo
In order to transform PillsGizmo into a physical product, we must implement various adjustments, such as creating a more user-friendly pill dispensing system that dispenses pills from a higher elevation, incorporating additional features like computer vision or sonars to avoid collisions with walls, and replacing alkaline batteries with rechargeable lithium-ion batteries. 
There are two ways to the robotic arm needs to be adjusted:
1. Change control of the robotic arm from arduino to mbed. We have enough control pins on the mbed and this would reduce price and complexity of the project.
2. Power distribution: we can use a battery pack instead of connecting several 9V or AA batteries in parallel to increase power, we can use a rechargeable battery pack since it has more power capability and is more sustainable. This will also allow for the arm to be controlled via Arduino as we would have common grounding. Using an arduino can also allow us to implement more things on the robot should we run out of space on the Mbed.
<br>

![343739813_799240607823718_8778923952141939910_n](https://user-images.githubusercontent.com/55515655/234674044-0307e9e9-5156-41c1-bbf3-e33b7be95e86.jpg)
