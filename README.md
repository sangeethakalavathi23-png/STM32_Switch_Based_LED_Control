## STM32 Switch-Based LED Control using Proteus

## Project Overview

This project demonstrates switch-based LED control using an STM32 microcontroller. The LED turns ON when the push button is pressed and turns OFF when the button is released.

The project was developed using STM32CubeMX and STM32CubeIDE and tested through Proteus simulation.

## Objectives

- Understand STM32 GPIO input and output configuration.
- Interface a push button with an STM32 microcontroller.
- Control an LED based on switch input.
- Develop Embedded C programming skills.
- Simulate the circuit using Proteus.

## Software and Tools Used

- STM32CubeMX
- STM32CubeIDE
- Proteus 8 Professional
- Embedded C

## Components Used

- STM32 Microcontroller
- Push Button Switch
- LED

## Working Principle

The push button is connected to an STM32 GPIO input pin, and the LED is connected to a GPIO output pin.
When the push button is pressed, the STM32 detects the input signal and turns ON the LED.
When the push button is released, the STM32 detects the inactive input state and turns OFF the LED.

## Implementation Steps

1. Configured GPIO input and output pins using STM32CubeMX.
2. Generated the project code.
3. Developed the Embedded C program in STM32CubeIDE.
4. Generated the required HEX file.
5. Loaded the HEX file into the STM32 component in Proteus.
6. Simulated and verified the switch-based LED control.

## Expected Simulation Results

Switch Condition| LED Status
Pressed| ON
Released| OFF

## Project Outcome

Successfully implemented switch-based LED control through STM32 GPIO interfacing and Proteus simulation.
This project helped improve my understanding of digital input, output control and Embedded C programming.
