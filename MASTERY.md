# Mastery check — CSS Project 1 — Profile card

“Nailed it” is a three-gate decision. You must pass **all three** gates; a green automated run alone is not mastery.

## Gate 1 — Automated project checks

From the repository root, run:

```sh
node --test test/mastery.test.mjs
```

Every check must pass without skipping, deleting, or weakening a check.

- [ ] Body typography and page colors establish an inherited base.
- [ ] Class-based card, skill-label, and action styles create distinct component roles without ID selectors.
- [ ] The action has separate hover and focus-visible rules, and the focus rule retains a visible outline.

These checks cover selected functional and structural criteria. They do **not** claim to judge visual quality, usability, or accessibility conformance.

## Gate 2 — Applicable manual browser and accessibility checks

- [ ] Use the keyboard to focus the action link and confirm its indicator is visible against the card.
- [ ] Inspect one cascade conflict and identify the winning declaration, specificity, and source order.
- [ ] At 200% zoom, the card reflows without clipped text or page-level horizontal scrolling.

Record the browser, viewport/zoom, input method, and any assistive technology used.

## Gate 3 — Explain back

Answer all three prompts in your own words. Each answer passes when it is accurate, points to concrete evidence in this project, and explains the reason or trade-off—not merely what a line says. A peer, mentor, or reviewer should ask one follow-up where an answer is unclear and record pass/revise for every prompt.

1. Which text and color values inherit from body, and where did you intentionally override them?
2. Why did you choose class selectors for the component instead of an ID or deeply nested selectors?
3. How do hover and focus-visible serve different interactions?

## Evidence record

Keep this short record in an issue, pull request, or learning log:

- Commit checked:
- Automated command, date/time, and result:
- Manual check environment and result for each item (or the documented not-applicable reason):
- Explain-back reviewer and pass/revise result for prompts 1–3:
- Help, tools, examples, or references used:
- Remaining limitation or next improvement:

## Honest boundary

This is formative practice, not a certification or proof of independent authorship. The repository owner can edit both code and visible checks, so CI records evidence about one revision rather than guaranteeing mastery. Manual observations and explain-back review remain necessary, and no single project demonstrates complete accessibility or professional readiness.
