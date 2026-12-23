# assets

CAD files (STEP) and drawings for the robot's ROBOTIS DYNAMIXEL AX-12A servo, the brackets that connect it, the thruster and the battery.

## What is in `assets/`

9 STEP files, sorted into one folder per component type, plus the drawings. All paths are relative to this README. All dimensions are in millimetres.

### Servo and brackets

| Servo | Front bracket | Back bracket | Idler parts |
|---|---|---|---|
| `servo/AX-12A.step`, `servo/AX-12A_horn.step` (horn) | `brackets/FP04-F2.step` | `brackets/FP04-F3.step` | `idler/BPF-BU_bushing.step` (bushing), `idler/BPF-WA_washer.step` (washer) |

Each servo needs one front bracket and one back bracket. There is one copy of each part, so place it as many times as needed in your assembly.

- **Front bracket (FP04-F2):** clamps the servo horn and the idler, and rotates with the servo.
- **Back bracket (FP04-F3):** bolts to the servo body and does not rotate.
- **Idler (BPF-BU + BPF-WA):** the pivot on the side opposite the horn. The AX-12A has no separate idler horn.
- **Optional front brackets:** `brackets/FP04-F1.step` (offset) and `brackets/FP04-F4.step` (long) can replace FP04-F2.

### Thruster and battery

| Folder | Component | STEP file | Other files |
|---|---|---|---|
| `thruster/` | Schübeler DS-86-AXI HDS, 120 mm | None found, use the drawing | `thruster/Schubeler_fan_dimensions_drawing.jpg`, `thruster/Schubeler_HDS-Series_datasheet.pdf` |
| `battery/` | LiPo 6S 4500 mAh, 22.2 V | `battery/Battery_6S_4500mAh_envelope_137x42x50.step` | None |

- **Thruster size:** inner diameter 120.0, outer diameter 122.6, duct length 78.0, length with intake ring 108.0, intake ring diameter 165.0, width across mounting tabs 147.0, mounting screws M4x12.
- **Thruster limits:** 101 N max. thrust, 7,500 W max. power, 35,500 rpm max. speed, 290 g, 56 mm max. motor diameter, 8 mm shaft.
- **Battery:** the STEP file is a plain 137 x 42 x 50 box for checking fit, not a manufacturer model. It has no wires or connector. Weight is about 670 g (Tattu 4500 mAh 6S 25C, XT60).

## Part sizes and sources

| File | Size (mm) | Drawing | Source |
|---|---|---|---|
| `servo/AX-12A.step` | 32.0 x 50.5 x 40.1 | `servo/AX-12A_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=99) |
| `servo/AX-12A_horn.step` | 22.0 x 22.0 x 6.7 | `servo/AX-12A_horn_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=2124) |
| `idler/BPF-BU_bushing.step` | 10.0 x 10.0 x 7.1 | `idler/BPF-BU_bushing_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=414) |
| `idler/BPF-WA_washer.step` | 12.0 x 12.0 x 1.9 | `idler/BPF-WA_washer_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=410) |
| `brackets/FP04-F1.step` | 48.8 x 38.1 x 34.1 | `brackets/FP04-F1_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=322) |
| `brackets/FP04-F2.step` | 48.8 x 25.0 x 37.1 | `brackets/FP04-F2_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=326) |
| `brackets/FP04-F3.step` | 25.0 x 9.0 x 38.0 | `brackets/FP04-F3_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=330) |
| `brackets/FP04-F4.step` | 48.8 x 29.0 x 64.7 | `brackets/FP04-F4_drawing.pdf` | [ROBOTIS](https://shop-global.robotis.com/service/download.php?no=334) |
| `battery/Battery_6S_4500mAh_envelope_137x42x50.step` | 137.0 x 42.0 x 50.0 | None | [Dimensions from Gens Tattu](https://genstattu.com/tattu-4500mah-22-2v-25c-6s1p-lipo-battery-pack-with-xt60-plug.html) |
| `thruster/Schubeler_fan_dimensions_drawing.jpg` | See above | This file | [Fan Jets USA](https://fanjetsusa.com/wp-content/uploads/2023/02/Fan_Dimensions-pdf.jpg) |
| `thruster/Schubeler_HDS-Series_datasheet.pdf` | See above | None | [Schübeler](https://www.schubeler.com/wp-content/uploads/2021/02/HDS-Series.pdf) |

The servo, idler and bracket STEP files are the original ROBOTIS files, only renamed.
