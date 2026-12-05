# Frontend Mentor - Social links profile solution

This is a solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ).

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### Screenshot

![Social links profile](./screenshot.png)

### Links

- Solution URL: [GitHub repo](https://github.com/eslamshaban-dev/social-links-profile)
- Live Site URL: [Live site](https://eslamshaban-dev.github.io/social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Local variable font with `@font-face`

### What I learned

Links should be real links. I first built the social buttons with `<div>`,
so you couldn't click them or reach them with the keyboard.
Now they are `<a>` tags inside a list:

```html
<ul class="social-links">
  <li><a href="#" class="social-link">GitHub</a></li>
  <li><a href="#" class="social-link">Frontend Mentor</a></li>
</ul>
```

I also added `:focus-visible` next to `:hover`,
so keyboard users see the same state as mouse users:

```css
.social-link:hover,
.social-link:focus-visible {
  background-color: var(--green);
  color: var(--grey-700);
}
```

### Continued development

I want to stop using `position: absolute` to center things,
and get better at the difference between `max-width` and `min-width`.

### AI Collaboration

I built the first version myself. Then I used Claude to review it.
It explained the problems in my code and wrote some of the fixes,
like the sizes and the centering. I applied them and made sure
I understood each change.

## Author

- GitHub - [eslamshaban-dev](https://github.com/eslamshaban-dev)
- LinkedIn - [Eslam Shaban](https://www.linkedin.com/in/eslamshaban-dev)
