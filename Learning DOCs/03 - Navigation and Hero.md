---
tags:
  - anime-nexus
  - css
  - navigation
  - hero
---

# Navigation and Hero

The source markup is in [[../index.html|index.html]] and the styles are in [[../css/style.css|css/style.css]]. This note explains the navbar, logo, hero, and category tabs.

## Navbar

The navbar is:

```css
.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background-color: var(--primary-color);
    padding: 1rem clamp(1rem, 4vw, 4rem);
    gap: 1rem;
    flex-wrap: wrap;
    border-bottom: 3px solid #2e1065;
    border-end-start-radius: 1.5rem;
}
```

Implementation:

- `display: flex` creates a one-row layout.
- `align-items: center` vertically aligns logo and links.
- `justify-content: space-between` pushes the logo and link list to opposite sides.
- `padding` scales horizontal whitespace with the viewport.
- `gap` separates the flex items if wrapping occurs.
- `flex-wrap: wrap` lets the list move below the logo on narrow screens.
- `border-bottom` supplies a darker brand edge.
- `border-end-start-radius` applies a logical corner radius at the block-end/start side, equivalent here to the lower-left edge in left-to-right writing.

## Logo

The nested `.logo` rule sets the decorative font, fluid size, bold weight, and white text. `.highlight` changes only the `NeXus` span to `#b172eb`.

The markup relies on a span, as explained in [[01 - HTML Structure]].

## Navigation links

The nested `ul` rule removes bullets and uses flex for spacing:

```css
ul {
    list-style: none;
    display: flex;
    align-items: center;
    gap: clamp(1rem, 3vw, 2.5rem);
}
```

The link rules remove underlines and prepare an animated underline.

Each link:

- uses white secondary text
- removes the default underline
- uses `position: relative` as the positioning reference for `::after`
- transitions color over 250ms

`::after` creates a generated 100%-wide, 2px bar. It starts scaled to zero and originates at the right. On hover it scales to full size from the left.

Keyboard focus uses `:focus-visible` to show a 2px outline with 6px spacing and a slight radius.

## Hero

The `.hero` section is text-centered and padded:

```css
.hero {
    text-align: center;
    padding: 2rem 2rem;
}
```

The heading:

- uses Cinzel through the global `h1` rule
- uses a fluid size of `clamp(2rem, 1vw, 4rem)`
- uses the primary purple

The hero call-to-action is an inline-block anchor. This allows padding and margins while preserving navigation semantics.

Its interactions are:

- purple background and white text at rest
- 200ms background and movement transitions
- 2px upward movement on hover
- a strong outline and inverted white/purple focus state

The focus state uses `outline-offset: -4px`, placing part of the ring inside the button.

## Category navigation

The category `<nav>` uses Flexbox:

- wrapping is allowed
- items stretch vertically
- spacing scales by viewport width
- horizontal page padding is fluid
- `margin-top` separates it from the hero

Each button removes its native border and uses only a bottom border. This makes the tabs visually like a text navigation row rather than raised controls.

### States

| State | Visual result |
|---|---|
| Rest | Transparent background, normal text |
| Hover | Purple text and 3px purple bottom border |
| `:focus-visible` | 3px outline, subtle gray transparent surface, blur |
| `.active` | Purple text and 3px purple bottom border |

No markup currently adds `class="active"` to a category button, so the active underline state is CSS-ready but not automatically displayed. This is a separate implementation gap from the category data attributes.

The status message remains screen-reader-only and is not a visible selected-tab indicator.
