---
module: CS107
week: 2
lecture: 6
title: Data Representation
sources: [Lecture 6 slides (Canvas)]
tags: [CS107, CS107/week2, floating-point, ascii, unicode, images, sound, revision]
---

# L06 · Data Representation

> [!summary] In one minute
> Everything is stored as bits, so every representation is a **trade‑off between range, precision and size**. **Real numbers**: binary places after the radix point are ½, ¼, ⅛, …. Convert fractions by **repeatedly multiplying by 2** and reading the whole parts **top‑down**. **Floating point** = **sign × mantissa × base^exponent** (IEEE 754). **Text** maps characters to codes (**ASCII** 7‑bit, **Unicode** for everything). **Colour** is usually **RGB, 8 bits per channel** (hex #RRGGBB). **Images** are **raster** (pixels) or **vector** (shapes). **Sound** is **sampled** (CD: 44.1 kHz, 16‑bit, stereo).

**Module:** [[CS107 Overview]] · **Prev:** [[L04-05 Binary Arithmetic & Two's Complement]] · **Next:** [[L07-08 Encoding & Storage; Logic Gates & Tables]] · **Practice:** [[CS107 W02 Practice - Representation & Arithmetic]]

---

## 1. Finite data, infinite world
- The world is **continuous**, but n bits give only **2ⁿ** patterns (8 bits = 256 values, 24‑bit colour = 16.7M).
- Every representation chooses its **range** (how far values go) and **precision** (how finely they're divided).
- The test is **fitness for purpose**: too little detail is wrong, too much wastes storage and time. A CD isn't the real waveform, but nobody can hear the difference.
- A **bit** is the smallest unit of information.

## 2. Real numbers in binary
Positions right of the **radix point** are **2⁻¹ (½), 2⁻² (¼), 2⁻³ (⅛), 2⁻⁴ (1/16)…**

**Binary → decimal:** 10.0101₂ = 2 + 0 + 0 + ¼ + 0 + 1/16 = **2.3125₁₀**

**Decimal → binary:**
- **Whole part:** repeatedly ÷2, then read the remainders **bottom‑up**.
- **Fractional part:** repeatedly **×2**, take the whole part (0 or 1), keep the fraction, and read the whole parts **top‑down**. Stop when the fraction is 0 or you have enough precision.

Example: **3.625**
- 3 = 11₂
- 0.625×2 = **1**.25 → 0.25×2 = **0**.5 → 0.5×2 = **1**.0
- So 3.625 = **11.101₂**

Example: **0.3** never terminates: 0.0**1001**1001…₂. Some decimals **can't be stored exactly** in binary.

## 3. Floating point
**value = sign · mantissa · base^exponent**
- **Sign:** +1/−1, stored as 0/1 (1 bit).
- **Mantissa:** the significant digits (an integer).
- **Base:** fixed (2 in hardware), so it isn't stored.
- **Exponent:** shifts where the radix point "floats" (an integer).

Example: π ≈ 3.14159 = **+1 · 314159 · 10⁻⁵**

**IEEE 754** is the standard most processors follow. **Single precision (32‑bit)** = 1 sign bit + **8 exponent bits** + **23 mantissa (fraction) bits**. **Double precision (64‑bit)** = 1 + 11 + 52.

**Scientific notation** keeps the point right of the first digit: 12001.32708 = **1.200132708E+4**. Likewise 123.332 = 1.23332E+2 and 0.0034 = 3.4E−3.

## 4. Text
- Each character is assigned a **bit pattern**, and text is a sequence of them.
- **Complications:** many alphabets and symbols, accented variants (e, è, é, ë), and **direction** (Arabic and Hebrew are right‑to‑left).

| Standard | Year | Bits | Notes |
|---|---|---|---|
| **ASCII** | 1960s | **7** (128 chars), later extended to 8 | first **32 are control characters** (newline, tab, etc.). English only |
| EBCDIC | 1960s | 8 | IBM |
| ISO 8859‑1 (**Latin‑1**) | 1987 | 8 | Western European |
| **Unicode** | 1993– | 8/16/32 (**UTF‑8, UTF‑16, UTF‑32**) | ~144k characters, 154 scripts, emoji. **First 256 = extended ASCII** |

## 5. Colour
- **RGB:** intensity of **red, green, blue**, usually **8 bits each (0–255)**, so **24‑bit colour gives about 16.7M colours**. Humans see about 10M.
- (0,255,0) = green, (255,255,255) = white, (0,0,0) = black, (150,75,0) = brown = **#964B00** in hex.
- Other models: **HSV** (hue, saturation, value), **CMY**, and **CMYK** (printing).
- **Colour depth** = bits per colour. More bits means more colours.

## 6. Images
| Raster | Vector |
|---|---|
| A grid of **pixels**, each storing a colour | **Mathematically defined shapes** (lines, curves, fills) |
| Resizing gives **pixelation** | Scales cleanly |
| Large files | Often smaller, but **poor for photos** |
| BMP, GIF, PNG, **JPEG** | **SVG** |

- **Resolution** = number of pixels.
- **1‑bit (binary) image:** 1 bit per pixel, so an 8×8 image = 8 bytes.
- **Greyscale:** 1 byte per pixel (0 = black, 255 = white).
- **Colour:** 3 bytes per pixel (RGB).
- **Size calculation:** 800 × 600 = 480,000 pixels × 3 bytes = **1,440,000 bytes (about 1.37 MB)**. Doubling both sides gives **4×** the size.
- **JPEG** is a **lossy compression**: it averages colour over small areas because the eye blurs them anyway. It works in the frequency domain and drops the high‑frequency detail.

## 7. Sound
- Sound is air‑pressure change. A microphone membrane converts it to a signal, which is **sampled** at regular intervals (the **sampling frequency**).
- Humans hear up to about **20 kHz**. Common rates: AM radio about 11 kHz, **CD 44.1 kHz**, DVD 48 kHz, Blu‑ray 96 kHz.
- **Bit depth:** 16‑bit gives 65,536 levels per sample.
- **CD stereo size:** 2 bytes × 44,100 samples/s × 2 channels = **176,400 bytes/s, about 10 MB/min**.
- **MP3** compresses to about **1 MB/min** (about 1/10).

---

## ⚠️ Common mistakes
- Reading fractional bits **bottom‑up**. For fractions, read the whole parts **in the order produced** (top‑down).
- Assuming every decimal fraction has an exact binary form (0.1 and 0.3 don't).
- Forgetting the base isn't stored in floating point.
- Confusing **ASCII (7‑bit, 128)** with **extended ASCII (8‑bit, 256)**.
- Image size slips: forgetting to multiply by **bytes per pixel**, or mixing up bits and bytes.

## 🔗 Related
- [[L04-05 Binary Arithmetic & Two's Complement]]
- [[L07-08 Encoding & Storage; Logic Gates & Tables]]: encoding and compression in more depth
- [[L22-23 High Level Languages; Limits of Hardware]]: IEEE 754 errors (round‑off, underflow, cancellation)
- [[L28-29 Computer Networks; Building Web Pages]]: hex colours in CSS

---

## 🃏 Flashcards
#flashcards/CS107/data-representation

What are the place values right of the binary point?::½, ¼, ⅛, 1/16… (2⁻¹, 2⁻², 2⁻³, …)
How do you convert a decimal fraction to binary?::Repeatedly multiply by 2, take the whole part each time, and read them in order (top‑down)
0.625₁₀ in binary?::0.101₂
Floating point formula?::sign × mantissa × base^exponent
What's the mantissa?::The significant digits of the number
IEEE 754 single precision bit layout?::1 sign, 8 exponent, 23 mantissa bits (32 total)
How many characters does 7‑bit ASCII have?::128
What are the first 32 ASCII codes?::Control (non‑printing) characters such as newline and tab
Name three Unicode encodings::UTF‑8, UTF‑16, UTF‑32
24‑bit RGB gives how many colours?::2²⁴ ≈ 16.7 million
#FF0000 is what colour?::Red (255, 0, 0)
Raster vs vector?::Raster = grid of pixels (pixelates when scaled). Vector = maths‑defined shapes (scales cleanly)
Why does JPEG compression work?::Human vision blurs colour over small areas, so averaging nearby colours (dropping high‑frequency detail) isn't noticed
CD audio sample rate and bit depth?::44.1 kHz, 16‑bit, stereo
Uncompressed CD audio rate?::176,400 bytes/s, about 10 MB per minute

---

## ✍️ Self‑test
> [!question]- Q1. Convert 101.011₂ to decimal.
> 4 + 1 + ¼ + ⅛ = **5.375**

> [!question]- Q2. Convert 6.75₁₀ to binary.
> 6 = 110. Then 0.75×2 = 1.5 → **1**, 0.5×2 = 1.0 → **1**. So **110.11₂**

> [!question]- Q3. Convert 0.1₁₀ to binary (6 places). What do you notice?
> 0.1→0.2(0)→0.4(0)→0.8(0)→1.6(1)→1.2(1)→0.4(0), giving 0.000110… It **repeats forever**, so 0.1 can't be stored exactly.

> [!question]- Q4. Write 0.000456 in scientific notation, and as sign/mantissa/exponent with a 3‑digit mantissa (base 10).
> **4.56E−4**. Sign +1, mantissa 456, exponent −6.

> [!question]- Q5. How many bytes is an uncompressed 1920×1080 24‑bit image?
> 1920 × 1080 × 3 = **6,220,800 bytes** (about 5.9 MB)

> [!question]- Q6. How big is 3 minutes of uncompressed CD‑quality stereo audio?
> 176,400 × 180 = **31,752,000 bytes** (about 30 MB)

> [!question]- Q7. Give the hex code for RGB (0, 128, 255).
> **#0080FF**

> [!question]- Q8. Why would you use SVG for a logo but JPEG for a photo?
> A logo is simple shapes, so a vector scales cleanly and is small. A photo has continuous detail that vectors can't describe well, so a raster with lossy compression fits better.

> [!question]- Q9. Why isn't ASCII enough for a global app?
> It has only 128 (or 256) characters, covering English. It can't hold other scripts, many accents or emoji, so you need Unicode.

> [!question]- Q10. Which would you increase to make digital audio more faithful, and what's the cost?
> Increase the **sampling rate** and/or **bits per sample**. The cost is bigger files and more processing.
