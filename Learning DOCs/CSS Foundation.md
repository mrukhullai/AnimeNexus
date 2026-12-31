---
tags:
  - anime-nexus
  - css
  - foundation
---

# CSS Foundation

The complete shared implementation is in [[../css/style.css|css/style.css]]. It uses a modern nested-CSS syntax: nested rules are placed inside a parent selector and reference the parent through descendant relationships or `&`.

This note connects the stylesheet to [[01 - HTML Structure]].

## Reset and global box model

The universal selector at the start of the stylesheet resets margin and padding for every element:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

`box-sizing: border-box` means an element's declared width includes padding and border. This is important for the fixed 300px card and full-width media.

## Custom properties

The `:root` block defines the design system:

| Property | Value | Purpose |
|---|---|---|
| `--primary-color` | `#54349a` | Brand purple |
| `--background-color` | `#FFFFFF` | Page/card white |
| `--secondary-color` | `#FFFFFF` | White text and borders |
| `--post-secondary-color` | `#8e8c8c` | Neutral gray used for special states |
| `--text-color` | `#24213A` | Main dark text |
| `--font-logo` | `Cinzel Decorative` | Logo |
| `--font-heading` | `Cinzel` | Headings |
| `--font-body` | `Inter` | Body, controls, card labels |

`var()` retrieves these values. Changing a root variable affects every declaration using it.

`interpolate-size: allow-keywords` allows the browser to interpolate selected intrinsic size values when animating size. It is an additional opt-in feature, not required for the rest of the layout.

## Base typography

`body` uses:

- `Inter`
- white background
- dark text
- `2rem` bottom margin

`h1`, `h2`, and `h3` use the Cinzel heading font by default. Individual components can override that heading family.

## Screen-reader utility

`.sr-only` visually removes content without removing it from assistive technology:

- absolute positioning
- `1px × 1px` dimensions
- zero padding
- negative margin
- clipped 50% of the box
- no wrapping
- no border

The utility is used by the live status text in [[01 - HTML Structure]].

## CSS nesting

Traditional selectors are implied by nesting:

```css
.navbar {
    .logo {
        ...
    }

    ul {
        a {
            ...
        }
    }
}
```

The nested `.logo` becomes `.navbar .logo`; the nested `a` becomes `.navbar ul a`. `&` refers to the current parent selector.

Examples:

- `&::after` means `.navbar ul a::after`
- `&:hover` means `.navbar ul a:hover`
- `&:focus-visible` means `.navbar ul a:focus-visible`

Nestling organizes CSS by component, but it is not an HTML inheritance mechanism.

## Responsive units

The stylesheet combines fixed and fluid units:

| Unit | Meaning |
|---|---|
| `rem` | Relative to root font size |
| `px` | Fixed screen pixel |
| `vw` | Percentage of viewport width |
| `%` | Percentage of containing dimension |

`clamp(min, preferred, max)` provides a bounded responsive value. For example:

```css
font-size: clamp(1.5rem, 2vw, 2.5rem);
```

The logo stays at least `1.5rem`, grows with viewport width, and stops at `2.5rem`.

## Modern selectors and functions

The stylesheet uses several modern CSS features:

| Feature | Example |
|---|---|
| `:is()` | `:is(:hover, &:has(:focus-visible))` in the card |
| `:has()` | detects whether the card contains a focus-visible descendant |
| `color-mix()` | mixes gray or black with transparent or text colors |
| `rgb(from ...)` | derives relative RGB channels from a computed mixed color |
| `backdrop-filter` | blurs content behind a focus or overlay surface |
| `aspect-ratio` | defines card media proportions |
| `scroll-snap-type` | snaps horizontal card scrolling |

Browser support for these features varies. The visual implementation should be treated as a modern-browser baseline.

## Layout design model

The stylesheet uses two layout systems:

- Flexbox for `.navbar`, `.category-navigation`, `.anime-row`, and other one-dimensional arrangements
- CSS Grid for `.grid-view`, an available alternative layout not currently activated

See [[05 - Layout and Responsiveness]].
