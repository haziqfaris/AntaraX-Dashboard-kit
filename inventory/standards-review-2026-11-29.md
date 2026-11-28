# Standards review, 29 Nov 2026

**Status:** proposed. Only the owner decides. This page changes no standard, so `VERSION` and `CHANGELOG.md` are untouched. If the owner accepts an item, it goes into the SPEC it names with a version bump, and the decision is recorded in the brand kit's `guide/10-decisions-log.md`.

A review against WCAG 2.2, NIST SP 800-63B, OWASP ASVS, W3C Design Tokens and Nielsen's heuristics found the kit aligned on most points. WCAG 2.2 AA, NIST SP 800-63B and contrast are already covered. Three things remain.

| # | Item | Where it would land | Proposal |
|---|---|---|---|
| 1 | WCAG 2.2 adds checks that need a named test: Focus Not Obscured (a sticky bar must not hide the focused item), Target Size (24 by 24 pixels at least) and Dragging Movements | `axle/SPEC.md` accessibility line, `app/SPEC.md` accessibility line | Name the three checks in the accessibility line, and add them to the automated checks in CI |
| 2 | Brand tokens are `tokens.json` and CSS, not in the W3C Design Tokens (DTCG) format | brand kit 13, `axle/tokens.css` | Offer a DTCG export beside `tokens.json` so design tools can read it. CSS stays the source |
| 3 | Passkeys are "later, as an addition" (`getting-in/SPEC.md`, two-step method) | `getting-in/SPEC.md` §7 | Set a trigger for when they are added, for example when a product's identity provider supports them, and record it as an open question |

Not a gap: password rules, contrast ratios and the WCAG version, which the specs already state.
