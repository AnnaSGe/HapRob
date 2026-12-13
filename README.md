# HapRob

A prosthetic hand prototype that uses muscle activity to command the grip, fingertip force to limit the squeeze, and vibration to relay grip force to the user.

## Components

### Sensors

#### Muscle sensing · MyoWare 2.0

Two skin electrodes measure the small voltage difference created by muscle activity, and a third provides a reference. The sensor amplifies and filters the surface EMG signal and can run at 3.3 V or 5 V. It exposes three analog outputs.

| Pin | Signal | Use |
| --- | --- | --- |
| `RAW` | Amplified, filtered EMG centered near half the supply voltage | Inspect the waveform or process it in firmware |
| `RECT` | Full-wave rectified EMG | Inspect signal amplitude before smoothing |
| `ENV` | Smoothed envelope that rises with muscle activity | Control hand opening and closing |

Use a classic 5 V Arduino Uno or Nano for the first prototype. Connect MyoWare `VIN` to 5 V, `GND` to ground, and `ENV` to `A0`. For on-body testing, use battery power and disconnect mains-connected USB and bench equipment. [MyoWare specifications](https://myoware.com/Products/Technical-Specifications/) · [SparkFun hookup guide](https://learn.sparkfun.com/tutorials/getting-started-with-the-myoware-20-muscle-sensor-ecosystem/hardware-hookup)

Calibrate using the highest relaxed reading **R** and the lowest steady reading **C** during the weakest clench the hand should detect. Start with a close threshold of `R + 0.60 × (C − R)` and an open threshold of `R + 0.30 × (C − R)`. Open after about 80 ms continuously below the open threshold. If the readings overlap, check electrode placement and signal quality before choosing thresholds.

MyoWare is the first choice because its hardware envelope simplifies control and its raw output helps diagnose dropouts. The BioAmp EXG Pill is an alternative if firmware will compute the envelope. For the existing Muscle Sensor v3, log `SIG` through a 10-second clench with the motors off. A steady `SIG` while the grip command drops points to the ADC or firmware.

#### Fingertip force · FSR 400 or FSR 402

An FSR is a two-terminal resistor. Its resistance is high when unloaded and drops as force presses on the sensing area. Its nonlinear response is useful for relative force. Calibrate it in the final fingertip mount if you need readings in newtons.

Start with one FSR 402 on the thumb pad. Use the smaller FSR 400 if the pad has limited space. Connect one FSR terminal to 5 V and the other to `A1`, with a 10 kΩ resistor from `A1` to ground. The Arduino reading rises as grip force increases. [FSR hookup guide](https://learn.sparkfun.com/tutorials/force-sensitive-resistor-hookup-guide)

| Candidate | Listing details | Price shown in reference screenshot |
| --- | --- | --- |
| Soushine FSR400 long tail | Listed as 5.6 mm, SKU R207615 | ₹199 |
| Soushine FSR402 long tail | Listed as 14.7 mm, SKU R207617 | ₹249 |

### Actuators

- **Finger motors.** Motor selection is pending. The finger drive should support slow closing and stop adding force when the controller reaches the grip limit.
- **Haptic motor.** A coin-style eccentric rotating mass (ERM) motor vibrates as its offset weight spins. Drive the 3 V motor through a transistor or motor driver with flyback protection. Vary PWM duty cycle to vary perceived vibration intensity and map it to the measured grip force. The reference listing shows an 8 mm diameter, 3.4 mm thickness, 3 cm leads, and 2.5–3 V DC operation (Robu SKU 1368284, ₹64 in the screenshot).

## Methodology

### Grip behavior to test

1. Close slowly when `ENV` crosses the close threshold. Use the FSR to detect contact.
2. Compare the rise in force with actual finger travel after contact. A sponge typically compresses farther for the same force rise than a rigid object. Begin with a sponge and a rigid plastic block, and log force readings at measured finger gaps. [Grip stiffness measurement](https://link.springer.com/article/10.1007/s00170-024-13678-6)
3. Stop increasing squeeze at a conservative force limit even if the user keeps clenching. A stiff object can still be fragile, as with an egg. Validate the limit on the assembled hand before testing with fragile objects.
4. Use vibration to relay grip force while holding. Open when `ENV` meets the release condition.
