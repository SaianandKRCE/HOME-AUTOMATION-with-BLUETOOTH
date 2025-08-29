# HOME-AUTOMATION-with-BLUETOOTH

MENTOR NAME : NEELA SANTHOSH

DOMAIN : EMBEDDED SYSTEMS

INTERN ID: CT04DY586


TASK DESCRIPTION: 
The goal of this task is to control a relay module connected to an Arduino using serial communication. The relay is used to switch an external device (such as an LED, motor, or any electrical appliance) ON or OFF based on user input from the Serial Monitor.

Hardware Setup:

A relay module is connected to digital pin 7 of the Arduino.

The relay controls an external load (e.g., an LED or appliance).

The Arduino communicates via USB with a computer for serial input.


Functionality:

At startup, the relay is turned OFF by setting the control pin (pin 7) to HIGH.

The program continuously checks for serial input from the user.

If the user sends the character '1', the relay is turned ON (pin set to LOW), activating the connected device.

If the user sends the character '0', the relay is turned OFF (pin set to HIGH), deactivating the connected device.


Control Method:

User inputs are sent via the Serial Monitor in the Arduino IDE. Only characters '1' and '0' are recognized to control the relay.

Outcome:

This program provides a simple and effective method to remotely control electrical devices through serial commands, useful for home automation, prototyping, or educational projects.

working principle:
The Arduino controls a relay module through digital pin 7, allowing it to switch an external device ON or OFF. When the program starts, the relay is initialized in the OFF state by setting the pin to HIGH, which prevents current from flowing through the relay's control circuit. The Arduino continuously listens for input via serial communication. When the user sends the character '1' through the Serial Monitor, the Arduino sets pin 7 to LOW, activating the relay and turning the connected device ON. When the character '0' is received, pin 7 is set to HIGH, deactivating the relay and turning the device OFF. This simple logic provides reliable control over electronic devices using just a serial interface.

