# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/MAARYOH/SOCIAL-LINKS)
- Live Site URL: [Live Site on GitHub Pages](https://github.com/MAARYOH/SOCIAL-LINKS/)

## My process

### Built with

- Semantic HTML5 markup
- SCSS (modular architecture with `_reset.scss` via `@use`)
- Local variable font (`@font-face`)
- Flexbox
- BEM methodology
- Mobile-first workflow

### What I learned

Working on this challenge helped me solidify how to structure a modular SCSS setup using a custom `_reset.scss` partial imported via `@use "reset";`. I also practiced building full-width interactive link buttons inside a flexbox column layout without `align-items: center` shrinking their width, and implemented accessible `:hover` and `:focus-visible` states.

```html
<ul class="profile__links">
  <li class="profile__item">
    <a class="profile__btn" href="#">GitHub</a>
  </li>
  <li class="profile__item">
    <a class="profile__btn" href="#">Frontend Mentor</a>
  </li>
</ul>
```

```scss
.profile__links {
  display: flex;
  flex-direction: column;
  width: 100%;
  margin: 22px 0 0;
  gap: 16px;
}

.profile__btn {
  display: block;
  text-align: center;
  padding: 12px;
  border-radius: 8px;
  background-color: hsl(0, 0%, 20%);
  font-size: 0.875rem;
  font-weight: 700;

  &:hover,
  &:focus-visible {
    background-color: hsl(75, 94%, 57%);
    color: hsl(0, 0%, 8%);
  }
}
```

### Continued development

In upcoming challenges, I want to continue practicing responsive sizing with `rem` units, refining CSS Grid layouts, and building multi-column page sections.

### Useful resources

- [A (more) Modern CSS Reset by Andy Bell](https://piccalil.li/blog/a-more-modern-css-reset/) - Used as the foundation for `_reset.scss` to handle `box-sizing`, default margins, and list styles cleanly.
- [MDN Web Docs - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - Helped me implement keyboard-accessible focus states alongside `:hover`.

### AI Collaboration

- **Tools used:** AI coding assistant.
- **How it was used:** For setting up a modular `_reset.scss` file with `@use`, debugging Flexbox alignment for full-width list items, and verifying typography weights for the variable `Inter` font.
- **What worked well:** Clear step-by-step explanations of how `flex-direction: column` affects `align-items` and how to structure clean BEM class names.

## Author

- Frontend Mentor - [@MAARYOH](https://www.frontendmentor.io/profile/MAARYOH)
- GitHub - [@MAARYOH](https://github.com/MAARYOH)
