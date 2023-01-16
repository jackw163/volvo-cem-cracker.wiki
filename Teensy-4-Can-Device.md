The volvo-cem-cracker project is based on a Teensy 4 microcontroller, but any Arduino board that is above 150/200 MHz and has built-in CAN controllers should work. It utilizes two CAN transceivers for communication with the car's Central Electronic Module (CEM). There are many different types of CAN transceivers available, both in 3.3V and 5V varieties, but it is important to ensure that the logic level of the Arduino board and the CAN transceiver match. Using a 5V logic on a 3.3V board can cause damage to the microcontroller. P3 cars do not technically require the second low-speed CAN transceiver, so if only working on P3 vehicles, it is possible to get away with using only one transceiver. Please look at he sections below for specific information on parts of the device!

#Power
Power should be at least a couple of amps to make sure sufficient power is available at all times, ideally a buck dc-dc inverter drawing 12v from the obd2 port. any >2amp power supply will work but make sure the ground is shared between all devices to make sure there are no communication problems.

#Can Transceivers
SN65HVD230 transceivers are ideal although some members have found 5v transceivers have worked where 3.3v ones haven't so if your setup isn't working and its not a wiring fault then swapping for a 5v model with a logic level shifter between it and the teensy. Generally if the chip has canH canL and the rx tx pins for the teensy it should work.

#Teensy / Arduino
Teensy 4 is the device this code was written for specifically although multiple users have reported the 4.1 teensy also works fine. generally if neither is available it can be replaced with similar, minimum of 150/200mhz and built in can controllers as these would add more complexity and points of failure if external to the Arduino board. esp32 based devices do not work due to signalling issues!

