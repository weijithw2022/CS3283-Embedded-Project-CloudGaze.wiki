# CloudGaze

## Project Overview
This project, part of Module CS3283 (Embedded Systems) in Semester 5, aims to enhance the efficiency and reliability of solar panel tracking systems. By leveraging wind direction and object detection, it aims to notify the system of optimal solar panel energy output.

I will focus on two paths where I can find the solution to this problem and come up with the most efficient, reliable, and fault-tolerant one.

1. Using an LDR mesh
2. Using a Camera

In this wiki, I will note my progress, the changes I made to the existing code, the decisions I made and why I made them, and the diagrams that prove my claim.

## Week 1:

### Day 1 (02/09/24):
Purchased the items I needed for method 1.

### Day 2 (03/09/24):
Tested out the sensor reading for one LDR.

The circuit:
  
![circuit](https://github.com/user-attachments/assets/80789a8b-1206-45b3-9d64-84e9209a5383)

Observations:

1. According to the brightness LDR values change.
2. The serial value it reads from the LDR varies from 0 to 1000.

Problems:

1. Does it work the same way as it is under the sun?
2. Can you identify the value change when encountering clouds? Is the difference noticeable?

### Day 3 (04/09/24):
Tested out the readings for two LDRs.

Circuit:

![circuit (1)](https://github.com/user-attachments/assets/108a0c50-1a2d-4afa-ba1a-aef66e89ef65)


Observations:

1. You can individually measure the LDR values but there should be a cover to prevent interference from each LDR to the other.

### Day 4 (05/09/24):
Wrote the code to calculate the speed of a cloud by measuring the time difference between two adjacent LDR (Light Dependent Resistor) sensors and the distance between the LDRs. 

### Day 5 (06/09/24):

Tested out with three LDRs to get the direction of the cloud's movement. 

![circuit (2)](https://github.com/user-attachments/assets/beadf915-3458-46bd-b593-61919ca7d663)

Logic:

If the LDR1 value changes first by threshold and then LDR2 changes its value by threshold, then the direction should be East. Otherwise, it went South. 

### Day 6 (07/09/24):

Tested out the LDR values for 1 LDR. 

Observations:

At 10.30 a.m.-:

1. The LDR serial value varied between 1007-1009 in direct sunlight.

<img width="308" alt="Screenshot 2024-09-07 at 10 38 46" src="https://github.com/user-attachments/assets/6c924ea8-43f9-472d-9460-0953fc39c1be">

2. When the sun was covered with a cloud the value varied between 1004-1006. 

<img width="117" alt="Screenshot 2024-09-07 at 10 36 18" src="https://github.com/user-attachments/assets/955aee44-5a51-4397-a626-c9c42ae9d84b">

