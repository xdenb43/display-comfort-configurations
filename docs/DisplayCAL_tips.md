# DisplayCAL tips & tricks     
  
DisplayCAL has a very good official documentation, but saving here fast tips & tricks.

> [!NOTE]
> Everything regarding SpyderX below also applies to most of the Spyder family excluding hardware/firmware limitations (e.g. OLED and QD-OLED native support).

## Table of contents

- [Download links](#download-links)
- [Installation steps](#installation-steps)
- [Calibration configuration](#calibration-configuration)
  - [Display & instrument tab](#display--instrument-tab)
    - [Mode and corrections](#mode-and-corrections)
      - [DataColor SpyderX](#datacolor-spyderx)
      - [X-Rite/Calibrite](#x-ritecalibrite)
    - [Other params explanation](#other-params-explanation)
  - [Calibration tab](#calibration-tab)
    - [Calibration speed](#calibration-speed)
  - [Profiling tab](#profiling-tab)
	- [Profile type](#profile-type)
	- [Amount of Patches](#amount-of-patches)

## Download links  

| Repo                          | State                   | Link                                         | Comment                                                                                                |
| ----------------------------- | ----------------------- | -------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| official                      | outdated<br>but working | <https://displaycal.net/>                    | possible to use but need to manually download latest Argyll CMS and add Argyll binaries to system path |
| python 3 project<sup>❤️</sup> | actively maintained     | <https://github.com/eoyilmaz/displaycal-py3> | best choice for Dec 2026                                                                              |
| Argyll CMS                    | actively maintaned      | <https://www.argyllcms.com/>                 | need to be downloaded manually sometimes                                                               |                                                             |

> **Tip:** Argyll CMS manual download required for official version or for offline installation

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Installation steps  

- Download and install
- Add ArgyllCMS: ```File``` -> ```Locate ArgyllCMS executables```   
	- **either** download Argyll CMS automatically and that's all  
	- **or** point already downloaded location (try to omit ```spaces``` in dir names)   
- Connect device:
	- **SpyderX**: install Argyll USB drivers and check DeviceManager uses Argyll driver, not SpyderX native driver
	- **X-Rite/Calibrite**: allow DisplayCAL to auto-detect device using ```Tools``` -> ```Detect display device and instruments```  

> [!IMPORTANT]
> there could be some errors with python 3 project version during calibration process.
>
> **Troubleshooting:**  
> *Windows*: if any error is seen first time then try clean install. If it doesn't help then ask any AI to support.    
> *Linux*: use ```flatpak```  
> *MacOS*: read installation guides carefully  

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Calibration configuration  

Recomendation: turn on ```Options``` -> ```Show Advanced options```  

### Display & instrument tab

- Choose your ```display```  
- Check ```instrument``` is currectly selected  
- Select ```Mode``` and ```Correction``` <sup>see below</sup>  
- Select ```output levels``` (```Full range``` for PC/laptop)  

#### Mode and corrections

Different logic for different instruments  

##### DataColor SpyderX   

```Mode``` dropdown selects the hardware-level backlight calibration stored inside the sensor's firmware, while the ```Correction``` dropdown should almost always be left at ```Auto (None)``` unless you have a custom matrix file (```.ccmx```) created specifically for your exact monitor and SpyderX unit.  

The SpyderX handles backlight technology matching internally via the ```Mode``` menu.

1. The ```Mode``` field (SpyderX backlight presets)

   | Mode                                               | Backlight technology                                     | When to choose                                                                                                                                                             |
   | -------------------------------------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | Generic                                            | Standard                                                 | Use as a fallback if you are completely unsure of your display's backlight type, or for older standard-gamut displays                                                      |
   | LCD White LED<br>(Standard LED)                    | Blue LED + Yellow Phosphor<br>(typical WLED)             | **Most common choice for standard-gamut (~100% sRGB) displays.** Select this for typical office monitors and standard laptop panels.                                       |
   | LCD PFS Phosphor WLED, RGB LED<br>(Wide Gamut LED) | Potassium Fluorosilicate (PFS / KSF) Phosphor or RGB LED | **Best choice for modern wide-gamut (~95–100% DCI-P3) displays.** Select this for Apple Retina/Studio displays, modern gaming monitors (Nano IPS), and wide-gamut laptops. |
   | LCD GB-r-LED                                       | Green-Blue LED + Red Phosphor                            | Select this for older professional wide-gamut (~99% AdobeRGB) photo-editing monitors (e.g., older Dell UltraSharp UP series, Eizo ColorEdge, BenQ SW, NEC PA).             |

	> **Note:** The SpyderX hardware firmware does **not** include a dedicated native mode for **OLED** or **QD-OLED** panels. For OLED displays, users typically select LCD PFS Phosphor WLED, RGB LED (or Generic) and rely on a custom ```.ccmx``` matrix correction for accuracy.  

2. The ```correction``` field always set ```Auto (none)```  
   The SpyderX does not support universal spectral corrections (```.ccss``` files) because Datacolor does not expose the sensor's raw spectral sensitivity curves to ArgyllCMS. Selecting ```.ccss``` files from the online database is either disabled or ineffective for the SpyderX.
   
   **When to change it:** Only select a correction if you find or create a Colorimeter Correction Matrix (```.ccmx```) in the DisplayCAL Colorimeter Corrections database that was measured using a SpyderX alongside a spectrophotometer on your exact monitor model. (If you use a ```.ccmx``` file, make sure you set the Mode dropdown to the exact same mode that was used when that .ccmx was created—usually ```Generic``` or ```LCD White LED```).

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

##### X-Rite/Calibrite
  
The logic is the exact opposite of the SpyderX: the ```Mode``` field controls sensor timing/refresh synchronization, while the ```Correction``` field is critical for matching your display's backlight spectrum using ```.ccss``` files

1. The ```Mode``` field (sensor timing & refresh sync)

   | Mode                 | When to choose                                                                                                                                                                                                                          |
   | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
   | LCD<br>(generic)     | **Default for almost all modern displays.** Use this for standard LCDs (IPS, VA, TN) as well as **OLED** and **QD-OLED** panels (even though it says "LCD")                                                                             |
   | Refresh<br>(generic) | Use for **pulse-driven or flickering displays** where the image is drawn sequentially or strobed—such as **CRTs, plasma TVs, DLP projectors,** or displays with aggressive **PWM dimming** / black frame insertion (BFI / ULMB) enabled |

2. The ```Correction``` field (spectral corrections ```.ccss``` vs ```.ccmx```)  
   Because X-Rite/Calibrite sensors store their factory spectral sensitivity curves inside the hardware firmware, ArgyllCMS can combine those curves with **Colorimeter Correction Spectral Samples** (```.ccss```) to accurately profile any display technology.
   
   - Step 1: Check the online database first for your exact monitor model (or panel model) 
   - Step 2: Fallback to built-in spectral corrections (if your exact monitor is not in the online database). Built-in corrections have user-friendly names so it's easy to choose the correct one.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

#### Other params explanation

| Parameter                               | Purpose                                                                                                                                                                                                                                                       | When to set                                                                                                                                                                                                                                                                                                            |
|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| White level drift compensation          | Periodically displays a reference white patch during measurements to check if the display's luminance has shifted                                                                                                                                             | OLED displays with aggressive ABL (Automatic Brightness Limiter) that cannot be disabled in the service menu, When a display or projector experiences significant brightness shifts as it warms up (e.g., older CCFL-backlit LCDs, projectors, or plasma TVs)                                                          |
| Black level drift compensation          | Compensates for thermal drift in the measurement device itself by periodically measuring a black patch                                                                                                                                                        | **Only when using spectrophotometers**                                                                                                                                                                                                                                                                                 |
| Override minimum display update delay   | Forces a manual wait time (in milliseconds) between the moment DisplayCAL sends a patch color change and when it actually appears on screen. By default, ArgyllCMS automatically measures the output latency (typically around 200 ms) or uses a safe default | Only in rare cases where external hardware sits between the GPU and the display, introducing heavy input lag (e.g., external video processors, LUT boxes, AV receivers, wireless HDMI, or capture cards), which could cause the sensor to read the previous patch instead of the new one                               |
| Override display settle time multiplier | Multiplies (extends or shortens) the time DisplayCAL waits after a patch appears on screen so the panel pixels or phosphors fully settle into a stable luminance state before taking a reading. ```1.000000``` is the standard default                        | A multiplier **greater than 1** (e.g., ```1.5``` or ```2.0```) is useful for slow-responding displays with noticeable persistence or ghosting (CRTs, plasmas, or slow VA panels with heavy overdrive artifacts) <br> A multiplier **less than 1** is occasionally used to speed up measurements on ultra-fast displays |

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Calibration tab  

#### Calibration speed

The **Calibration speed** slider controls the number of grayscale calibration passes and patches measured to build the 1D video card LUT (VCGT) before profiling begins. More passes yield smoother grayscale transitions (reducing color banding) at the cost of extra measurement time.


| Calibration Speed    | Patches / Passes          | Colorimeters | Spectrophotometers | When to Choose It                                                                                                                                            |
| :-------------------- | :------------------------- | :------------ | :------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Very fast**        | ~12–16 patches (1 pass)   | ~1–2 min     | ~3–5 min           | Quick sanity checks, rough tests, or profiling displays with near-perfect factory grayscale tracking.                                                        |
| **Fast** *(Default)* | ~24–32 patches (2 passes) | ~2–3 min     | ~5–8 min           | **Recommended default for most setups.** Cuts calibration time in half compared to Medium with negligible accuracy difference (< 0.2 ΔE) on modern displays. |
| **Medium**           | ~48–64 patches (3 passes) | ~3–5 min     | ~10–15 min         | Good step up for displays with noticeable factory grayscale tinting, non-linear gamma, or when using a `Single curve + matrix` profile.                      |
| **Slow**             | ~96 patches (4 passes)    | ~6–10 min    | ~20–30 min         | Recommended for problematic panels needing heavier VCGT correction or when chasing maximum grayscale accuracy.                                               |
| **Very slow**        | ~192+ patches (5+ passes) | ~12–20 min   | ~40–60+ min        | Only for displays with severe tonal jumps/banding, or critical reference profiles (not recommended for slow spectrophotometers due to thermal drift).        |


> **Tip:** Calibration speed **only affects grayscale calibration (white balance and gamma)**—it does not change the accuracy of the final ICC color profile, which is determined by the patch count on the **Profiling** tab.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Profiling tab  

#### Profile type

The **Profile type** setting determines how DisplayCAL mathematically describes your display's color behavior inside the ICC profile.
Choosing the right type is a balance between **color accuracy** (especially on non-linear panels) and **application compatibility** (especially in Windows and games).

| Profile Type                     | Structure & Complexity                              | Pros                                                                                                                                                                                  | Cons                                                                                                                                                                     | When to Choose It                                                                                                                              |
| -------------------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **XYZ LUT + matrix** *(Default)* | 3D Lookup Table + fallback Matrix + 1D curves       | **Highest accuracy.** Captures complex, non-linear display behavior (saturation shifts, hue twists, cross-talk). Includes a matrix fallback for apps that don't support LUT profiles. | Larger file size. **Ignored or mishandled by some Windows apps**, browsers, or games that only read simple matrix profiles. Requires more patches (400+) to look smooth. | **Best for color-critical work** (Adobe Photoshop, Lightroom, Capture One, GIMP, darktable) on macOS or properly configured Windows workflows. |
| **Curves + matrix**              | 3x 1D Tone Response Curves (RGB) + 3x3 Color Matrix | **Maximum compatibility.** Fast, lightweight, and supported by virtually every color-managed app, browser, and OS compositor. Smooth gradients even with fewer patches.               | Assumes the display behaves linearly (additive RGB). Cannot correct complex hue shifts or non-linear saturation errors.                                                  | **Best for general Windows use, gaming, web browsing**, or older/buggy software that breaks with LUT profiles.                                 |
| **Single curve + matrix**        | 1x shared 1D Tone Response Curve + 3x3 Color Matrix | Smallest profile size; forces neutral gray balance across all RGB channels.                                                                                                           | Less accurate if the display's R, G, and B channels have noticeably different gamma curves.                                                                              | Useful for troublesome displays where per-channel curves introduce color banding or tinting in gradients.                                      |
| **Gamma + matrix**               | Simple mathematical gamma value + 3x3 Color Matrix  | Simplest possible ICC profile; zero banding from curve interpolation.                                                                                                                 | Least accurate; ignores real-world shadow roll-off (like sRGB/BT.1886 near-black behavior).                                                                              | Only for troubleshooting or legacy software that rejects custom tone curves.                                                                   |

> **Rule of thumb:**
> * Use **`XYZ LUT + matrix`** (with ~400–1000+ patches) for **photo/video editing and color-critical apps**.
> * Use **`Curves + matrix`** (with ~100–250 patches) if you notice **color shifts, broken shadows, or ignored profiles** in Windows apps, browsers, or games.


#### Amount of Patches  

The **Amount of patches** slider controls how many color samples DisplayCAL measures across your display's gamut to build the final ICC profile.
The optimal number depends heavily on your chosen **Profile type** and **measurement instrument**.

| Patches count                             | Approx. time<br>colorimeter | Approx. time<br>Spectrophotometer | Best matching profile type                       | When to choose                                                                                                                                                                                   |
| ----------------------------------------- | --------------------------- | --------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **~50–175**<br>*(Small / Auto-optimized)* | ~2–5 min                    | ~6–15 min                         | **Curves + matrix**<br>**Single curve + matrix** | **Ideal for matrix profiles.** Since matrix profiles only calculate 3 primary chromaticities and tone curves, adding hundreds of extra patches gives almost zero accuracy benefit.               |
| **~400–600**<br>*(Medium)*                | ~10–15 min                  | ~30–45 min                        | **XYZ LUT + matrix**                             | **Minimum recommended for LUT profiles.** Captures non-linear gamut behavior well enough for general photo editing without overly long run times.                                                |
| **~1,000–1,500**<br>*(Large)*             | ~25–35 min                  | *Not recommended* (too slow)      | **XYZ LUT + matrix**                             | **Sweet spot for color-critical LUT profiling** with fast colorimeters (i1Display Pro, Calibrite, SpyderX). Produces smooth 3D LUT interpolation with high accuracy.                             |
| **~2,000–4,000+**<br>*(Massive)*          | ~50–90+ min                 | *Not recommended*                 | **XYZ LUT + matrix**                             | **Diminishing returns.** Only useful for unstable/highly non-linear displays (like OLEDs, projectors, or wide-gamut panels with tricky tone mapping) using a fast, thermally stable colorimeter. |

> **Key takeaways:**
> * **Using `Curves + matrix`?** Keep patches around **100–175** — measuring 1,000+ patches for a matrix profile only wastes time.
> * **Using `XYZ LUT + matrix`?** Use at least **425–1,000+ patches** — too few patches (e.g., <200) on a LUT profile can cause coarse interpolation and subtle color banding.
> * **Using a Spectrophotometer (i1Pro, ColorMunki)?** Stick to **100–400 patches** to avoid instrument thermal drift during long sessions.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

