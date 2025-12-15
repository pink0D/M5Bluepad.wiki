**WARNING: only Atomic Motion Base has hardware battery protection! All other units can just measure input voltage. The code has some checks to prevent running motors, but the hardware will remain powered even if the battery is discharged. Always disconnect the battery when the controller is not used!**

# Atom Lite + Atomic Motion Base

<a href="https://postimg.cc/QBHNP1GQ" target="_blank"><img src="https://i.postimg.cc/QBHNP1GQ/IMG-1619.jpg" alt="IMG-1619"></a>

| Motor type | Max connected motors | Voltage | Max current |
| :--- | :--- | :--- | :--- |
| Servo (3-pin connectors) | 4x | 3.7V | Limited by 18350 battery max current |
| DC motor (2-pin connectors) | 2x | 3.7V | Limited by 18350 battery max current |
| Servo (grove-to-pin adapters) | 3x | 5V | 2.4A |

This setup has 3x grove ports that can be used as servo outputs (2x on Atomic Base and 1x on Atom Lite).

Total 9x motors can be attached and controlled. Every motor has independent control channel.

[Sketch example](https://github.com/pink0D/M5Bluepad/blob/main/examples/AtomicLiteMotion/AtomicLiteMotion.ino)

# Atom Lite + Atomic Motion Base + Unit 8Servos

<a href='https://postimg.cc/d7QBRRrG' target='_blank'><img src='https://i.postimg.cc/d7QBRRrG/IMG-1677.jpg' alt='IMG-1677'></a>

| Motor type | Max connected motors | Voltage | Max current |
| :--- | :--- | :--- | :--- |
| Servo (3-pin connectors on Atomic Base) | 4x | 3.7V | Limited by 18350 battery max current |
| DC motor (2-pin connectors on Atomic Base) | 2x | 3.7V | Limited by 18350 battery max current |
| Servo (grove ports on Atomic Base) | 2x | 5V | 2.4A |
| Servo (3-pin connectors on Unit 8Servos) | 8x | 5V | 2.4A |

Port A on Atom Lite is used to connect Unit 8Servo, so only 2x grove ports on Atomic Base can be used for servo connection.

Total 14x motors can be attached and controlled. Every motor has independent control channel.

5V power supply is common for Atom Lite, Atomic Base, Unit 8Servo and has a total 2.4A (continuous) / 5A (peak) current limit. High power consuption can affect the stability of the controller itself.

[Sketch example](https://github.com/pink0D/M5Bluepad/blob/main/examples/Unit8Servos/Unit8Servos.ino)

# Atom Lite + Atomic HDriver Base + External battery

<a href='https://postimg.cc/kVfRLcym' target='_blank'><img src='https://i.postimg.cc/kVfRLcym/IMG-1678.jpg' alt='IMG-1678'></a>

| Motor type | Max connected motors | Voltage | Max current |
| :--- | :--- | :--- | :--- |
| Servo (grove port on Atom Lite) | 1x | 5V | 0.5A (continious) |
| DC motor | 1x | Up to 24V | 1.5A (continuous), 2A (peak) |

**This setup has no hardware battery protection.** 

Multiple Power Functions motors can be connected to the driver's output, but they will share a common control channel. 

Recommended motors (2S battery, 7.4V): 2xL-Motor **or** 1x Monster Motor

Recommended motors (3S battery, 11.1V): 1xL-Motor

[Connecting Power Functions motors](https://github.com/pink0D/M5Bluepad/wiki/Attaching-Power-Functions-motor-to-M5Stack-Atomic-HDriver-Base)

[Sketch example](https://github.com/pink0D/M5Bluepad/blob/main/examples/HDriverBase/HDriverBase.ino)

# Other recommendations

Actual electrical charateristics of DC motors may vary. Here are some guidelines to consider:
- Normally, **stall current** of all attached motors should not exceed the **peak value** the motor driver can handle. Otherwise the motors won't even start
- **Load current** of all attached motors should be within the driver's limitation for **continious current**
- Current consumption is very different for 7.4V (2S battery) and 11.1V (3S battery) power supply. This means 2x motors may run stable with a 2S battery, but will cause the driver fault on 3S power supply. Sometimes 2x motors with 2S battery give more mechanical power than 1x motor with 3S power supply.
- Typical LiPo batteries do not have specifications for discharge rating. An unrated battery can usually provide only 0.5-1C continious discharge current, which is too low for DC motors. For stable operation, it is recommened to use **high current rated batteries** (10C and up).

Some data on LEGO-compatible motors can be found on YouTube: 

[LEGO-compatible motors testing](https://www.youtube.com/watch?v=kP-kjG4N_zI)

[Test results](https://drive.google.com/file/d/1KYb1vnxXwx6x-V2tKyvcvMcOFA5w-4p9/view?usp=drive_link)
