# Overview

It is possible to flash the prebuilt binaries to the M5 Atom controller without installing Arduino IDE and without coding any sketches. Prebuilt binaries provide basic functionality for RC control with some customization through web-based tools.

# Downloading prebuilt binaries

Prebuilt binaries can be downloaded from [M5Bluepad releases](https://github.com/pink0D/M5Bluepad/releases).

| Image | Description |
|---|---|
| HDriver-WebConfig | Power Functions motor connected directly to HDriver base + GeekServo + 2S/3S battery ([link](https://github.com/pink0D/M5Bluepad/wiki/Attaching-Power-Functions-motor-to-M5Stack-Atomic-HDriver-Base)) | 
| MK40Adapter-WebConfig | Mould King Power Moduel 4.0 + GeekServo ([link](https://github.com/pink0D/M5Bluepad/wiki/Controlling-Mould-King-modules-and-GeekServo-with-ESP32)) | 
| MK60Adapter-WebConfig | Mould King Power Moduel 6.0 + GeekServo ([link](https://github.com/pink0D/M5Bluepad/wiki/Controlling-Mould-King-modules-and-GeekServo-with-ESP32)) | 

# Flashing the image

The image can be flashed to the controller using just a web-based [ESPWebTool](https://esptool.spacehuhn.com/).
1. Connect the controller to the USB port on your desktop
2. Make sure the baud rate is set to 115200 (click the settings icon under the Connect button)
3. Click **Connect** and select the port which the controller is connected to
4. Leave just one row in the partition table so the configuration matches the screenshot (**the offset must be set to 0**)
5. Select the downloaded image file and start flashing by clicking **Program**
6. Reboot and reconnect the controller after flashing

<img alt="image" src="https://github.com/user-attachments/assets/b6c73063-ef90-4db9-b2d2-0a2926451e8a" />
<img alt="image" src="https://github.com/user-attachments/assets/966c241e-a8a7-452a-b591-2a1f6d96fad0" />
<img alt="image" src="https://github.com/user-attachments/assets/efce7e5e-9d17-43cc-b79b-3f486b102d21" />

# Configuration with the serial terminal

Configuration can be uploaded to the controller through serial port using a web-based [Serial Terminal](https://terminal.spacehuhn.com/)

1. Connect the controller to the USB port on your desktop
2. Download configuration template:
* for HDriver-WebConfig, use [config.json](https://github.com/pink0D/M5Bluepad/blob/main/examples/WebConfig/HDriverWebConfig/config.json) from the example
3. Using any text editor, copy all contents from the template (**including header and footer**) and edit the config. Below are the parameters for HDriver-WebConfig:

| Parameter | Description |
|---|---|
| motorMinPWM | Minimum motor duty cycle (0-100), 25 is the default value |
| motorInvert | Invert motor rotation (**true** or **false**) |
| motorBrake | Enable motor braking with left trigger (**true** or **false**) |
| servoMaxAngle | Max servo rotation angle in each direction (0-180), 90 is the default value for a 180-servo |
| servoInvert | Invert servo rotation (**true** or **false**) |
| simpleMode | Default mode (**false**): left stick to steer, right trigger to accelerate, hold R1 or Triangle to reverse while accelerating. Simple mode (**true**): left stick up/down to control motor direction, right stick left/right to control the servo. The mode can be also swithed by pressing L2+R2 simultaneously |
| autoPowerOn | Power on the controlled when the battery is connected (**true** or **false**). If set to false, click M5 Atom button to wake up the controller |
| autoPairing | Start bluetooth pairing after startup (**true** or **false**) |
| wifiSSID | WiFi connection SSID |
| wifiPassword | WiFi connection password |
| botToken | Telegram bot token for sending notifications if the battery is left connected after 30 minutes. This function is unstable - **always disconnect the battery if the controller is not used!** |
| chatId | Telegram chat id ([read more about creating Telegram bots](https://randomnerdtutorials.com/telegram-esp32-motion-detection-arduino/)) |
| deviceName | Device name to be used in Telegram notifications |

4. Set the baud rate to 115200 in [Serial Terminal](https://terminal.spacehuhn.com/) and **Connect** to the controller
5. Copy entire configuration file contents to the terminal's input and click **Send**
6. You should see a messsage from the controller if the configuration was loaded successfully
7. Reboot the controller and then it's ready to be used

<img alt="image" src="https://github.com/user-attachments/assets/71bdf3a5-ed5d-4890-a88a-51ff1c5621ef" />
<img alt="image" src="https://github.com/user-attachments/assets/5857979a-c954-492b-acd3-a127bc264047" />
<img alt="image" src="https://github.com/user-attachments/assets/17b308a2-5ff9-4617-9c22-2343590c95c9" />

# Configuration with WebConfig

MK40Adapter and MK60Adapter support configuration by using web-based application. After flashing the binaries, use your browser and navigate to the following pages:
* [MK40WebConfig](https://pink0d.github.io/MK40WebConfig/) for MK 4.0 adapter
* [MK60WebConfig](https://pink0d.github.io/MK60WebConfig/) for MK 6.0 adapter

1. Click **Connect** to establish a connection to the controller and read it's current configuration
2. Make changes to the configuration
3. Click **Update device** to upload the configuration

The WebConfig tool was created with AI-tools without proper debugging, so it is currently very unstable and sometimes things do not work for the first time. If you get any error messages, just retry. It is also possible to make a configuration and save it to a file, then upload the file using [Serial Terminal](https://terminal.spacehuhn.com/) as described above. **====JSON START====** and **====JSON END====** need to be added manually before sending the config to the controller.




