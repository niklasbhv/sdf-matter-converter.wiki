This wiki page showcases the structure and how to build the demonstrator. This demonstrator showcases the integration of a sdf conversion tool into the Matter concept of a bridge to convert between the Matter data model and any data model with a mapping to sdf at runtime. Finally, this integration will ensure interoperability between devices with different data models and enable the direct interaction between them.

## Components

### Hardware

The demonstrator is built around Espressifs ESP32 lineup of microcontrollers as well as an Arduino Nano 33 BLE. The following microcontrollers were used:

- ESP32-C3
- ESP32-H2 (x2)
- Arduino Nano 33 BLE

Additionally, the demonstrator requires network components and a CoAP server that will later provide the necessary files for the conversion process. For the communication with the ESP32-H2 as well as the Arduino Nano 33 BLE, a Thread border router is needed in order to communicate with the IEEE802.15.4 standard. This demonstrator utilizes the ESP-Thread-border-router from Espressif for this task. For the communication with the ESP32-C3 and the CoAP server, a router with Wi-Fi and IPv6 support was used. Finally, for the CoAP server, a Raspberry-Pi model 3B+ was used.

### Software

The software for the demonstrator consists of the C++ Matter implementation and the microcontroler RTOS Zephyr.
For the ESP32-C3 and the two ESP32-H2's, the availale examples from the Matter repository for their designated task is used.

## Functionality

For demonstrating the integration of a SDF converter into a Matter bridge, the before mentioned microcontrollers were used for different purposes

### Matter devices

The Matter devices are used representatives for common Matter devices with one devices providing the functionality of a switch and one device providing the functionality of a light. Additionally, a third Matter device is used as a bridge
to later translate interactions between Matter and non Matter devices.

The switch as well as the light are using on the existing examples from the Matter repository for the ESP32 platform.

The implementation of the bridge is based on the example of a Matter bridge from the Matter repository for the ESP32 platform. The implementation was extended with a CoAP server and client implementation as well as the sdf-matter-converter
and mechnisms to enable the translation of interactions. For the conversion process the bridge needs to load the required files for the conversion process from the server.

### Non Matter device

The non Matter device features a combined switch and light functionality and is used represent a device with a foreign data and interaction model that can't natively interact with Matter devices. For this, the non Matter device utilizes
LwM2M for its data model and communicates via a CoAP server and a CoAP client with other devices. 

### Thread border router

The Thread border router is a special router that is used to communicate with IEEE802.15.4 based networks.

### Raspberry-Pi

The Raspberry-Pi is used as a configuration server, featuring a CoAP server implementation that provides the necessary documents for the conversion process. Additionally, the Pi is used to comission new Matter devices.

## Building and flashing

### Matter

### Zephyr

## Operation

## Result

As a result of this demonstrator, the bridge should automatically configure itself at runtime based on the informations provided by the configuration server as well as the information from the conversion process and afterwards deploy
a Matter representation for the non Matter device and a non Matter representation, compatible with the non Matter device, for the Matter device. This way Matter devices should able to communicate with non Matter devives by interacting with 
its Matter representation and vise versa. Additionally, the bridge will translate interactions with any of its generated representation to be compatible with the target device. If the demonstrator works, a User should be able to trigger a interaction
from the Matter to the non Matter device by pressing its button and vise versa.