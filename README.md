# IoT Based Smart Home Automation System 
##  Project Overview

This project implements a low-cost, voice-controlled smart home automation system using IoT technologies. The system allows users to control home appliances remotely using Google Assistant, providing unlimited range, ease of use, and improved accessibility.

The solution integrates Google Assistant, IFTTT, Adafruit IO, and NodeMCU (ESP8266) to control household devices through voice commands securely over the internet.

## Objectives

Develop a user-friendly voice-controlled home automation system

Enable remote control of appliances from anywhere

Reduce cost compared to traditional smart home systems

Design a scalable and upgradeable IoT architecture

## Technologies Used
Hardware

NodeMCU (ESP8266 Wi-Fi Module)

Relay Module

Power Supply

Home Appliances (Bulbs, Fans, etc.)

Software & Platforms

Arduino IDE

Google Assistant

IFTTT

Adafruit IO

Wi-Fi Network

## System Architecture

User gives a voice command via Google Assistant

Google Assistant processes the command using NLP

IFTTT Applet validates the command

HTTP request is sent via Adafruit IO Webhooks

NodeMCU receives the request

Relay module switches the appliance ON/OFF

## Working Mechanism
Front-End Flow

Voice command → Google Assistant → IFTTT Applet

Back-End Flow

IFTTT → Adafruit IO → NodeMCU → Relay → Appliance

## Advantages

Voice-controlled automation

Unlimited connectivity range (Internet-based)

Low-cost implementation

Secure access via Google account

No need for a custom mobile application

Real-time appliance control

## Limitations

Requires stable internet connection

Basic security implementation

Limited to predefined commands

## Future Enhancements

Integration with home security systems

Mobile dashboard for monitoring

Expansion to offices and industrial automation

AI-based usage analytics

Energy consumption monitoring

## Result
<img width="325" height="239" alt="image" src="https://github.com/user-attachments/assets/216c9eed-a042-46bf-8189-966176d20d85" />

The system successfully controlled home appliances using voice commands through Google Assistant with reliable response time and stable connectivity.

## Conclusion

This project demonstrates an efficient and affordable approach to smart home automation using IoT and cloud services. It provides users with seamless control of home appliances from anywhere in the world using simple voice commands, enhancing convenience and accessibility.
