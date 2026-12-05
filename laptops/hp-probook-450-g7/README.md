<!-- PAGE_STATUS: DRAFT -->

# HP ProBook 450 G7    

15.6-inch 16:9 IPS display with a **BOE0852** panel and standard White LED backlight.

Calibration optimized for visual comfort using Calibrite Display Pro HL and DisplayCAL-py3.

Official product page: <https://hp.it-shop.bg/uploaded/2/6/ProBook-450-G7-QS.pdf>

[![Page status](badges/status.svg)](#)
[![ICC profile](badges/icc.svg)](https://xdenb43.github.io/display-comfort-configurations/laptops/hp-probook-450-g7/badges/icc.html)
[![Verification report](badges/report.svg)](https://xdenb43.github.io/display-comfort-configurations/laptops/hp-probook-450-g7/badges/report.html)

## Table of contents

- [Specifications](#specifications)
  - [Color characteristics](#color-characteristics)
- [Calibration](#calibration)
  - [Environment and targets](#environment-and-targets)
  - [OSD settings](#osd-settings)
- [Downloads](#downloads)
  - [ICC/ICM profile](#iccicm-profile)
  - [Reports](#reports)
- [Brightness response curve](#brightness-response-curve)

## Specifications  

| Parameter          | Value            |
| ------------------ | ---------------- |
| Screen size        | 15.6"            |
| Panel type         | IPS              |
| Aspect ratio       | 16:9             |
| Resolution         | 1920 × 1080      |
| Backlight          | White LED (WLED) |
| Refresh rate       | 60 Hz            |
| Typical brightness | ~275 nits        |
| Contrast ratio     | ~900:1           |
| Viewing angle(H/V) | 178°(H)/178°(V)  |
| Response time      | ~21 ms           |

### Color characteristics  

**Gamut coverage**
|      Color gamut       | Declared/known<br>coverage | Calibrated and measured<br>coverage |
| :--------------------: | :------------------------: | :---------------------------------: |
| Wide color gamut (WDC) |             -              |                  -                  |
|          sRGB          |           ~ 58%            |               59.01%                |
|          NTSC          |           ~ 43%            |                  -                  |
|         DCI-P3         |           ~ 39%            |               42.17%                |
|       Adobe-RGB        |             -              |               41.01%                |
   
**Color depth:** `6-bit + FRC`    

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## Calibration  

Calibration objective: **Visual comfort with reduced eye strain during prolonged use.**  

### Environment and targets

**Calibration environment**

| Parameter        | Value                                    |
| ---------------- | ---------------------------------------- |
| Calibration date | 2026-12-05 (YYYY-MM-DD)                  |
| Instrument       | Calibrite Display Pro HL Rev. D          |
| Software         | DisplayCal-py3 3.9.19<br>ArgyllCMS 3.5.0 |

**Calibration target**

| Parameter          | Value        |
| ------------------ | ------------ |
| Preset             | Office & Web |
| Target white point | D65 (6500 K) |
| Target white level | as measured  |
| Target gamma       | 2.2          |

> Note: calibration was performed with the display brightness preset to `74%`, resulting in a measured luminance of approximately `120 cd/m²`.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## Downloads

1. [ICC profile](https://xdenb43.github.io/display-comfort-configurations/laptops/hp-probook-450-g7/BOE0852_D6500_2.2_F-S_XYZLUT_MTX.icm)  
2. [Verification report (HTML)](https://xdenb43.github.io/display-comfort-configurations/laptops/hp-probook-450-g7/Measurement_Report_BOE0852.html)  

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


## Brightness response curve

Post-calibration measurement with [ArgyllCMS/spotread](https://www.argyllcms.com/doc/spotread.html)

> [!NOTE]
> Recommended luminance levels:
>
> - Night: `80–100` cd/m²
> - Evening: `100–120` cd/m²
> - Daylight: `120–140` cd/m²
> - Bright daylight: `140–160` cd/m²

![Brightness vs. Luminance](brightness_vs_luminance_BOE0852.png) 

| OSD Brightness (%) | Luminance (cd/m²) |
| :----------------: | :---------------: |
|         0          |        10         |
|         10         |        15         |
|         20         |        20         |
|         30         |        29         |
|         40         |        42         |
|         50         |        60         |
|        `60`        |       `78`        |
|        `70`        |       `102`       |
|        `80`        |       `135`       |
|        `86`        |       `160`       |
|         90         |        177        |
|        100         |        235        |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>