# Power Functions motor

[Sketch example](https://github.com/pink0D/M5Bluepad/blob/main/examples/HDriverBase/HDriverBase.ino)

[Flashing prebuilt binaries without coding](https://github.com/pink0D/M5Bluepad/wiki/Flashing-prebuilt-binaries-without-Arduino-IDE)

To connect a Power Functions motor to the Atomic HDriver Base you will need to make some wire connections.

The VH3.96-4P terminal (the orange plug with screw wire clips) is usually included with the M5Stack unit.
Power Functions plug can be made from an extension cable. The motor is powered by 2x inner wires, so these wires should be slightly more in length that the outer. Strip the inner wires and fix them in the orange connector. For a more reliable electric connection, it is recommended to use wire lugs so wires do not break near ensulation's end.

<a href='https://postimg.cc/TLk3wf2R' target='_blank'><img src='https://i.postimg.cc/TLk3wf2R/IMG-1680.jpg' alt='IMG-1680'></a>
<a href='https://postimg.cc/D421V2CY' target='_blank'><img src='https://i.postimg.cc/D421V2CY/IMG-1679.jpg' alt='IMG-1679'></a>
<a href='https://postimg.cc/kVfRLcym' target='_blank'><img src='https://i.postimg.cc/kVfRLcym/IMG-1678.jpg' alt='IMG-1678'></a>
<a href="https://postimg.cc/vDCZzy3M" target="_blank"><img src="https://i.postimg.cc/vDCZzy3M/IMG_1772.jpg" alt="IMG_1772"></a>

# External battery

The same steps need to be done with the battery connector. The type of the connector should match the battery's connector. Some common connector types for 2S(7.4V) and 3S (11.1V) batteries are JST, SM-2P, XT30 and T-Plug.

**WARNING! Be careful and review the pinout of unit you are making connection to. Wrong wire connections or short circuits (especially for batteries) can have damaging consequences!**

# Attaching servos to grove ports

Additionally, you may need Grove wires and Grove-To-Servo adapter to connect a 3-wire servo to a grove port (2.54 servo pins are not directly compatible with grove sockets).

[Connector Grove to SERVO](https://shop.m5stack.com/products/connector-grove-to-grove-pin-servo?variant=16804768120922)

[Grove cable](https://docs.m5stack.com/en/accessory/cable/grove_cable)


