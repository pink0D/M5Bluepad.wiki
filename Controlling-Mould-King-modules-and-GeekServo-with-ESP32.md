# The concept

Mould King 4.0 and 6.0 modules can be controlled either with their bundled controller or with the smartphone app via Bluetooth connection. The concept used here is to connect a bluetooth gamepad to an ESP32, which processes inputs and then acts as a controller for the Mould King module. A GeekServo can be additionally controlled by a PWM pin.

[**YouTube demo**](https://www.youtube.com/watch?v=LXuBOkmJJFU)

[![Alt text](assets/photo/f5.jpg)](assets/photo/f5.jpg)

# Wiring

ESP32 boards are usually powered with a 5V power source. To eliminate the need of an additional power source, the supply from the MK module is used. Since MK module has an internal 2S LiPo battery, the output voltage is 7.4V, so a buck converter is required to reduce that to 5V.

[**M5Stack Atom-Lite**](https://docs.m5stack.com/en/core/ATOM%20Lite) is a small ESP32 controller with Bluetooth Classic support, which is needed for gamepad connection.

[**M5Stack Atomic HDriver Base**](https://docs.m5stack.com/en/atom/Atomic%20H-Driver%20Base) features a built-in voltage regulator and it also has pin holes so the assembly can be easily attached to a LEGO vehicle.

[**Grove cable**](https://docs.m5stack.com/en/accessory/cable/grove_cable)  and 
[**Connector Grove to SERVO**](https://shop.m5stack.com/products/connector-grove-to-grove-pin-servo?variant=16804768120922) are required to connect a standard 3-wire servo to the Atom's grove port.

A Power Functions extension cable is used to connect the power supply from the MK module. The outer wires need to be connected to the VIN and GND terminals of the HDriver Base. For a more reliable electric connection, it is recommended to use wire lugs so wires do not break near ensulation's end.

[![Alt text](assets/photo/t6.jpg)](assets/photo/f6.jpg)
[![Alt text](assets/photo/t7.jpg)](assets/photo/f7.jpg)

[![Alt text](assets/PFPort.png)](assets/PFPort.png)

# Flashing prebuilt binaries without coding
It is possible to flash the prebuilt binaries to the M5 Atom controller without installing Arduino IDE and without coding any sketches: [wiki link](https://github.com/pink0D/M5Bluepad/wiki/Flashing-prebuilt-binaries-without-Arduino-IDE)

# Arduino IDE setup for making your own sketches

1. Install boards and libraries in Arduino IDE ([wiki](https://github.com/pink0D/M5Bluepad/wiki/Arduino-IDE-configuration))
2. Download and install the latest release of the [MouldKingino](https://github.com/pink0D/MouldKingino/releases) library
3. Start with uploading [TestBluepad32](https://github.com/pink0D/M5Bluepad/blob/main/examples/TestBluepad32/TestBluepad32.ino) example to test connection between your gamepad and the controller
4. Explore the [MouldKingAdapter](https://github.com/pink0D/M5Bluepad/blob/main/examples/MouldKingAdapter/MouldKingAdapter.ino) sketch and learn how BluepadHub handles gamepad's input to control motors and servos

# Alternative boards

It's possible to make a smaller version of the adapter using [Atomic DIY Proto Kit](https://docs.m5stack.com/en/atom/atomic). A small voltage regulator can be placed inside the DIY base and some wire connections need to be soldered to provide 5V power to the Atom controller and to connect the servo pin header to the power supply (either 5V or 7.4V from the MK module) and to the PWM pin.

[![Alt text](assets/photo/t8.jpg)](assets/photo/f8.jpg)
[![Alt text](assets/photo/t9.jpg)](assets/photo/f9.jpg)

Generally, any ESP32 board can be used. The ESP32 chip needs to support Bluetooth Classic so it can connect to a gamepad. A list of supported chips can be found [here](https://github.com/pink0D/M5Bluepad). 

[CameraBrick](https://github.com/pink0D/CameraBrick) is one of possible options. Some customization may be needed, review [ESP32CAM_ServoAdapter](https://github.com/pink0D/M5Bluepad/blob/main/examples/ESP32CAM_ServoAdapter/ESP32CAM_ServoAdapter.ino) as an example.

<a href="https://postimg.cc/MnHDc9By" target="_blank"><img src="https://i.postimg.cc/MnHDc9By/IMG_1745.jpg" alt="IMG_1745"></a>
<a href='https://postimg.cc/VJDg73qs' target='_blank'><img src='https://i.postimg.cc/VJDg73qs/IMG-1746.jpg' alt='IMG-1746'></a>

