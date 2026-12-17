![Karasawa — contour map of the 24 left-hand keycaps.](karasawa.png)

[日本語で読む](README.ja.md) · [3D preview](https://kecbigmt.github.io/karasawa/preview.html) · [STL files](stl/) · [CC BY-NC 4.0](LICENSE)

# Karasawa

**[v0.1.0](https://github.com/kecbigmt/karasawa/releases/tag/v0.1.0)** · Pre-release · [Download ZIP](https://github.com/kecbigmt/karasawa/releases/download/v0.1.0/karasawa-v0.1.0.zip)

Karasawa is a low-profile keycap set designed for column-staggered layouts.

Our goal was to find the shape that best follows the natural movement of your fingers. The key tops rise where your fingers reach forward or curl back, and the inner edges dip where you slide between columns.

**Prototype designed for compatibility with Cornix LP.**

## Profiles

Each row puts the high point of the keycap in a different place along the path of your finger.

![Side profiles and center heights of the four Spread caps. Normal measures 5.00 mm, Tilted 5.68 mm, Thumb 5.93 mm and Crest 7.13 mm.](shapes.png)

| Profile | Position | Front-to-back shape |
|---|---|---|
| Normal | Home row | Nearly level along the center. F and J use Normal Homing, which adds a raised bar. |
| Tilted | Top and bottom letter rows | The slope gets steeper away from the home row. Rotate the bottom row 180°. |
| Thumb | Thumb keys | Starts lower than Tilted and rises at a nearly constant slope from the middle to the back. |
| Crest | Bottom modifiers and arrow keys | A ridge just before the back edge lets you press the key without using your fingertips or moving your hand out of its home position. |

## Variants

The variant determines which side edges stay raised. Where one finger covers two columns, only the outer edges rise.

![Normal caps and their cross sections. Spread has two raised edges. Verso has a raised left edge and Recto a raised right edge, so their flat sides meet in the middle.](variants.png)

**Spread** has two raised edges and forms a hollow of its own. **Verso** keeps the left edge, **Recto** the right. Place them like facing pages in a book, Verso on the left and Recto on the right, so the low edges face each other.

## Example layout

![Left half with Tilted on the top and bottom letter rows, Normal on the home row except for Normal Homing on F, Crest on the modifiers and Thumb on the three thumb keys.](left-half.png)

**Use the color to find the profile and the text under each key to find the variant.** For example, the yellow F takes [NormalHomingVerso.stl](stl/NormalHomingVerso.stl). Its neighbor G takes [NormalRecto.stl](stl/NormalRecto.stl). Colors and labels are guides only. The caps are blank.

Open the [3D preview](https://kecbigmt.github.io/karasawa/preview.html) in your browser. Drag to rotate the left half or turn on contours to follow the ridges across rows.

## Files and printing

We recommend **Fast** for everyday use. Both finishes feel about the same under your fingers. Choose **Fine** if you want to minimize visible layer lines for a cleaner finish.

| Project | Fast (0.08 mm) | Fine (0.06 mm) |
|---|---|---|
| FirstPair (F and G) | [54 min · 2.49 g](FirstPair-fast.3mf) | [1 h 20 min · 2.51 g](FirstPair-fine.3mf) |
| Karasawa (all 48 caps) | [24 h 18 min · 73.74 g](Karasawa-fast.3mf) | [35 h 27 min · 74.33 g](Karasawa-fine.3mf) |

Karasawa includes **eight plates of six caps each**. Print one plate at a time. Each takes about 2 h 55 min to 3 h 19 min on Fast or 4 h 16 min to 4 h 49 min on Fine.

| Left | Right | Plate |
|---|---|---|
| 01 | 05 | Index |
| 02 | 06 | Middle and Ring |
| 03 | 07 | Pinky |
| 04 | 08 | Crest and Thumb |

For smaller layouts, delete unneeded keys from the object list in Bambu Studio before slicing. Each object includes its position and part name. If you already printed FirstPair, remove `F - NormalHomingVerso` and `G - NormalRecto` from plate 01 to print just the other four caps.

Time and material estimates come from Bambu Studio 02.09.02.65. Traditional timelapse is unsupported.

Karasawa is still a prototype. Print results and switch fit may vary depending on your printer, material, and settings. We recommend printing FirstPair before committing to a full set.

### Example print setup

I used the following setup and settings to print the prototypes. If you use a different printer or filament, treat these settings as a starting point and adjust them for your setup.

| Item | Used for prototyping |
|---|---|
| Printer | Bambu Lab A1 |
| Nozzle diameter | 0.2 mm |
| Filament | Bambu Lab PLA Matte |
| Build plate | Bambu Cool Plate SuperTack |

### Example print settings

| Setting | Fast | Fine |
|---|---:|---:|
| Layer height | 0.08 mm | 0.06 mm |
| Outer wall speed | 30 mm/s | 20 mm/s |
| Outer brim width | 5 mm | 8 mm |
| Supports | Automatic tree | Automatic tree |

For other printers, import the [STLs](stl/) in millimeters, keep their **45° print orientation** and enable tree supports. The `_rot90` suffix in FirstPair refers to rotation on the print bed.

All caps have an 18 mm square base and a 1.28 mm cross slot. Print angle affects fit. Never force a tight stem.

### Parts and mounting for all 48 keys

**Rotate only the bottom letter row by 180°** so the high edge faces you. The table lists the parts before rotation. For example, V uses the same TiltedRecto as T, so its raised edge ends up on the left. Face the F and J bars toward you and the raised ends of Thumb and Crest away from you.

| STL | Left | Right | Total |
|---|---|---|---:|
| [NormalSpread](stl/NormalSpread.stl) | S, D | K, L | 4 |
| [NormalVerso](stl/NormalVerso.stl) | Caps | H, Pipe | 3 |
| [NormalRecto](stl/NormalRecto.stl) | A, G | Enter | 3 |
| [NormalHomingVerso](stl/NormalHomingVerso.stl) | F | — | 1 |
| [NormalHomingRecto](stl/NormalHomingRecto.stl) | — | J | 1 |
| [TiltedSpread](stl/TiltedSpread.stl) | W, E, X, C | I, O, Comma, Dot | 8 |
| [TiltedVerso](stl/TiltedVerso.stl) | Tab, R, Z, B | Y, P, M, Slash | 8 |
| [TiltedRecto](stl/TiltedRecto.stl) | Q, T, Shift, V | U, Back, N, ↑ | 8 |
| [ThumbSpread](stl/ThumbSpread.stl) | 3 thumbs | 3 thumbs | 6 |
| [CrestSpread](stl/CrestSpread.stl) | Alt | ← | 2 |
| [CrestVerso](stl/CrestVerso.stl) | Ctrl | ↓ | 2 |
| [CrestRecto](stl/CrestRecto.stl) | Win | → | 2 |

## Feedback

If you print a set, please share your printer, nozzle, filament and stem fit in GitHub Issues. Which keys felt easiest to reach? Where did your finger catch an edge?

## License

Karasawa © 2026 [kecy](https://github.com/kecbigmt). The models and preview are available under [CC BY-NC 4.0](LICENSE). Credit the creator, link to the source and license, and indicate any changes. You may order prints for personal use from a print service.
