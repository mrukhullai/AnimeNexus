# Anime Nexus

> **Discover. Discuss. Connect.**

Anime Nexus is an interactive anime discovery and community platform currently being developed as a static front-end project. It presents anime in a visual, poster-led interface with discovery categories, scrolling shelves and hover information, with the long-term goal of connecting anime enthusiasts through discussion and shared recommendations.

This repository currently represents an early UI and design implementation rather than a complete application.

## Project Overview

Anime fans often have to move between separate services to discover new releases, track upcoming titles, browse trends and discuss shows. Anime Nexus is designed as one destination for that experience.

The central vision is:

- **Discover** upcoming and newly released anime.
- **Discuss** opinions, genres and recommendations.
- **Connect** with a wider community of anime fans.

The current implementation establishes the visual foundation of the discovery experience. Its main page includes a branded navigation area, a hero introduction and horizontally scrollable anime shelves. Community and account-oriented pages are present as placeholders for future development.

## Features

The following features reflect what exists in the current codebase.

| Feature | Current implementation | Status |
|---|---|---|
| Homepage navigation | The Home, Community and Join Us links are wired to their corresponding HTML pages. | Implemented |
| Hero section | Includes the `Discover. Discuss. Connect.` heading, supporting copy and a Join Anime Nexus call-to-action. | Implemented |
| Anime discovery categories | New Releases, Upcoming Anime, Trending and Top Favorites buttons are rendered. | Interface only; no category switching logic |
| Horizontal anime shelves | The New Releases and New Series shelves use a non-wrapping, horizontally scrollable Flexbox layout. | Implemented |
| Anime cards | Eight cards use 16:9 media areas with posters, titles and genre labels. | Implemented |
| Poster media | Eight local poster images are available and used as video poster artwork. | Implemented |
| Video element structure | Cards contain muted, inline `<video>` elements with posters; seven also include `loop` and a source reference. | Implemented structurally |
| Card overlays | A positioned overlay displays title and genre information over the media, with hover/focus interactions. | Implemented |
| Long-title handling | Long titles are clamped to one line and expand on hover. | Implemented with CSS |
| Favourite checkbox interface | Each card has a custom checkbox rendered as a star; it switches between outline and gold star states. | Implemented visually |
| Show All control | A Show All button is shown on shelf hover or keyboard focus. | Interface only; no activation logic |
| Grid stylesheet | A reusable `.grid-view` grid layout is defined in CSS. | Styling prepared; not connected to controls |
| Responsive layout | Fluid spacing, flexible navigation and `clamp()` typography rely on viewport size. | Partial |
| Community page | The page shell is created but has no visible content. | Placeholder |
| Join page | The page shell is created but has no visible content. | Placeholder |
| JavaScript behaviour | `script.js` is loaded by the homepage but contains only a commented-out Show All selector. | Not implemented |

### Important Behaviour Notes

- The favourite control changes appearance while it is checked, but there is no persistence or application-level favourite model.
- The category buttons have `data-category` values but no JavaScript handlers, and the displayed shelves do not change when a category is selected.
- The Show All controls have no JavaScript activation logic.
- Seven cards reference `./assets/videos/jjk.mp4`, but no `assets/videos/` directory or video file exists in the repository. These cards rely on their poster images in the current project.
- The `Black Clover` card is a `<video>` with a poster but has no `src` attribute.
- No search, filtering, backend service, account system or data API is implemented.

## Technology Stack

| Technology | Use |
|---|---|
| HTML5 | Page structure, navigation, semantic sections and form controls |
| CSS3 | Layout, visual design, interactions and responsive behavior |
| JavaScript | Loaded on the homepage through `js/script.js`; behavior is currently not implemented |
| CSS nesting | Organizes component styles for navigation, categories, cards and controls |
| CSS custom properties | Centralizes colors and font families in `:root` |
| Flexbox | Implements navigation and horizontal anime shelves |
| CSS Grid | Provides a `.grid-view` layout rule for future category browsing |
| Modern CSS features | `clamp()`, `:has()`, `:is()`, `color-mix()`, `aspect-ratio`, `scroll-snap-type`, `backdrop-filter`, `interpolate-size` and relative RGB syntax |
| Google Fonts | Inter, Cinzel, Cinzel Decorative and Space Grotesk are loaded externally |
| HTML `<video>` | Card media structure with posters and muted inline playback attributes |

No package manager, build tool, framework or local server dependency is currently present in the repository.

## Project Structure

```text
AnimeNexus/
├── index.html
├── community.html
├── join.html
├── README.md
├── map,txt
├── .gitignore
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── Nero.png
│       ├── Tensura.png
│       ├── One Piece.jpg
│       ├── Jujutsu kaisen.jfif
│       ├── Chainsaw Hero Beneath Blue Skies.png
│       ├── Sunset Scout Over the Walled City.png
│       ├── Forest Mastermind Anime Portrait.png
│       └── Electric Blue Puzzle Gaze.png
├── Dummy/
│   └── .html
└── Learning DOCs/
    ├── Anime Nexus — CSS Learning Notes 1.md
    ├── 01 - HTML Structure.md
    ├── CSS Foundation.md
    ├── 03 - Navigation and Hero.md
    ├── 04 - Anime Cards.md
    ├── 05 - Layout and Responsiveness.md
    └── 06 - Pages and Assets.md
```

### Key Files

- `index.html` - Main discovery page, navigation, hero, category controls and anime shelves.
- `community.html` - Placeholder page shell for the future community experience.
- `join.html` - Placeholder page shell for the future join or registration experience.
- `css/style.css` - Shared stylesheet containing the design system and component-level CSS.
- `js/script.js` - Linked homepage script containing no active behavior.
- `assets/images/` - Local poster and artwork assets used by the anime cards.
- `map,txt` - A small repository layout reference; the filename contains a comma.
- `Dummy/.html` - Experimental HTML/CSS content for favourite and title styling.
- `Learning DOCs/` - HTML and CSS learning notes tied to the project's implementation, with a reference index.

## Getting Started

The project is a dependency-free static website.

### Option 1: VS Code Live Server

1. Clone the repository:

```bash
git clone https://github.com/mrukhullai/AnimeNexus.git
cd AnimeNexus
```

2. Open the project folder in VS Code.
3. Install the Live Server extension if it is not already available.
4. Open `index.html`.
5. Use **Open with Live Server**.

### Option 2: Open Directly

Open `index.html` in a modern browser. Live Server is recommended because it provides automatic reload and a conventional local web-server environment.

No `npm install`, package installation or build step is required.

## Development Status

### Implemented

- Static homepage and navigation
- Hero copy and join call-to-action
- Category and shelf markup
- Horizontal anime cards
- Poster-based card presentation
- Card overlay and hover/focus styling
- Custom star checkbox styling
- Shared CSS variables and nested component styles
- Responsive spacing and sizing rules

### Planned or Interface Only

- Category selection behavior
- Show All and grid-view behavior
- Video asset integration
- Community and Join Us page content
- JavaScript-driven interaction

### Placeholder or Incomplete

- `community.html` contains only an empty page shell.
- `join.html` contains only an empty page shell.
- `script.js` contains no active application logic.
- No anime data source or dynamic card rendering exists.
- The `Dummy/.html` file is not connected to the main application.

## Roadmap

1. Add JavaScript category switching and active category states.
2. Implement Show All expansion or route users to a dedicated category view.
3. Activate the prepared grid layout for category browsing.
4. Add anime search, filtering and sorting.
5. Add video assets or replace missing video references with local/verified media.
6. Build out the Community and Join Us pages.
7. Introduce persistent favourites using browser storage or a future backend.
8. Move static anime card data into a structured data source.
9. Improve responsive and cross-browser behavior for modern CSS features.
10. Add accessible page titles, document sections and meaningful community content.

## Future Vision

Anime Nexus aims to evolve from a static visual prototype into a complete anime discovery destination. The intended end state includes structured anime data, searchable catalogues, release calendars, recommendation and trending views, personalized favourites, community discussions and user profiles.

Community features should remain accessible and useful at every stage: clear discovery tools should lead naturally into discussions, recommendations and connections with other anime enthusiasts.

## Contributing

Contributions are welcome once they follow the scope of the current project.

1. Fork or clone the repository.
2. Create a focused branch for your change.
3. Preserve the existing HTML, CSS and asset structure unless a change explicitly requires otherwise.
4. Test the result in a modern browser and, preferably, through VS Code Live Server.
5. Submit a pull request describing the behavior changed and how it was verified.

Please do not present placeholder or proposed features as completed behavior.

## License

No license file or license declaration is currently included in the repository. Licensing for Anime Nexus has not yet been specified.
