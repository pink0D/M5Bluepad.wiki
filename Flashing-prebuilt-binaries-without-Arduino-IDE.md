# Overview

It is possible to flash the prebuilt binaries to the M5 Atom controller without installing Arduino IDE and without coding any sketches. Prebuilt binaries provide basic functionality for RC control with some customization through web-based UI.

# Downloading prebuilt binaries

Prebuilt binaries can be downloaded from [M5Bluepad releases](https://github.com/pink0D/M5Bluepad/releases).

| Image | Description | Default WiFi Settings |
|---|---|---|
| AtomLite-HDriverBase-WebConfig | Universal firmware for [**Atom-Lite**](https://docs.m5stack.com/en/core/ATOM%20Lite) and [**Atomic HDriver Base**](https://docs.m5stack.com/en/atom/Atomic%20H-Driver%20Base) combo<br><br>Supports both [direct connection of Power Functions motor to HDriver base](https://github.com/pink0D/M5Bluepad/wiki/Attaching-Power-Functions-motor-to-M5Stack-Atomic-HDriver-Base) and [Mould King adapter setup](https://github.com/pink0D/M5Bluepad/wiki/Controlling-Mould-King-modules-and-GeekServo-with-ESP32)| SSID: M5BLUEPAD<br> Hostname: m5bluepad.local |
| GeekShield-MK-WebConfig | **[GeekShield MK](https://github.com/pink0D/GeekShield/wiki/GeekShield-MK)** firmware | SSID: MKGEEK<br> Hostname: mkgeek.local|

# Flashing the image

Connect the controller to the USB port on your desktop. 

Make sure there are no external connections to the controller for now. 

HDriver base, Mould King module, GeekServo and the battery unit should be connected later.

1. Flash the image to the controller using a web-based [ESPWebTool](https://esptool.spacehuhn.com/)
2. Set the baud rate to 115200 (click the settings icon under the Connect button)
3. Click **Connect** and select the port which the controller is connected to
4. Leave just one row in the partition table so the configuration matches the screenshot (**the offset must be set to 0**)
5. Select the downloaded image file and start flashing by clicking **Program**
6. Disconnect the controller from USB port

Now you can assembly the controller with other required components.

![image](assets/web/web1.png)
![image](assets/web/web2.png)
![image](assets/web/web3.png)

# Set up the controller using WiFi connection

1. Power on the attached Mould King module or connect the battery so the controller is started
2. When the controller is started for the first time, it automatically gets into WiFi mode
3. To enter WiFi mode for a controller which was previously set up, **press and hold the button on top of the Atom-Lite** while starting the controller until Atom's LED makes 3x $\color{purple}{\text{purple}}$ blinks.
Another way to enter WiFi mode is to hold the button pressed and reboot Atom-Lite with the reset button on its side.
4. Use a smartphone or any other device to connect to controller's WiFi Access Point which has **no password by default**
5. After connecting to WiFi, launch the browser and navigate to the Web Config UI using controller's default hostname **m5bluepad.local**
6. (Optional) Add a homescreen shortcut for quickly launching the config UI next time

*WiFi connection might be unstable, sometimes several attempts are needed to connect to ESP32's Access Point and to load the web app.*

![image](assets/web/web4.png)
![image](assets/web/web12.png)

# Resetting controller settings

If you get any problems after updating controller's settings, you can wipe all configuration by holding the button for 10 seconds during startup. White LED blinking indicates that the device has been reset and it will reboot with default settings. The firmware itself is not erased.

# Changing WiFi settings

Navigate to the **WiFi** tab to change the connection settings. Multiple WiFi networks can be added so the ESP32 connects to an existing network eliminating the need to change the smartphone's WiFi connection. If ESP32 can't connect to the networks from the specified list, then it starts its own Access Point. The name and password for the AP can be adjusted. 

When **Auto start WiFi** option is selected, WiFi will start even if the button is not pressed during controller startup. This option is automatically turned on each time WiFi settings are updated.

Click **Save** to update settings. The controller will reboot to apply new network settings.

![image](assets/web/web5.png)

# Controller connection

Press and hold the controller's button until it starts flashing blue. This indicates pairing mode: turn on your controller and pair it with ESP32. The blue LED means the connection has been established.

To reset bluetooth pairing, press and hold the button until the LED flashes white.

When controller is connected, pressing Options (Menu) button also activates WiFi mode.

# Mould King adapter configuration

Select type of the Mould King module to be controlled by the adapter. You can disable MK control if you don't need to connect it (when [using only the HDriver](https://github.com/pink0D/M5Bluepad/wiki/Attaching-Power-Functions-motor-to-M5Stack-Atomic-HDriver-Base)).

Click **Save** button to apply settings. When the module type changes, the controller automatically initiates the connection with Mould King module. For a successfull connection, the MK module needs to be in pairing mode. In case the connection is not established, reboot the controller so the MK module and the controller are started at the same time.

Each MK channel can be controlled independently. If you need to control multiple channels with the same input, duplicate input settings for both channels.

![image](assets/web/web6.png)
![image](assets/web/web7.png)

**Analog** input controls the channel with the selected controller's stick or trigger. Use **Invert** toggle to change the direction for the channel. The **Reverse** option only inverts the direction while the selected button is pressed. **Brake** option allows to quickly stop the channel with the selected controller input. The MK modules do not support motor braking, so the controller set's the channel output to the opposite direction within a short **Braking timeout**. Set timeout to zero if this function is not needed, then braking will result in just setting the channel to neutral state.

**Buttons** control the channel in a simple way with  **Up**/**Down** buttons. **Sticky** toggle makes the controller to keep the channel state even after the button is released. Clicking the button again will stop the channel.

**Stepper** mode adds an option to gradually increase or decrease the channel's output power;

**Min power** and **Max power** can be used to set the limits for the channel's output. For MK 6.0, it is recommended to set Min.power to 25%.

Channel settings are saved every time the **Save** button is clicked. If a gamepad is connected to the controller, you can test the settings immediately after saving.

# HDriver channels

![image](assets/web/web8.png)

The **HDriver** channels has some additional settings.

**Soft start time** limits max motor acceleration so full power is reached smoothly even when throttle is fully pressed on the controller. This helps to reduce motor currents so HDriver does not get into fault state immediately, this is especially useful with 3S batteries.

# Servo channels

![image](assets/web/web9.png)

**Servo** channels are configured mostly the same way as the other channel types.

There are two ways to adjust servo channels parameters.

Set **Servo units** to **angle** so the servo's neutral position and max rotation are entered in degrees.

**Micros** option allows to set the pulse range direcly is *us*. For example, 500..2500 range makes the servo rotate &plusmn;180

# Extensions

![image](assets/web/web10.png)
![image](assets/web/web11.png)

The **Ext** tab allows to configure the other options for the controller.

Use **Profiles** to save and restore named configurations for channels.

**Bluetooth** settings allow to enable pairing mode automatically after the controller starts. Usually you should select this option, but this sometimes does not work properly with XBox controllers.

**Deep sleep** should be turned on if the controller is powered from a LiPo battery to automatically shut down after idle timeout. With this option turned on, when the battery is connected to the HDriver Base, you need to press the button on top of the Atom-Lite to start the controller. To enter WiFi mode, keep the button pressed until purple LED flashes appear. Another way to enter WiFi mode is to hold the button pressed and reboot the Atom-Lite with a reset button on its side.

**Telegram Bot** can be used to send notifications using Telegram. Since HDriver Base does not have any kind of battery discharge protection, these notifications can warn when the controller remains powered on with the battery.

*Deep sleep and Telegram Bot are not required to be used when the controller is powered from the Mould King module.*

# LED color statuses

| Color | Description |
|---|---|
| $\color{green}{\text{Green}}$ | Controller started |
| $\color{blue}{\text{Blue (flashing)}}$ | Pairing mode |
| $\color{blue}{\text{Blue}}$ | Gamepad connected |
| $\color{purple}{\text{Purple (flashing)}}$ | WiFi mode active |
| $\color{red}{\text{Red}}$ | HDriver fault (overcurrent) |
| $\color{yellow}{\text{Yellow (flashing)}}$ | Battery low |

# Custom firmware

If you need more advanced functions for your controller, please consider further information

- [Arduino IDE configuration](https://github.com/pink0D/M5Bluepad/wiki/Arduino-IDE-configuration)
- [M5Bluepad Examples](https://github.com/pink0D/M5Bluepad/tree/main/examples)
- [WebConfig sketch](https://github.com/pink0D/M5Bluepad/blob/main/examples/WebConfig/WebConfig.ino)
- [WebConfig react app](https://github.com/pink0D/UniConfigWeb)

