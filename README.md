# CSS Project 1 — Profile card

Style a semantic learner profile while keeping selectors shallow and every link state visible.

Companion notes: [CSS notes](https://kodenvibe.tech/notes/css/).

## Start your own copy

On GitHub, select **Use this template** → **Create a new repository**, choose whether it will be public or private, then clone your new repository and edit that copy.

**Time-box:** 45 minutes<br>
**Prerequisite:** CSS Foundations Lesson 1 and the HTML track<br>
**After-lesson milestone:** you can trace the cascade and style default, hover, and keyboard-focus states.

## Start

Open `index.html`; it already loads `styles.css`. Complete the CSS `TODO` comments. Do not change the HTML merely to make a selector easier.

## Acceptance checklist

- [ ] The external stylesheet loads with no console/network error.
- [ ] Element and class selectors each have a clear reason to exist.
- [ ] The card uses a class rather than an ID selector.
- [ ] Text color inherits from `body` unless a component needs a different role.
- [ ] The skill label, card border, and action link are visually distinct without deep selectors.
- [ ] Default, hover, and `:focus-visible` link states remain readable.
- [ ] The focus indicator is not removed and is visible against the card.
- [ ] In Developer Tools you can name the winning rule in one cascade conflict.

## Finish

Navigate with keyboard only, then inspect the computed `color` and `border-color`.

<!-- mastery-kit:start -->
## How to know you nailed it

[![Mastery checks](https://github.com/kodenvibekenya/css-profile-card/actions/workflows/mastery.yml/badge.svg)](https://github.com/kodenvibekenya/css-profile-card/actions/workflows/mastery.yml)

Open [MASTERY.md](MASTERY.md), then run:

```sh
node --test test/mastery.test.mjs
```

The untouched challenge is expected to start red. Keep the failures visible while you work; make the implementation satisfy the checks instead of deleting, skipping, or weakening them.

A project is complete only when the automated checks, real-use/manual checks, and all three explain-back prompts pass. The [free KODE Ń VIBE mastery guide](https://kodenvibe.tech/notes/mastery/) explains why a green check alone is not enough.
<!-- mastery-kit:end -->
