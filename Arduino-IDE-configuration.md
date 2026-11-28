# Install boards

Add [ESP32](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) and [Bluepad32](https://bluepad32.readthedocs.io/en/latest/plat_arduino/) boards in Arduino IDE:

1. Start **Arduino IDE**
2. Open *File->Preferences...*
3. Append the following URLs (separated by commas ,) to **Additional board manager URLs**
- https://espressif.github.io/arduino-esp32/package_esp32_index.json
- https://raw.githubusercontent.com/ricardoquesada/esp32-arduino-lib-builder/master/bluepad32_files/package_esp32_bluepad32_index.json
4. Check your workspace directory location - this will be needed for library installation later 
5. Save changes by clicking *OK*

![image](assets/ide/ide1.png)

Next, install ESP32 and Bluepad32 boards using the Board Manager:

1. Navigate to the Board Manager in the left sidebar
2. Type *"ESP32"* in the search box
3. Install **esp32** *by Espressif*
4. Install **esp32_bluepad32** *by Ricardo Quesada*

![image](assets/ide/ide2.png)

# Install libraries

## Common libraries

The [ESP32Servo](https://github.com/madhephaestus/ESP32Servo) and [Adafruit NeoPixel](https://github.com/adafruit/Adafruit_NeoPixel) libraries can be installed using Library Manager:

1. Navigate to Library Manager in the left sidebar
2. Type *ESP32Servo* in the search box
3. Install **ESP32Servo** library
4. Repeat same steps for **Adafruit NeoPixel**, **UniversalTelegramBot**, **ArduinoJson** and **M5Atomic-Motion** libraries
5. Confirm additional dependency downloads, if asked by Arduiono IDE

![image](assets/ide/ide3.png)

## Custom libraries

The **M5Bluepad** and **MouldKingino** libraries need to be copied to your workspace manually:

1. Download latest library versions from GitHub
[https://github.com/pink0D/M5Bluepad/releases](https://github.com/pink0D/M5Bluepad/releases)
[https://github.com/pink0D/MouldKingino/releases](https://github.com/pink0D/MouldKingino/releases)

2. Use *Sketch->Include Library->Add .ZIP Library* menu to add all custom libraries to your workspace

3. (Optional) Restart the **Arduino IDE** if you don't see the new library examples in later steps

# Compile test sketch 

Once you've installed boards and libraries, you can compile a test sketch to check that your Arduino IDE setup is correct.

1. Open **TestBluepad32** example by navigating *File->Examples->M5Bluepad* (you might need to scroll down the examples menu since the list is usually very long)
2. Select **M5Stack-ATOM** from *Tools->Board->* **esp32_bluepad32**  menu
3. Press **Ctrl+R** or select *Verify/Compile* from *Sketch* menu

**A successful compilation means that now Arduino IDE is ready to upload the sketch to your board**

![image](assets/ide/ide4.png)
![image](assets/ide/ide5.png)
![image](assets/ide/ide6.png)

