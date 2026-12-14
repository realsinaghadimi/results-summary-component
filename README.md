# Frontend Mentor - Results Summary Component

A responsive results summary card built as a solution to the [Frontend Mentor Results Summary Component challenge](https://www.frontendmentor.io/challenges/results-summary-component-CE_K6s0maV).

The project presents a test result with an overall score, a rank, a percentile message, and a breakdown of four category scores (Reaction, Memory, Verbal, and Visual) with a continue button. It uses a mobile-first responsive layout and modern CSS features, including custom properties, fluid typography and spacing, cascade layers, CSS nesting, and data-attribute-driven theming.

## Table of contents

- [Overview](#overview)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [Features](#features)
- [Modern CSS techniques](#modern-css-techniques)
- [Built with](#built-with)
- [Project structure](#project-structure)
- [Getting started](#getting-started)
- [What I learned](#what-i-learned)
- [Continued development](#continued-development)
- [Useful resources](#useful-resources)
- [AI collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

The page displays a results summary with an overall score of 76 out of 100, a "Great" rank, and a message saying the user scored higher than 65% of people who have taken the test. A summary section lists four category scores, each with its own icon and accent color, followed by a "Continue" button. The layout changes from a vertically stacked card on smaller screens to a two-column card on wider screens.

### Screenshots

**Desktop**

![Desktop preview](./screenshots/desktop-screenshot.jpeg)

**Mobile**

![Mobile preview](./screenshots/mobile-screenshot.jpeg)

### Links

- **Live site:** Add your deployed project URL here.
- **GitHub repository:** Add your repository URL here.
- **Frontend Mentor challenge:** [Results Summary Component](https://www.frontendmentor.io/challenges/results-summary-component-CE_K6s0maV)

## Features

- Responsive, mobile-first layout that stacks on small screens and becomes two columns from `37.5rem` (600px) and up.
- Gradient results panel with a translucent circular score badge.
- Four color-coded summary items (Reaction, Memory, Verbal, and Visual), each with its own icon, tint, and accent color.
- Inline SVG icons that inherit their color from the item's accent color.
- Fluid typography and spacing with CSS `clamp()`.
- Reusable CSS custom properties for colors, gradients, fonts, font weights, type scale, and spacing.
- Self-hosted variable font (Hanken Grotesk) with `font-display: swap`.
- "Continue" button with a gradient hover state and a visible keyboard focus outline.
- Soft card shadow and rounded corners on larger screens.

## Modern CSS techniques

The stylesheet uses modern CSS features to keep the design responsive, consistent, and maintainable.

### Fluid typography and spacing

CSS `clamp()` defines the type and spacing scales. Values grow or shrink smoothly with the viewport while staying within minimum and maximum limits, so the design needs very few breakpoints.

```css
:root {
    --step-1: clamp(1.35rem, 1.2386rem + 0.4751vw, 1.6663rem);
    --step-5: clamp(2.7994rem, 1.9326rem + 3.6981vw, 5.2609rem);

    --space-xs: clamp(0.875rem, 0.853rem + 0.0939vw, 0.9375rem);
    --space-l: clamp(2.25rem, 2.162rem + 0.3756vw, 2.5rem);
}
```

### CSS custom properties and HSL color tokens

Colors are stored as raw HSL values (without the `hsl()` wrapper) and then wrapped into ready-to-use tokens. Keeping the raw values makes it easy to add transparency anywhere without defining a second color.

```css
:root {
    --clr-neutral-hsl-700: 224, 30%, 27%;
    --clr-neutral-700: hsl(var(--clr-neutral-hsl-700));
}

.summary-score {
    color: hsl(var(--clr-neutral-hsl-700), 0.5); /* same color, 50% opacity */
}
```

The `:root` selector contains reusable design tokens for:

- Primary, secondary, and neutral colors.
- Gradients (`--gradient-primary` and `--gradient-to-transparent`).
- Accent colors for the four summary categories.
- Font family and font weights.
- Fluid type scale (`--step--2` to `--step-5`).
- Fluid spacing scale (`--space-2xs` to `--space-l`).

### Data attributes for theming

Each summary item sets a single `--item-color` custom property through a `data-item-type` attribute. The background tint, icon stroke, and title color all derive from that one value, so adding a new category only needs a new accent color and one attribute selector.

```html
<div class="summary-item" data-item-type="accent-1">...</div>
```

```css
.summary-item {
    background-color: hsl(var(--item-color), 0.1);
}

.summary-item svg {
    stroke: hsl(var(--item-color));
}

.summary-item[data-item-type="accent-1"] {
    --item-color: var(--clr-accent-1);
}
```

### CSS cascade layers

The stylesheet separates its rules into cascade layers to keep the order of precedence predictable:

```css
@layer base {
    /* Font face, colors, gradients, type scale, and spacing tokens */
}

@layer reset {
    /* Box sizing, margins, line height, media defaults, and text wrapping */
}

@layer layout {
    /* Page layout and component styles */
}
```

### CSS nesting and media queries

Nested rules keep related component styles and responsive behavior together. The card switches to a two-column grid at the desktop breakpoint:

```css
.results-summary {
    width: min(100%, 46rem);
    display: grid;

    @media (min-width: 37.5rem) {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        border-radius: var(--border-radius);
        overflow: hidden;
        box-shadow: 0.5rem 1rem 3rem hsl(var(--clr-neutral-hsl-700), 0.2);
    }
}
```

### Layout utilities

Two small utility classes handle most of the spacing in the component:

- `.grid-flow` creates a vertical grid stack with a consistent gap. Adding `data-spacing="large"` increases the gap.
- `.flex-group` aligns an icon and its label in a row with a small gap.

### Other modern CSS details

- `aspect-ratio: 1 / 1` with `border-radius: 50%` creates the circular score badge.
- `width: min(100%, 46rem)` keeps the card fluid on small screens and capped on large ones.
- `100svh` on the body avoids layout jumps from mobile browser toolbars.
- Logical properties such as `inline-size`, `block-size`, `min-block-size`, `max-inline-size`, and `margin-inline` describe dimensions in relation to the writing direction.
- `text-wrap: balance` on headings and `text-wrap: pretty` on paragraphs improve line breaking.
- `:is()` groups selectors in the reset layer without extra specificity.
- `interpolate-size: allow-keywords` is enabled only for users who have no reduced-motion preference.

### Accessibility and interaction

- Semantic structure with `<main>` and a clear heading hierarchy (`h1` for the page title, `h2` for the summary section, and `h3` for each category).
- `:focus-visible` provides a clear outline for keyboard navigation on the button.
- The button hover and focus states share the same gradient feedback.
- Text sizes are set in `rem`-based fluid values so they respect the user's browser font size settings.

## Built with

- Semantic HTML5
- Modern CSS
- CSS custom properties
- CSS cascade layers (`@layer`)
- CSS nesting
- CSS logical sizing properties
- Fluid typography and spacing with `clamp()`
- CSS Grid
- Flexbox
- Inline SVG icons
- Mobile-first workflow
- Media queries
- Self-hosted variable font: Hanken Grotesk

No JavaScript, framework, build tool, or external UI library is required.

## Project structure

The project uses the following structure. The `screenshots/` folder contains the desktop and mobile preview images referenced above:

```text
results-summary-component/
├── assets/
│   ├── fonts/
│   │   └── HankenGrotesk-VariableFont_wght.ttf
│   └── images/
│       └── favicon-32x32.png
├── screenshots/
│   ├── desktop-screenshot.jpeg
│   └── mobile-screenshot.jpeg
├── index.html
├── style.css
└── README.md
```

## Getting started

No dependencies or build tools are required.

1. Clone your repository:

   ```bash
   git clone <your-repository-url>
   ```

2. Move into the project directory:

   ```bash
   cd results-summary-component
   ```

3. Open `index.html` in your browser.

   You can also use the Live Server extension in Visual Studio Code to preview the page locally.

## What I learned

- Building a responsive card layout with a mobile-first workflow.
- Creating fluid typography and spacing scales with `clamp()`.
- Organizing CSS with cascade layers.
- Storing colors as raw HSL values so transparency can be applied anywhere.
- Driving component variants with data attributes and a single custom property.
- Applying CSS nesting and media queries to component styles.
- Building layouts with CSS Grid and Flexbox, and creating reusable utilities like `.grid-flow` and `.flex-group`.
- Styling inline SVG icons with CSS by setting `stroke` from a custom property.
- Creating gradients, including a gradient that fades to transparent for the score badge.
- Using `aspect-ratio` and `border-radius` to build a perfect circle.
- Self-hosting a variable font with `@font-face` and `font-display: swap`.
- Improving keyboard accessibility with `:focus-visible`.

## Continued development

- Connect the "Continue" button to real navigation or functionality if the project is extended.
- Generate the score and summary items from data (for example with JavaScript) instead of hardcoding them.
- Add `aria-hidden="true"` to the decorative SVG icons so screen readers skip them.
- Review color contrast, especially the semi-transparent text on the gradient panel.
- Test the layout across more screen sizes and browsers.
- Review keyboard navigation and screen-reader behavior.
- Add the live project and repository URLs to the Links section after deployment.

## Useful resources

- [Frontend Mentor - Results Summary Component](https://www.frontendmentor.io/challenges/results-summary-component-CE_K6s0maV) - The original challenge brief.
- [Utopia](https://utopia.fyi/) - A fluid type and space scale generator, which is the source of the `--step-*` and `--space-*` tokens.
- [MDN - CSS `clamp()`](https://developer.mozilla.org/en-US/docs/Web/CSS/clamp) - Documentation for fluid and bounded values.
- [MDN - CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties) - A guide to reusable CSS variables.
- [MDN - CSS cascade layers](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer) - Documentation for organizing the cascade.
- [MDN - CSS nesting](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting) - A guide to nested style rules.
- [MDN - CSS Grid](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - A guide to grid-based layouts.
- [MDN - `aspect-ratio`](https://developer.mozilla.org/en-US/docs/Web/CSS/aspect-ratio) - Documentation for sizing elements by ratio.
- [MDN - `text-wrap`](https://developer.mozilla.org/en-US/docs/Web/CSS/text-wrap) - Documentation for balanced and pretty text wrapping.

## AI collaboration

Claude was used as a supporting tool for preparing and organizing this project documentation. The results summary page itself is built with HTML and CSS.

## Author

- GitHub: Add your GitHub profile link here.

## Acknowledgments

- [Frontend Mentor](https://www.frontendmentor.io/) for providing the challenge and design brief.