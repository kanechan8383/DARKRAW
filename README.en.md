<p align="center">
  <a href="README.md">简体中文</a> ·
  <b>English</b>
</p>

<div align="center">

# DARKRAW

**Built from a photographer's point of view — AI enhancement, RAW editing, liquify, skin retouch and color grading in one window**

*Fast RAW editing · AI denoise / sharpen / upscale · Liquify · Skin retouch · Color grading — built in pure Rust*

![Version](https://img.shields.io/badge/version-0.8.8-4b8bf5)
![Platform](https://img.shields.io/badge/platform-Windows%20x64%20%7C%20macOS%20(Apple%20Silicon)-lightgrey)
![Rust](https://img.shields.io/badge/built%20with-Rust-orange)

[Download latest](../../releases/latest) · [Report an issue](../../issues)

</div>

---

## What is this

DARKRAW is a desktop RAW processing application developed independently by a photographer. The problem it solves is very specific: **retouching a single portrait RAW usually means bouncing between three or four applications** — one to decode and grade, one to liquify, one to retouch skin, then back to the first one for another grading pass. DARKRAW folds all of these steps into one workflow, so you can open a file and finish the whole job in a single window.

The 0.8 series brings AI into that workflow: a unified AI panel handles denoise, sharpen and upscale; portrait detection has been rebuilt around calibratable landmarks; face-shape, skin-tone and skin-retouch presets all write to underlying parameters you can keep tuning; and on the lighting side, Backlight, Face Light and Soft Focus have also been rebuilt, along with Color Clone, which learns a palette from a reference photo.

Speed is the first priority: multi-core scheduling and the graphics pipeline are tuned for real retouching workloads, and on most hardware they will saturate the available compute, keeping color grading and liquify feedback as close to real time as possible.

> From 0.1 to 0.8.8, the entire project has been developed by me alone.

## What's new in 0.8.8

0.8.8 "Dark Gold" rebuilds the visual language, moves AI sharpen and AI super resolution to the Nomos8kSC and MoSR model pair, and adds limb and waist keypoints with manual correction to portrait detection. This release focuses on stability and detail fixes.

### 1. Rebuilt interface: "Dark Gold"

Every icon and control has been redrawn: a deep black base with restrained gold highlights, less decoration and stronger hierarchy; tool panels, comparison view and filmstrip are re-arranged so attention stays on the image. The new color system pairs a dark base with restrained gold accents; the comparison workflow uses side-by-side original and result views; the color panel groups the shadows / midtones / highlights wheels and sliders in one place; a bottom filmstrip makes culling faster.

<img src="docs/screenshots/0.8.8/01-dark-gold-ui.jpg" alt="Dark Gold interface and color panel" width="100%">

### 2. Limb and waist detection and correction

Portrait detection now covers the whole body: limbs and waist gain keypoint detection and manual correction, so local adjustments stay reliable in seated, crossed-leg and arm-occluded poses. Yellow control boxes and anchors show the detected regions; if automatic detection is off the mark, drag the anchors or use the correction brush; face, skin and body each form their own group with independent parameters.

<img src="docs/screenshots/0.8.8/02-body-mask.jpg" alt="Portrait detection with limb and waist anchor correction" width="100%">

### 3. AI sharpen updated: Nomos8kSC and MoSR

Sharpen moves to the Nomos8kSC and MoSR model pair. Compared with classic sharpening, the new models separate subject detail from skin so clarity rises while noise and halos stay suppressed: detail enhancement and edge sharpening are separate, with independent Detail and Strength sliders; smart subject detection prioritizes features and contours so skin is not over-sharpened; after upscaling, sharpen strength is matched automatically.

<img src="docs/screenshots/0.8.8/03-ai-sharpen.jpg" alt="AI sharpen detail and strength panel" width="100%">

### 4. AI super resolution upgraded: Nomos8kSC and MoSR

AI super resolution switches to a new model pair: Nomos8kSC rebuilds high-frequency detail and edges while MoSR focuses on texture transitions and coherence. Choose between Nomos8kSC ×4 and Nomos2 HQ Mod4 ×4 (high precision) as needed, with 2x / 3x / 4x scales; GPU-accelerated inference makes 4x preview and generation noticeably faster, and complex textures such as hair, fabric and leaf veins no longer smear.

<img src="docs/screenshots/0.8.8/04-ai-superres.jpg" alt="AI super resolution Nomos8kSC / MoSR model selection" width="100%">

## What's new across 0.8 (0.8.0 → 0.8.6)

| Update | Description |
| --- | --- |
| **Makeup and eye detail** (0.8.6) | 12 makeup categories with 10+ theme looks, 8 lip shades and 8 pupil tones, four studio catchlight presets, rebuilt natural catchlight, mask feathering and manual liquify brushes |
| **Unified AI panel** | Denoise, sharpen and upscale live in one panel, each with its own toggle and instant preview |
| **AI upscaling** | Real-ESRGAN x4plus and BSRGAN built in, 2× / 3× / 4×; tiled inference caps VRAM peaks, and results are written as 16-bit TIFF linear copies and auto-stacked |
| **Portrait detection rebuilt** | YuNet face detection, a 458-point mesh quantized to 68 landmarks plus 3 hairline points; landmarks can be dragged to calibrate, and multi-person shots get per-person Face n / Body n targets |
| **Skin tone presets** | 9 swatches map to four underlying channels — Bright, Whiten, Warmth and Tint — so you can keep tuning with sliders; "extend to body" spreads the same values from face to skin |
| **Face shape presets** | 8 presets write 7 contour parameters and 13 feature-ratio parameters at once, complementing automatic face liquify |
| **GPU neural operators** | Expanded convolution, activation, normalization and other operators so AI denoise runs mainly on the GPU backend, with automatic fallback to CPU when no device is available |
| **Backlight rebuilt** (0.8.0) | Subject, hair and background bloom handled in separate layers, plus face light and group-shot support |
| **Soft Focus** (0.8.0) | Softens highlights only — shadows and midtones stay untouched |
| **Color Clone** (0.8.0) | Learns a palette from any reference photo, 9 nameable slots, palette learned before exposure adjustments |

## Changelog

### v0.8.8

**New**
- Nomos8kSC ×4 / MoSR super-resolution models with 2x, 3x and 4x upscaling
- Nomos8kSC ×4 / MoSR sharpen models with independent Detail and Strength parameters
- Limb and waist keypoints for portrait detection, with manual anchor correction
- "Dark Gold" theme with redesigned icons and control states

**Improved**
- Comparison view and filmstrip re-arranged for faster switching
- Color panel regrouped into shadows / midtones / highlights
- GPU inference scheduling optimized, shortening wait times for large images
- Tool panel indentation and scrolling tuned

**Fixed**
- Fixed portrait region misalignment in complex poses
- Fixed preview thumbnail refresh lag at high magnification
- Fixed sharpen preview and export mismatch on some machines
- Fixed low contrast on some sliders in the dark theme

### v0.8.6

1. New theme makeup: the Makeup panel is split into 12 categories — Theme Makeup, Brows, Eyeshadow, Eyeliner, Lashes, Circle Lenses, Aegyo Sal, Blush, Lipstick, Contour, Pupil Color and Lip Color — with 10+ built-in looks and a new Makeup Amount slider in Quick Edit.
2. New lip color: 8 shades — Classic Red, Milk Tea, Bean Paste, Rose, Coral Orange, Maple, Rotten Tomato and Cherry — applied in one click while preserving lip texture.
3. New pupil color: 8 tones — Misty Blue, Mocha, Tipsy Green, Amber, Rose Pink, Smoky Violet, Teal and Wine — combinable with theme makeup.
4. Studio catchlight adds four presets; amount, size, position and rotation remain adjustable.
5. Natural catchlight rebuilt for a more believable eye highlight.
6. Masks gain Feather and Feather Edge controls for smoother transitions.
7. New manual liquify: Push, Pinch, Bloat, Twirl and Restore brushes with size, feather and strength, plus undo and reset.

### v0.8.5

1. A new unified AI panel that adds three AI capabilities: denoise, sharpen and upscale.
2. AI upscaling ships two super-resolution models, Real-ESRGAN x4plus and BSRGAN, making full use of GPU compute. It supports 2×, 3× and 4× scales; inference uses tiling to cap VRAM peaks, with safeguards on the longest edge and total pixel count. Output is a 16-bit TIFF linear copy written next to the original and automatically stacked.
3. Portrait and face detection rebuilt: face detection uses YuNet, and the 3D mesh is the 458-point model quantized to 68 landmarks plus 3 hairline points. Landmarks can be dragged to calibrate — feature points act as fixed anchors while the rest move elastically, so a single point cannot drag the face out of shape. In multi-person scenes each person gets its own editing target (Face n / Body n) with independently stored parameters; full-body segmentation uses a model-generated mask combined with pose landmarks, providing accurate geometric constraints for liquify and body shaping.
4. The 9 skin-tone swatches are not stacked color layers — they map to four underlying channels: Bright, Whiten, Warmth and Tint. Clicking a swatch writes those four values, so you can keep fine-tuning with the sliders without losing freedom. "Extend to body" uses the body mask to spread the same skin-tone values from the face to the skin.
5. The 8 face-shape presets (Custom, Classic, Youthful, Sharp, Boyish, Round, Long, Square) are essentially parameter combinations: each writes 7 contour parameters (face width, jawline, masseter, chin, chin shape, upper-face width, forehead height) and 13 feature-ratio parameters, making quick adjustments easy and complementing automatic face liquify.
6. Expanded GPU neural operators (convolution, activation, normalization and more) so AI denoise inference runs mainly on the GPU backend, lowering CPU usage and end-to-end latency. Device selection is automatic, falling back to CPU when no device is available, with both backends sharing one pipeline.
7. Rebuilt the system settings panel, organizing scattered options by category.
8. Rebuilt the interface animations and the launch splash for a smoother experience.

### v0.8.0

- Backlight fully rebuilt: subject, hair and background bloom in separate layers, face light added, group shots supported
- New Soft Focus: softens highlights only, leaving shadows and midtones untouched
- New Color Clone: learns a palette from any reference photo, with 9 custom slots
- Batch runs in an exclusive mode with a progress card, per-photo automation strength
- New splash screen, two-column export dialog, "show original" button, cleanup of deleted files when refreshing a folder

## Screenshots

### AI and image quality

#### Unified AI panel

<img src="docs/screenshots/0.8.5/01-ai-panel.jpg" alt="Unified AI panel" width="100%">

AI denoise, AI sharpen and AI upscale share one panel and toggle independently. Upscale offers 2×, 3× and 4×, with tiled inference and pixel safeguards in the same panel; output is a 16-bit TIFF linear copy.

### Portrait and face

#### Landmark-accurate face calibration

<img src="docs/screenshots/0.8.5/02-face-landmark-calibration.jpg" alt="Landmark-accurate face calibration" width="100%">

Detection produces 68 landmarks plus 3 hairline points; the landmarks can be dragged directly to calibrate. Feature points stay fixed as anchors while the rest move elastically, so a single point cannot distort the face.

#### Detailed face liquify

<img src="docs/screenshots/0.8.5/03-face-liquify-detail.jpg" alt="Detailed face liquify" width="100%">

Face shape and features are split into individual sliders — face width, jawline, masseter, chin, eyes, nose and lips — with the original and result side by side.

#### Face shape presets

<img src="docs/screenshots/0.8.5/04-face-shape-presets.jpg" alt="Face shape presets" width="100%">

8 presets: Custom, Classic, Youthful, Sharp, Boyish, Round, Long and Square — click to apply.

#### Quick slimming with face shape presets

<img src="docs/screenshots/0.8.5/05-face-shape-slim.jpg" alt="Quick slimming with face shape presets" width="100%">

A preset writes 7 contour parameters and 13 feature-ratio parameters at once; the amount slider scales the whole combination, and every value stays editable afterwards.

#### Skin tone

<img src="docs/screenshots/0.8.5/06-skin-tone.jpg" alt="Skin tone" width="100%">

9 swatches map to four underlying channels — Bright, Whiten, Warmth and Tint — and remain adjustable with sliders. Turn on "extend to body" to spread the same values across the skin.

#### Extended body skin retouch

<img src="docs/screenshots/0.8.5/07-body-skin-retouch.jpg" alt="Extended body skin retouch" width="100%">

The body mask extends retouch and skin tone from the face to shoulders, neck and arms, sharing one set of parameters.

#### Automatic skin retouch

<img src="docs/screenshots/0.8.5/08-auto-skin-retouch.jpg" alt="Automatic skin retouch" width="100%">

The quick-edit panel offers single-slider smart enhance, auto skin retouch and auto body shaping to set the overall direction before detailed work.

#### Skin retouch presets

<img src="docs/screenshots/0.8.5/09-skin-presets.jpg" alt="Skin retouch presets" width="100%">

Bundled presets for wedding, children, poster, men's business and ID portraits; switching presets keeps texture, gloss and other fine controls available.

#### New catchlight controls

<img src="docs/screenshots/0.8.5/10-catchlight-adjust.jpg" alt="New catchlight controls" width="100%">

Catchlights come in natural, cinematic and ring-light forms, alongside feature sharpening, eye-area sharpening, eye brightness and pupil density.

### Body and pose

#### Body detection (seated)

<img src="docs/screenshots/0.8.5/11-body-detection-1.jpg" alt="Body detection (seated)" width="100%">

Pose landmarks cover shoulders, elbows, wrists, hips, knees and ankles; even crossed legs in a seated pose are located separately, and hand, waist and leg parameters stay independent.

#### Body detection (arm raised)

<img src="docs/screenshots/0.8.5/12-body-detection-2.jpg" alt="Body detection (arm raised)" width="100%">

Poses with an arm above the head are recognized just as reliably, providing geometric constraints for liquify and body shaping.

#### Body detection (walking)

<img src="docs/screenshots/0.8.5/13-body-detection-3.jpg" alt="Body detection (walking)" width="100%">

Even a wide walking stride follows the leg contour, with the segmentation mask and landmarks jointly constraining the deformation.

### Light

#### Rebuilt backlight

<img src="docs/screenshots/0.8.5/14-backlight.jpg" alt="Rebuilt backlight" width="100%">

Backlight treats subject, hair and background bloom separately: with Side Backlight selected in the Lighting Assistant, rim-light strength and range, hair light, backlight glow, ambient warmth and face-light blend can each be tuned.

#### Face light

<img src="docs/screenshots/0.8.5/15-face-light.jpg" alt="Face light" width="100%">

The Lighting Assistant offers five lighting types — none, side backlight, face light, Rembrandt and butterfly. With face light selected, light strength, shadow fill, light brightness, color temperature and range are each adjustable, rebuilding facial depth in seconds.

#### Soft Focus

<img src="docs/screenshots/0.8.5/16-soft-focus.jpg" alt="Soft Focus" width="100%">

Soft Focus acts on highlights only, leaving shadows and midtones intact; combined with grain and vignette it produces a soft film look quickly.

### Color

#### Full Fujifilm digital color presets

<img src="docs/screenshots/0.8.5/17-fujifilm-presets.jpg" alt="Full Fujifilm digital color presets" width="100%">

The presets include the full Fujifilm digital film and film-simulation set, previewable in the list, with the original and result side by side.

#### Adjustable preset detail and grain

<img src="docs/screenshots/0.8.5/18-preset-grain.jpg" alt="Adjustable preset detail and grain" width="100%">

Presets are not a black box: grain size, grain roughness, clarity and curves all remain adjustable after applying.

#### Color Clone

<img src="docs/screenshots/0.8.5/19-color-clone.jpg" alt="Color Clone" width="100%">

Learn a palette from any reference photo into 9 nameable slots; clone strength, luminance retention and shadow/midtone/highlight weights are adjustable, with skin protection.

### Core workflow

#### HSL and color grading

<img src="docs/screenshots/0.8.5/20-hsl-grading.jpg" alt="HSL and color grading" width="100%">

HSL adjusts hue, saturation and luminance per hue channel, with an eyedropper for targeted edits; color grading offers three independent wheels for shadows, midtones and highlights.

#### Quick edit

<img src="docs/screenshots/0.8.5/21-quick-edit.jpg" alt="Quick edit" width="100%">

Quick edit puts smart enhance, auto skin retouch and auto body shaping at the top of the panel — set the overall look first, then refine in each panel, with the histogram and curve always visible.

#### High-precision masks

<img src="docs/screenshots/0.8.5/22-high-precision-mask.jpg" alt="High-precision masks" width="100%">

Masks cover subject, sky, background and brush, plus linear, radial, luminance and color shapes; colored overlays and pins confirm coverage, with adjustable opacity.

## Key features

### AI processing
- Unified AI panel for denoise, sharpen and upscale
- AI denoise runs mainly on the GPU backend, with automatic device detection and CPU fallback
- AI super resolution uses the Nomos8kSC ×4 and Nomos2 HQ Mod4 ×4 (high precision) models, with 2x / 3x / 4x scales
- AI sharpen uses the Nomos8kSC ×4 / MoSR models with independent Detail and Strength sliders, matched automatically after upscaling
- Upscaled results are written as 16-bit TIFF linear copies next to the original and auto-stacked

### RAW editing
- Reads camera RAW files directly, with fast decoding and preview
- Exposure, contrast, highlight/shadow, white balance and other basic adjustments apply in real time
- Non-destructive editing workflow, reversible at any time

### Portrait and liquify
- **Landmark calibration**: 68 landmarks plus 3 hairline points, draggable; feature points anchor while the rest move elastically
- **Multi-person editing**: per-person Face n / Body n targets with independently stored parameters
- **Body detection**: limb and waist keypoints with manual anchor correction for accurate regional adjustments in complex poses
- **Liquify**: push, pull, bloat and pinch brushes stay responsive at high resolution

### Skin retouch and tone
- Smart retouching that preserves skin texture and avoids the "plastic" look
- Three-level blemish handling with independent texture, gloss and evenness controls
- 9 skin-tone swatches write to four underlying channels — bright, whiten, warmth, tint — and stay adjustable
- "Extend to body" uses the body mask to spread face parameters across the skin
- Bundled presets for wedding, poster, children, men's business and ID portraits

### Face shape and features
- 8 presets: Custom, Classic, Youthful, Sharp, Boyish, Round, Long, Square
- Each preset writes 7 contour and 13 feature-ratio parameters, scaled by an amount slider
- Face liquify and feature refinement are adjustable item by item, with original/result comparison
- Dedicated eye group: red-eye removal, eye color, pupil density, lashes and double eyelid

### Makeup and eyes
- 12 makeup categories: theme makeup, brows, eyeshadow, eyeliner, lashes, circle lenses, aegyo sal, blush, lipstick, contour, pupil color, lip color
- 10+ theme makeup looks, with a Makeup Amount slider in Quick Edit
- 8 lip shades and 8 pupil tones that preserve texture and eye highlights
- **Studio catchlight**: four presets with amount, size, position and rotation
- **Natural catchlight**: a more believable highlight, even in close-up
- **Liquify**: automatic face liquify plus manual brushes (push / pinch / bloat / twirl / restore)

### Color grading and presets
- Full Fujifilm digital film and film-simulation looks, still adjustable after applying
- Grain size, grain roughness, clarity and curves remain editable
- **Color Clone**: learn a palette from a reference photo, 9 nameable slots, skin protection
- **HSL**: hue, saturation and luminance for each hue channel, with an eyedropper
- **Color grading**: three independent wheels for shadows, midtones and highlights

### Light
- **Backlight rebuilt**: subject, hair and background bloom in separate layers, face light and glow independently adjustable
- **Lighting Assistant**: five patterns — none, side backlight, face light, Rembrandt, butterfly — with strength, rim light, hair light and ambient warmth
- **Soft Focus**: softens highlights only, leaving shadows and midtones untouched

### Masks
- Smart masks: subject, sky, background, plus freehand brush
- Shape masks: linear, radial, luminance, color
- Colored overlay display and pins to confirm mask coverage, with adjustable opacity

### Batch
- Exclusive run mode with a centered progress card; cancel a single item or all of them
- Per-photo automation strength, so photos never interfere with each other

## Download and installation

<table>
<tr>
<td>

**Baidu Netdisk (recommended)**: [DARKRAW 0.8.8 download](https://pan.baidu.com/s/1xMPHRomFQYuohKH1HwP_pw?pwd=jiet), code: `jiet`

- `DARKRAW-0.8.8-macOS-arm64.zip` (macOS Apple Silicon)
- `DARKRAW-0.8.8-win-x64.zip` (Windows x64)

**GitHub Releases**: [v0.8.8 assets](../../releases/tag/v0.8.8) (GitHub access required)

</td>
</tr>
</table>

### Windows (x64)

1. Download `DARKRAW-0.8.8-win-x64.zip`
2. Extract it to any folder (a non-system drive is recommended)
3. Double-click `DARKRAW.exe` to run

Portable — no installation and no extra runtimes required. If SmartScreen blocks the first launch, choose "More info → Run anyway".

### macOS (Apple Silicon / M series)

> M-series chips only. Intel Macs are not supported yet.

1. Download and extract `DARKRAW-0.8.8-macOS-arm64.zip`
2. Drag DARKRAW into the Applications folder
3. If macOS blocks the first launch, go to System Settings → Privacy & Security, find the blocked DARKRAW entry and click "Open Anyway" once

<img src="docs/macos-open-anyway.jpg" alt="System Settings → Privacy & Security → Open Anyway" width="640">

## System requirements

- **Windows**: Windows 11 (64-bit); Windows 10 and earlier are not supported
- **macOS**: Apple Silicon (M1 / M2 / M3 / M4 / M5 series)
- **CPU**: Intel Core i5 10th gen (e.g. i5-10400) or AMD Ryzen 5 2600 and above
- **GPU**: 4GB of VRAM or more; for AI compute (AI denoise, AI sharpen and AI upscaling) a GTX 1060 6GB / RX 580 8GB or better is recommended
- **Graphics API**: DirectX 12 and Vulkan only, with Vulkan preferred
- **Memory**: 16GB or more recommended; 32GB for high-megapixel RAW files or 4× upscaling

> **A note on M1**: the AI modules (AI denoise, AI sharpen and AI upscaling) rely on GPU neural inference and run slowly on M1, so they are not recommended there. Regular RAW editing, liquify and skin retouch are unaffected. For AI features, an M2 or newer is recommended.

## Tech stack

- Built on **LightCraft** (a photo library and RAW development engine written in pure Rust)
- All logic implemented in **pure Rust**, with no heavyweight runtime dependencies
- Image and portrait capabilities are powered by **open-source models**
- Development tooling: **TRAE IDE**

## Built on LightCraft — thanks to open source

DARKRAW's foundation is built on **LightCraft** — a cleanly implemented, pure Rust photo library and RAW development engine (MIT OR Apache-2.0). Credit goes to its upstream author, and thanks to every open-source project and model this application uses and to the people behind them.

| Project / Model | Author / Source | Purpose | License |
| --- | --- | --- | --- |
| LightCraft | storytold (the upstream project this app is built on) | Base framework | MIT OR Apache-2.0 |
| egui · eframe · egui_extras | Emil Ernerfeldt and contributors | UI | MIT OR Apache-2.0 |
| wgpu | the gfx-rs community | GPU rendering and compute | MIT OR Apache-2.0 |
| rayon | the rayon-rs project | Data parallelism | MIT OR Apache-2.0 |
| Serde · serde_json | David Tolnay and contributors | Serialization | MIT OR Apache-2.0 |
| image · png · zune-jpeg · tiff | their respective authors | Image codecs | MIT OR Apache-2.0 |
| candle | Hugging Face | Tensor operations | MIT OR Apache-2.0 |
| YuNet | Shiqi Yu, via OpenCV Zoo | Face detection | MIT |
| PP-HumanSeg | Baidu PaddleSeg, exported by OpenCV Zoo | Portrait segmentation | Apache-2.0 |
| RawNIND UtNet2 | darktable-ai, trained on the RawNIND dataset | RAW denoising | GPL-3.0 |
| Real-ESRGAN x4plus | Xintao Wang et al. | AI upscaling | BSD-3-Clause |
| BSRGAN | Kai Zhang et al. | AI upscaling | Apache-2.0 |

> Copyright for each component belongs to its original authors and is distributed under its respective license. Full license texts ship with the release package.

## Feedback

If you run into a problem or have a feature suggestion, feel free to open an [issue](../../issues). Including a sample file (or comparable reproducible material), your system information and the steps you took will make it much faster to pin down.

## Notes

This project is developed and maintained independently by one person. The software is provided as is — please back up your original material; the exported file you save is the authoritative result.
