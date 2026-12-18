# 3-DOF Pick-and-Place Robotic Arm (ME-226 CEP)

A cost-effective, lightweight 3-Degree of Freedom (3-DOF) serial robotic manipulator designed, modeled, and evaluated as a Complex Engineering Problem (CEP) for **Theory of Machines (ME-226)**. The project integrates SolidWorks CAD modeling, truss-based structural optimization, 3D-printed links, and ESP32-based servo actuation for lightweight pick-and-place tasks.

## Overview
- **Configuration:** Serial chain with revolute joints (base rotation, shoulder, elbow/gripper)
- **Mobility / DOF Analysis:** Kutzbach criterion ($n = 5, j = 4, h = 0 \rightarrow F = 4$, practical constrained $\text{DOF} = 3$)
- **Structural Feature:** Truss-like internal cutouts in links to reduce mass and printing material while preserving rigidity
- **Control & Actuation:** ESP32 microcontroller with servo actuation (wiring schematic also references a PCA9685 16-channel PWM driver)

## Testing & Results
| Test No. | Payload (g) | Base Rotation | Arm Movement | Result |
| :---: | :---: | :---: | :---: | :---: |
| 1 | 50 | Smooth | Stable | Successful |
| 2 | 100 | Smooth | Stable | Successful |
| 3 | 150 | Slightly Slower | Stable | Successful |

- **Observed Performance:** Good structural strength and mechanical stability, effective weight reduction, stable servo performance, and satisfactory motion accuracy.

## Limitations
- Limited payload capacity and servo motor speed constraints
- Minor vibration at extended reach positions
- Sensitivity to power stability and servo angular resolution

## Future Improvements
- Higher-torque servos, metal joints/bearings, and rechargeable power packs
- Closed-loop feedback, inverse kinematics motion planning, and sensor/vision-guided picking
- Wireless/IoT telemetry and full FEA structural verification

## Documentation
- Full project report: [`docs/cepreport.pdf`](docs/cepreport.pdf)
