# Project structure

The structure of interaction between the main function and modules of the application, both among themselves and with the outside world, is described.

![project structure](https://github.com/AndrewLaptev/ble_light_esp32/blob/main/docs/images/project_structure.png)

# Algorithm

At startup, the application registers all callback functions (handlers) for Bluetooth stack events, and initializes the connection database and the LED control module. The application simultaneously performs Bluetooth advertising and waits for connections from the BLight mobile application. During the initialization of the connection from BLight, the access token is checked, after which the connection is added to the connection database, where, in addition to the identification information, the light mode selected by the user is also located. If the connection is in the database, then the access token is not checked. As soon as the connection is interrupted, the record from the database is deleted.

The application allows you to service several (up to 5-8) Bluetooth Low Energy connections at once. To regulate the light mode with multiple connections, the consensus method (averaging) between user light modes is used. During the creation or deletion of a new entry in the connection database, a new calculation of the total light mode takes place and its smooth change through the LED control module via PWM.

# Getting Started

Here is a description of how you can install and run the application from the source files

To run the application, you need one or more ESP32 WROOM DevKit v1 (or ESP32 Wemods D1 mini) microcontrollers, as well as a PC running Ubuntu or Windows OS

The use of PlatformIO and ESP-IDF is possible both separately and as an integration with various IDE or text editors.

This guide will consider the option of installing **PlatformIO + ESP-IDF + VSCode на ОС Ubuntu**

### Prerequisites

1. Download and install [VScode](https://code.visualstudio.com/download)

2. In VSCode, go to the `Extensions` section and install PlatformIO

3. Open `PlatformIO->Platforms->Embedded` and specify `Expressif` in the search bar, select `Expressif 32` from the results, install version 4.2.0 (you can also install the newest one, but compatibility problems may arise)

4. Install [rules](https://docs.platformio.org/en/latest/core/installation/udev-rules.html) udev subsystems for supported PlatformIO devices

### Installation

1. Clone a repository
   ```sh
   git clone https://github.com/AndrewLaptev/ble_light_esp32
   ```
2. Open the downloaded repository in VSCode, the PlatformIO extension should detect the project and open additional functionality in the VSCode interface

3. If you need to configure the project for assembly, then open the `PlatformIO:New Terminal` and enter a command to open the project configuration menu
   ```sh
   pio run -t menuconfig
   ```
4. Connect the ESP 32 microcontroller to the computer and select `PlatformIO:Upload`. After compiling and downloading the firmware, the output of its operation will be displayed in the serial output monitor