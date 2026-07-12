# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

![QR code component preview](./screenshot.jpg)

Users should be able to:

- See hover and focus states for all interactive elements on the page
- View the optimal layout depending on their device's screen size

### Links

- Solution URL: [GitHub Repository](https://github.com/Axmerko/fm-blog-preview-card)
- Live Site URL: [https://vercel.com/axmerko/fm-blog-preview-card-axmerko]

## My process

### Built with

- Semantic HTML5 markup
- CSS standard styling
- Flexbox
- Mobile-first workflow

### What I learned

During this project, I significantly deepened my understanding of modern CSS layout techniques and the CSS cascade. I successfully implemented a neo-brutalist design style using hard shadows and focused on building a fully responsive component without relying on fixed pixel dimensions.

Here are a few key techniques I applied:

**1. Neo-brutalist Shadows**
Instead of typical soft drop shadows, I used `box-shadow` with a `0px` blur radius to create the solid, sharp offset effect required by the design.

```css
.card {
  border: 1px solid #121212;
  box-shadow: 8px 8px 0px #121212;
}
```

**2. Fluid Mobile Responsiveness**
To ensure the card doesn't stretch edge-to-edge on small mobile screens, I utilized the `calc()` function. This maintains a consistent 24px safety margin on both sides regardless of the viewport width.

```css
.card {
  max-width: 384px;
  width: calc(100% - 48px);
}
```

**3. CSS Specificity and Cascade**
I learned how to properly manage CSS specificity, using the child combinator (`>`) to target exact elements and prevent broader rules from overwriting specific font weights.

### Continued development

In future projects, I plan to continue refining my skills with flexible layouts and perfect pixel-to-code translation. This solid foundation in HTML and CSS will be crucial as I transition into building more complex, logic-heavy applications using frameworks like React Native and TypeScript.

### AI Collaboration

- **Tools used:** Gemini
- **How I used it:** I used Gemini as a pair-programming assistant to debug CSS layout issues, specifically identifying why certain elements were overflowing their containers and resolving CSS cascade conflicts.
- **What worked well:** Discussing the differences between `margin` and `padding` and breaking down Flexbox behavior helped me fix alignment issues efficiently while understanding the underlying concepts.

## Author

- Miroslav Adrian Axmann
- GitHub - [Axmerko](https://github.com/Axmerko)
- Frontend Mentor - [@Axmerko](https://www.frontendmentor.io/profile/Axmerko)