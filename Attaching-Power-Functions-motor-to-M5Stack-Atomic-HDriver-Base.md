# Power Functions motor

[Sketch example](https://github.com/pink0D/M5Bluepad/blob/main/examples/HDriverBase/HDriverBase.ino)

[Ready-to-use firmware featuring Web Config UI over WiFi ](https://github.com/pink0D/M5Bluepad/wiki/Flashing-prebuilt-binaries-without-Arduino-IDE)

To connect a Power Functions motor to the Atomic HDriver Base you will need to make some wire connections.

The VH3.96-4P terminal (the orange plug with screw wire clips) is usually included with the M5Stack unit.
Power Functions plug can be made from an extension cable. The motor is powered by 2x inner wires, so these wires should be slightly more in length that the outer. Strip the inner wires and fix them in the orange connector. For a more reliable electric connection, it is recommended to use wire lugs so wires do not break near ensulation's end.

[![Alt text](assets/photo/t1.jpg)](assets/photo/f1.jpg)
[![Alt text](assets/photo/t2.jpg)](assets/photo/f2.jpg)
[![Alt text](assets/photo/t3.jpg)](assets/photo/f3.jpg)
[![Alt text](assets/photo/t4.jpg)](assets/photo/f4.jpg)

# External battery

The same steps need to be done with the battery connector. The type of the connector should match the battery's connector. Some common connector types for 2S(7.4V) and 3S (11.1V) batteries are JST, SM-2P, XT30 and T-Plug.

**WARNING! Be careful and review the pinout of unit you are making connection to. Wrong wire connections or short circuits (especially for batteries) can have damaging consequences!**

# Attaching servos to grove ports

Additionally, you may need Grove wires and Grove-To-Servo adapter to connect a 3-wire servo to a grove port (2.54 servo pins are not directly compatible with grove sockets).

[Connector Grove to SERVO](https://shop.m5stack.com/products/connector-grove-to-grove-pin-servo?variant=16804768120922)

[Grove cable](https://docs.m5stack.com/en/accessory/cable/grove_cable)


