# Gamut clamping     
  
## Why gamut clamping is necessary

Modern wide-gamut displays can reproduce a broader range of colors than standard sRGB displays. 
However, this does not always mean better color reproduction.

Most everyday content — websites, applications, images, and video — is designed for the sRGB color space. 
When this content is displayed on a wide-gamut monitor without proper color management or gamut clamping, colors may appear excessively saturated and inaccurate.  
Reds, greens, and other highly saturated colors can look noticeably different from their intended appearance.

**Gamut clamping** restricts the display's output to a target color space, such as sRGB, preventing colors from exceeding its boundaries. This makes the display behave more like a standard-gamut monitor when working with sRGB content.

The same principle applies to other color spaces:

- **sRGB clamp** for everyday desktop use, web content, and applications designed for sRGB
- **DCI-P3 clamp** for content designed for DCI-P3
- **Adobe RGB clamp** for workflows involving Adobe RGB images and color-critical photography or printing
- **Rec. 2020 clamp** for workflows involving Rec. 2020 content, where supported.

Without the appropriate clamp or color-managed workflow, a wide-gamut display may show colors outside the intended color space. 
Conversely, restricting a display to sRGB when working with wide-gamut content unnecessarily limits its reproducible colors.

> [!IMPROTRANT]
> Gamut clamping is not always necessary. Applications with proper ICC color management can automatically convert content colors into the display's native gamut. In such applications, an additional sRGB clamp may be unnecessary and can even restrict the available gamut. Clamping is particularly important for applications that do not support color management or do not handle it correctly.

The **goal is not always to use the widest available gamut, but to match the display's output gamut to the color space of the content** — either through application-level color management or display-level gamut clamping.

<p align="right">
  <a href="#table-of-contents">⬆ Toc</a>
</p>

