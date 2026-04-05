# Quarto Presentation CSS Classes

This document lists all available CSS classes for the hand-drawn highlighter effects.

---

## Text Highlights

Use with Quarto span syntax: `[text]{.highlight .CLASS}`

### Usage

```markdown
[important text]{.highlight .mark-yellow}
[key concept]{.highlight .mark-green}
[circle this]{.highlight .mark-circle}
```

### Available Classes

| Class          | Description                     |
|----------------|---------------------------------|
| `.highlight`   | Base class (required)           |
| `.mark-yellow` | Yellow highlighter              |
| `.mark-green`  | Green highlighter               |
| `.mark-pink`   | Pink highlighter                |
| `.mark-blue`   | Blue highlighter                |
| `.mark-orange` | Orange highlighter              |
| `.mark-purple` | Purple highlighter              |
| `.mark-circle` | Circular highlight around text  |

---

## Standalone Components

Use Quarto fenced div syntax for these components.

### Dash

A standalone highlighter stroke.

```markdown
::: {.dash .yellow}
:::

::: {.dash .pink .vertical}
:::

::: {.dash .blue .diagonal}
:::
```

| Class            | Description                                |
|------------------|--------------------------------------------|
| `.dash`          | Base class (required)                      |
| `.yellow`        | Yellow color                               |
| `.green`         | Green color                                |
| `.pink`          | Pink color                                 |
| `.blue`          | Blue color                                 |
| `.orange`        | Orange color                               |
| `.purple`        | Purple color                               |
| `.vertical`      | Swap width/height for vertical orientation |
| `.diagonal`      | 45 degree angle                            |
| `.diagonal-down` | -45 degree angle                           |

**CSS Custom Properties:**
- `--dash-width`: Width of stroke (default: 120px)
- `--dash-height`: Thickness of stroke (default: 16px)
- `--dash-angle`: Rotation angle (default: 0deg)

### Curve

A half-circle arc (180 degrees).

```markdown
::: {.curve .yellow}
:::

::: {.curve .pink style="--curve-size: 150px;"}
:::
```

| Class                                                       | Description           |
|-------------------------------------------------------------|-----------------------|
| `.curve`                                                    | Base class (required) |
| `.yellow`, `.green`, `.pink`, `.blue`, `.orange`, `.purple` | Color classes         |

**CSS Custom Properties:**
- `--curve-size`: Diameter (default: 100px)
- `--curve-thickness`: Stroke width (default: 12px)
- `--curve-angle`: Rotation (default: 0deg)

### Arc

An elliptical arc for flexible curves.

```markdown
::: {.arc .yellow}
:::

::: {.arc .blue .flip}
:::
```

| Class                                                       | Description                |
|-------------------------------------------------------------|----------------------------|
| `.arc`                                                      | Base class (required)      |
| `.flip`                                                     | Flip arc to curve downward |
| `.yellow`, `.green`, `.pink`, `.blue`, `.orange`, `.purple` | Color classes              |

**CSS Custom Properties:**
- `--arc-width`: Horizontal size (default: 120px)
- `--arc-height`: Vertical size (default: 60px)
- `--arc-thickness`: Stroke width (default: 10px)
- `--arc-angle`: Rotation (default: 0deg)

### Circle

A complete circle using SVG with gradient stroke.

```markdown
::: {.circle .yellow}
<svg viewBox="0 0 100 100">
  <circle cx="50" cy="50" r="42" fill="none" stroke-width="10"/>
</svg>
:::
```

| Class                                                       | Description           |
|-------------------------------------------------------------|-----------------------|
| `.circle`                                                   | Base class (required) |
| `.yellow`, `.green`, `.pink`, `.blue`, `.orange`, `.purple` | Color classes         |

**CSS Custom Properties:**
- `--circle-size`: Diameter (default: 80px)
- `--circle-angle`: Rotation (default: 0deg)

### Shape

Apply highlighter effect to any SVG path.

```markdown
::: {.shape .pink}
<svg width="80" height="75" viewBox="0 0 80 75">
  <path d="M40 70 C10 45 0 25 20 10..."/>
</svg>
:::
```

| Class                                                       | Description           |
|-------------------------------------------------------------|-----------------------|
| `.shape`                                                    | Base class (required) |
| `.yellow`, `.green`, `.pink`, `.blue`, `.orange`, `.purple` | Color classes         |

**CSS Custom Properties:**
- `--shape-thickness`: Stroke width (default: 10px)
- `--shape-angle`: Rotation (default: 0deg)

---

## Slide Themes

Decorative backgrounds positioned **relative to the paper** (not the viewport). Themes use JavaScript to create DOM elements that stay locked to the paper edges when the window is resized.

### Usage

```markdown
## My Slide Title {.theme-slide1}

Slide content here...
```

### Available Themes

| Class            | Name              | Description                                       |
|------------------|-------------------|---------------------------------------------------|
| `.theme-slide1`  | Scattered Dashes  | Colorful dashes and shapes scattered around edges |
| `.theme-slide2`  | Shapes Only       | Stars, hearts, spirals, checkmarks (no dashes)    |
| `.theme-slide3`  | Diagonal Pattern  | All dashes at 45 degree angles                    |
| `.theme-slide4`  | Frame Border      | Dashes arranged around all four edges             |
| `.theme-slide5`  | Vertical Emphasis | Vertical dashes on left and right sides (blue)   |
| `.theme-slide6`  | Warm Colors       | Yellow, orange, and pink only                     |
| `.theme-slide7`  | Cool Colors       | Blue, green, and purple only                      |
| `.theme-slide8`  | Confetti          | Many small shapes scattered everywhere            |
| `.theme-slide9`  | Circular          | Dashes in a loose circular pattern                |
| `.theme-slide10` | Top Heavy         | Elements clustered along top edge                 |
| `.theme-slide11` | Bottom Heavy      | Elements clustered along bottom edge              |
| `.theme-slide12` | Corners           | Elements in all four corners                      |
| `.theme-slide13` | Rainbow Sides     | Colors arranged along left and right sides        |

### How It Works

Themes are defined in `all-the-js-code.html` in the `PAPER_THEMES` object. Each theme is an array of decoration objects:

```javascript
'theme-slide1': [
  { type: 'dash', color: 'yellow', top: '-10%', left: '5%', width: '38%', angle: -8 },
  { type: 'star', color: 'orange', top: '45%', right: '-6%', width: '14%', angle: 15 },
  { type: 'heart', color: 'pink', top: '25%', left: '-5%', width: '12%', angle: -10 },
  // ...
],
```

**Decoration properties:**
- `type`: `'dash'`, `'star'`, `'heart'`, `'check'`, or `'spiral'`
- `color`: `'yellow'`, `'green'`, `'pink'`, `'blue'`, `'orange'`, or `'purple'`
- `top` / `bottom`: Vertical position (% relative to paper height)
- `left` / `right`: Horizontal position (% relative to paper width)
- `width`: Size as % of paper width
- `angle`: Rotation in degrees

**Negative values** (e.g., `top: '-10%'`) position elements outside the paper edges.

---

## Color Reference

All colors available in the system:

| Name   | RGB Values  | Hex       |
|--------|-------------|-----------|
| Yellow | 255 232 62  | #ffe83e |
| Green  | 91 233 92   | #5be95c |
| Pink   | 255 100 185 | #ff64b9 |
| Blue   | 100 180 255 | #64b4ff |
| Orange | 255 165 80  | #ffa550 |
| Purple | 180 130 255 | #b482ff |

---

## Tools

### Dash Position Tool

Open `dash-position-tool.html` in a browser to visually position dashes and shapes for slide themes.

**Features:**
- Drag elements to reposition (positions are paper-relative)
- Add/delete elements
- Export JavaScript code for `PAPER_THEMES`
- Load themes from existing JS

**Output format:**

```javascript
'theme-slide1': [
  { type: 'dash', color: 'yellow', top: '-10%', left: '5%', width: '38%', angle: -8 },
  { type: 'star', color: 'orange', top: '45%', right: '-6%', width: '14%', angle: 15 },
],
```

Copy the output and paste it into the `PAPER_THEMES` object in `all-the-js-code.html`.

---
