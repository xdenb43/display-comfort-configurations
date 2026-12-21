# DisplayCAL tips & tricks     
  
DisplayCAL provides [comprehensive official documentation](https://displaycal.net/SNAPSHOT_README.html#toc) for the original application.  
This page collects practical tips and tricks based on hands-on experience.

## Table of contents

- [Download links](#download-links)
- [Installation steps](#installation-steps)
- [Calibration configuration](#calibration-configuration)
  - [Display & instrument tab](#display--instrument-tab)
    - [Mode and corrections: Datacolor SpyderX](#mode-and-corrections-datacolor-spyderx)
    - [Mode and corrections: X-Rite/Calibrite](#mode-and-corrections-x-ritecalibrite)
    - [Other parameters explanation (use defaults)](#other-parameters-explanation-use-defaults)
  - [Calibration tab](#calibration-tab)
    - [Calibration speed](#calibration-speed)
  - [Profiling tab](#profiling-tab)
    - [Profile type](#profile-type)
    - [Amount of patches](#amount-of-patches)

## Download links  

|       Project       |          Status          |                                     Link                                     | Comment                                                                                                                      |
| :-------------------: | :------------------------: | :----------------------------------------------------------------------------: | ---------------------------------------------------------------------------------------------------------------------------- |
| Original DisplayCAL | Legacy<br>v3.8.9.3, 2019 |                 [Official website](https://displaycal.net/)                  | Still available, but uses an outdated ArgyllCMS download package (v2.1.0 mod). A newer version should be installed manually. |
|  DisplayCAL-py3 ❤️  |   Actively maintained    | [Latest release](https://github.com/eoyilmaz/displaycal-py3/releases/latest) | **Recommended for modern systems.** Python 3-based community fork with ongoing development and updated instrument support.   |
|      ArgyllCMS      |     Current: v3.5.0      |                [Official website](https://www.argyllcms.com/)                | Required measurement and profiling engine. Can be downloaded automatically by DisplayCAL-py3 or installed manually.          |

> **Tip:** Manual ArgyllCMS installation is required for any offline setup and strongly recommended when using the original DisplayCAL 3.8.9.3 to avoid its outdated download package.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Installation steps  

1. Download and install DisplayCAL. For modern systems, use the latest stable DisplayCAL-py3 release and follow it's [installation instructions](https://github.com/eoyilmaz/displaycal-py3).  
2. Configure ArgyllCMS:
   - **DisplayCAL-py3**  
     If ArgyllCMS is not detected, allow DisplayCAL to download a matching build automatically via `File` -> `Locate ArgyllCMS executables` menu item.
       
   - **Manual installation**  
     Download ArgyllCMS separately and specify its directory via `File` -> `Locate ArgyllCMS executables` menu item.
        
   - **Original DisplayCAL 3.8.9.3**  
     Install a newer ArgyllCMS version *manually* instead of using the outdated built-in download and specify its `bin` directory to system `PATH` variable.
  
4. Connect the measurement instrument:
   
   - **SpyderX (Windows)**  
     Install the ArgyllCMS instrument driver via `Tools` -> `Instrument` -> `Install ArgyllCMS instrument drivers` menu item *OR* directly from ArgyllCMS `usb` directory. Check Windows Device Manager to ensure that the ArgyllCMS driver is being used instead of the Datacolor driver.
     
   - **X-Rite / Calibrite**  
     Connect the instrument and let DisplayCAL detect it via `Tools` -> `Detect display device and instruments`. Most i1Display Pro-based colorimeters do not require a separate ArgyllCMS driver installation.

> **Troubleshooting:**  
> DisplayCAL-py3 may occasionally install incorrectly with dependency-related issues, resulting in unexpected errors during the calibration process.
> * **Windows:** Perform at least `1` complete clean reinstall of DisplayCAL-py3. If doesn't help, ask AI to support.
> * **Linux:** Check app permissions! Otherwise try using the `Flatpak` version, which may avoid dependency-related issues.
> * **macOS:** Check app permissions! See the platform-specific installation guide (step 1 above) for details.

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

#### Mode and corrections: Datacolor SpyderX

| Parameter  | Value                                                                                                                                                                                           |
| :----------: | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|    Mode    | Selects one of 4 predefined display-type calibration presets supported by the SpyderX driver. See [SpyderX tricks](SpyderX_tricks.md) for details.                                              |
| Correction | Leave this setting at default `Auto (None)` unless you have a custom Colorimeter Correction Matrix (`.ccmx`) measured using a reference spectrometer for your specific SpyderX unit and display |
   
<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Mode and corrections: X-Rite/Calibrite
  
The logic is the exact opposite of the SpyderX: the `Mode` field controls sensor timing/refresh synchronization, while the `Correction` field is critical for matching your display's backlight spectrum using `.ccss` files

1. The `Mode` field (sensor timing & refresh sync)
   
|         Mode         | When to choose                                                                                                                                                                                                  |
| :--------------------: | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
|   LCD<br>(generic)   | **Default for most modern displays.** Use for conventional LCDs (IPS, VA, TN), as well as OLED and QD-OLED panels.                                                                                              |
| Refresh<br>(generic) | Intended primarily for CRT, Plasma, and single-chip DLP displays, where image updates can interfere with measurement timing. May also help with certain displays exhibiting low-frequency backlight flickering. |
   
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

The `Calibration speed` setting controls the time and measurement effort spent on grayscale calibration before profiling begins.

Lower speeds perform more test measurements and refinement passes, use tighter accuracy tolerances, and allow more thorough calibration of the display's grayscale response.

|  Calibration speed  | Relative effort | When to choose                                                                                                                   |
| :-----------------: | :-------------: | :------------------------------------------------------------------------------------------------------------------------------- |
|      Very high      |     Minimum     | Quick calibration. Suitable when the display is already close to the desired white point and grayscale response.                 |
| High<br>*(default)* |    Moderate     | **Recommended for most displays.** Provides a good balance between calibration accuracy and measurement time.                    |
|       Medium        |    Increased    | More thorough calibration. Use when additional refinement is desired or High does not achieve the required calibration accuracy. |
|         Low         |      High       | Demanding calibration. Consider when tighter calibration tolerances and additional refinement are necessary.                     |
|      Very low       |     Maximum     | Maximum calibration effort. Intended for specialized calibration tasks. Usually unnecessary for routine display calibration.     |

> **Key takeaways:**
> * `High` is the recommended default for most calibration tasks.
> * `Medium` is worth considering when additional grayscale refinement is desired.
> * `Low` and `Very low` are rarely necessary for routine calibration.
> * `Very high` is suitable for quick calibration when the display is already close to the target.

> [!IMPORTANT]
> Calibration speed affects the grayscale calibration process and the resulting calibration curves (VCGT) used by the graphics card's 1D video LUT. It does not change the number of color patches measured during profiling or the sampling density of the ICC profile's color characterization.
>
> Overall color accuracy depends on both calibration and profiling, as well as the accuracy and repeatability of the measurement instrument and display.

> [!NOTE]
> Calibration speed does not directly determine gradient smoothness or eliminate color banding. Such artifacts may also result from limited GPU LUT precision, driver behavior, signal bit depth, or calibration curve loading.
>
> Calibration speed does not apply when the tone curve is set to `As measured`, in which case DisplayCAL hides this setting.
<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Profiling tab

#### Profile type

The `Profile type` setting determines how DisplayCAL mathematically describes your display's color behavior in the ICC profile.

The main difference between profile types is how accurately they can represent the display's behavior and how widely their data structures are supported by color management systems (CMMs).

| Profile Type                    | Structure & complexity                                            | Pros                                                                                                                                                                                                                                                                                                                                                     | Cons                                                                                                                                                                                                                                                                      | When to choose                                                                                                                                                                                                                    |
| ------------------------------- | ----------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| XYZ LUT + matrix<br>*(default)* | 3D XYZ Color Lookup Table (cLUT) + matrix/TRC tags                | **Most flexible characterization.** Can describe complex, non-additive display behavior that a matrix-based model cannot fully represent. Includes matrix/TRC tags as a fallback for CMMs that cannot use LUT-based profile data. Supports additional perceptual and saturation rendering tables when configured through advanced gamut mapping options. | More complex profile structure. Requires more measurement patches for reliable results. Sparse or uneven measurements can lead to inaccuracies, unevenness, or contouring. Applications using only the matrix fallback cannot benefit from the full LUT characterization. | **Recommended as the default choice.** Particularly useful when the display exhibits complex color behavior or when maximum characterization flexibility is desired. Also suitable for general use thanks to its matrix fallback. |
| Curves + matrix                 | 3 independent 1D shaper curves (one per RGB channel) + 3×3 matrix | Good accuracy for displays with predictable, additive RGB behavior. Relatively compact profile. Generally produces smooth results and requires fewer measurement patches than LUT-based profiles. Broad compatibility with color-managed applications.                                                                                                   | Cannot fully describe complex, non-additive display behavior or interactions between RGB channels. Does not support perceptual or saturation rendering intents.                                                                                                           | A good choice for well-behaved displays that can be accurately described by a matrix and independent tone response curves. Also useful when a simpler matrix-based profile is specifically needed for compatibility.              |
| Single curve + matrix           | 1 shared 1D shaper curve for all RGB channels + 3×3 matrix        | Uses one shared tone response curve for all RGB channels. Can help preserve grayscale neutrality when independent channel curves introduce unwanted color tints.                                                                                                                                                                                         | Cannot represent differences between individual RGB channel responses. May be less accurate when channels have noticeably different tone response characteristics. Does not support perceptual or saturation rendering intents.                                           | Use when independent RGB curves degrade grayscale neutrality despite an otherwise good calibration.                                                                                                                               |
| Gamma + matrix                  | 3 independent gamma functions (one per RGB channel) + 3×3 matrix  | Simple and compact profile structure. Allows individual gamma values for each RGB channel.                                                                                                                                                                                                                                                               | Less flexible than arbitrary shaper curves. Cannot accurately describe tone response curves that deviate from a simple gamma function, such as the sRGB transfer function. Does not support perceptual or saturation rendering intents.                                   | For specific compatibility requirements where applications expect simple gamma-based tone response curves.                                                                                                                        |
| Single gamma + matrix           | 1 shared gamma function for all RGB channels + 3×3 matrix         | Simplest matrix-based option with a single gamma function shared across all channels. Can accommodate applications that do not accept independent gamma curves.                                                                                                                                                                                          | Least flexible option. Cannot describe channel-specific tone response differences or deviations from a simple gamma function. Does not support perceptual or saturation rendering intents.                                                                                | Use when a shared gamma function helps preserve grayscale neutrality better than independent channel gamma values.                                                                                                                |

> **Rule of thumb:**
> * Use **`XYZ LUT + matrix`** as the default choice when you want the most detailed characterization of your display. Its matrix fallback also provides compatibility with applications that cannot use LUT-based profiles.
> * Use **`Curves + matrix`** when the display behaves predictably and additively, or when a simpler matrix-based profile is specifically needed.
> * Use **`Single curve + matrix`**, **`Gamma + matrix`**, or **`Single gamma + matrix`** only when a specific display characteristic or compatibility requirement calls for them.

> [!NOTE]
> The required number of measurement patches depends on the display, profile type, and testchart distribution. DisplayCAL's Auto-optimized testchart recommends **175 patches for XYZ LUT profiles** (112 minimum). Lab LUT profiles require more measurements: approximately 600 recommended, with 425 as the minimum. These values are practical guidelines, not strict requirements.

> [!IMPORTANT]
> Profile type alone does not determine application compatibility or color accuracy. Applications need ICC color management to use the profile's color characterization for color space conversions.
>
> Applications that ignore ICC profiles may still be affected by calibration curves (VCGT) loaded into the graphics card's 1D video LUT. However, VCGT does not provide full color management or gamut mapping.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Amount of patches

The optimal `Amount of patches` depends on the display's behavior, the selected profile type, the desired characterization accuracy, and measurement stability.

For DisplayCAL's optimized XYZ LUT profiling, **175 patches is the recommended default**, while 112 patches is the minimum. Increasing the patch count is optional and should be justified by the display's characteristics or specific accuracy requirements.

| Intended use                               | Recommended patches |   Profile type   | When to choose                                                                                                                                                                  |
| ------------------------------------------ | :-------------------: | :----------------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Office, Web & everyday use                 |         175         | XYZ LUT + matrix | Recommended standard characterization for everyday use, web browsing, and general desktop applications.                                                                         |
| Web design & digital graphics              |         175         | XYZ LUT + matrix | Suitable for creating websites, interfaces, and digital graphics requiring accurate color reproduction.                                                                         |
| General & professional photo editing       |         175         | XYZ LUT + matrix | Suitable for most photographic workflows, including print soft proofing. Additional measurements may be useful if display characteristics or verification results justify them. |
| Video editing (ICC profiling)              |         175         | XYZ LUT + matrix | Standard display characterization. Video editing alone does not require a higher patch count.                                                                                   |
| DaVinci Resolve (dedicated 3D LUT)         |        1,553        | XYZ LUT + matrix | Default testchart for DisplayCAL's dedicated Resolve 3D LUT workflow (D65, Rec.709 / 1886).                                                                                     |
| Additional high-density characterization   |       300–600       | XYZ LUT + matrix | Optional for displays with complex color behavior or when independent verification reveals systematic color inaccuracies that may benefit from denser profiling measurements.   |
| Specialized high-accuracy characterization |     1,000–2,000     | XYZ LUT + matrix | For demanding characterization tasks where additional measurement density is justified and the display and instrument remain stable throughout the process.                     |

> **Key takeaways:**
> * **175 patches is the recommended default for XYZ LUT + matrix profiles** when using DisplayCAL's Auto-optimized testchart.
> * **For office, web, digital graphics, and photo editing**, 175 patches is normally sufficient. The intended application alone is not a reason to increase the count.
> * **For more demanding workflows**, consider additional measurements only when display characteristics or verification results justify them.
> * **For DaVinci Resolve**, use the dedicated Resolve 3D LUT workflow with its default 1,553 patches. This is a separate workflow from ordinary ICC profiling.

> [!IMPORTANT]
> The number of patches does not need to be adjusted automatically for different measurement instruments. Colorimeters and spectrophotometers may differ in measurement speed, accuracy, and stability, but these differences do not inherently require different patch counts.

> [!NOTE]
> ArgyllCMS provides general guidelines of around 200–600 patches for typical display characterization and 1,000–2,000 for high-quality characterization. These are broad guidelines rather than strict requirements. DisplayCAL's optimized XYZ LUT testcharts use a more efficient patch distribution, allowing good characterization with fewer measurements.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

