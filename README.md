# ComfyUI-Speech-Bubble

[English](README.md) | [日本語 (README_JP.md)](README_JP.md)

---

A custom node for **[ComfyUI](https://github.com/comfyanonymous/ComfyUI)** that overlays comic/manga speech bubbles and text onto generated images.

> **This is a fork** of [miya805843/ComfyUI-Speech-Bubble](https://github.com/miya805843/ComfyUI-Speech-Bubble). See [Changes in this fork](#changes-in-this-fork) for what's different.

---

### Changes in this fork

- **Much faster bubble borders.** The border used to be grown with one large `MaxFilter` over the whole 2x-supersampled image, so time grew with image size × border width². It is now grown only around the bubble, 1 pixel at a time with a 3×3 filter. The output is pixel-identical, and it's 4–30× faster (a 1664×2432 image with a border of 10 went from ~17 s to ~0.6 s).
- **Manual bubble size** (`bubble_width`, `bubble_height`). Set the size in pixels instead of letting it be calculated from the text. `-1` = automatic, `0` = no bubble (text only, no fill, border or tail).
- **Text rotation** (`text_rotation`). Rotates the text by any angle (positive = clockwise), for example horizontal text turned 90°. The automatic bubble size and shape follow the rotated text.
- **Text alignment** (`text_align`): `center` (default), `left` or `right`. For vertical text it aligns columns to the top, middle or bottom.
- **Tail offset** (`tail_offset`). Slides the tail tip left (negative) or right (positive) in pixels, to aim it at a character's mouth while keeping the 4 base directions. Works on all bubble types.
- **Grouped inputs.** New inputs sit next to related ones: `text_align` and `text_rotation` after `direction`, size after `bubble_type`, and `tail_offset` after `tail_length`.

With default values the output is the same as the original node, except text now defaults to centered (pick `left` for the original look).

> **Upgrading from the original node:** ComfyUI stores a node's settings as a list in on-screen order, so workflows saved with the original node load with values in the wrong fields. Re-create the node (or right-click → *Fix node*), re-enter your settings and save the workflow once.

---

### Preview

| Horizontal Dialogue (横書き) | Vertical Dialogue (縦書き) |
| :---: | :---: |
| ![Horizontal Speech Bubble Example](horizontal.png) | ![Vertical Speech Bubble Example](vertical.png) |

---

- **Vertical & Horizontal Layout**:
  - Supports Japanese vertical text (right-to-left columns) and horizontal text.
  - Left, center or right alignment (`text_align`); for vertical text this means top, middle or bottom. Indentation can be adjusted with full-width spaces (`　`) or spaces.
  - Text rotation by any angle (`text_rotation`).
  - Punctuation adjustment: Positions commas (`、`) and periods (`。`) to the lower-right of the preceding character for horizontal fonts in vertical mode.
  - Automatic rotation for brackets (`（）`, `「」`), dashes, and prolonged sound marks (`ー`).
- **4 Bubble Styles**:
  - `ellipse`: Elliptical speech balloon.
  - `rounded_rect`: Rounded rectangle (narration box).
  - `thought`: Cloud shape with thought dots.
  - `shout`: Spiked burst bubble.
  - `seed`: Parameter to vary cloud and spike shapes (supports ComfyUI's `control_after_generate`).
- **Tail Direction and Length**:
  - Direction: `bottom_left`, `bottom_right`, `top_left`, `top_right`, or `none`.
  - `tail_length`: Adjusts the tail length multiplier.
  - `tail_offset`: Slides the tail tip left or right in pixels.
- **Manual or Automatic Bubble Size**:
  - `bubble_width` / `bubble_height`: `-1` fits the text, `0` hides the bubble, any other value is the size in pixels.
- **Bubble Background Opacity**:
  - `bubble_opacity`: Adjusts background transparency while keeping text and border outlines opaque.
- **Font Name Detection & Custom Fonts**:
  - Parses font metadata (Name Table) to display localized font family names.
  - Automatically detects system fonts on Windows, macOS, and Linux.
  - Supports custom fonts placed in the `fonts/` directory (`.ttf`, `.otf`, etc.).
- **Text Stroke / Outline (袋文字)**:
  - `text_border_width` and `text_border_color` add an outline around characters.
  - Supports both vertical and horizontal text layouts.
- **Color Preview Swatches**:
  - Displays color preview swatches next to `text_color`, `text_border_color`, `bubble_color`, and `bubble_border_color` input widgets.
- **Anti-Aliasing**:
  - 2x supersampling with Lanczos downsampling.

---

### Installation

#### Via Git Clone
Navigate to your ComfyUI `custom_nodes` directory:
```bash
cd ComfyUI/custom_nodes/
git clone https://github.com/INuBq8/ComfyUI-Speech-Bubble.git
```
Then restart ComfyUI.

#### Requirements
- `Pillow >= 9.5.0`
- `numpy`
- `torch` (already included in ComfyUI)

---

### Node Parameters

<p align="center">
  <img src="node.png" alt="ComfyUI Speech Bubble Node" width="400">
</p>

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `image` | `IMAGE` | - | Input image tensor from a generator node (e.g. KSampler). |
| `text` | `STRING` | Multiline | Dialogue or caption text. Full-width spaces (`　`) can be used for indenting. |
| `direction` | `ENUM` | `vertical` | Text direction: `vertical` (Japanese manga style) or `horizontal`. |
| `text_align` | `ENUM` | `center` | `center`, `left` or `right`. Horizontal text: line alignment. Vertical text: `left` = top, `center` = middle, `right` = bottom of each column. |
| `text_rotation` | `FLOAT` | `0` | Rotates the text in degrees (`-360` to `360`, positive = clockwise). The automatic bubble size follows the rotated text. |
| `bubble_type` | `ENUM` | `ellipse` | Bubble shape: `ellipse`, `rounded_rect`, `thought`, or `shout`. |
| `bubble_width` | `INT` | `-1` | Bubble width in pixels. `-1` = automatic (fit the text), `0` = no bubble (text only). |
| `bubble_height` | `INT` | `-1` | Bubble height in pixels. `-1` = automatic (fit the text), `0` = no bubble (text only). |
| `tail_direction` | `ENUM` | `bottom_left`| Direction of the tail: `bottom_left`, `bottom_right`, `top_left`, `top_right`, or `none`. |
| `tail_length` | `FLOAT` | `0.7` | Tail length multiplier (`0.0` to `3.0`), relative to the bubble's larger radius. Set to `0.0` for no tail. |
| `tail_offset` | `INT` | `0` | Moves the tail tip left (negative) or right (positive), in pixels. |
| `pos_x` / `pos_y` | `FLOAT` | `0.5`, `0.35`| Normalized bubble center position on the image (`0.0` to `1.0`). |
| `font_name` | `ENUM` | System Default | Selected font from system fonts or local `fonts/` folder. |
| `font_size` | `INT` | `36` | Font size in pixels (the font's em size, so letters are smaller: Latin capitals are roughly ¾ of it). |
| `text_color` | `STRING` | `#000000` | Hex code or color name for dialogue text. |
| `text_border_width` | `INT` | `0` | Outline/stroke thickness in pixels. Set to `0` for no outline. |
| `text_border_color` | `STRING` | `#FFFFFF` | Color of the text outline/stroke. |
| `bubble_color` | `STRING` | `#FFFFFF` | Hex code or color name for the bubble background. |
| `bubble_border_width` | `INT` | `3` | Border thickness for the bubble in pixels. |
| `bubble_border_color` | `STRING` | `#000000` | Outline border color for the bubble. |
| `padding` | `INT` | `24` | Padding between text and bubble boundary. |
| `max_chars_per_line` | `INT` | `10` | Automatic wrapping character limit per column/line. |
| `line_spacing` | `INT` | `6` | Spacing between lines or vertical columns. |
| `thought_bump_size` | `FLOAT` | `1.0` | Size multiplier for thought (cloud) bumps and shout (spike) heights (`0.2` to `3.0`). |
| `seed` | `INT` | `0` | Random seed for procedural shapes (supports `control_after_generate`). |
| `bubble_opacity`| `FLOAT` | `1.0` | (Optional) Background opacity (`0.0` to `1.0`) to reveal hair or background through the bubble. |
| `opacity` | `FLOAT` | `1.0` | (Optional) Overall opacity of the entire speech bubble and text (`0.0` to `1.0`). |

---

### License

This project is licensed under the [MIT License](LICENSE).
