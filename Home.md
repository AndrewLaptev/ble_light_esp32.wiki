# Project structure

The structure of interaction between the main function and modules of the application, both among themselves and with the outside world, is described.

![project structure](https://github.com/AndrewLaptev/ble_light_esp32/blob/main/docs/images/project_structure.png)

# Algorithm

**Input data:** `ACCESS_TOKEN` and `input_brightness/input_color_temp` messages from BLight app

**Output data:** PWM to LED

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

<!-- DOCUMENTATION -->
# Modules description
This section describes the structure of the project, as well as the main functions of the functional modules and the logic of the application in general.

The application is made according to the modular principle. The main application startup code is contained in the file `src/main.c`, in this file there are functions from modules in the folder `lib`.

Config files:

* `Kconfig.projbuild` - contains application-specific settings that can be edited before compilation via the settings menu `pio run -t menuconfig`

* `partitions.csv` - it contains the memory layout in the microcontroller, in this case it is expanded from the standard 1 MB to 2 MB.

* `platformio.ini` - responsible for setting up the entire project, for a more detailed study, refer to the [manual](https://docs.platformio.org/page/projectconf.html)

* `sdkconfig.defaults` - contains the general ESP-IDF settings, which are set by default

## Modules
This section describes the basic functionality of all modules, without in-depth analysis of all structures and standard features of working with ESP-IDF, FreeRTOS and ESP-32.

### common
Provides access to the main parameters of the application to other modules, implements the structures necessary for Bluetooth operation, as well as functions for working with GATT and GAP.

### connections
Implements a database of multiple connections of mobile devices with a microcontroller. Provides full database management: creating and deleting records, changing the values of light modes (brightness and color temperature).

### ledc_control
Provides interaction with the connected lamp via two PWM channels: one channel for controlling the cold temperature LED, the second channel for controlling the warm temperature LED. Implements a smooth transition between temperature and brightness values.

### service_auth
Implements the GATT event handler function, which creates the GATT service `Authentication` with the characteristic `Authorization data`. This function processes all events related to reading/writing/indication/notification of authentication characteristics, and it also enters the connection into the database of connections of the `connections` module.

### service_light
Implements the GATT event handler function, which creates the GATT service `Light manage` with the characteristic `Level of light`. This function processes all events related to reading/writing/indication/notification of authentication characteristics, and it also enters the connection into the database of connections of the `connections` module. The `consensus_light_set` function controls the consensus light mode, i.e. when several users with their own light modes connect to one microcontroller, this function finds the average value between all the consensus modes. When the user disconnects, the consensus is recalculated.

# Usage
After installing everything necessary to build and download the application to the microcontroller , immediately before downloading , you should type the command to open the project configuration menu 
```sh
pio run -t menuconfig
```
and go to the section `BLightESP32 Configuration`. In this section, you can configure all the necessary user parameters:
- `Device name` - default `ESP_LIGHT_NODE`
- `Access token` - access token for the BLight application, default `12345`
- `Max DB connections size` - maximum connections in db, default `5`
- `MIN color temperature` - minimum color temp on LED, default `2700`
- `MAX color temperature` - maximum color temp on LED, default `6500`

After configuring these parameters, at your discretion, run the assembly of the application and upload to the microcontroller, and then connect to it through the BLight application.
