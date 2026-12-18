# SpyderX practical tricks     
  
SpyderX Pro and SpyderX Elite are absolutelly equal by hardware, but limited with Datacolor native software.  
Using of DisplayCal app breaks all limitations and provides much more calibration possibilities.

## Table of contents


## SpyderX with different display types

| **Display / Panel Type**                                                                                            | **Spectral Characteristics**                                                                           | **SpyderX Measurement Bias (without CCMX)**                                                                                       | **Workaround Without a Reference Instrument**                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Conventional 95–100% sRGB IPS** (MateBook, mid-range office Dell/HP displays)                                     | Standard blue LED with yellow YAG phosphor. Closely matches the SpyderX factory calibration.           | **Accurate readings** (minimal deviation; neutral white point).                                                                   | Calibrate using the standard **LCD White LED** correction at **6500K**.                                                                             |
| **Budget laptop displays with 45% NTSC / 50–65% sRGB** (BOE, AUO, Innolux panels in office laptops)                 | Low-cost LEDs with a shifted red spectral peak and a pronounced factory blue-green imbalance (7200K+). | **Red/magenta bias**, particularly visible in grayscale gradients.                                                                | Set **Whitepoint → As measured** or adjust the white point using the **Visual whitepoint editor**.                                                  |
| **Budget desktop VA and entry-level 24–27" IPS displays** (Dahua, budget AOC/Acer/Samsung models with 90–105% sRGB) | Restricted red and blue spectral output with a broad peak in the green-yellow region.                  | **Yellow-green bias** (a muddy tint in white).                                                                                    | Adjust the white point using the **Visual whitepoint editor** or manually tune the monitor's RGB controls by eye.                                   |
| **Wide-gamut displays (100%+ sRGB, 90%+ DCI-P3, QLED, Nano IPS, MacBook)**                                          | Narrow spectral peaks from PFS/KSF phosphors or quantum dots.                                          | In *Standard LED* mode — **strong green/yellow bias**; in *Wide LED* mode — **unstable readings**, often with a magenta/red bias. | Look for a matching `.ccmx` correction in the DisplayCAL online database, or avoid using SpyderX with these displays without a suitable correction. |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

