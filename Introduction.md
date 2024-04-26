Tilt Tracker 

Explain and document your project in a style similar to the mbed notebook pages used in labs with text, code, wiring, photos, and video


project idea, provide instructions, code, and hardware setups

 longer video on the web page


----------------

# Introduction to the Tilt Tracker Project

Welcome to the wiki page for our Tilt Tracker project, an innovative embedded system designed to provide real-time tracking and visualization of tilt using advanced sensor technology.

## Project Overview

The Tilt Tracker is built around the MBED microcontroller platform, coupled with an IMU chip that captures accurate accelerometer and gyroscope readings. This enables the device to calculate the roll and pitch angles, which are fundamental for understanding orientation changes.

## Hardware Components

- **MBED Microcontroller**: Serves as the central processing unit of the tilt tracker, handling data acquisition and processing.
- **IMU Chip**: Gives us acceleration and gyroscope readings.
- **Speaker**: Used for audio feedback for alerts.
- **RGB LEDs**: Provide visual feedback on the roll and pitch.

## Functionality

The functionality of the Tilt Tracker revolves around its ability to measure and process tilt data in real-time. Here’s how it works:
1. The IMU chip continuously reads acceleration and gyroscopic data to assess the orientation of the device.
2. The microcontroller computes the roll and pitch based on these readings.
3. The calculated data is sent through a serial connection to a computer.
4. A dedicated Flask application running on the computer uses Three.js for a dynamic visualization of the data, represented through an airplane model on a web interface.

## Visualization

The Flask app enhances the user experience by providing a graphical representation of the tilt tracker’s output. Using Three.js, the app displays an animated airplane model that adjusts its orientation based on the real-time tilt data received from the tracker.

This project integrates complex hardware handling with sophisticated software visualization techniques to offer a comprehensive system for tilt monitoring and analysis.
