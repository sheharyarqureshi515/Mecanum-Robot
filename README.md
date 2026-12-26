# ESP32 Mecanum Robot Control PCB

I designed and hand-soldered a **119 × 67 mm, two-layer PCB** for a four-wheel robot. An ESP32 receives Bluetooth commands from my phone and controls each wheel independently. In prototype tests, I drove the robot forward, backward and sideways and turned it in place.

![The assembled Mecanum robot with its custom control board mounted above the aluminum chassis](images/robot.jpg)

[Five-page project overview](docs/Mecanum-Robot-PCB.pdf) · [Board layout and test points](docs/board.md)

## Getting the robot to move sideways

The Dabble app sends a direction command to the ESP32. Two TB6612FNG dual H-bridge drivers handle four DC gear motors. Each motor has two direction inputs and a pulse-width modulation (PWM) input for speed control.

The tricky part was translating a sideways command into four wheel directions. For a right strafe, one diagonal pair drives forward while the other runs in reverse. The wheels’ angled rollers let the chassis move sideways without turning. I corrected the strafe mapping in firmware and demonstrated the motion on the assembled robot.

![Three top views showing wheel directions for forward motion, strafing right and turning clockwise](images/wheel-directions.png)

The diagram shows standard wheel patterns for illustration. [Game Manual 0 explains the drive math](https://gm0.org/en/latest/docs/software/tutorials/mecanum-drive.html).

## Building the board

I drew the schematic and routed both copper layers in Autodesk Fusion Electronics. I sent the Gerber files to JLCPCB, hand-soldered the components and mounted the assembled board on standoffs above the aluminum frame.

![Bare PCB on the left and the assembled board with the ESP32, regulator and camera on the right](images/assembly.jpg)

I added five test points to make the power distribution easier to inspect. Two of them sit on opposite sides of the camera supply diode, which makes its voltage drop accessible for measurement. The [board notes](docs/board.md) show where each point sits and what it measures.

## Prototype results

| Subsystem | What I observed |
| --- | --- |
| Motor control | The robot responded to Bluetooth commands and demonstrated forward, reverse, sideways and rotational motion. |
| Camera | The XIAO ESP32S3 Sense streamed live video over Wi-Fi to a browser during a separate USB-powered test. |
| Repeatability | Intermittent Bluetooth disconnections and a slower rear-right wheel affected later runs. |
| Mechanical fit | The board mounted on the chassis. I would shorten it by 8 mm in the next revision and orient the camera toward the front. |

**Design review only.** The power system and onboard camera supply still require validation. This portfolio contains photographs, diagrams and design notes. Fabrication files and firmware are excluded.

---

Sheharyar Qureshi · Electrical Engineering · Stony Brook University · ESE 323 · December 2026
