---
tags:
  - anime-nexus
  - css
  - layout
  - responsive
  - accessibility
---

# Layout and Responsiveness

The layout implementation is in [[../css/style.css|css/style.css]]. This note explains the shelf scrolling, grid preparation, interaction states, and responsive considerations.

## Horizontal shelf

`.anime-row` is the main carousel/shelf layout:

```css
display: flex;
flex-wrap: nowrap;
overflow-x: auto;
gap: 1.25rem;
padding: 0 clamp(1rem, 3vw, 3rem);
scroll-snap-type: x mandatory;
scrollbar-width: none;
```

`flex-wrap: nowrap` prevents cards from moving to another row. `overflow-x: auto` creates a horizontal scroll region when cards extend beyond the viewport.

`scroll-snap-type: x mandatory` and the card's `scroll-snap-align: start` make cards snap to the start edge as the user swipes or scrolls.

The scrollbar is intentionally hidden by `scrollbar-width: none`. This is not a complete scrollbar solution; the WebKit rule listed in the stylesheet also targets the scrollbar:

```css
&::-webkit-scrollbar,
&:not(.grid-view) .anime-card:nth-child(n + 11) {
    display: none;
}
```

Although written together in nested CSS, the combined selector has two parts:

- hide WebKit scrollbars
- hide cards 11 and later when the row is not `.grid-view`

The second rule is surprising because the anime row currently contains only eight cards. It is prepared for a future list containing more than ten items.

## Shelf spacing

`.anime-shelf`:

- gains 1rem top margin
- uses `clamp(1rem, 4vw, 4rem)` horizontal padding

The heading has:

- body font instead of the default heading font
- fluid `1.2rem` to `1.5rem` size
- weight 600
- `0.75rem` bottom margin

This makes shelf titles quieter than the Cinzel hero heading.

## Grid layout

The `.grid-view` class changes `.anime-row` from a flex strip into a responsive grid:

```css
display: grid;
grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
gap: 1.25rem;
padding: 0 clamp(1rem, 3vw, 3rem);
```

The grid creates as many 280px-plus columns as fit, using `1fr` to distribute remaining space.

There is no JavaScript or markup that adds `.grid-view`, so it does not activate from the Show All button.

## Responsive behavior

The project uses several responsive techniques:

- fluid navbar horizontal padding
- fluid category spacing
- fluid logo text
- fluid hero and shelf headings
- wrapping navbar and category items
- `overflow-x: auto` for cards
- Grid `auto-fill` for future alternate layout

The card width itself is fixed at 300px. On very small screens, the shelf padding and overflow region still allow horizontal scrolling rather than shrinking cards.

## Interaction transitions

The stylesheet uses transitions for:

- navbar link color and underline
- hero call-to-action background and movement
- category text and border
- card favourite opacity
- gold/outline star appearance
- overlay title expansion
- Show All visibility, position, scale, and color

Fast, 150–250ms changes support hover feedback without requiring a heavy animation system.

## Focus behavior

Every custom interactive surface has a `:focus-visible` treatment:

- navbar links receive an outline
- category buttons receive an outline and tinted surface
- hero button receives an inward outline and inverted colors
- favourite checkbox receives an outline
- Show All receives an outline

Keyboard focus should remain visible even though the default layout has no form wrapper around category or favourite controls.

The `.sr-only` status text is intentionally excluded from visual layout, while `aria-live="polite"` allows category changes to be announced if behavior is later implemented.

## Modern CSS assumptions

This stylesheet assumes a modern browser supporting:

- native CSS nesting
- `:has()`
- `:is()`
- `color-mix()`
- relative `rgb(from ...)`
- `backdrop-filter`
- `aspect-ratio`
- logical border properties
- `line-clamp`
- `interpolate-size`

Old or partially supporting browsers may ignore nested rules or individual modern declarations. The core page remains HTML-readable, but the designed layout and interactions may degrade.
