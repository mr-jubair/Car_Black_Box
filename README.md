# 🚗 Car Black Box System – Embedded Vehicle Monitoring & Event Logging

**Developed by:** N.S. Mahammed Jubair  
**Microcontroller:** PIC18F4580  
**Programming Language:** Embedded C  
**IDE:** MPLAB X IDE  
**Compiler:** XC8  

## 📌 Project Overview

The Car Black Box System is an embedded application developed using the PIC18F4580 microcontroller to monitor vehicle parameters and record important driving events.

The system reads vehicle speed through an ADC input, detects gear selection using a matrix keypad, and displays real-time information on a 16×2 Character LCD. It uses a DS1307 Real-Time Clock (RTC) to capture timestamps and a 24C02 external EEPROM to store event records.

The stored records can be viewed on the LCD or downloaded to a computer through UART communication using Tera Term.

## 🎯 Project Objectives

- Monitor vehicle speed and gear position.
- Display real-time vehicle information.
- Maintain accurate time using an RTC module.
- Store timestamped event records in external EEPROM.
- Provide options to view, download and clear stored logs.
- Allow the user to configure the RTC through a keypad-driven menu.

## ⚙️ Hardware Components

| Component | Purpose |
| PIC18F4580 | Main microcontroller |
| Potentiometer | Speed input through ADC |
| Matrix Keypad | Gear selection and menu navigation |
| 16×2 CLCD | Displays vehicle information |
| DS1307 RTC | Maintains real-time clock |
| 24C02 EEPROM | Stores event records |
| UART Interface | Transfers logs to a computer |
| Tera Term | Displays downloaded event data |

## 💻 Software & Technologies

- Embedded C Programming
- MPLAB X IDE
- XC8 Compiler
- ADC Interfacing
- I²C Communication
- UART Serial Communication
- LCD Interfacing
- Matrix Keypad Interfacing
- EEPROM Data Management
- RTC Interfacing

## 🔧 System Features

### 1. Vehicle Speed Monitoring
- Reads analog input from a potentiometer using the ADC module.
- Converts the ADC reading into a speed value ranging from 00 to 99.
- Displays the speed on the LCD.

### 2. Gear Position Monitoring
- Detects gear selection through the matrix keypad.
- Supports Neutral, Gears 1–5 and Reverse.
- Displays the selected gear on the dashboard.

### 3. Real-Time Clock
- Uses the DS1307 RTC module.
- Displays time in HH:MM:SS format.
- Allows the user to set and save the time through the menu.

### 4. Event Logging
- Captures event information along with time, speed and gear details.
- Stores records in the external 24C02 EEPROM.
- Supports up to 15 event records.

### 5. Menu-Driven Operations

The system provides the following menu options:

- **VIEW LOG:** Displays stored event records on the LCD.
- **DOWNLOAD LOG:** Transfers stored records through UART.
- **CLEAR LOG:** Clears the stored event records.
- **SET TIME:** Allows the user to configure the RTC.

### 6. UART Log Download
- Transfers stored records to a computer using UART.
- Displays the downloaded information through Tera Term.
- Presents the event details in a readable tabular format.

## 🏗️ System Architecture

       Speed Input (ADC)
              |
       Gear Selection
        (Keypad)
              |
       PIC18F4580 MCU
              |
    +---------+---------+
    |         |         |
   CLCD      DS1307    24C02
 Display      RTC      EEPROM
                        |
                    UART
                        |
                    Computer
                   (Tera Term)

## 🔄 Working Principle

1. The PIC18F4580 initializes the required peripherals.
2. The ADC reads the speed input from the potentiometer.
3. The keypad detects gear selection and user commands.
4. The RTC provides the current time.
5. Event information is stored in external EEPROM.
6. The user can access stored records through the menu.
7. UART transfers the stored records to a computer for viewing.

## 📚 Key Challenges & Learnings

- Interfacing multiple peripherals with the PIC18F4580 microcontroller.
- Implementing I²C communication with the RTC and external EEPROM.
- Managing timestamped event records in EEPROM.
- Developing a menu-driven interface using a matrix keypad.
- Formatting and transmitting stored records through UART.
- Debugging hardware and software interactions.

## 🚀 Skills Gained

- Embedded C Programming
- Microcontroller Programming
- Peripheral Interfacing
- ADC Configuration
- I²C and UART Protocols
- EEPROM Data Storage
- RTC Configuration
- Embedded System Debugging

## 👨‍💻 Author

**N.S. Mahammed Jubair**

B.Tech – Electronics and Communication Engineering

Interested in Embedded Systems, Automotive Electronics and Firmware Development.

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!
