[![Made with KiCad](https://img.shields.io/badge/Made%20with-KiCad-blue?logo=kicad&logoColor=white)](https://www.kicad.org/)
# MOTOR DRIVER WITH DRV8833 PCB Design using KICAD -ALTIMUM
## PCB TOP VIEW
![PCB TOP VIEW](frontview.png)
## PCB BOTTOM VIEW
![PCB BOTTOM VIEW](backview.png)

## Project Overview🔧
This motor driver circuit is built around the DRV8833 motor driver IC, which provides dual H-bridge functionality to control two DC motors or one bipolar stepper motor. The VCC supply powers the IC, while capacitors C1 (0.1 µF) and C3 (10 µF) act as decoupling capacitors to stabilize the voltage and filter noise. The LED (D1) with resistor R1 (4.7 kΩ) serves as a power indicator. The SLEEP pin is connected through the control header to enable or disable the driver, allowing low-power operation when not in use. Control signals (AIN1, AIN2, BIN1, BIN2) from an external microcontroller are fed through connector J2 to determine the direction and speed (via PWM) of the motors. The outputs (AOUT1, AOUT2, BOUT1, BOUT2) are connected to the motors through connector J1, where the internal H-bridge switches the current direction to achieve forward and reverse motion. The AISEN and BISEN pins are used for current sensing and are tied appropriately for stable operation. Additionally, the FAULT pin provides diagnostic feedback in case of overcurrent or thermal issues. Overall, this schematic demonstrates a well-structured implementation of a dual motor driver and represents my practical effort in learning PCB design using KiCad.
