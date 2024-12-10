# The Project

This repository holds a TCP server process that accepts incoming network connections from multiple client devices that upload sensor data with room temperatures. The sensor data is processed and mapped to sensor locations, then stored in a .csv file. All programming is done in C and makefile targets are used to build the project. This server process is the final assignment for the course: Operating Systems at Group T, KU Leuven University.


# The Sensor Monitoring System

The system consists of client-side sensor nodes that measure room temperature, and a central server that processes this information. A TCP connection is used for data transfer from the client sensor node to the server. The data is then processed by the sensor gateway (the server) and stored in a .csv file. The full system can be seen below.

![image](https://github.com/user-attachments/assets/8db3bad6-7979-4b52-829b-318203919c9d)
Image Source: Assignment Instructions.

A more detailed view of the Sensor Gateway can be seen below.

![image](https://github.com/user-attachments/assets/0b6c34d7-cd8d-4ec5-97b7-3a6cc4ea5a8e)
Image Source: Assignment Instructions.


