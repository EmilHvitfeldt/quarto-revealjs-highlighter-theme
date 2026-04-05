# quarto-revealjs-highlighter-theme

<!-- badges: start -->
<!-- badges: end -->

A [Quarto](https://quarto.org) extension adding hand-drawn highlighter effects and decorative slide themes to Reveal.js presentations.

![](example.gif)

## Installation

To start a new presentation:

```bash
quarto use template EmilHvitfeldt/quarto-revealjs-highlighter-theme
```

To add to an existing project:

```bash
quarto add EmilHvitfeldt/quarto-revealjs-highlighter-theme
```

Then set the format in your document YAML:

```yaml
format:
  highlighter-theme-revealjs: default
```

## Usage

### Text Highlights

Mark up inline text with `.highlight` and a color modifier:

```markdown
[important]{.highlight .mark-yellow}
[key concept]{.highlight .mark-green}
[warning]{.highlight .mark-pink}
[note]{.highlight .mark-blue}
[action]{.highlight .mark-orange}
[aside]{.highlight .mark-purple}
[circled]{.highlight .mark-circle}
```

### Slide Themes

Add a theme class to any slide heading for decorative edge decorations:

```markdown
## My Slide {.theme-slide1}
```

| Class            | Name              | Description                                       |
|------------------|-------------------|---------------------------------------------------|
| `.theme-slide1`  | Scattered Dashes  | Colorful dashes and shapes scattered around edges |
| `.theme-slide2`  | Shapes Only       | Stars, hearts, spirals, checkmarks                |
| `.theme-slide3`  | Diagonal Pattern  | All dashes at 45 degree angles                    |
| `.theme-slide4`  | Frame Border      | Dashes arranged around all four edges             |
| `.theme-slide5`  | Vertical Emphasis | Vertical dashes on left and right sides           |
| `.theme-slide6`  | Warm Colors       | Yellow, orange, and pink only                     |
| `.theme-slide7`  | Cool Colors       | Blue, green, and purple only                      |
| `.theme-slide8`  | Confetti          | Many small shapes scattered everywhere            |
| `.theme-slide9`  | Circular          | Dashes in a loose circular pattern                |
| `.theme-slide10` | Top Heavy         | Elements clustered along top edge                 |
| `.theme-slide11` | Bottom Heavy      | Elements clustered along bottom edge              |
| `.theme-slide12` | Corners           | Elements in all four corners                      |
| `.theme-slide13` | Rainbow Sides     | Colors arranged along left and right sides        |

Use `.paperless` to remove the paper card effect on a specific slide:

```markdown
## Title Slide {.paperless}
```

### Standalone Components

Decorative elements that can be placed anywhere in a slide:

```markdown
::: {.dash .yellow}
:::

::: {.curve .pink style="--curve-size: 150px;"}
:::

::: {.arc .blue .flip}
:::
```

See [DOCUMENTATION.md](DOCUMENTATION.md) for the full component reference.

### Dash Position Tool

Open `dash-position-tool.html` in a browser to visually design new slide themes. Drag elements to reposition them, then copy the generated JavaScript output into the `PAPER_THEMES` object in `_extensions/highlighter-theme/highlighter-theme.html`.

## Build

```bash
quarto render mydocument.qmd
```

## Going further

Read the [Quarto documentation on reveal.js format](https://quarto.org/docs/presentations/revealjs/)
