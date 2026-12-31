---
tags:
  - anime-nexus
  - css
  - cards
  - video
  - favourites
---

# Anime Cards

This note covers the shared markup in [[../index.html|index.html]] and the card rules in [[../css/style.css|css/style.css]].

## Card structure

Each `.anime-card` is an `<article>` with:

```text
article.anime-card
├── video.card-media
├── div.card-overlay
│   ├── h3.card-title
│   └── p.card-genres
└── input.favorite
```

The card is `position: relative`, making it the positioning context for the absolute favourite button and overlay.

## Card dimensions

```css
.anime-card {
    flex: 0 0 300px;
    width: 300px;
    aspect-ratio: 16 / 9;
    overflow: hidden;
}
```

- `flex: 0 0 300px` sets grow to zero, shrink to zero, and basis to 300px.
- `width: 300px` reinforces the fixed card width.
- `aspect-ratio: 16 / 9` derives height from width.
- `overflow: hidden` prevents media or overlay content from visibly escaping the rounded card.

The card has a 1px white border and 0.75rem radius. Its background is white, which is relevant if the media leaves blank space or before the poster appears.

`scroll-snap-align: start` tells the horizontal shelf to align the card at the start of a scroll position.

## Card media

`.card-media` is block-level and fills 100% of both dimensions:

```css
width: 100%;
height: 100%;
object-fit: contain;
```

`object-fit: contain` preserves the entire video/image poster rather than cropping it. Depending on the source's aspect ratio, this can leave visible blank regions inside the 16:9 card.

All eight cards use local posters under `assets/images/`. The Jujutsu Kaisen entry uses a missing video path and is mostly useful here for poster presentation unless the media is added.

See [[06 - Pages and Assets]] for the file inventory.

## Overlay

The `.card-overlay` is positioned absolute with:

- `bottom: 10px`
- `left: 0.75rem`
- `right: 0`
- `max-width: calc(100% - 1.5rem)`

It acts as a positioned text panel inside the card. The padding is `0.75rem 1rem`, and the text is small/white. It uses a blurred translucent dark surface created from:

```css
background: rgb(
    from color-mix(in oklch, black 60%, var(--text-color))
    r g b / 70%
);
```

This calculation mixes 60% black with 40% `--text-color`; the result is converted to RGB and given 70% alpha. `backdrop-filter: blur(3px)` further softens the media behind the overlay.

The overlay is a stacking neighbor of the absolute favourite control. It does not define a `z-index`, so normal source and stacking order matters; the favourite explicitly receives `z-index: 1`.

`pointer-events: none` prevents the overlay container from blocking normal card interactions. The title itself restores `pointer-events: auto`, although no link or button behavior is attached to it.

## Card title

The title uses:

- Inter
- `1rem`
- weight 600
- `1.3` line height
- one-line clamping

The clamping implementation is both modern and legacy:

```css
line-clamp: 1;
display: -webkit-box;
-webkit-line-clamp: 1;
line-clamp: 1;
-webkit-box-orient: vertical;
overflow: hidden;
```

`-webkit-line-clamp` is the browser mechanism that provides line clamping here. The additional `line-clamp` declarations are forward-compatible variants. On hover:

- line clamping is removed
- `height` becomes `max-content`
- the full title can expand within the overlay

The title has `cursor: pointer` although it is not currently an anchor or button. It should be changed to ordinary text or implemented as a real link if interaction is intended.

## Genre line

The `.card-genres` rule uses Inter, `0.875rem`, normal weight, and no extra responsive behavior. The text is not clamped and may wrap within the overlay depending on available width.

## Favourite checkbox

The native checkbox:

```html
<input type="checkbox" class="favorite" aria-label="Favorite Black Clover">
```

is converted with `appearance: none` and `-webkit-appearance: none`.

The CSS sets:

- absolute position at the top-right
- `z-index: 1`
- 2rem square
- circular shape
- centered grid
- no border or padding
- pointer cursor
- initially transparent and non-interactive

The star is rendered by a pseudo-element:

| State | Content |
|---|---|
| Rest | `☆` |
| Checked | `★` in gold |

The 0.3s transition animates star color and scale.

The star becomes visible only while:

- the card is hovered
- or the card contains a focus-visible control

This is implemented through:

```css
&:is(:hover, &:has(:focus-visible)) .favorite
```

The checkbox's own `:focus-visible` state also receives an outline. Its native checked state controls the CSS pseudo-element but is not persisted.

## Show All control

The `.more-btn-container` reserves 3rem of height. The `.load-more-btn` is:

- transparent
- text-like
- initially invisible
- non-interactive
- slightly moved downward

The parent shelf reveals it on `.anime-shelf:is(:hover, :focus-within)`. This means hover or keyboard focus anywhere inside the shelf makes the control visible and interactive.

The control has:

- scale and transform transitions
- 5% growth on hover
- purple text on hover
- a visible keyboard outline
- a subtly tinted focus background

No event handler or grid toggle is connected to it.
