<!-- PAGE_STATUS: DRAFT -->

# BenQ EX3210U   

32-inch 4K UHD IPS gaming monitor featuring a **Quantum Dot-enhanced W-LED edge-lit backlight with 16-zone local dimming**, 144 Hz refresh rate, AMD FreeSync Premium Pro, and 1 ms MPRT response time.

Calibration objective: **comfortable everyday use with reduced eye strain during prolonged use, targeting the sRGB color space.**

> [!IMPORTANT]  
> Color gamut clamp to sRGB strongly required!   
> TODO: add link

Official product page: <https://www.benq.com/en-us/monitor/gaming/ex3210u.html>

[![Page status](badges/status.svg)](#)
[![ICC profile](badges/icc.svg)](https://xdenb43.github.io/display-comfort-configurations/monitors/benq-ex3210u/badges/icc.html)
[![Verification report](badges/report.svg)](https://xdenb43.github.io/display-comfort-configurations/monitors/benq-ex3210u/badges/report.html)

## Table of contents

- [Display specifications](#display-specifications)
- [Calibration environment and targets](#calibration-environment-and-targets)
- [OSD settings](#osd-settings)
- [Calibration results](#calibration-results)
  - [Gamut coverage](#gamut-coverage)
  - [Brightness response curve](#brightness-response-curve)
- [Downloads](#downloads)


## Display specifications  

| Parameter           | Value                                       |
| ------------------- | ------------------------------------------- |
| Screen size         | 32" (31.5" viewable)                        |
| Panel type          | IPS                                         |
| Aspect ratio        | 16:9                                        |
| Resolution          | 3840 × 2160                                 |
| Backlight           | W-LED Edge-lit with Quantum Dot enhancement |
| Local dimming       | 16 zones                                    |
| Refresh rate        | 144 Hz                                      |
| Brightness(typ)     | 300 cd/m²                                   |
| Brightness(peak)    | 600 cd/m² (HDR)                             |
| Contrast ratio      | 1000:1                                      |
| Viewing angle (H/V) | 178°(H)/178°(V)                             |
| Response time       | MPRT 1 ms / GtG 2 ms                        |
| Color depth         | 10 bit (8 bit + FRC)                        |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## Calibration environment and targets

### Calibration environment

| Parameter        | Value                                    |
| ---------------- | ---------------------------------------- |
| Calibration date | 2026-12-12 (YYYY-MM-DD)                  |
| Instrument       | Calibrite Display PRO HL rev. D          |
| Software         | DisplayCal-py3 3.9.19<br>ArgyllCMS 3.5.0 |

### Calibration target

| Parameter          | Value        |
| ------------------ | ------------ |
| Preset             | Office & web |
| Target white point | D65 (6500 K) |
| Target white level | 120 cd/m²    |
| Target gamma       | 2.2          |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## OSD settings  
    
- Input: `DisplayPort`  
- Refresh rate: `120 Hz`  
- HDR: `OFF`  
- Brightness: `13`  
- Color vibrance: `10`  
- Light tuner: `0`  
- Contrast: `50`  
- Sharpness: `5`  
- B.I.+: `OFF`  
- Gamma: `3`  
- Color Temperature:  
    - Red: `94`  
    - Green: `96`   
    - Blue: `100`  
- AMA: `0`  
- BlurReduction: `OFF`  
- Eye care: everything `OFF` (zero values)  
- RGB PC Range: `RGB (0-255)`  

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## Calibration results  

### Gamut coverage  

|      Color gamut       | Declared/known<br>coverage | Measured coverage  |
| :--------------------: | :------------------------: | :----------------: |
| Wide color gamut (WCG) |     :heavy_check_mark:     | :heavy_check_mark: |
|          sRGB          |           ~100%            |       99.56%       |
|          NTSC          |             -              |         -          |
|         DCI-P3         |            98%             |       93.40%       |
|       Adobe-RGB        |            99%             |       99.49%       |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Brightness response curve

Post-calibration measurement with [ArgyllCMS/spotread](https://www.argyllcms.com/doc/spotread.html)

> [!WARNING]    
> Values exceeding the manufacturer's specified SDR brightness of `300` cd/m² should be considered provisional.  
> The monitor was operating in Custom mode with HDR and B.I.+ disabled.  
> Further verification is required to establish the accuracy of the upper brightness range.  

> [!NOTE]
> Recommended luminance levels:
>
> - Night: `80–100` cd/m²
> - Evening: `100–120` cd/m²
> - Daylight: `120–140` cd/m²
> - Bright daylight: `140–160` cd/m²

![Brightness vs. Luminance](brightness_vs_luminance_benq-ex3210u.png) 

| OSD Brightness (%) | Luminance (cd/m²) |
| :----------------: | :---------------: |
|         0          |        64         |
|      -> 4 <-       |     -> 81 <-      |
|      -> 9 <-       |     -> 103 <-     |
|         10         |        107        |
|      -> 13 <-      |     -> 119 <-     |
|      -> 18 <-      |     -> 141 <-     |
|         20         |        149        |
|      -> 23 <-      |     -> 161 <-     |
|         30         |        191        |
|         40         |        231        |
|         50         |        272        |
|         60         |        313        |
|         70         |        352        |
|         80         |        390        |
|         90         |        429        |
|        100         |        467        |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Downloads

> [!IMPORTANT]  
> The ICC profile was created with native display color space using the [OSD settings](#osd-settings) listed above.  
> Different monitor settings (brightness, RGB gain, contrast, etc.) may reduce color accuracy.  

1. [ICC profile](https://xdenb43.github.io/display-comfort-configurations/monitors/benq-ex3210u/EX3210U_120cdm2_D6500_2.2_F-S_XYZLUT_MTX.icm)  
2. [Verification report (HTML)](https://xdenb43.github.io/display-comfort-configurations/monitors/benq-ex3210u/Measurement_Report_BenQ-EX3210U.html)  

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>
