---
tags:
  - anime-nexus
  - pages
  - assets
  - status
---

# Pages and Assets

This note separates implemented, placeholder, and missing pieces in the current repository.

## Page status

| Page | Implementation |
|---|---|
| [[../index.html\|index.html]] | Full current discovery UI |
| [[../community.html\|community.html]] | Empty placeholder shell |
| [[../join.html\|join.html]] | Empty placeholder shell |

The community and join pages use an empty `<header>`, `<main>`, and `<footer>` with no visible content or navigation. Their titles are empty, and they do not currently share the navbar markup used on the home page.

## Assets

The repository contains eight poster images:

- `Nero.png` -> Black Clover
- `Electric Blue Puzzle Gaze.png` -> Blue Lock
- `Jujutsu kaisen.jfif` -> Jujutsu Kaisen
- `Tensura.png` -> That Time I Got Reincarnated as a Slime
- `Chainsaw Hero Beneath Blue Skies.png` -> Chainsaw Man
- `One Piece.jpg` -> One Piece
- `Sunset Scout Over the Walled City.png` -> Attack on Titan
- `Forest Mastermind Anime Portrait.png` -> Classroom of the Elite

All image paths in the card markup use relative `./assets/images/...` URLs. This makes the poster resolution depend on the page's repository root.

## Video references

Seven cards reference `./assets/videos/jjk.mp4`; this repository has no `assets/videos` directory or video file. The only exception is the missing-video/no-`src` Black Clover entry.

When a `<video>` has no loaded source or the source cannot be found:

- it may remain blank
- a valid `poster` image can still be displayed
- playback controls and playback behavior are still not established

The card is designed around video elements, but the current local implementation is primarily poster-led.

## JavaScript status

[[../js/script.js|js/script.js]] contains only:

```js
// const showAllBtns = document.querySelectorAll('.load-more-btn');

// showAllBtns.forEach(btn => {
```

It has no active behavior.

The page therefore does not implement:

- category switching
- active category state
- status-message updates
- Show All expansion
- `.grid-view` activation
- video hover playback
- favourite persistence
- card filtering or data loading

## Dummy experiment

[[../Dummy/.html|Dummy/.html]] contains a standalone experiment for:

- coloring only the "Nexus" word within a heading
- hiding a checkbox
- a separate, commented-looking pseudo-element star example

It is not referenced by the home page or shared stylesheet and does not affect the running application.
