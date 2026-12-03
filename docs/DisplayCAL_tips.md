# DisplayCAL tips & tricks     
  
DisplayCAL provides [comprehensive official documentation](https://displaycal.net/SNAPSHOT_README.html#toc).  
This page collects practical tips and tricks based on hands-on experience.

> [!NOTE]
> SpyderX-specific information below apply primarily to the SpyderX family.  
> Other DataСolor Spyder instruments may differ.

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

|         Project         |           Status            |                                     Link                                     | Comment                                                                                                                            |
| :-----------------------: | :---------------------------: | :----------------------------------------------------------------------------: | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Original DisplayCAL** | Legacy <br> v3.8.9.3, 2019 |                 [Official website](https://displaycal.net/)                  | Still available, but uses an outdated ArgyllCMS download package (v2.1.0). A newer ArgyllCMS version must be installed separately. |
|  **DisplayCAL-py3 ❤️**  |     Actively maintained     | [Latest release](https://github.com/eoyilmaz/displaycal-py3/releases/latest) | **Recommended for modern systems.** Python 3-based community fork with ongoing development and updated instrument support.         |
|      **ArgyllCMS**      |           v3.5.0            |                [Official website](https://www.argyllcms.com/)                | Required measurement and profiling engine. Can be downloaded automatically by DisplayCAL-py3 or installed manually.                |

> **Tip:** DisplayCAL-py3 can download a matching ArgyllCMS build automatically, but manual ArgyllCMS installation *strongly* required for *any offline setup* and for the *original DisplayCAL 3.8.9.3*.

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

DisplayCAL-py3 default (pre-configured) values are ready for optimal calibration and profiling result.  
But for full options access turn on `Options` -> `Show Advanced options`.  

### Display & instrument tab

- Choose your `Display`  
- Check that the `Instrument` is correctly selected  
- Select `Mode` and `Correction` <sup> see below</sup>  
- Select `output levels` (`Full range` for PC/laptop)  

#### Mode and corrections - Datacolor SpyderX   

`Mode` dropdown selects the hardware-level backlight calibration stored inside the sensor's firmware, while the `Correction` dropdown should almost always be left at `Auto (None)` unless you have a custom matrix file (`.ccmx`) created specifically for your exact monitor and SpyderX unit.  

The SpyderX handles backlight technology matching internally via the `Mode` menu.

1. The `Mode` field (SpyderX backlight presets)
   
   | Mode                                               | Backlight technology                                     | When to choose                                                                                                                                                             |
   | -------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | Generic                                            | Standard                                                 | Use as a fallback if you are completely unsure of your display's backlight type, or for older standard-gamut displays                                                      |
   | LCD White LED<br>(Standard LED)                    | Blue LED + Yellow Phosphor<br>(typical WLED)             | **Most common choice for standard-gamut (~100% sRGB) displays.** Select this for typical office monitors and standard laptop panels.                                       |
   | LCD PFS Phosphor WLED, RGB LED<br>(Wide Gamut LED) | Potassium Fluorosilicate (PFS / KSF) Phosphor or RGB LED | **Best choice for modern wide-gamut (~95–100% DCI-P3) displays.** Select this for Apple Retina/Studio displays, modern gaming monitors (Nano IPS), and wide-gamut laptops. |
   | LCD GB-r-LED                                       | Green-Blue LED + Red Phosphor                            | Select this for older professional wide-gamut (~99% AdobeRGB) photo-editing monitors (e.g., older Dell UltraSharp UP series, Eizo ColorEdge, BenQ SW, NEC PA).             |

	> **Note:** The SpyderX hardware firmware does **not** include a dedicated native mode for **OLED** or **QD-OLED** panels. For OLED displays, users typically select LCD PFS Phosphor WLED, RGB LED (or Generic) and rely on a custom `.ccmx` matrix correction for accuracy.  

2. The `Correction` field (always set to `Auto (None)`)
   
   The SpyderX does not support universal spectral corrections because Datacolor does not expose its raw spectral sensitivity curves to ArgyllCMS.

   **When to change it:** Only if you apply a verified Colorimeter Correction Matrix (`.ccmx`) specifically created for the SpyderX and your exact monitor model.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Mode and corrections - X-Rite/Calibrite
  
The logic is the exact opposite of the SpyderX: the `Mode` field controls sensor timing/refresh synchronization, while the `Correction` field is critical for matching your display's backlight spectrum using `.ccss` files

1. The `Mode` field (sensor timing & refresh sync)
   
   | Mode                 | When to choose                                                                                                                                                                                                                          |
   | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | LCD<br>(generic)     | **Default for almost all modern displays.** Use this for standard LCDs (IPS, VA, TN) as well as **OLED** and **QD-OLED** panels (even though it says "LCD")                                                                             |
   | Refresh<br>(generic) | Use for **pulse-driven or flickering displays** where the image is drawn sequentially or strobed—such as **CRTs, plasma TVs, DLP projectors,** or displays with aggressive **PWM dimming** / black frame insertion (BFI / ULMB) enabled |

2. The `Correction` field (spectral corrections `.ccss` vs `.ccmx`)  
   Because X-Rite/Calibrite sensors store their factory spectral sensitivity curves inside the hardware firmware, ArgyllCMS can combine those curves with **Colorimeter Correction Spectral Samples** (`.ccss`) to accurately profile any display technology.
   
   - Step 1: Check the online database first for your exact monitor model (or panel model) 
   - Step 2: Fallback to built-in spectral corrections (if your exact monitor is not in the online database). Built-in corrections have user-friendly names so it's easy to choose the correct one.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Other params explanation

| Parameter                               | Purpose                                                                                                                                                                                                                                                       | When to set                                                                                                                                                                                                                                                                                                            |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| White level drift compensation          | Periodically displays a reference white patch during measurements to check if the display's luminance has shifted                                                                                                                                             | When a display or projector experiences significant brightness shifts as it warms up (e.g., older CCFL-backlit LCDs, projectors, or plasma TVs).<br>OLED displays with aggressive ABL (Automatic Brightness Limiter) that cannot be disabled in the service menu.                                                          |
| Black level drift compensation          | Compensates for thermal drift in the measurement device itself by periodically measuring a black patch                                                                                                                                                        | **Only when using spectrophotometers**                                                                                                                                                                                                                                                                                 |
| Override minimum display update delay   | Forces a manual wait time (in milliseconds) between the moment DisplayCAL sends a patch color change and when it actually appears on screen. By default, ArgyllCMS automatically measures the output latency (typically around 200 ms) or uses a safe default | Only in rare cases where external hardware sits between the GPU and the display, introducing heavy input lag (e.g., external video processors, LUT boxes, AV receivers, wireless HDMI, or capture cards), which could cause the sensor to read the previous patch instead of the new one                               |
| Override display settle time multiplier | Multiplies (extends or shortens) the time DisplayCAL waits after a patch appears on screen so the panel pixels or phosphors fully settle into a stable luminance state before taking a reading. `1.000000` is the standard default                        | A multiplier **greater than 1** (e.g., `1.5` or `2.0`) is useful for slow-responding displays with noticeable persistence or ghosting (CRTs, plasmas, or slow VA panels with heavy overdrive artifacts) <br> A multiplier **less than 1** is occasionally used to speed up measurements on ultra-fast displays |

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

