# SpyderX practical tricks     
  
SpyderX Pro and SpyderX Elite are **hardware-identical**; their functionality is differentiated only by Datacolor's native software.

Using DisplayCAL removes these software limitations and provides significantly more calibration options.

> [!NOTE]
> SpyderX-specific recommendations below apply primarily to the SpyderX family.
> Other Datacolor Spyder models may differ in supported display types, measurement modes, and correction handling.

## Table of contents

- [Built-in measurement modes](#built-in-measurement-modes)
- [Quick display calibration feasibility test](#quick-display-calibration-feasibility-test)
  - [Additionally for laptops](#additionally-for-laptops)
- [Instrument characteristics across different display types](#instrument-characteristics-across-different-display-types)
  - [Laptops](#laptops)
  - [PC monitors](#pc-monitors)
- [Workarounds for correcting unwanted white point color casts](#workarounds-for-correcting-unwanted-white-point-color-casts)
  - [1. Artificially increasing the target white point](#1-artificially-increasing-the-target-white-point)
  - [2. Using the native white point (`As measured`)](#2-using-the-native-white-point-as-measured)
  - [3. Visual whitepoint editor](#3-visual-whitepoint-editor)
  - [4. RGB gain adjustment (desktop monitors)](#4-rgb-gain-adjustment-desktop-monitors)
  - [5. Color-critical work](#5-color-critical-work)
  - [6. 10-point grayscale RGB balance adjustment](#6-10-point-grayscale-rgb-balance-adjustment)

## Built-in measurement modes

SpyderX supports 4 built-in spectral measurement modes:

| Display technology (SpyderX / ArgyllCMS) | Intended backlight type / purpose                                                                                                                                                                                          |
| :--------------------------------------: | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| General                                  | CCFL and other older display technologies; also select this mode if you are **unsure about your monitor's backlight type**.                                                                                                |
| Standard LED                             | White LED (W-LED), LCD displays with a standard color gamut (sRGB).                                                                                                                                                        |
| Wide Gamut LED                           | RGB LED / PFS phosphor, wide-gamut LCD displays (Adobe RGB / DCI-P3). In DisplayCAL, this built-in mode is also called **LCD PFS Phosphor WLED, RGB LED** (sometimes shortened to **PFS Phosphor WLED** in the interface). |
| GB LED                                   | Green/Blue LED (GB-r LED), wide-gamut LCD displays.                                                                                                                                                                        |

> [!WARNING]
> These are built-in instrument measurement modes, not interchangeable spectral corrections (CCMX).  
> **SpyderX does not have dedicated measurement modes for OLED or Mini-LED displays.**

> **Sources:**  
> [1. ArgyllCMS - SpyderX instrument modes](https://www.argyllcms.com/doc/instruments.html)  
> [2. Datacolor - SpyderX User Guide](https://www.datacolor.com/spyder/wp-content/uploads/2023/05/SpyderX-User-Guide.pdf)

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Quick display calibration feasibility test

1. **Visually inspect the display (without a measuring instrument).**
   - If the white background looks **neutral or slightly cool** (bluish), but **not strongly cyan**, this is a good sign. However, it is not a guarantee: visual white-point assessment is reliable for no more than 10–15 seconds because it is subjective and cannot replace instrument measurements.

2. **Check the RGB bars in DisplayCAL's interactive window with the white point set to `As measured`:**
   - If the **red bar (R) is noticeably lower** than the green and blue bars (by more than 10–15%), this is a **typical indication** that calibration is likely to **shift the white point toward red/magenta**.
   - If the **green bar (G) or the combined red-and-green (yellow) level is noticeably lower** than the others, while the display **does not look purple**, a shift toward **green/yellow** is likely.

3. **What to do with these results**
   - **If OSD controls are available (desktop monitor):**  
     first, **try balancing the bars using RGB gain controls** (reduce the channels that are too high rather than boosting the channels that are too low). If the bars become centered after adjustment, calibration is more likely to proceed without introducing an unwanted color cast.
   - **If OSD controls are unavailable (laptop), or balancing the bars does not help:**  
     treat the RGB imbalance as a warning that SpyderX's built-in spectral correction **may not be suitable** for your display.  
     In this case:
     - Try an alternative correction mode (e.g. PFS Phosphor / Wide LED instead of Standard LED).
     - Use DisplayCAL's Visual Whitepoint Editor or an alternative workaround.
     - Be prepared for the white point to remain imperfect without a suitable CCMX/CCSS correction.

> **Key clarification:**  
> The R/G/B bars are a **diagnostic tool**, not a definitive verdict. They indicate **how well the instrument's spectral response matches the display** before calibration and suggest **what can be adjusted** (RGB gain, correction mode, target white point) before concluding that accurate calibration is not possible.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Additionally for laptops   

- If RGB gain controls are unavailable and the bars in DisplayCAL show a noticeable imbalance in one or more channels (significantly higher or lower than the others), while the screen does not look obviously tinted (strong green or magenta cast), **do not use 6500K as the target white point** - this carries a high risk of introducing an unwanted color cast.  

- Instead, set **Whitepoint** to `As measured`. SpyderX will adjust the gamma curve without attempting to alter the white balance, preserving the display's factory white point. </div>

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Instrument characteristics across different display types

### Laptops

| **Display / Panel Type**                                                                | **Characteristics / Spectrum**                                                                                                                                                                                         | **SpyderX Color Shift**<br>**(without CCMX)**                                                                                                                                                                                                                                                 | **What to Do / Workarounds Without a Second Instrument**                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Standard sRGB laptops**<br><br>**90–100% sRGB**<br>**<90% DCI-P3**                    | Conventional WLED (blue LED + yellow YAG phosphor).<br><br>Mid-range and high-end models may use PFS phosphor with a limited sRGB gamut.                                                                               | In most cases, **no significant shift**, although individual deviations are possible.<br><br>With PFS backlighting, the **Standard LED** mode may produce a **persistent green tint**.                                                                                                        | 1. Use **Standard LED / LCD White LED** mode with a **6500K** target white point.<br><br>2. If the white consistently looks greenish, compare it with **Wide LED / PFS Phosphor** mode.<br><br>3. If the white develops a pink tint in Wide LED mode, try *As measured*.<br><br>4. If the white is still unsatisfactory in either mode, use the Visual Whitepoint Editor or an alternative workaround.       |
| **Budget laptops**<br><br>**50–65% sRGB<br>45% NTSC**                                    | Most commonly, conventional WLED (blue LED + yellow YAG phosphor).<br><br>However, PFS phosphor with a limited sRGB gamut is becoming increasingly common.                                                             | May shift toward **green/yellow** (a muddy, swamp-like tint) or **pink/magenta**.<br><br>With PFS backlighting, the **Standard LED** mode may produce a **persistent green tint**.                                                                                                            | the same as above                                                                                                                                                                                                                                                                                                                                                                                            |
| **Wide-gamut laptops (PFS / QD / OLED)**<br><br>≥ **90% DCI-P3**<br>≥ **85% Adobe RGB** | **PFS / KSF phosphor:** narrow, extremely sharp peaks in the red region.<br><br>**QD-LED / Quantum Dots:** narrow peaks in the red and green regions.<br><br>**OLED:** often broader, but well-defined spectral peaks. | • **PFS phosphor:** A **green tint** may occur in **Wide LED / PFS Phosphor** mode; **Standard LED** may produce a pronounced **green/yellow tint**.<br><br>• **QD-LED / Quantum Dots:** often produces a **green tint** after calibration.<br><br>• **OLED and Mini-LED are not supported.** | 1. For **PFS**, use **Wide LED / PFS Phosphor**. For **QD-LED**, there is no built-in correction; Wide LED may produce a **purple/pink tint**.<br><br>2. If the white is still unsatisfactory, use the Visual Whitepoint Editor or an alternative workaround.<br><br>3. Look for a suitable **CCMX/CCSS** in the DisplayCAL database.<br><br>4. If none of these solutions help, use a different instrument. |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### PC monitors

| **Display / Backlight Type**                                                                                                                                       | **Characteristics / Spectrum**                                                                                                                                                                                         | **SpyderX Color Shift**<br>**(without CCMX)**                                                                                                                                                                                                                                                 | **What to Do / Workarounds Without a Second Instrument**                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Reference-grade desktop displays**<br>**sRGB (YAG)**<br><br>**99–100% sRGB**<br>**72% NTSC**<br>**70–75% Adobe RGB**                                             | Conventional WLED (blue LED + yellow YAG phosphor).<br><br>Mid-range and high-end models may use PFS phosphor with a limited sRGB gamut.                                                                               | In most cases, **no significant shift**, although individual deviations are possible.<br><br>With PFS backlighting, the **Standard LED** mode may produce a **persistent green tint**.                                                                                                        | 1. Use **Standard LED / LCD White LED** mode with a **6500K** target white point.<br><br>2. Use Interactive Display Adjustment and **manually adjust the RGB channels** via the OSD menu. Then calibrate.<br><br>3. If the white consistently looks greenish, compare it with **Wide LED / PFS Phosphor** mode.<br><br>4. If the white develops a pink tint, try *As measured*.<br><br>5. If the white is still unsatisfactory in either mode, use the Visual Whitepoint Editor or an alternative workaround.         |
| **Budget desktop displays**<br><br>**90–105% sRGB**<br>**90–95% DCI-P3**<br>**>85–90% Adobe RGB**<br><br>or<br><br>**90–95% sRGB with limited PFS phosphor gamut** | Most commonly, conventional WLED (YAG phosphor).<br><br>However, PFS phosphor is becoming increasingly common in models with a gamut close to 100% sRGB.                                                               | May shift toward **green/yellow** (a muddy, swamp-like tint) or **pink/magenta**.<br><br>With PFS backlighting, the **Standard LED** mode may produce a **persistent green tint**.                                                                                                            | the same as above                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **Wide-gamut displays**<br><br>**≥90% DCI-P3**<br>**≥99% Adobe RGB**                                                                                               | **PFS / KSF phosphor:** narrow, extremely sharp peaks in the red region.<br><br>**QD-LED / Quantum Dots:** narrow peaks in the red and green regions.<br><br>**OLED:** often broader, but well-defined spectral peaks. | • **PFS phosphor:** A **green tint** may occur in **Wide LED / PFS Phosphor** mode; **Standard LED** may produce a pronounced **green/yellow tint**.<br><br>• **QD-LED / Quantum Dots:** often produces a **green tint** after calibration.<br><br>• **OLED and Mini-LED are not supported.** | 1. Use **Wide LED / PFS Phosphor** mode. If the white has a pronounced green or pink tint, visually compare it with Standard LED and PFS modes.<br><br>2. Evaluate the white **visually only**, using the Visual Whitepoint Editor or an alternative workaround.<br><br>3. Look for a suitable **CCMX/CCSS** in the DisplayCAL database.<br><br>4. If none of these solutions help, use a different instrument.                                                                                                       |
| **Older / budget office LCD monitors**<br><br>**<90% sRGB**                                                                                                        | Conventional WLED (blue LED + yellow YAG phosphor) with a limited gamut.                                                                                                                                               | In most cases, **no significant shift**, although individual deviations are possible.<br><br>With an **incorrect measurement mode** (e.g. Wide LED / PFS), the white may shift toward **pink/magenta**. Severe display degradation or an unusual spectrum may cause a **green/yellow tint**.  | 1. Use **Standard LED / LCD White LED** mode.<br><br>2. **Target: 6500K** as a baseline, but for visual comfort, **6000–5800K** is also acceptable if the white is too harsh on the eyes.<br><br>3. Use Interactive Display Adjustment and **manually adjust the RGB channels** via the OSD menu. Then calibrate.<br><br>4. **Brightness: 80–120 cd/m²**.<br>Gamma: 2.2; if shadow detail is crushed, try 2.0–2.1.<br><br>5. If the white is still unsatisfactory, try *As measured* or the Visual Whitepoint Editor. |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Workarounds for correcting unwanted white point color casts

Some displays develop unwanted color casts when SpyderX is used to calibrate the white point to specific coordinates (e.g. 6500K), as described above.

The following workarounds may help correct the white point.

### 1. Artificially increasing the target white point  
If, after calibration to 6500K (D65), the white consistently develops a green tint, and RGB gain controls are unavailable (laptop) or adjusting them has not helped, you can try **increasing the target white point** artificially to the 7000K–8000K range, in increments of 100–300K above 6500K. This visually masks the green tint by artificially making the white point cooler.
   
Recommended sequence:
- 6500K
- 6800K
- 7000K
- 7300K
- 7500K and above
  
> Simple approach: takes time to find a satisfactory value through repeated calibration cycles.  
> Suitable only for general use (office & web).

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### 2. Using the native white point (`As measured`)
If, after calibration to 6500K (D65), the white consistently develops unwanted color casts, you can set the white point to `As measured`, preserving the native white point set by the manufacturer. This works if the laptop's native white point looks visually neutral and does not have unwanted color casts (magenta, green, red, or muddy green).

> Simple approach: quick and easy.  
> Suitable only for general use (office & web).

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### 3. Visual whitepoint editor
Case when no OSD controls available (laptops) or OSD adjustments are insufficient.  
*Software-level correction (VCGT)* — works in any display mode and on any display, but depends on the OS loading the calibration LUT.

Set the white point visually using the **Visual whitepoint editor**, and measure its value BEFORE calibration (or after resetting all calibration results). Then calibrate using the `As measured` white point.

> [!WARNING]
> Human eyes adapt very quickly. You have only 5–7 seconds to judge the white point. After that, you need to shift your gaze to the surrounding environment, move your eyes back and forth for 20–30 seconds, and then assess the white again within another 5–7 seconds. This applies even if you have a calibrated reference display nearby.

> Difficult approach: GURU-level skill, time-consuming, extremely precise.  
> Suitable for general use (office & web) and potentially for color-critical work.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### 4. RGB gain adjustment (desktop monitors)
*Hardware-level correction* — remains active outside the OS, reduces the load on VCGT and the risk of banding.

Iterative procedure:  
1. First, calibrate using the `As measured` white point.
2. Then, use the **OSD RGB control to reduce the unwanted color cast**, relying on your visual perception of white.
3. Recalibrate using `As measured`.
4. Repeat the cycle.

> Difficult approach: time-consuming, requires a trained eye (PRO level).  
> Suitable only for general use (office & web).

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### 5. Color-critical work

**First, adjust the OSD** (remove most of the color cast at the hardware level),  
**then use the Visual whitepoint editor** to fine-tune the target white point.

> Difficult approach: GURU-level skill, time-consuming, extremely precise.  
> Suitable for general use (office & web) and for color-critical work.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### 6. 10-point grayscale RGB balance adjustment
HCFR → DisplayCAL `As measured`

Iterative procedure:

1. Set the white point using **HCFR 2019**.
2. Run DisplayCAL calibration using the `As measured` white point.
3. Visually check the white after calibration.
4. Repeat the cycle if necessary.

HCFR (especially the 2019 version) uses its own, more targeted white-point adjustment mechanism, which is often more convenient for manually adjusting RGB gain. DisplayCAL's interactive adjustment (*Interactive Display Adjustment*) primarily focuses on 100% IRE (a full white field), whereas HCFR allows you to view and control white balance across the entire grayscale range (10-point calibration). This can produce a more uniform result with fewer unwanted color casts in the shadows.

For HCFR to display correct target values, you need to select the correct backlight type (e.g. **White LED** for an sRGB monitor).

> Difficult approach: accessible skill level, time-consuming, reasonably accurate.  
> Suitable for general use (office & web) and potentially for color-critical work.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>
