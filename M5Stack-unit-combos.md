The table below describes some typical combinations of M5Stack units which can be used to build multi-motor RC vehicles.

| Setup  | Max servos  | Max motors | Comments |
| :---           |    :----        |   :----     |    :----    |
| Atomic Motion Base with attached 18350 battery | 4+2 | 2x GeekServo Red/Blue | 3.7V supplied to servos/motors. Max current (power) is limited by 18350 battery current rating |

**WARNING: only Atomic Motion Base has hardware for battery protection! All other units can just measure input voltage. The code has some checks to prevent running motors, but the hardware and wireless radio will continue to take power even if the battery is discharged. Always disconnect the battery when the controller is not used!**

Actual electrical charateristics of DC motors may vary. Here are some guidelines to consider:
- Normally, **stall current** of all attached motors should not exceed the **peak value** the motor driver can handle. Otherwise the motors won't even start
- **Load current** of all attached motors should be within the driver's limitation for **continious current**
- Current consumption is very different for 7.4V (2S battery) and 11.1V (3S battery) power supply. This means 2x motors may run stable with a 2S battery, but will cause the driver fault on 3S power supply. Sometimes 2x motors with 2S battery give more mechanical power than 1x motor with 3S power supply.
- Typical LiPo batteries do not have specifications for discharge rating. An unrated bettery can usually provide only 0.5-1C discharge current, which is too low for DC motors. For stable operation, it is recommened to use **high current rated batteries** (10C and up).

Some data on LEGO-compatible motors can be found on YouTube: 

[LEGO-compatible motors testing](https://www.youtube.com/watch?v=kP-kjG4N_zI)

[Test results](https://drive.google.com/file/d/1KYb1vnxXwx6x-V2tKyvcvMcOFA5w-4p9/view?usp=drive_link)
