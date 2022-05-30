# CPU

Microchip PIC 16F1829

| Pin     | Function | Note       |
|---------|----------|------------|
| 1       |          |            |
| 2       | RC5      | Q1 Ctrl    |
| 3       | RC4      | Backlight  |
| 4       | RC3      | LCD Reset  |
| 5       | RC6      | PSU Latch  |
| 6       | RC7      | Laser PSU Ctrl           |
| 7       | RB7      | Breach     |
| 8       | SCK1     | LCD        |
| 9       | RB5      | Trigger    |
| 10      | SDA1     | LCD        |
| 11      | RC2      | LED Ctrl   |
| 12      |          |            |
| 13      | AN4      | P Sensor   |
| 14      | AN2      | Coil V     |
| 15      |          |            |
| 16      |          |            |
| 17      | Vss      |            |
| 18      | Vdd      |            |
| 19      | RA5      | Safety     |
| 20      | AN3      | Battery V  |

# Parts

## ICs

| Name | Marking | Part        | Datasheet  |
|------|---------|-------------|------------|
|IC1   |         | PIC16F1829  | https://ww1.microchip.com/downloads/en/DeviceDoc/41440A.pdf |
|IC2   |         |             |            |
|IC3   | Ht2     | PUMH1       | https://assets.nexperia.com/documents/data-sheet/PEMH1_PUMH1.pdf |
|IC4   | Dt2     | PUMD2       | https://assets.nexperia.com/documents/data-sheet/PEMD2_PIMD2_PUMD2.pdf |
|IC5   | HW38    | MCP1703     | https://ww1.microchip.com/downloads/en/DeviceDoc/22049f.pdf           |
|IC6   | L562    |Ti TPS560200 | https://www.ti.com/lit/ds/symlink/tps560200.pdf?ts=1649956420165&ref_url=https%253A%252F%252Fwww.ti.com%252Fproduct%252FTPS560200 |

## Semiconductors
| Name | Marking | Part        | Datasheet  |
|------|---------|-------------|------------|
| Q1   |         | FDMC86102LZ | https://www.onsemi.com/pdf/datasheet/fdmc86102lz-d.pdf |
| D1   |         | SS115       | https://www.taiwansemi.com/en/products/details/SS115 |

## Pressure Sensor

https://www.cynergy3.com/sites/default/files/cynergy3-imp-v5.pdf

## LCD

https://www.midasdisplays.com/product-explorer/lcds/mono-cog-character-lcds/mccog21605b/mccog21605b6w-fptlwi

# Programming / Debug

Connecting a MPLab Pickit 4

| GCU Pin | Function | Pickit4 Pin |
|---------|----------|------------|
| 1       |  VDD     | 2          |
| 2       |  MCLR    | 1          |
| 3       |  PGC     | 5          |
| 4       |  VSS     | 3          |
| 5       |  PGD     | 4          |

![IMG_4038](https://user-images.githubusercontent.com/100051760/162761850-8ed04a51-09e9-4bcb-b0a1-f048fc364918.jpg)

