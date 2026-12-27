## 1. Understanding how CSS works

CSS controls how HTML elements look, how they are positioned, how much space they occupy and how they respond to interactions.

Think of it this way:

- HTML defines the structure.
    
- CSS controls the presentation.
    
- JavaScript controls behaviour and interaction.
    

For example:

```
<div class="anime-card">
    <video class="card-media"></video>
</div>
```

```
.anime-card {
    width: 300px;
    aspect-ratio: 16 / 9;
}
```

The HTML creates the card. The CSS determines its dimensions.

**Anime Nexus reference:** The actual `.anime-card` styling is in [[css/style.css]] — lines 187–195.

---

## 2. Selectors — choosing what to style

A selector tells CSS which HTML elements should receive a particular style.

|Selector|What it targets|
|---|---|
|`h1`|All h1 elements|
|`.anime-card`|Elements with the anime-card class|
|`#main`|The element with id="main"|
|`.anime-card video`|Videos inside anime-card elements|
|`.anime-card:hover`|Anime cards being hovered over|

**Anime Nexus references:**

- Universal selector `*`: [[css/style.css]] — line 1.
    
- Element selectors `body`, `h1`, `h2`, `h3`: [[css/style.css]] — lines 21 and 27.
    
- Class selectors such as `.navbar` and `.hero`: [[css/style.css]] — lines 41 and 105.
    

### Multiple classes

Remember this:

```
<div class="anime-card card"></div>
```

Both classes belong to the same element.

You can target either class:

```
.anime-card {
    width: 300px;
}

.card {
    border-radius: 12px;
}
```

You can also target an element that has both:

```
.anime-card.card {
    /* Styles */
}
```

The difference is important.

- `.anime-card .card` means an element with class `card` inside an element with class `anime-card`.
    
- `.anime-card.card` means one element carrying both classes.
    

---

## 3. CSS nesting

You're already using nested CSS in Anime Nexus.

For example:

```
.navbar {
    display: flex;

    .logo {
        font-size: 2rem;
    }

    ul {
        display: flex;

        a {
            text-decoration: none;
        }
    }
}
```

This is CSS nesting.

It helps group styles according to the HTML structure.

The equivalent traditional CSS is:

```
.navbar {
    display: flex;
}

.navbar .logo {
    font-size: 2rem;
}

.navbar ul {
    display: flex;
}

.navbar ul a {
    text-decoration: none;
}
```

Both approaches express the same relationships.

**Important:** Nesting doesn't create HTML elements. It simply organizes CSS selectors.

**Anime Nexus reference:** Your actual nested navigation styles are in [[css/style.css]] — lines 41–103. The nested `.logo`, `ul`, `a`, and `&:hover` rules are particularly useful examples.

---

## 4. The box model

Every HTML element can be understood as a rectangular box.

The box model has four important parts:

1. Content — the actual content.
    
2. Padding — space between content and border.
    
3. Border — the element's boundary.
    
4. Margin — space outside the border.
    

Example:

```
.anime-card {
    padding: 1rem;
    border: 1px solid purple;
    margin: 1rem;
}
```

**Anime Nexus references:**

- Padding: [[css/style.css]] — lines 46, 107 and 184.
    
- Border: [[css/style.css]] — lines 49, 151–153 and 192.
    
- Margin: [[css/style.css]] — lines 34, 107 and 147.
    

### box-sizing

Your stylesheet starts with:

```
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}
```

The `*` selector targets every element.

`box-sizing: border-box` makes the declared width include the content, padding and border.

For example:

```
.card {
    width: 300px;
    padding: 20px;
    border: 2px solid purple;
}
```

With `border-box`, the total width remains 300px.

Without it, the padding and borders would increase the total width.

**Anime Nexus reference:** [[css/style.css]] — lines 1–5, particularly line 4 for `box-sizing`.

---

## 5. CSS dimensions and units

You'll encounter several units in your stylesheet.

|Unit|Meaning|Example|
|---|---|---|
|`px`|Pixels|`width: 300px`|
|`%`|Percentage of a relevant containing dimension|`width: 100%`|
|`rem`|Relative to the root font size|`padding: 1rem`|
|`vw`|Percentage of viewport width|`font-size: 2vw`|
|`vh`|Percentage of viewport height|`height: 50vh`|

**Anime Nexus references:**

- `px`: [[css/style.css]] — lines 49, 53, 188–193.
    
- `rem`: [[css/style.css]] — lines 46–47, 53, 66, 107 and 117.
    
- `vw`: [[css/style.css]] — lines 46, 53, 66 and 110.
    
- `%`: [[css/style.css]] — lines 77, 199 and 200.
    

### Understanding clamp()

You've used this:

```
padding: 1rem clamp(1rem, 4vw, 4rem);
```

`clamp()` accepts three values:

```
clamp(minimum, preferred, maximum)
```

It tells CSS to use a preferred value while respecting a minimum and maximum.

In this example:

- Minimum: `1rem`
    
- Preferred: `4vw`
    
- Maximum: `4rem`
    

This is useful for responsive layouts.

**Anime Nexus references:** [[css/style.css]] — lines 46, 53, 66, 110, 145–146 and 184.

---

## 6. Flexbox — arranging elements

Your anime row uses Flexbox:

```
.anime-row {
    display: flex;
    flex-wrap: nowrap;
    overflow-x: auto;
    gap: 1.25rem;
}
```

**Anime Nexus reference:** [[css/style.css]] — lines 179–185.

Let's understand each declaration.

### display: flex

Makes the element a flex container. Its direct children become flex items.

By default, they are arranged horizontally.

**Reference:** [[css/style.css]] — line 180.

### flex-wrap: nowrap

Prevents the items from moving onto another line.

**Reference:** [[css/style.css]] — line 181.

### overflow-x: auto

Allows horizontal scrolling when the contents exceed the available width.

**Reference:** [[css/style.css]] — line 182.

### gap: 1.25rem

Creates space between the cards.

**Reference:** [[css/style.css]] — line 183.

### Understanding flex sizing

Your card uses:

```
.anime-card {
    flex: 0 0 300px;
}
```

**Anime Nexus reference:** [[css/style.css]] — line 188.

This shorthand represents:

```
flex-grow: 0;
flex-shrink: 0;
flex-basis: 300px;
```

- Grow: don't expand to fill extra space.
    
- Shrink: don't become narrower to fit.
    
- Basis: start with a width of 300px.
    

This is why your cards maintain their size when placed inside the scrolling row.

---

## 7. Aspect ratio and object fitting

Your card uses:

```
aspect-ratio: 16 / 9;
```

This establishes the width-to-height relationship.

A 300px-wide card with a 16:9 ratio will be approximately 169px tall.

**Anime Nexus reference:** [[css/style.css]] — line 190.

For images and videos, you'll encounter:

```
object-fit: cover;
```

and:

```
object-fit: contain;
```

**Cover:** fills the available area, potentially cropping some of the image.

**Contain:** displays the entire image, potentially leaving empty space.

Your current stylesheet uses `contain`:

```
.card-media {
    object-fit: contain;
}
```

**Anime Nexus reference:** [[css/style.css]] — lines 197–202, particularly line 201.

For our anime previews, we'll experiment with these to find the best presentation.

---

## 8. Positioning — important for our overlay design

This is one of the most important concepts for the next stage.

CSS has different positioning modes.

### Static

```
.card {
    position: static;
}
```

The default positioning behaviour. Elements follow the normal document flow.

### Relative

```
.card {
    position: relative;
}
```

The element stays in the normal flow, but it can also establish a positioning reference for absolutely positioned descendants.

**Anime Nexus reference:** Your navigation links already use `position: relative` in [[css/style.css]] — line 71.

### Absolute

```
.card-info {
    position: absolute;
    bottom: 0;
    left: 0;
}
```

The element is positioned relative to its nearest positioned ancestor.

This is how we can place text over the bottom of an anime poster.

**Anime Nexus reference:** Your `.sr-only` accessibility class uses `position: absolute` in [[css/style.css]] — line 30. The card overlay example above is a technique we haven't implemented yet.

### How the overlay works

Imagine this structure:

```
<div class="anime-card">
    <video class="card-media"></video>

    <div class="card-info">
        <h3>Black Clover</h3>
        <p>Action · Adventure · Fantasy</p>
    </div>
</div>
```

The card becomes the positioning reference:

```
.anime-card {
    position: relative;
}
```

The information becomes an overlay:

```
.card-info {
    position: absolute;
    bottom: 0;
    left: 0;
}
```

The `bottom` and `left` properties position the information relative to the card.

This is the foundation of option 2.

---

## 9. Pseudo-classes and pseudo-elements

You've already used these in your navigation.

### Pseudo-classes

They target an element in a particular state.

```
button:hover {
    color: purple;
}
```

`:hover` applies when the pointer is over the element.

**Anime Nexus references:** [[css/style.css]] — lines 87, 125 and 162.

```
button:focus-visible {
    outline: 3px solid purple;
}
```

`:focus-visible` provides a visible focus indicator when keyboard navigation requires it.

**Anime Nexus references:** [[css/style.css]] — lines 96, 130 and 167.

### Pseudo-elements

They let you style a particular part of an element or create a decorative element.

You've used:

```
a::after {
    content: "";
}
```

`::after` creates a generated element after the anchor's content.

Your navigation uses it to create an animated underline.

**Anime Nexus reference:** [[css/style.css]] — lines 74–85.

---

## 10. Transitions

Transitions make changes between CSS states gradual.

Example from your stylesheet:

```
.button {
    transition: background-color 200ms ease,
                transform 200ms ease;
}
```

This means changes to the background colour and transform happen over 200 milliseconds.

Without a transition, the change would happen immediately.

We'll use transitions later for the overlay's appearance.

**Anime Nexus references:**

- Navigation link transition: [[css/style.css]] — line 72.
    
- Navigation underline transition: [[css/style.css]] — line 84.
    
- Hero button transition: [[css/style.css]] — line 123.
    
- Category button transition: [[css/style.css]] — line 160.
    

---

## 11. Backgrounds and gradients

A background can be a colour, image or gradient.

For example:

```
.card-info {
    background: linear-gradient(
        transparent,
        rgba(0, 0, 0, 0.85)
    );
}
```

This creates a gradient that transitions from transparent to dark.

Why is this useful?

Because text placed over anime artwork can be difficult to read. A gradient improves contrast while allowing the artwork to remain visible.

**Anime Nexus reference:** We haven't implemented this gradient yet. It will be part of our card overlay experiment.

---

## 12. CSS custom properties

Your stylesheet defines:

```
:root {
    --primary-color: #54349a;
    --background-color: #FFFFFF;
    --text-color: #24213A;
}
```

These are CSS custom properties, commonly called CSS variables.

**Anime Nexus reference:** [[css/style.css]] — lines 7–19.

You can reuse them:

```
.navbar {
    background-color: var(--primary-color);
}

.hero h1 {
    color: var(--primary-color);
}
```

If you change the primary colour in `:root`, every declaration using that variable receives the new value.

This makes maintaining a consistent design much easier.

**Anime Nexus references:**

- Variable definitions: [[css/style.css]] — lines 7–19.
    
- Variable usage in the navbar: [[css/style.css]] — line 45.
    
- Variable usage in the hero: [[css/style.css]] — line 111.
    

---

# What to understand before continuing

For the Anime Nexus card experiment, these are the concepts worth understanding first:

1. Selectors and nested CSS.
    
2. The box model.
    
3. Flexbox and dimensions.
    
4. Relative and absolute positioning.
    
5. Z-index and stacking.
    
6. Pseudo-classes.
    
7. Transitions and gradients.
    

You don't need to master every CSS property before continuing.

## Our learning approach

As we build the overlay card, we'll follow this process:

**Understand → Predict → Implement → Inspect → Experiment.**

I can explain a property, but you'll get to predict what happens when we change it. Then we'll test your prediction in the browser.

The goal is not just to finish Anime Nexus. It's to understand the CSS well enough that you can design your next interface without blindly relying on generated code.

---

## Reference maintenance

The line numbers in this document refer to the version of `css/style.css` we inspected on the `main` branch.

Whenever the stylesheet changes significantly, we should update the references so they continue pointing to the correct declarations.

**Important:** The references to `[[css/style.css]]` open the local stylesheet in Obsidian. The accompanying line numbers tell you exactly where to inspect the code.