# DisplayCAL tips & tricks     
  
DisplayCAL provides [comprehensive official documentation](https://displaycal.net/SNAPSHOT_README.html#toc) for the original application.  
This page collects practical tips and tricks based on hands-on experience.

> [!NOTE]
> SpyderX-specific recommendations below apply primarily to the SpyderX family.
> Other Datacolor Spyder models may differ in supported display types, measurement modes, and correction handling.

## Table of contents

- [Download links](#download-links)
- [Installation steps](#installation-steps)
- [Calibration configuration](#calibration-configuration)
  - [Display & instrument tab](#display--instrument-tab)
    - [Mode and corrections](#mode-and-corrections)
      - [Datacolor SpyderX](#datacolor-spyderx)
      - [X-Rite/Calibrite](#x-ritecalibrite)
    - [Other params explanation](#other-params-explanation)
  - [Calibration tab](#calibration-tab)
    - [Calibration speed](#calibration-speed)
  - [Profiling tab](#profiling-tab)
	- [Profile type](#profile-type)
	- [Amount of patches](#amount-of-patches)

## Download links  

|         Project         |          Status          |                                     Link                                     | Comment                                                                                                                      |
| :-----------------------: | :------------------------: | :----------------------------------------------------------------------------: | ---------------------------------------------------------------------------------------------------------------------------- |
| **Original DisplayCAL** | Legacy<br>v3.8.9.3, 2019 |                 [Official website](https://displaycal.net/)                  | Still available, but uses an outdated ArgyllCMS download package (v2.1.0 mod). A newer version should be installed manually. |
|  **DisplayCAL-py3 ❤️**  |   Actively maintained    | [Latest release](https://github.com/eoyilmaz/displaycal-py3/releases/latest) | **Recommended for modern systems.** Python 3-based community fork with ongoing development and updated instrument support.   |
|      **ArgyllCMS**      |     Current: v3.5.0      |                [Official website](https://www.argyllcms.com/)                | Required measurement and profiling engine. Can be downloaded automatically by DisplayCAL-py3 or installed manually.          |

> **Tip:** Manual ArgyllCMS installation is required for any offline setup and strongly recommended when using the original DisplayCAL 3.8.9.3 to avoid its outdated download package.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Installation steps  

1. Download and install DisplayCAL. For modern systems, use the latest stable DisplayCAL-py3 release.  
2. Configure ArgyllCMS:
   * **DisplayCAL-py3:** If ArgyllCMS is not detected, allow DisplayCAL to download a matching build automatically via `File` -> `Locate ArgyllCMS executables` menu item.
   * **Manual installation:** Download ArgyllCMS separately and specify its directory via `File` -> `Locate ArgyllCMS executables` menu item.
   * **Original DisplayCAL 3.8.9.3:** Install a newer ArgyllCMS version *manually* instead of using the outdated built-in download and specify its `bin` directory to system `PATH` variable.  
3. Connect the measurement instrument:
   
   * **SpyderX (Windows):** Install the ArgyllCMS instrument driver via `Tools` -> `Instrument` -> `Install ArgyllCMS instrument drivers` menu item *OR* directly from ArgyllCMS `usb` directory. Check Windows Device Manager to ensure that the ArgyllCMS driver is being used instead of the Datacolor driver.
     
   * **X-Rite / Calibrite:** Connect the instrument and let DisplayCAL detect it via `Tools` -> `Detect display device and instruments`. Most i1Display Pro-based colorimeters do not require a separate ArgyllCMS driver installation.

> [!IMPORTANT]
> DisplayCAL-py3 may occasionally install incorrectly with dependency-related issues, resulting in unexpected errors during the calibration process.

> **Troubleshooting:**
> * **Windows:** Perform at least `1` complete clean reinstall of DisplayCAL-py3. If doesn't help, ask AI to support.
> * **Linux:** Try using the `Flatpak` version, which may avoid dependency-related issues.
> * **macOS:** Check application permissions, see the platform-specific installation guide for details.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Calibration configuration

DisplayCAL-py3 default settings provide a good starting point for calibration and profiling.  
For additional configuration options, enable `Options` -> `Show advanced options`.

### Display & instrument tab

- Select the target `Display`.
- Check that the correct `Instrument` is selected.
- Select the appropriate `Mode` and `Correction` (see below).
- Set `Output levels` to `Auto` by default. For PC monitors, use `Full range` when the entire signal chain is configured for full-range RGB (0–255). Verify the GPU and display input settings, especially when using HDMI.

#### Mode and corrections - Datacolor SpyderX

The `Mode` dropdown selects one of four predefined display-type calibration presets supported by the SpyderX driver. Each preset is designed for a specific category of display backlight technology.

The `Correction` dropdown should normally remain at `Auto (None)`. SpyderX does not support generic spectral corrections (CCSS). Custom correction matrices (CCMX) can be used when created for the specific display and colorimeter combination using a reference spectrometer.

1. The `Mode` field (SpyderX backlight presets)
   
   | Mode                                               | Backlight technology                          | When to choose                                                                                                            |
   | -------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
   | Generic                                            | CCFL (Cold Cathode Fluorescent Lamp)          | For older LCD displays with CCFL backlighting. Not a universal fallback for unknown display types.                        |
   | LCD White LED<br>(Standard LED)                    | Blue LED + Yellow Phosphor (WLED)             | For conventional LCD displays using standard white LED backlighting.                                                      |
   | LCD PFS Phosphor WLED, RGB LED<br>(Wide Gamut LED) | PFS/KSF phosphor-based WLED or RGB LED        | For wide-gamut LCD displays using these backlight technologies. Commonly found in modern wide-gamut monitors and laptops. |
   | LCD GB-r-LED                                       | Green and Blue LEDs + Red Phosphor (GB-R LED) | For older professional wide-gamut LCD monitors using GB-R LED backlighting.                                               |

   > **Note:** SpyderX does not provide dedicated measurement presets for OLED or QD-OLED displays. Using any of the available presets is therefore an approximation. For better accuracy, use a custom `.ccmx` correction created with a reference spectrometer for the specific display and SpyderX combination.

2. The `Correction` field (default: `Auto (None)`)

   Leave this setting at `Auto (None)` unless you have a custom Colorimeter Correction Matrix (`.ccmx`) measured using a reference spectrometer for your specific SpyderX unit and display.
   
<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Mode and corrections - X-Rite/Calibrite
  
The logic is the exact opposite of the SpyderX: the `Mode` field controls sensor timing/refresh synchronization, while the `Correction` field is critical for matching your display's backlight spectrum using `.ccss` files

1. The `Mode` field (sensor timing & refresh sync)
   
   | Mode | When to choose |
   | -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
   | LCD<br>(generic) | **Default for most modern displays.** Use for conventional LCDs (IPS, VA, TN), as well as OLED and QD-OLED panels. |
   | Refresh<br>(generic) | Intended primarily for **CRT, Plasma, and single-chip DLP displays**, where image updates can interfere with measurement timing. May also help with certain displays exhibiting low-frequency backlight flickering. |
   
2. The `Correction` field (spectral corrections: `.ccss` / `.ccmx`)

   i1Display Pro-based colorimeters store individual spectral sensitivity data in the instrument. ArgyllCMS can combine this data with display spectral samples (`.ccss`) to calculate a correction matching the display's spectral characteristics.

   - Step 1: Check the online colorimeter correction database for a `.ccss` file matching your exact monitor model or panel.
   - Step 2: If no exact match is available, look for a correction matching the same display technology and backlight type.
   - Step 3: If no suitable spectral correction is available, use an appropriate built-in correction or leave the setting at `Auto (None)` rather than selecting an unrelated correction.   
       <br>
   > **Note:** `.ccmx` files are also supported but contain a correction matrix created for a specific colorimeter and display combination, typically using a reference spectrometer. Unlike `.ccss`, they do not rely on the colorimeter's stored spectral sensitivity data.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Other parameters explanation (use defaults)

| Parameter                               | Purpose                                                                                                                                                                                                           | When to set                                                                                                                                                                                                                                                                                                 |
| --------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| White level drift compensation          | Periodically measures a white reference patch to track and compensate for gradual changes in display luminance during measurements.                                                                               | When a display or projector exhibits noticeable luminance drift during long measurement sessions, for example while warming up. It is not specifically designed to compensate for OLED ABL.                                                                                                                 |
| Black level drift compensation          | Periodically measures a black patch to compensate for measurement deviations caused by thermal drift in the instrument's black calibration.                                                                       | Mainly for non-temperature-stabilized instruments, such as i1Pro and ColorMunki spectrophotometers. Generally unnecessary for temperature-stabilized colorimeters.                                                                                                                                          |
| Override minimum display update delay   | Sets a minimum delay between sending a patch color change and its actual appearance on screen. The default is 200 ms. Some instruments automatically measure and adjust this delay during instrument calibration. | Only when the default delay is insufficient, for example with TVs using extensive image processing or external video processing equipment that introduces additional latency.                                                                                                                               |
| Override display settle time multiplier | Scales the modeled settling time after a new patch appears on screen, allowing additional time for the display to reach a stable luminance. `1.000000` is the default value.                                      | A multiplier **greater than 1** (e.g., `1.5` or `2.0`) can help with displays that require longer settling times, such as CRTs, plasmas, or LCDs with slow response characteristics. A multiplier **less than 1** should only be used when measurements confirm that a shorter settling time is sufficient. |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Calibration tab  

#### Calibration speed

The `Calibration speed` setting controls how much time and measurement effort DisplayCAL spends calibrating the display before profiling begins.

It determines the number of grayscale measurements, iterative refinement passes, and calibration tolerances used to adjust the display's neutral axis, white point, and tone response.

Lower calibration speeds perform more measurements and refinement passes, allowing tighter convergence toward the calibration targets at the cost of additional measurement time.

|  Calibration speed   | Refinement passes | Grayscale measurements per pass<sup>*</sup> | When to choose                                                                                                                                                                       |
| :--------------------: | :-----------------: | :-------------------------------------------: | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
|    **Very high**     |         1         |                     16                      | **Quick calibration and basic checks.** Suitable when the display is already close to the desired white point and grayscale response.                                                |
| **High** *(Default)* |         2         |                   16 → 32                   | **Recommended for most displays.** Provides a good balance between calibration accuracy and measurement time. Suitable for office, web, digital graphics, and general photo editing. |
|      **Medium**      |         3         |                16 → 32 → 64                 | **More thorough calibration.** Useful when the display has noticeable grayscale inaccuracies, white balance deviations, or when tighter calibration tolerances are desired.          |
|       **Low**        |         4         |              12 → 24 → 48 → 96              | **High-effort calibration.** Consider for displays with difficult grayscale tracking or when Medium does not achieve the desired calibration results.                                |
|     **Very low**     |         5         |           8 → 16 → 32 → 64 → 128            | **Maximum calibration effort.** Intended for demanding calibration scenarios or troubleshooting. Usually unnecessary for routine display calibration.                                |

> \*The measurement sequences represent grayscale refinement samples for each iteration, not the total number of physical measurements. Additional preliminary measurements and verification readings are also performed.*

> **Key takeaways:**
> * **High** is the recommended default for most calibration tasks. It provides a good balance between accuracy and measurement time.
> * **Medium** is worth considering when the display has noticeable white balance or grayscale tracking deviations, or when additional calibration refinement is desired.
> * **Low** and **Very low** are intended for specific situations where additional refinement is justified by measurement results. They are generally unnecessary for routine calibration.
> * **Very high** is suitable for quick calibration checks or displays that already track the desired grayscale and white point accurately.

> [!IMPORTANT]
> Calibration speed affects the grayscale calibration process and the resulting calibration curves (VCGT) used by the graphics card's 1D video LUT. It does not change the number of color patches measured during profiling or the sampling density of the ICC profile's color characterization.

However, overall profile accuracy depends on both calibration and profiling, as well as the accuracy and repeatability of the measurement instrument and display.

> [!NOTE]
> Calibration speed does not directly determine the smoothness of displayed gradients or eliminate color banding. Such artifacts can also be caused by limited video card LUT resolution, driver behavior, signal bit depth, or calibration LUT loading.
>
> Calibration speed is not applicable when the tone curve is set to `As measured`, in which case DisplayCAL hides this setting

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Profiling tab  

#### Profile type

The `Profile type` setting determines how DisplayCAL mathematically describes your display's color behavior in the ICC profile.

The main difference between profile types is how accurately they can represent the display's behavior and how widely their data structures are supported by color management systems (CMMs).

| Profile Type | Structure & complexity | Pros | Cons | When to choose |
| -------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **XYZ LUT + matrix** *(Default)* | 3D XYZ Color Lookup Table (cLUT) + fallback shaper curves and 3×3 matrix | **Most flexible and detailed characterization.** Can describe complex, non-additive display behavior that a matrix-based model cannot fully represent. Includes matrix/shaper tags as a fallback for applications or CMMs that do not support LUT-based profiles. Supports LUT-based rendering intents and gamut mapping workflows. | More complex profile structure. Requires more measurement patches for reliable results. Sparse or uneven measurements can lead to inaccuracies, unevenness, or contouring. Applications using only the matrix fallback cannot benefit from the full LUT characterization. | **Recommended as the default choice.** Particularly useful when the display exhibits complex color behavior or when maximum characterization flexibility is desired. Also suitable for general use thanks to its matrix fallback. |
| **Curves + matrix** | 3 independent 1D shaper curves (one per RGB channel) + 3×3 matrix | Good accuracy for displays with predictable, additive RGB behavior. Relatively compact profile. Generally produces smooth results and requires fewer measurement patches than LUT-based profiles. Broad compatibility with color-managed applications. | Cannot fully describe complex, non-additive display behavior or interactions between RGB channels. Does not support perceptual or saturation rendering intents. | A good choice for well-behaved displays that can be accurately described by a matrix and independent tone response curves. Also useful when a simpler matrix-based profile is required for compatibility. |
| **Single curve + matrix** | 1 shared 1D shaper curve for all RGB channels + 3×3 matrix | Simple matrix-based profile. Uses the same tone response curve for all three channels, which can help with applications that do not handle separate channel curves correctly. | Cannot represent differences between the individual R, G, and B tone response curves. May be less accurate when the channels have noticeably different responses. Does not support perceptual or saturation rendering intents. | Use only when an application or color management system has compatibility issues with independent RGB shaper curves. |
| **Gamma + matrix** | 3 independent gamma functions (one per RGB channel) + 3×3 matrix | Simple and compact profile structure. Allows individual gamma values for each RGB channel. | Less flexible than arbitrary shaper curves. Cannot accurately describe tone response curves that deviate from a simple gamma function, such as the sRGB transfer function. Does not support perceptual or saturation rendering intents. | For specific compatibility requirements where applications expect simple gamma-based tone response curves. |
| **Single gamma + matrix** | 1 shared gamma function for all RGB channels + 3×3 matrix | Simplest matrix-based option with a single gamma function shared across all channels. Can accommodate applications that do not accept independent gamma curves. | Least flexible option. Cannot describe channel-specific tone response differences or deviations from a simple gamma function. Does not support perceptual or saturation rendering intents. | Use only when required by specific legacy software or compatibility limitations. |

> **Rule of thumb:**  
> * Use **`XYZ LUT + matrix`** as the default choice when you want the most detailed characterization of your display. Its matrix fallback also provides compatibility with applications that cannot use LUT-based profiles.
> * Use **`Curves + matrix`** when the display behaves predictably and additively, or when a simpler matrix-based profile is specifically needed.
> * Use **`Single curve + matrix`**, **`Gamma + matrix`**, or **`Single gamma + matrix`** only when a specific application or compatibility requirement calls for them.

> [!NOTE]
> The number of measurement patches depends on the display, the profile type, the desired accuracy, and the available measurement time. Matrix/shaper profiles generally require fewer patches, while LUT-based profiles benefit from denser measurements. As a rough reference, ArgyllCMS suggests a few hundred patches as a minimum, around 200–600 for typical profiling, and 1000–2000 for high-quality display characterization. These are guidelines, not strict requirements.

> [!IMPORTANT]
> Profile type alone does not determine application compatibility or color accuracy. An application must support ICC color management to use the display profile. Applications that ignore ICC profiles, including many games, will not benefit from either LUT-based or matrix-based profiles.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Amount of patches  

The optimal `Amount of patches` depends on the display's behavior, the selected profile type, the desired characterization accuracy, and measurement stability.

For DisplayCAL's optimized XYZ LUT profiling, **175 patches is the recommended default**, not a low-quality or basic setting. Increasing the patch count is optional and should be justified by the display's characteristics or specific accuracy requirements.

| Intended use                                         | Recommended patches |   Profile type   | When to choose                                                                                                                                                                 |
| ---------------------------------------------------- | :-----------------: | :--------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Office & everyday use**                            |       **175**       | XYZ LUT + matrix | Standard display characterization for everyday desktop use, office applications, and general-purpose tasks.                                                                    |
| **Web browsing & sRGB content**                      |       **175**       | XYZ LUT + matrix | Suitable for web browsing, viewing sRGB content, and general color-managed applications.                                                                                       |
| **Web design & digital graphics**                    |       **175**       | XYZ LUT + matrix | Recommended for creating websites, interfaces, and digital graphics where accurate color reproduction is important.                                                            |
| **General photo editing**                            |     **175–300**     | XYZ LUT + matrix | Suitable for most photographic workflows. Additional measurements may be useful for displays with more complex color behavior.                                                 |
| **Professional photo editing & print soft proofing** |     **175–600**     | XYZ LUT + matrix | Consider a denser testchart when working with demanding color-critical workflows or when profile verification indicates that additional characterization may improve accuracy. |
| **Video editing (ICC profiling)**                    |       **175**       | XYZ LUT + matrix | Standard display characterization. Video editing alone does not require a higher patch count.                                                                                  |
| **DaVinci Resolve (dedicated 3D LUT)**               |      **1,553**      | XYZ LUT + matrix | DisplayCAL's recommended default for its dedicated Resolve 3D LUT workflow (D65, Rec.709 / 1886).                                                                              |
| **Specialized high-accuracy characterization**       |    **600–2,000**    | XYZ LUT + matrix | For demanding characterization tasks or displays with complex behavior, provided that the display and measurement instrument remain stable throughout the process.             |

> **Key takeaways:**  
> * **175 patches is the recommended default for XYZ LUT + matrix profiles** when using DisplayCAL's optimized testchart. It provides a good balance between characterization accuracy and measurement time.
> * **For office, web, digital graphics, and general photo editing**, 175 patches is normally sufficient. There is no need to increase the count solely because the work involves photography or digital content creation.
> * **For demanding photographic workflows**, consider increasing the count to 300–600 patches when display characteristics or verification results justify it.
> * **For DaVinci Resolve**, use the dedicated Resolve 3D LUT workflow with its default 1,553 patches. This is a separate workflow from ordinary ICC profiling.
> * **For specialized high-accuracy profiling**, 600–2,000 patches can be considered, but additional measurements do not guarantee proportionally better results.

> [!IMPORTANT]
> The number of patches is independent of the measurement instrument's nominal accuracy. Different instruments may require different measurement times and have different stability characteristics, but they do not inherently require different patch counts.

> [!NOTE]
> ArgyllCMS provides general guidelines of around 200–600 patches for typical display characterization and 1,000–2,000 for high-quality characterization. DisplayCAL's optimized XYZ LUT testcharts can achieve good results with fewer measurements due to their optimized patch distribution. These recommendations should not be treated as conflicting requirements.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

