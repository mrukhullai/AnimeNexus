# Anime Nexus Reference Index

The current documentation is organized around the actual HTML, CSS, and asset implementation.

## Notes

1. [[01 - HTML Structure]]
2. [[CSS Foundation]]
3. [[03 - Navigation and Hero]]
4. [[04 - Anime Cards]]
5. [[05 - Layout and Responsiveness]]
6. [[06 - Pages and Assets]]

## Source files

- [[../index.html|Main HTML page]]
- [[../css/style.css|Shared CSS stylesheet]]
- [[../community.html|Community placeholder]]
- [[../join.html|Join placeholder]]
- [[../js/script.js|Linked JavaScript]]
- [[../Dummy/.html|Standalone CSS/HTML experiment]]

## Main implementation map

| Area | HTML | CSS | Current behavior |
|---|---|---|---|
| Design tokens | Font links in page heads | `:root` variables | Implemented |
| Navbar | `.navbar`, `.logo`, link list | nested navbar flex rules | Implemented |
| Hero | `.hero`, heading, paragraph, CTA | centered responsive block | Implemented |
| Category controls | `.category-navigation`, `button[data-category]` | tab-like states | Interface only |
| Shelves | `.anime-shelf`, `.anime-row` | Flexbox horizontal strip | Implemented |
| Cards | `<article>`, `<video>`, overlay, checkbox | fixed 16:9 cards | Visual implementation |
| Grid | No `.grid-view` applied | responsive CSS Grid | Prepared, inactive |
| Favourite | native checkbox | pseudo-element stars | Visual, not persisted |
| Show All | `<input>` control | reveal and hover states | Interface only |

## How to study this project

Start with [[01 - HTML Structure]], then read [[CSS Foundation]]. Continue through [[03 - Navigation and Hero]], [[04 - Anime Cards]], and [[05 - Layout and Responsiveness]] to trace markup from structure to presentation.
