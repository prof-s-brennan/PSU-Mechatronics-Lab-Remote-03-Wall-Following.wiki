Welcome to the PSU-Mechatronics-Lab-Remote-03-Wall-Following Wiki

This is the code repository for the Mechatronics Wall following Robot

# Overview
This code runs a simulation of a wall following robot using MATLAB code. 


# Emulation of an IR sensor
The emulation of the IR sensor is achieved by a simple interpolation approach, via a function call: 
IR_distance = fcn_emulateIRSensorDistance(distance)

A test script, script_test_fcn_emulateIRSensorDistance.m, is included.

The result is an IR sensor reading that is noisy, like the original sensor.
![IRSensorEmulation](fcn_emulateIRSensorDistance.png)
