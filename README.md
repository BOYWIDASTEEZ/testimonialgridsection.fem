# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Links

- Solution URL: (https://github.com/BOYWIDASTEEZ/testimonialgridsection.fem.git)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

## ⚙️ My Process

- 1. Setting Up the Project
- Created the HTML structure with multiple card elements
- Assigned individual classes to each card (card-1 to card-5)
- Linked the CSS file to style the layout

---

- 2. Building the Desktop Grid Layout
- Used CSS Grid to structure the layout:
  - Defined a 4-column grid using `grid-template-columns: repeat(4, 1fr)`
  - Added spacing between cards using `gap`
- Positioned and resized certain cards using:
  - `grid-column: span`
  - `grid-row: span`
- Adjusted visual layering using `z-index` where necessary

---

- 3. Styling the Cards
- Applied background colors and text colors to each card
- Added visual hierarchy using spacing and layout
- Ensured each card had a consistent design structure

---

- 4. Making the Layout Responsive
- Introduced a media query for small screens (`max-width: 400px`)
- Changed the grid to a single column:
  ```css
  grid-template-columns: 1fr;
  ```

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

- 1. CSS Grid Layout

- Learned how to use:
  - `display: grid`
  - `grid-template-columns`
  - `grid-column` and `grid-row`
- Used `repeat()` to create flexible column layouts

---

- 2. Responsive Design with Media Queries

- Used `@media (max-width: 400px)` to target mobile screens
- Overrode desktop grid settings to create a single-column layout
- Understood how layouts adapt based on screen size

---

- 3. Stacking Elements on Mobile

- Converted the grid into a single column:

```css
grid-template-columns: 1fr;
```

### Continued development

Use this section to outline areas that you want to continue focusing on in future projects. These could be concepts you're still not completely comfortable with or techniques you found useful that you want to refine and perfect.

## Author

- Frontend Mentor - [@BOYWIDASTEEZ](https://www.frontendmentor.io/profile/BOYWIDASTEEZ)
