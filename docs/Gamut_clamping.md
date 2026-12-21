# Gamut clamping     

A very good article about gamut clamping: <https://pcmonitors.info/articles/taming-the-wide-gamut-using-srgb-emulation/>

## Table of contents

- [Why gamut clamping is necessary](#why-gamut-clamping-is-necessary)
- [Gamut clamping tools](#gamut-clamping-tools)
  - [GPU-level solutions](#gpu-level-solutions)
  - [Alternative: OS-level color management](#alternative-os-level-color-management)
  - [Last resort: Monitor OSD sRGB mode](#last-resort-monitor-osd-srgb-mode)
  
## Why gamut clamping is necessary

Most SDR content - including websites, Windows applications, games, images and video - is designed for **sRGB**. On a wide-gamut display, this content may appear excessively saturated if the display operates at its full native gamut without proper color management.

An installed **ICC profile does not solve this universally**. Although color-managed applications (such as Photoshop and compatible web browsers) can use ICC color management, many games, some Windows components and certain video playback paths may not handle display color management correctly. As a result, colors may still appear oversaturated in those applications.

**Gamut clamping** restricts the display's output to a target color space, such as sRGB. This helps prevent excessive saturation in applications that do not perform their own color management.

Other target color spaces can also be used:
- **sRGB / Rec.709** - standard SDR desktop use and content. They share the same primaries and white point, but have different transfer characteristics.
- **Display P3** - content and workflows designed for the Display P3 color space.
- **Adobe RGB** - photography and print workflows.
- **BT.2020 (Rec. 2020)** - compatible wide-gamut video workflows.

> [!IMPORTANT]
> A gamut clamp and an ICC profile are not inherently incompatible. The ICC profile should describe the display in its **current operating mode**. If the display is clamped to sRGB, use a profile measured in that clamped state.
>
> Avoid applying two separate gamut transformations to the same content. In particular, when using the gamma calibration feature in novideo_srgb, do not load the same ICC profile as an active display profile in Windows or in applications. Follow the tool's instructions for this configuration.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

## Gamut clamping tools

### GPU-level solutions

- **NVIDIA**: [novideo_srgb](https://github.com/ledoge/novideo_srgb)
   - Applies a color space conversion at the GPU level.
   - Supports sRGB / Rec.709, Display P3, Adobe RGB and BT.2020.
   - Uses display primaries obtained from the monitor's EDID or an ICC profile.
   - An ICC profile can provide more accurate gamut information than generic EDID data.
  
- **AMD**: native driver functionality

  `Display` -> `Custom Color`:  
     - `Custom Color`: `enabled`
     - `Color Temperature Control`: `disabled`
     - If necessary, switch `Color Temperature Control` to `enabled` and then back to `disabled` to activate sRGB emulation.  
          <br>
   > **Note:** AMD's sRGB emulation relies on the monitor's EDID data. Incorrect or incomplete EDID information may prevent accurate gamut clamping. The resulting white point and grayscale balance may also require adjustment.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

### Alternative: OS-level color management

- **Windows**: [Windows ACM (Auto Colour Management)](https://www.youtube.com/watch?v=QD_l0xmvMEU)

  `System` -> `Display` -> `Color management` -> `Automatically manage color for apps`: `enabled`

  ACM provides system-level color management for supported displays and applications. SDR applications that do not explicitly target a wider color space are generally mapped to sRGB, including applications that do not implement their own color management.  
  > **Note:** ACM availability depends on Windows version, GPU and driver support. Its behavior also differs from traditional ICC-based color management. Some legacy ICC compatibility configurations can affect how gamut mapping is applied to particular content paths.  

- **Linux KDE Plasma Wayland**: [sRGB color intencity](https://discuss.kde.org/t/working-color-correction-in-plasma-wayland/28969)

  `Settings` -> `Display` -> `sRGB color intensity`:
  - `0%`: no gamut expansion; sRGB content is mapped using Rec.709 primaries.
  - `100%`: maximum gamut expansion towards the display's native primaries.  
    <br>
  > **Note:** This setting controls how sRGB-assumed content is mapped towards the display's native gamut. It is not a conventional sRGB emulation toggle: higher values make sRGB content more saturated.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>


### Last resort: monitor OSD sRGB mode

Easy to enable and works independently of the operating system.

However, it is often less flexible than GPU-level solutions: it may lock RGB Gain, brightness and other picture controls. Factory sRGB emulation may also have an imperfect white point, gamma or overall color accuracy.


<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>
