---
module: CS107
week: 2
lecture: 6
title: Data Representation
source: Panopto recording "Lecture 6 Data Representation" (49 min, Troy), auto-captions
tags: [CS107, CS107/week2, panopto, floating-point, ascii, unicode, colour, images, revision]
---

# L06 · Data Representation (Panopto notes)

> [!summary] In one minute
> The world is **continuous and infinite**, but computers are **finite and discrete**, so every representation trades **detail against size**. **Real numbers** use binary fractions (½, ¼, ⅛ …) and are stored as **floating point** (sign, mantissa, base, exponent) following **IEEE 754** (float = 32-bit, **double** = 64-bit). **Text** is a **lookup table**: each character gets a fixed-length bit pattern (**ASCII** 7/8-bit, **Unicode** UTF-8/16/32). **Colour** is usually **RGB**, 8 bits per channel = 24-bit ≈ 16.7 M colours, often written in **hex**. **Images** are either **raster** (a grid of pixels, compressed by e.g. **JPEG**) or **vector** (shapes described mathematically, e.g. **SVG**, which scales without loss). *Sound was moved to the next lecture.*

**Lecture notes:** [[L06 Data Representation]] · **Prev:** [[L04-05 Binary Arithmetic & Two's Complement (Panopto)]] · **Next:** [[L07-08 Encoding & Storage; Logic Gates & Tables (Panopto)]] · **Transcript:** [[transcripts/Lecture 6 Data Representation|Lecture 6 transcript]]

---

## 1. Continuous vs discrete, detail vs size `[02:06]`
- **Continuous:** between any two points (time, colour, numbers) there are **infinitely many values**. Your eye sees shades of green across a jacket, not one flat block.
- **Machines are finite:** n bits give 2ⁿ possibilities (8 bits = 256).
- **Trade-off:** too little detail gives **wrong or imprecise answers**. Too much detail **wastes space**. Pick what the task needs.
- Even a single bit is useful for any two-state distinction (in gear or not, extra security check or not), as with Boolean variables.

## 2. Real numbers in binary `[06:11]`
- Real numbers are a **bigger infinity** than ℕ, ℤ or ℚ: a whole part plus a fractional part, which can be infinite (⅓ = 0.333…).
- The point is properly called the **radix point** ("decimal point" only applies in base 10).
- Places to the right of the point are **2⁻¹ = ½, 2⁻² = ¼, 2⁻³ = ⅛, 2⁻⁴ = 1⁄16 …**

**Example:** 10.0101₂ = 2 + 0·½ + 1·¼ + 0·⅛ + 1·1⁄16 = **2.3125₁₀**

### Decimal → binary for real numbers `[18:29]`
- **Whole part:** repeated division with remainders, as before.
- **Fractional part:** the **multiply-by-2 method**. Multiply the fraction by 2. The whole part (0 or 1) is the next bit and the new fraction carries on. Stop when the fraction is 0, or when it **starts repeating**.

**3.625 →** 3 = 11; 0.625×2 = **1**.25 → 0.25×2 = **0**.5 → 0.5×2 = **1**.0 → **11.101₂**

**0.3 →** 0.6 (**0**) → 1.2 (**1**) → 0.4 (**0**) → 0.8 (**0**) → 1.6 (**1**) → 1.2 (**1**) … repeats → **0.0100110011…₂**

> [!tip] Exam tip from the lecturer
> For a repeating fraction, **write until the cycle repeats, then add "…"**. You won't be asked to write out all 32/64 bits.

## 3. Floating point & IEEE 754 `[10:17]`
- **FLOPS** = floating-point operations per second, a historic performance measure for scientific computing (gigaflops, petaflops).
- **Standard form has four parts:** **sign × mantissa × base^exponent**.
  - **Sign:** 1 bit.
  - **Mantissa:** the significant digits. **In floating point it's always an integer.**
  - **Base:** usually fixed (2 in computers, 10 for humans). Computers still need to *present* base 10 to users.
  - **Exponent:** an integer that **shifts ("floats") the radix point**.
- Each part has a **fixed number of bits**, which limits both the **range** and the **granularity**.

**Example (π):** round or truncate 3.14159 to a set number of significant digits, then move the point 5 places right to make an integer mantissa: **314159 × 10⁻⁵**.

- **IEEE** = Institute of Electrical and Electronics Engineers. It publishes **standards**: fixed, agreed ways of doing something so different groups' systems can communicate.
- **IEEE 754:** a 32-bit layout of **sign | exponent | fraction**. The order and lengths are arbitrary, but *everyone agrees* on them.
- **Double precision** (64-bit) = **double** in programming languages. It has twice the precision of `float`, so don't use it for small or imprecise values.
- **Scientific notation:** keep **one digit to the left** of the point (mantissa between 0 and 10), e.g. 1.2345 × 10⁴, which computers print as **1.2345E+4** (old character sets couldn't do superscripts).
- History: precise calculation was the *first* job of stored-program computers. **Klára von Neumann** developed calculations for Los Alamos on one of the earliest computers.

## 4. Text `[22:35]`
**Key idea: a lookup table.** Give each character a number, store that number in binary, and use a **fixed length** so no separators are needed.
- Complications: many languages, accents and diacritics, other symbols, and different text directions (Arabic and Hebrew run right to left).

| Standard | Bits | Notes |
|---|---|---|
| **ASCII** (American Standard Code for Information Interchange) | **7-bit (128 chars)**, later extended to 8-bit | Roman letters, digits, symbols, **control characters**. **No £ sign**: "#" was the US "pound sign" |
| ISO character sets | 8-bit | International Standards Organisation |
| **Unicode** (UTF-8 / UTF-16 / UTF-32) | 8/16/32 | Today's standard. 150+ modern and historic scripts (Latin, Cyrillic, Devanagari, CJK ideographs, hieroglyphs), **plus emoji**. **The first 256 characters match extended ASCII**, so it's backwards compatible |

- **Control characters** are non-printing: **LF** (line feed = new line, from line printers), **ACK** (acknowledgement, for quick communication).
- ASCII can't write **Welsh** (missing diacritics).
- Unicode code points are written like **U+1F300** (an emoji).
- "#" is a **hash symbol**. A *hashtag* is a tag that uses one.

## 5. Colour `[30:42]`
- Colour is the brain's interpretation of **wavelengths of light** (longer = redder, shorter = bluer). Wavelengths are awkward to store (big numbers, logarithmic spread), so we use discrete models instead.
- **RGB (additive, mixing light):** the intensity of red, green and blue. **8 bits each, 0–255 → 24-bit ≈ 16.7 million colours**. Humans perceive about **10 million**, so that's plenty.
  - **RGBA:** **A = alpha = transparency**, useful in 3D modelling for translucency, lighting and shadows.
  - Often written in **hex** with a # (CSS): RGB(150, 75, 0) brown = **#964B00**.
- **CMY(K) (subtractive, mixing pigments):** cyan, magenta, yellow (+ black). Used in **printing**; newspapers print colour check squares in the margin.
- **HSV:** **Hue** (position on the colour wheel), **Saturation** (how vivid), **Value** (light/dark).
- **More bits ≠ new colours.** More bits give **finer divisions** between colours.

## 6. Images `[37:00]`
- A **pixel** (picture element) is, strictly, a **dimensionless point**. Colloquially it also means "spread pixels" and **display elements** (the dots of light on a screen).
- **Resolution** = the number of pixels: a device's capacity to *resolve* an image.

### Raster graphics `[40:56]`
An image is a **2-D grid of pixel colours**. Formats: **BMP** (raw bitmap), compressed **GIF, PNG, JPEG**.
| Image | Bits per pixel |
|---|---|
| Pure black & white | **1 bit** (on/off) → a **bitmap** |
| Greyscale | **1 byte** (0 = black … 255 = white) |
| Colour | **24 bits / 3 bytes** RGB |

> [!example] Size calculation `[43:02]`
> 800 × 600 = **480,000 pixels** × 3 bytes = **1,440,000 bytes ≈ 1.37 MB** uncompressed.
> The actual JPEG of Megan's cat was only **32,207 bytes**, thanks to **compression**.

**JPEG** (Joint Photographic Experts Group): **lossy compression**. It approximates areas of similar colour instead of storing every pixel. It uses a **Fourier transform**: find the frequency components and **discard high-frequency detail** (rapid change) the eye can't see. Enlarge the image and you see **compression artefacts**. Cameras shoot **RAW** (about a bitmap) and you choose the quality when exporting.

### Vector graphics `[41:00]`
- **Describe the objects** (e.g. a circle with radius, centre and colour) and **render** them for display.
- **Scaling = changing a property** (the radius), so there's **no loss of quality**.
- Format: **SVG**. Good for **simple images and UI elements**, poor for natural photographs.

| | Raster | Vector |
|---|---|---|
| Stores | every pixel's colour | shapes and their properties |
| Scaling | distorts / pixelates | lossless |
| Best for | photographs | logos, icons, UI |
| Formats | BMP, GIF, PNG, JPEG | SVG |

## Quick self-test
1. 10.0101₂ in decimal? → **2.3125**
2. 3.625₁₀ in binary? → **11.101**
3. What are the four parts of floating-point form? → **Sign, mantissa, base, exponent**
4. What's the difference between float and double? → **32-bit vs 64-bit (double precision)**
5. How many characters are in original ASCII? → **128 (7-bit)**. What's missing for UK users? → **£**
6. How is Unicode related to ASCII? → **Its first 256 characters are extended ASCII.**
7. How many colours does 24-bit RGB give? → **~16.7 million**. What is "A" in RGBA? → **Alpha (transparency)**
8. Uncompressed size of an 800×600 24-bit image? → **1,440,000 bytes (~1.37 MB)**
9. Why do vector images scale without loss? → **You change a property instead of resampling pixels.**
