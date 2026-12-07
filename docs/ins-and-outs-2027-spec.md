# 2027 Ins & Outs 9:16 Card & Jan-19 Friction Specification

Reference architecture behind [TraitCard's 2027 Ins & Outs Maker](https://traitcard.com/2027-ins-and-outs-maker/).

## 1. Editorial 1080×1920 (`9:16`) Canvas Spec

- **Canvas Dimensions**: Fixed `1080 × 1920 px` vertical format optimized for Instagram Stories, Pinterest pins, phone wallpapers, and iMessage/WhatsApp sharing.
- **Zero-Upload Local Rendering**: Rendered client-side via HTML5 Canvas (`image/png`) with Web Share API (`navigator.share({ files })` when supported) and direct PNG fallback download.
- **4 Editorial Skins**:
  - `notes`: Warm cream memo sheet with faint ruled lines, top translucent tape accents, and rounded containers.
  - `swiss`: Bold high-contrast modernist poster grid with vermilion block headers (`#E8452C` / `#111111`).
  - `receipt`: Monospaced thermal paper aesthetic with sawtooth top/bottom edges and dashed totals.
  - `grid`: `1px` architectural drafting cells (`48px` / `96px` sub-grid) with corner registration crosshairs.
- **Dynamic Layout Fit**: Iterates body font size from `35px`/`31px` down to `18px` with dynamic line wrapping and organic hand-drawn strikethrough curves on `OUT` items so 1–8 items per column never overflow.

## 2. Subtraction-First Behavioral Model (Beating the Jan 19 Dip)

New Year lists commonly stall around Day 18–21 when work routines resume and users stack new `IN` goals without adding physical friction to old `OUT` loops:

1. **Subtraction First**: Identify the top 2 `OUT` habits with highest evening/tired-weekday relapse pull.
2. **20-Second Environmental Friction**: Redesign default rooms (hallway phone charging, muted group threads) rather than relying on late-night willpower.
3. **10-Minute Minimum Floor**: Shrink the #1 `IN` anchor to a rainy-day minimum so messy Wednesdays do not collapse into streak abandonment.
