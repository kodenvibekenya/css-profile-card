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
## Get your automatic project grade

1. [Create your own copy](https://github.com/kodenvibekenya/css-profile-card/generate) from this template.
2. Read [MASTERY.md](MASTERY.md), then create an attempt branch:

   ```sh
   git switch -c attempt/my-project
   ```

3. Build the project and run the same check GitHub uses:

   ```sh
   node --test test/mastery.test.mjs
   ```

4. Commit and push the attempt branch:

   ```sh
   git add .
   git commit -m "Complete project attempt"
   git push -u origin attempt/my-project
   ```

GitHub Actions grades every pushed attempt automatically. **PASS — NAILED IT** means every required check passed. **REVISE — KEEP BUILDING** means the run shows what to fix before you push again. You do not need the KODE Ń VIBE owner to review or start anything; the template's `main` branch stays quiet on purpose.

The [free grading guide](https://kodenvibe.tech/notes/mastery/) explains the result and its limits.
<!-- mastery-kit:end -->
