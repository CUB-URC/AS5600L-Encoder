# AS5600L I2C Magnetic Angle Encorder for NEMA 18 Pancake and NEMA 23

The board is designed to be compliant with the Qwiic Connect System. There are no I2C pull-up's as this intended for use with a Raspberry Pi or Jetson Nano Development Kit.

### AS5600L Datasheet
https://www.infineon.com/assets/row/public/documents/30/49/infineon-as5600l-datasheet-en.pdf

## Power
3.3V Input through either J1, J2, or J3.

## Direction
The direction the AS5600L uses to report the angle can be changed by soldering jumper JP1, in a default state of Clockwise, soldering the jumper puts it into a Counter-Clockwise state.

## Schematic

![Schematic](src/schematic.png)

## PCB Front

![PCB Front](src/pcb-top.png)

## PCB Back

![PCB Back](src/pcb-bottom.png)
