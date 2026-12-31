---
tags:
  - anime-nexus
  - html
  - structure
---

# HTML Structure

This note documents the actual HTML in [[../index.html|index.html]], [[../community.html|community.html]], and [[../join.html|join.html]].

## Document setup

All three pages use HTML5 (`<!DOCTYPE html>`), the `en` language attribute, UTF-8 metadata, and the mobile viewport declaration. The home page is the only one with an application title and loaded JavaScript.

- [[../index.html]]: title is `Anime Nexus | Home`; the document loads CSS and `js/script.js`.
- [[../community.html]]: title is currently empty.
- [[../join.html]]: title is currently empty.

The viewport declaration:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

allows CSS viewport units and responsive layout to match the real device width instead of a scaled desktop layout.

## External resources

The home page preconnects to Google Fonts and loads several font families:

- Inter
- Space Grotesk
- Cinzel
- Cinzel Decorative

The same Inter/Space Grotesk Google Fonts import is repeated in each page. The home page adds the decorative and heading families in separate stylesheet links. The shared stylesheet declares matching font variables in [[CSS Foundation]].

The stylesheet link is relative to the repository root:

```html
<link rel="stylesheet" href="css/style.css">
```

The homepage script is deferred:

```html
<script src="js/script.js" defer></script>
```

`defer` delays execution until parsing finishes. It also keeps the script in document order. The current script contains no active behavior.

## Page landmark structure

The home page has a navigation landmark, a main landmark, and a footer landmark:

```html
<nav class="navbar">...</nav>
<main>...</main>
<footer></footer>
```

The `<nav>` label is implicit in the HTML rather than an explicit `aria-label`. The `<main>` contains the visual page content.

## Navbar markup

The logo is plain text inside a `<div>`:

```html
<div class="logo">Anime <span class="highlight">NeXus</span></div>
```

The logo's text and highlight are separate so `.highlight` can change only the `NeXus` portion. Navigation items are a standard list of anchors:

- Home -> `index.html`
- Community -> `community.html`
- Join Us -> `join.html`

This structure gives keyboard users real links and preserves ordinary browser navigation.

See [[03 - Navigation and Hero]] and [[CSS Foundation]].

## Hero markup

The hero is a `<section class="hero">` followed by a heading, paragraph, and anchor:

```html
<h1>Discover. Discuss. Connect.</h1>
<p>...</p>
<a class="button" href="join.html">Join Anime Nexus</a>
```

The call to action is an `<a>`, not a `<button>`, because it navigates to another page. It should continue to represent navigation even if the styling makes it look like a button.

## Category controls

The `<section class="anime-category">` contains a nested `<nav class="category-navigation">` of real `<button>` elements. Each button has:

- `type="button"` to prevent unintended form submission
- `data-category="..."` for future JavaScript hooks
- a visible label

The current category values are:

| Button | `data-category` |
|---|---|
| New Releases | `new-releases` |
| Upcoming Anime | `upcoming-anime` |
| Trending | `trending` |
| Top Favorites | `top-favorites` |

There is no active JavaScript handler, so clicking the buttons does not currently change the shelf content.

The status message:

```html
<p class="status-message sr-only" aria-live="polite">
    Showing New Releases
</p>
```

is visually hidden but available to assistive technology. `aria-live="polite"` is a prepared announcement mechanism for category changes.

## Shelf and card structure

A shelf is a `<div class="anime-shelf">` with a heading, an `.anime-row`, and a `.more-btn-container`.

```text
anime-shelf
├── h2
├── anime-row
│   └── article.anime-card × 4
└── more-btn-container
    └── input.load-more-btn
```

The first shelf is titled `New Releases`; the second is `New Series`. They are not generated from one shared data source.

Each card is an `<article>` containing:

1. A `<video class="card-media">`
2. A `<div class="card-overlay">`
3. An `<input type="checkbox" class="favorite">`

The article is a semantic grouping for one self-contained anime item. It is appropriate for an individual card rather than styling every card as a generic `<div>`.

See [[04 - Anime Cards]] for the media and overlay details.

## Media markup

Each card media element is a `<video>` rather than an `<img>`. It can use a poster image while stopped or during preview. Relevant attributes include:

- `poster`: image displayed before video playback
- `muted`: removes audio
- `loop`: restarts playback
- `playsinline`: keeps playback inside the page on supported mobile browsers
- `preload="none"`: avoids loading media until needed

The Black Clover card has a poster and no `src`, so it currently shows only poster artwork. Several other cards reference `./assets/videos/jjk.mp4`, but no video file exists in the repository. Missing media therefore leaves the poster as the visible fallback.

## Favourite markup

The favourite control is a native checkbox:

```html
<input type="checkbox" class="favorite" aria-label="Favorite Blue Lock">
```

The native input provides checked/unchecked semantics. CSS hides its native appearance and draws a pseudo-element star. The `aria-label` names the action for a screen reader.

No JavaScript writes the checked state to storage or updates a persistent favourites list.

## Show All markup

The Show All control is an `<input type="button" value="Show All" class="load-more-btn">`. It is semantically a button, but an HTML `<button type="button">` would be more consistent and easier to style. It is currently a real control with no JavaScript action.

## Placeholder pages

`community.html` contains a document shell with:

```html
<header></header>
<main></main>
<footer></footer>
```

`join.html` uses the same shell. Neither contains navigation, heading copy, forms, or page-specific content.

See [[06 - Pages and Assets]].
