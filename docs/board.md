[Back to the project](../README.md) · [View the five-page overview](Mecanum-Robot-PCB.pdf)

# PCB layout and power distribution

I designed the board around a central ESP32-DevKitC-32E. Two TB6612FNG drivers control the front and rear motor pairs. The camera runs on a separate XIAO ESP32S3 Sense near the edge of the board.

## Five test points

I wanted to distinguish the voltage at the regulator output from the voltage available to the camera. TP3 and TP4 sit on either side of diode D2. Comparing those two voltages would show the drop across the diode under the same load.

![Top of the PCB with the five numbered test points marked](../images/test-points.png)

| Marker | Board label | Purpose |
| --- | --- | --- |
| 1 | TP1 · GND | Common ground reference |
| 2 | TP2 · VMOTOR | Motor supply after the input diode |
| 3 | TP3 · +5V | Output of the TPS63070 buck-boost module |
| 4 | TP4 · CAM_5V | Camera supply downstream of D2 |
| 5 | TP5 · +3.3V | Logic supply from the ESP32 development board to both motor drivers |

The 5 V and 3.3 V labels are nominal design values. I demonstrated camera streaming with USB power. Operation from the PCB supply remains unverified.

## Top layer

The top view shows the component outlines, pads and copper routing. The large footprint to the left holds the buck-boost module. The two long rows of header holes near the center hold the main ESP32. The four motor connectors sit near the corners.

![Top view of the board with silkscreen, pads and routed copper](../images/top.png)

## Bottom layer

The broad teal area is the ground pour. The paths around the edges and between the headers show routing on the second copper layer. This view looks directly at the underside, so left and right are reversed relative to the top view.

![Bottom view showing the ground pour and routing on the second layer](../images/bottom.png)

The images use contrasting colors to show the layout exported from Autodesk Fusion Electronics. The fabricated board has black solder mask.

## What I would change

The fabricated outline measures **119 × 67 mm**. A **111 × 67 mm** outline would better fit the chassis. Before ordering another board, I would check the mounting holes and module clearances against the chassis and move the camera to face forward.

This prototype is documented for visual review only. Power-system validation is incomplete.
