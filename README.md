# Frontend Mentor - Product preview card component solution

This is a solution to the [Product preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover and focus states for interactive elements

### Screenshot

![](Screenshot.png)

### Links

- Solution URL: [ADD YOUR REPOSITORY URL HERE](https://github.com/aaldawy923-oss/product-preview-card-component-main/edit/main)
- Live Site URL: [ADD YOUR LIVE SITE URL HERE](https://aaldawy923-oss.github.io/product-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Responsive images with the `<picture>` element
- Media queries (desktop-first, one breakpoint at `48em`)
- [Google Fonts](https://fonts.google.com/) - Montserrat and Fraunces

### What I learned

#### Responsive images with picture

The design uses two different images, so one `<img>` with CSS was not enough. A `<source>` with a media condition swaps the image, and I used the same `48em` breakpoint in my CSS so the image and the layout change together.

```html
<picture>
  <source srcset="images/image-product-mobile.jpg" media="(max-width:48em)">
  <img src="images/image-product-desktop.jpg" alt="Gabrielle Essence perfume bottle">
</picture>
```

#### Making an image fill its half of a flex layout

Giving the image `height: 100%` and `object-fit: cover` lets it fill the column without being stretched, and `overflow: hidden` on the card keeps the rounded corners.

```css
.container .card picture img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

#### Smaller lessons

- `padding` is applied to each side, so a total gap of 25px between the screen and the card is `12.5px` per side.
- `em` is relative to the parent's font size while `rem` is relative to the root, which is why `2em` and `2rem` gave different sizes.
- A media query should come after the base rules, and its selector should match the base selector, so it does not depend on file order.
- Testing at the exact design width (375px) matters, because text wraps differently at other widths.

### Continued development

- Add a visible `:focus-visible` style for the button.
- Test the full range of screen sizes from 320px up, not only the two design widths.
- Focus more on HTML elements and learn more about Flexbox.
- Practice CSS Grid, since I used Flexbox for everything in this project.

### Useful resources

- [MDN - The picture element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/picture) - Helped me understand how to serve different images by screen size.
- [MDN - object-fit](https://developer.mozilla.org/en-US/docs/Web/CSS/object-fit) - Explained how to make an image fill a box without distortion.
- [MDN - Flexbox](https://developer.mozilla.org/en-US/docs/Learn/CSS/CSS_layout/Flexbox) - Reference for centering and for splitting the card into two equal columns.

### AI Collaboration

I used the free version of Claude as a mentor while building this project. I wrote the HTML and CSS myself. Claude reviewed my code, measured my page against the design, and gave hints and questions instead of finished code, which pushed me to find and fix mistakes myself (for example a misspelled tag, a misplaced `flex`, and the `em`/`rem` mix-up). It was a great tool for beginners and it worked well for this project. One thing that did not work well was when I tested at the wrong screen width and got confusing results, so I learned to check the viewport width first.

## Author

- Frontend Mentor - [@aaldawy923-oss](https://www.frontendmentor.io/profile/aaldawy923-oss)
- Name - Aldhwi-muhammad
