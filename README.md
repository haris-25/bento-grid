# Frontend Mentor - Bento Grid Solution

This is a solution to the Bento grid challenge on Frontend Mentor. Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Overview

### The Challenge

Users should be able to:

- View the optimal layout for the interface depending on their device's screen size (complex 4-column multi-row Bento grid on desktop, single-column stacked layout on mobile)
- See proper card image overflows, dropshadows, and responsive typography

### Links

- **Live Site URL:** [https://bento-grid-responsive.netlify.app/](https://bento-grid-responsive.netlify.app/)
- **Solution URL:** [https://github.com/haris-25/bento-grid](https://github.com/haris-25/bento-grid)

## My Process

### Built With

- Semantic HTML5 markup
- CSS custom styling & reset (`box-sizing: border-box`)
- Native CSS nesting for modular selector scoping
- Advanced CSS Grid (`grid-template-areas`) for multi-span Bento positioning
- CSS `overflow: clip` / `overflow: hidden` for cropped decorative card illustrations
- Responsive font sizing and spacing using `vw` and `vh` units
- Media queries for responsive layout transformations

### What I Learned

This challenge provided comprehensive practice with complex 2D CSS Grid layouts and managing overlapping decorative illustrations:

* Mapping out a multi-row, multi-column Bento grid using named grid areas:
```css
#bento-grid {
  display: grid;
  grid-template-areas: 
    "seven one   one   four"
    "seven two   three four" 
    "eight two   three four"
    "eight six   five  five";
  gap: 1.5vw;
}
```
Using native CSS nesting and direct child rules for clean component styling:
```css
#bento-grid > * {
  border-radius: 8px;
  padding: 1.5vw;
  display: grid;
  gap: 1.5vw;

  img {
    width: 100%;
  }

  h2 {
    font-size: 2.5vw;
    line-height: 2.5vw;
    font-weight: 600;
  }
}
```
Controlled image cropping and clipping within cards:
```css
#social-media-schedule {
  background-color: hsl(39, 100%, 71%);
  grid-area: three;
  overflow: clip;

  img {
    margin-bottom: -135px;
  }
}
```
