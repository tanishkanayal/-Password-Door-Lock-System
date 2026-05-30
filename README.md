Password Door Lock System

Overview

The Password Door Lock System is an embedded security project developed using Arduino. The system grants access only when the correct password is entered through the keypad. Upon successful authentication, a DC motor unlocks the door, while incorrect passwords result in access denial. An LCD display provides real-time user feedback.

Features

- Password-Based Authentication
- Secure Access Control
- DC Motor-Based Door Unlocking
- Unauthorized Access Prevention
- LCD Status Display
- Real-Time User Feedback

Technology Stack

- Arduino Uno
- Arduino IDE
- Embedded C / Arduino C++
- Keypad Module
- LCD Display
- DC Motor

Components Used

- Arduino Uno
- 4x4 Keypad
- 16x2 LCD Display
- DC Motor
- Motor Driver Module
- Power Supply
- Connecting Wires

Project Structure

```text
Password-Door-Lock-System/
├── Source_Code/
├── Documentation/
├── Circuit_Diagrams/
├── Report/
└── Presentation/
```

Working Principle

1. The user enters a password using the keypad.
2. The entered password is verified by the Arduino.
3. If the password is correct, the DC motor activates and unlocks the door.
4. If the password is incorrect, access is denied.
5. The LCD display shows the current system status and authentication results.

