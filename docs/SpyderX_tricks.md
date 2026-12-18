# SpyderX practical tricks     
  
SpyderX Pro and SpyderX Elite are **hardware-identical**; their functionality is differentiated only by Datacolor's native software.

Using DisplayCAL removes these software limitations and provides significantly more calibration options.

## Table of contents

- [SpyderX built-in display technology modes](#spyderx-built-in-display-technology-modes)
- [SpyderX with different display types](#spyderx-with-different-display-types)
- [Very fast display calibration feasibility test](#very-fast-display-calibration-feasibility-test)
- [Budget laptop and desktop panels](#budget-laptop-and-desktop-panels)
  - [Optimal DisplayCAL settings for budget panels](#optimal-displaycal-settings-for-budget-panels)

## SpyderX built-in display technology modes

The SpyderX supports **4 built-in spectral measurement modes**:

| Display technology | Intended backlight type                       |
| ------------------ | --------------------------------------------- |
| **General**        | CCFL and older display technologies (default) |
| **Standard LED**   | White LED (W-LED), standard-gamut LCD         |
| **Wide Gamut LED** | RGB LED, wide-gamut LCD                       |
| **GB LED**         | Green/Blue LED (GB-r LED), wide-gamut LCD     |

> [!IMPORTANT]
> These are predefined instrument measurement modes, not interchangeable spectral corrections (CCMX).  
> SpyderX has no dedicated OLED or Mini-LED mode.

Sources:
- [ArgyllCMS — SpyderX instrument modes](https://www.argyllcms.com/doc/instruments.html)
- [Datacolor — SpyderX User Guide](https://www.datacolor.com/spyder/wp-content/uploads/2023/05/SpyderX-User-Guide.pdf)

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## SpyderX with different display types

| **Display / panel type**                                                                                            | **Spectral characteristics**                                                                           | **SpyderX measurement bias (without CCMX)**                                                                                       | **Workaround without a reference instrument**                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Conventional 95–100% sRGB IPS** (MateBook, mid-range office Dell/HP displays)                                     | Standard blue LED with yellow YAG phosphor. Closely matches the SpyderX factory calibration.           | **Accurate readings** (minimal deviation; neutral white point).                                                                   | Calibrate using the standard **LCD White LED** correction at **6500K**.                                                                             |
| **Budget laptop displays with 45% NTSC / 50–65% sRGB** (BOE, AUO, Innolux panels in office laptops)                 | Low-cost LEDs with a shifted red spectral peak and a pronounced factory blue-green imbalance (7200K+). | **Red/magenta bias**, particularly visible in grayscale gradients.                                                                | Set **Whitepoint → As measured** or adjust the white point using the **Visual whitepoint editor**.                                                  |
| **Budget desktop VA and entry-level 24–27" IPS displays** (Dahua, budget AOC/Acer/Samsung models with 90–105% sRGB) | Restricted red and blue spectral output with a broad peak in the green-yellow region.                  | **Yellow-green bias** (a muddy tint in white).                                                                                    | Adjust the white point using the **Visual whitepoint editor** or manually tune the monitor's RGB controls by eye.                                   |
| **Wide-gamut displays (100%+ sRGB, 90%+ DCI-P3, QLED, Nano IPS, MacBook)**                                          | Narrow spectral peaks from PFS/KSF phosphors or quantum dots.                                          | In *Standard LED* mode — **strong green/yellow bias**; in *Wide LED* mode — **unstable readings**, often with a magenta/red bias. | Look for a matching `.ccmx` correction in the DisplayCAL online database, or avoid using SpyderX with these displays without a suitable correction. |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Very fast display calibration feasibility test

1. **Visual inspection** (no instrument):  
    - White should look **neutral** or **slightly cool (bluish)**, but never strongly cyan.  
2. Check the **RGB bars** in DisplayCAL `Interactive Display Adjustment` window:  
    - **Red (R) is 15–30%** below green and blue: **SpyderX will likely introduce a red/magenta cast**.  
    - **Green (G) or red + green (yellow) are significantly below** the others, while the display does not look purple: **SpyderX will likely introduce a green/yellow cast**.  

> [!TIP]  
> If any display without hardware RGB controls (laptop/desktop) shows an RGB channel deviation exceeding **10–15%** in DisplayCAL, 
> while the screen does not look visibly tinted, **never calibrate SpyderX to a 6500K white point**.
> Set `Whitepoint` to `As measured` instead: SpyderX will calibrate gamma and contrast without introducing an unwanted white-point shift.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Budget laptop and desktop panels  

**For budget 6-bit panels such as the BOE0852, an optimal SpyderX profile can be created in just 5 minutes using the following settings: Whitepoint — “As measured”, Gamma — “2.2 (Relative)”, Calibration Speed — “Medium”, and Profile Type — “Single curve + matrix”.**

The more demanding settings typically used for high-end monitors (6500K target white point, 3D LUT / XYZ LUT, and slow calibration) can actually produce worse results on budget laptop panels. They may distort the white balance and introduce visible banding in grayscale gradients.

### Optimal DisplayCAL settings for budget panels

- **Display & instrument** tab:  
  - **Mode:** `LCD White LED`  
  - **Correction:** `None` if no accurate .ccmx  
  - **White level drift compensation:** `disabled`  
  - **Black level drift compensation:** `disabled`  
- **Calibration** tab:  
  - **Interactive display adjustment:** `disabled`. 
  - **Whitepoint:** `As measured`
  - **White level:** `As measured`
    > Try to use comfort brightness value, usually 40-60% but some budget panels are stable only in 60+% brightness range
  - **Tone curve:** `Gamma 2.2`, `Relative` or `sRGB`.
     > On displays with ~800:1 contrast, **Absolute** gamma can crush dark gray tones into black, losing shadow detail. **Relative** gamma (DisplayCAL's default for Gamma 2.2) gently lifts near-black levels (0–10% gray), preserving shadow detail on budget panels.
  - **Calibration speed:** `Medium`
    > On 6-bit + FRC panels, High or Very High calibration speed may pick up temporal dithering noise, producing jagged GPU calibration curves and visible banding in skies and shadows. Medium offers the best balance, with measurements taking approximately 3–4 minutes.
- **Profiling** tab:
  - **Profile quality:** `Medium` or `High`
  - **Profile type:** `Single curve + matrix` instead of default `XYZ LUT + matrix`
    > `XYZ LUT` profiles work best in fully color-managed applications (Photoshop, Lightroom, Capture One). On low-gamut panels (50–60% sRGB), they may produce color artifacts in browsers, games, and the Windows UI. A simple matrix profile (`Single curve + matrix`) offers broader compatibility, minimal file size, and smoother gradients.
  - **Testchart:** `Auto-optimized`
  - **Amount of patches:** use default values set automatically for selected `Profile type`

See also other [DisplayCal tips](DisplayCAL_tips.md).
 
<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>
