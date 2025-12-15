# The concept

Mould King 4.0 and 6.0 modules can be controlled either with their bundled controller or with the smartphone app via Bluetooth connection. The concept used here is to connect a bluetooth gamepad to an ESP32, which processes inputs and then acts as a controller for the Mould King module. A GeekServo can be additionally controlled by a PWM pin.

<a href="https://postimg.cc/DSNc11QS" target="_blank"><img src="https://i.postimg.cc/DSNc11QS/IMG_1739.jpg" alt="IMG_1739"></a>

# Wiring

ESP32 boards are usually powered with a 5V power source. To eliminate the need of an additional power source, the supply from the MK module is used. Since MK module has an internal 2S LiPo battery, the output voltage is 7.4V, so a buck converter is required to reduce that to 5V.

[**M5Stack Atom-Lite**](https://docs.m5stack.com/en/core/ATOM%20Lite) is a small ESP32 controller with Bluetooth Classic support, which is needed for gamepad connection.

[**M5Stack Atomic HDriver Base**](https://docs.m5stack.com/en/atom/Atomic%20H-Driver%20Base) features a built-in voltage regulator which can be used for this purpose. It also has pin holes so the assembly can be easily attached to a LEGO vehicle.

A Power Functions extension cable is used to connect the power supply from the MK module. The outer wires need to be connected to the VIN and GND terminals of the HDriver Base.

<a href="https://postimg.cc/FY6x00bz" target="_blank"><img src="https://i.postimg.cc/FY6x00bz/IMG_1738.jpg" alt="IMG_1738"></a>

<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/19485735-9ccd-4e59-baa5-6bd10e620ac5" />

# Arduino IDE startup

# Alternative boards