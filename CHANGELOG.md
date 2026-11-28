# Changelog

The Dashboard kit has one version for all its standards (owner, 16 Oct 2026). Products pin it in `antarax-kit.lock` ([app/README.md](app/README.md#pin-the-kit)). Each release is tagged `v<version>` on `main`.

- **Major:** a product built to the previous version no longer conforms (a place, an order or a size changes).
- **Minor:** something new to adopt, or a rule tightened with a recorded way out.
- **Patch:** wording, mocks and tools only.

Every change needs an owner decision, recorded in the brand kit's `guide/10-decisions-log.md`.

## 1.25.0 · 28 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 28 Nov 2026, for AwanGan's Assist: "read a page's layout, extract tables, read handwriting, find objects in an image", "tables render as real tables", "objects render as labelled boxes over the image, drawn safely: SVG or CSS, never raw HTML from a model"; AwanGan decision 0076).

- **The chat app shows what a tool read from a picture** (`astryx/templates/ChatApp.tsx`, `README.md`, `kit-patterns.css`): `ChatTables` (a page's tables as tables, on Astryx's `Table`: each cell text only, never Markdown or HTML, the heading rows as the column headings, each table named, a wide one scrolling sideways) and `ChatBoxes` (labelled boxes over the picture the person sent, each drawn in CSS from its numbers and numbered on the picture, with the same boxes as a numbered list under it for a screen reader). Both print. First built in AwanGan's Assist at `/try`, where it passes `tools/check-product.mjs` at 1280 and 390px.
- **Adopt (a chat whose tools read tables or find things in a picture):** build them from these parts, never from a model's markup, list a page that shows them in `kit-pages.json`, and pin the lock to 1.25.0.

## 1.24.1 · 28 Nov 2026

Patch: a tool only (owner, haziqfaris, 28 Nov 2026, the same decision as 1.24.0).

- **`tools/check-shell.mjs` page width:** a lone child with its own ground (a card: a background or a border) is measured, not looked through. A short page whose one card spans the page, such as a page not found, passed the rule but failed the check, which measured the card's few lines of text inside it. A bare wrapper is still looked through, so a capped page wrapper is still caught.

## 1.24.0 · 28 Nov 2026

Minor: a rule tightened, with a recorded way out (owner, haziqfaris, 28 Nov 2026: "why does the UI skewed to the left instead of using all the spaces properly? make sure all the other pages are standardized and update the antaraX kit to make sure there are no unnecessary spaces"; brand kit guide/10). Juru's Post a job, a guided flow, sat in the left 980px of a 1600px page; the kit's own mocks and templates had taught the cap.

- **app/SPEC.md §11d, page width, the one source of the rule:** the page fills the area beside the sidebar, gutter to gutter; no `max-width` on the page, `main`, a page wrapper, a guided flow or a step form; more room means more columns (`auto-fill` grids, `.split` from 1100px), not wider things; prose keeps about 80 characters and a single field the width of what it holds, inside a layout that spans the page; a nearly empty page sits at the top left. AXLE points to it in axle/SPEC.md §6.4 and client projects in project/SPEC.md §8c; each spec's proving table gains a Page width row.
- **The templates fill the page:** `.guide-panel` (the guided flow) loses its 880px cap and `form.stepform` its 760px one; `.pickcards` and `.conncards` use `auto-fit`, so a few items share the row, and `.pickcards` takes balanced rows from `--cols` (`astryx/templates/kit-patterns.css`, `README.md`).
- **Balanced rows:** a short set shares its rows evenly, at most four across; six choices are two rows of three, never five and one (§11d).
- **The mocks fill the page:** every AXLE mock and both project AXLE mocks drop the 1320px (980px on Create an organisation) cap on `main`.
- **`tools/check-shell.mjs` measures it** at 1280px and wider: a page's content must reach within 80px of the window's right edge (the gutter and 48px), looking through a page wrapper that is the only child; a page of prose only passes. `tools/check-product.mjs` runs it on every page a product lists.
- **Adopt:** remove every cap on a page and its wrappers, make card and choice grids `auto-fit`, with balanced rows, put a second part beside the first, run `tools/check-product.mjs` at 1280 and 1920px (add 1920 to `widths` in `kit-pages.json`), and pin the lock to 1.24.0. A page that must stay narrow is recorded in the lock's `exceptions` as "Page width" with its reason.

## 1.23.0 · 27 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 27 Nov 2026, for AwanGan's Assist, phase C: "make an image from a description", "compare models: one question to two or three models side by side", "Helpful / Not helpful on every answer", "export a conversation to PDF"; AwanGan decision 0070).

- **The chat app gains pictures, comparing models, rating answers and a printed conversation** (`astryx/templates/ChatApp.tsx`, `README.md`, `kit-patterns.css`): `ChatImage` (a made picture with its description as its text alternative and Download), `ToolOffer` (Auto offers a tool when a message clearly asks for one), `ComparePicker` (two or three models, the most they could cost said before anything is sent), `ComposerMode`, `CompareAnswers` (side by side from 768px, tabs below, each with its own receipt, one kept as the reply), `AnswerFeedback` (Helpful and Not helpful, app/SPEC.md §9, with an optional reason from a fixed list) and `PrintSheet` with `PrintMessage` (the browser's print to PDF, A4, receipts included). `ToolMenu` takes `more` items beside the tools. All on Astryx's own parts: `Dialog`, `CheckboxList`, `TabList`, `ToggleButtonGroup`, `Selector`, `Button`, `Badge`. First built in AwanGan's Assist at `/try`, where it passes `tools/check-product.mjs` at 1280 and 390px, light and dark.
- **Adopt (a chat that makes pictures, compares models or takes ratings):** build them from these parts, list a page that shows them in `kit-pages.json`, and pin the lock to 1.23.0. A customer's Assist panel (app/SPEC.md §9) takes `AnswerFeedback` as it is; it still shows no model, provider or cost.

## 1.22.0 · 27 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 27 Nov 2026, for AwanGan's Assist: "attachments with a choice on each upload", "voice input: dictate a message", "AwanGan's tools in the message box, opened by + or by typing /"; AwanGan decision 0069).

- **The chat app gains files, tools and voice in the message box** (`astryx/templates/ChatApp.tsx`, `README.md`, `kit-patterns.css`): `AttachChoiceDialog` (every upload asks "Read it on our server first" or "Send it as it is", a choice that cannot be made greyed out with its reason), `AttachmentChip`, `ToolMenu` ("+"), `toolTrigger` ("/", Astryx's trigger menu), `ToolChip`, `ToolHead`, `Recording` and `useServerDictation` (recorded in the browser, transcribed by the product's own server, fitting Astryx's `ChatDictationButton`). All on Astryx's own parts: `Dialog`, `RadioList`, `DropdownMenu`, `ChatComposerInput`'s triggers, `ChatComposerDrawer`, `ChatDictationButton`, `FileInput`. Motion CSS only, none under `prefers-reduced-motion`. First built in AwanGan's Assist at `/try`, where it passes `tools/check-product.mjs` at 1280 and 390px, light and dark.
- **Adopt (a chat that takes files or tools):** build them from these parts, list a page that shows them in `kit-pages.json`, and pin the lock to 1.22.0.

## 1.21.0 · 27 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 27 Nov 2026, for AwanGan: "/try becomes AwanGan's own AI chat app, the same kind of app as Claude, ChatGPT or Grok", "drawn in AntaraX's own look from the kit, with the AI sparkle and the thinking motion", "every answer carries a receipt"; AwanGan decision 0068).

- **New template: the chat app** (`astryx/templates/ChatApp.tsx`, `README.md`, `kit-patterns.css`). A full-page chat on Astryx's own chat parts (`ChatLayout`, `ChatMessageList`, `ChatMessage`, `ChatMessageBubble`, `ChatComposer`, `Markdown`), with the kit's conversation list (new chat, search, rename, export, delete), the empty state with suggestions, the AI sparkle and its thinking motion, the masked chip and the receipt under every answer. The list folds into a drawer below 768px. Motion is CSS only and none under `prefers-reduced-motion`. First built in AwanGan's Assist at `/try`, where it passes `tools/check-product.mjs` at 1280 and 390px, light and dark.
- **The receipt** (model, on our server or paid, time, cost) is for a staff and developer chat only; app/SPEC.md §9's rule for a customer's Assist panel (no model, provider or cost) stands.
- **Adopt (a product that offers a full-page chat):** build it from the chat app, its bar from app/reference's `AppBar`, list its pages in `kit-pages.json`, and pin the lock to 1.21.0.

## 1.20.0 · 27 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 27 Nov 2026, for AwanGan's AXLE: developers should "create a new key" through "a guide wizard that shows me what I want to do, what I want to create, then I can choose which model or what kind of AI capabilities… Then I can generate my keys and I can start using it. It should be that simple", "interactive, animated"; AwanGan decision 0067).

- **New template: the guided flow** (`astryx/templates/README.md`, `kit-patterns.css`). One decision a screen under Astryx's `Stepper`, choice cards from `SelectableCard`, a review in plain lines, and a secret shown once with a copy button. The step is in the address; the heading of each step takes the focus; a choice that cannot be had is a plain card that says why. Motion is CSS only, from the theme's durations, and none at all under `prefers-reduced-motion`. First built in AwanGan's AXLE (Projects → New project), where it passes `tools/check-product.mjs` at 1280 and 390px.
- **The step form stays** for a form a person fills once and sends.
- **Adopt (an AXLE or app that makes something in several decisions):** build it from the guided flow rather than a new pattern, list each step's address in `kit-pages.json`, and pin the lock to 1.20.0.

## 1.19.0 · 27 Nov 2026

Minor: something new to adopt (owner, haziqfaris, 27 Nov 2026: "for all projects or products, can we standardise how the AI keys are managed?… Where to note this? AI Heuristiks? AntaraX kit?"; Heuristiks' REKA profile decision 0015, AwanGan decision 0059).

- **axle/SPEC.md §10.6:** one standard for AI keys, with four modes:
  1. platform keys;
  2. project keys in AwanGan;
  3. a backup to the product's own key only when AwanGan gives no answer;
  4. own keys switched on in AwanGan's AXLE for at most 7 days.

  Models & keys shows the mode in one line, a warning banner while the product is on its own keys, and the calls it made with its own key in the last 30 days, never their content. The old line "Nothing in AwanGan is built yet" is gone.
- **Adopt (every product's AXLE with AI):** read the mode and the direct calls from AwanGan, show them on Models & keys, and pin the lock to 1.19.0. AwanGan's own AXLE shows them on each project's Keys tab, with the switch.

## 1.18.0 · 27 Nov 2026

Minor: something new to adopt where a product needs it (owner, haziqfaris, 26 Nov 2026: "a developer who manages only their projects is the kit's Operator rung scoped to those projects", for AwanGan's AXLE; AwanGan decision 0056).

- **axle/SPEC.md §5.2:** an Operator may be limited to some organisations. They read every page; they act (keys, switches, routes, test calls) only on those named on their staff record; none named means every one. No other rung is limited, and a limit never widens a rung. The Staff page shows each Operator's organisations; a change is a staff change with a reason.
- **Adopt (an AXLE whose developers run their own organisations):** add the organisations to the staff record, check them in every action that names an organisation, show "Needs Operator on this organisation" on a control they cannot use, and pin the lock to 1.18.0.

## 1.17.0 · 25 Nov 2026

Minor: something new to adopt (owner, haziqfaris, 25 Nov 2026: "how to make sure the issue with the UI does not repeat and how this could be enforced to all in the framework so that other projects can also properly follow?", after AwanGan's AXLE was found off the kit: no kit scrollbars, its own top bar, hand-made forms and one-page dumps; AwanGan decision 0054).

- **The rule: AGENTS.md "Proving a page"** and README "Proving a product". Every product lists every page in `kit-pages.json`, runs the kit's checks on all of them in its own check and before every push, builds from the templates, and shows before-and-after pictures; UI work is done when the checks pass and the owner approves the pictures.
- **New: `tools/check-product.mjs`**: every kit check on every listed page at 1280 and 390px in one command (the shell, axe-core at WCAG 2.2 AA with script errors, the actions scan, the parts scan), a `report.md` and the screenshots; lock exceptions pass and are listed, an axe rule recorded as `"axe: <rule id>"`.
- **New: `tools/check-parts.mjs`**: one part per job in a product's screens (YaraOne's `lint-parts.mjs` for every product): no hand-made field, dialog, menu, tabs, fold or browser pop-up; `parts-ok: <why>` on the line for a real exception.
- **New: `astryx/templates/`**: the page header, tabs that are links, the list (stats strip, search, filter, sort, group in the address, CSV `axle-<product>-<list>-<date>.csv`), the step form and the ordered editor, from AwanGan's AXLE, with `kit-patterns.css`.
- **`tools/check-shell.mjs`:** the bar's gutter is measured in the column it floats in, so AXLE's bar beside its 240px sidebar (axle/SPEC.md §6, the mock's layout) passes; on a bar with the orange AXLE tag the staff menu is checked against AXLE's items (Your account, AXLE guide, Sign out) and Help's against the AXLE guide, not a customer app's.
- **astryx/SPEC.md §5:** Astryx 0.7.13 draws `Link` in the accent, which is orange in AXLE; a link is blue there, set after the theme (Astryx writes its rule after a theme's override).
- **Adopt (every customer app and AXLE):**
  1. `npm i -D playwright axe-core`; write `kit-pages.json` with every page and view; add the test that fails on a page not listed.
  2. Run `node tools/check-product.mjs kit-pages.json` against the running product until it passes; record what must stay in `antarax-kit.lock` with the owner's decision.
  3. Add it to the product's own check and its pre-push hook; pin the lock to 1.17.0.
  4. Move a screen to the templates when it is next changed; never invent a page pattern.

## 1.16.0 · 19 Nov 2026

Minor: something new to adopt (owner, haziqfaris, 19 Nov 2026: "make the scrollbar hidden and make it look and fit the color scheme of the dashboard and make sure this applies to all scrollbars", seen on AXLE's dark sidebar; brand kit guide/10). Builds on 1.15.1 and the brand kit's tokens 1.16.0.

- **The rule: app/SPEC.md §11c Scrollbars** (the one source; axle/SPEC.md §6.3 and project/SPEC.md §8b point to it). Every scrollable area in every product (page, sidebars, AXLE bar, menus, dialogs, tables, code panes) has a thin (about 8px) scrollbar, hidden at rest and shown while hovered, focused (keyboard) or scrolling, with a transparent track. Light thumb at low opacity on dark surfaces, neutral navy on light ones. Never removed; `prefers-reduced-motion` drops the fade; `forced-colors: active` shows the system's scrollbars.
- **Tokens (brand kit 1.16.0, synced):** `--shell-scroll-*` in `app/tokens.css`, `--axle-scroll-*` in `axle/tokens.css` (thumb per surface with hover, width 8px, radius 999px). `tools/sync-brand-kit.py` now generates the shell's scrollbar block; the Astryx themes changed only in their source line.
- **Reference CSS:** `app/reference/shell.css` ends with the rule (standard `scrollbar-width` and `scrollbar-color`; `::-webkit-scrollbar*` for browsers without `scrollbar-color`); `axle/reference/scrollbars.css` is the same rule on `--axle-scroll-*`; `app/reference/scrollbars.js` (optional) marks the area that is scrolling. `axle/mock/Phone.dc.html` draws the dark drawer with the rule; no other mock draws a scrollbar, and no render changed.
- **Checker:** `tools/check-shell.mjs` gains a "Scrollbars" check: every area that scrolls on the page has `scrollbar-width: thin` and a `scrollbar-color`, no scrollbar removed, and no thumb showing at rest; it passes under forced colours. It can only measure areas that scroll when it runs: a closed menu or dialog is a by-hand check (app SPEC §17).
- **Adopt (every customer app and AXLE):**
  1. Re-copy `app/tokens.css` / `axle/tokens.css` (or sync from brand kit 1.16.0), and re-copy `app/reference/shell.css` (customer apps) or `axle/reference/scrollbars.css` (AXLE) byte for byte; optionally `app/reference/scrollbars.js`, imported once.
  2. Put `shell-root` (or `axle-root`) on `<html>` or the app's outermost element; mark dark areas that are not the whole app (the AXLE sidebar, top bar and drawer, dark menus, code panes) `data-scroll-surface="dark"`.
  3. Remove any product CSS that styles scrollbars differently (`::-webkit-scrollbar`, `scrollbar-color`, `scrollbar-width: none`).
  4. Run `node tools/check-shell.mjs URL` and update the pin in `antarax-kit.lock` to 1.16.0.
- **Pointers:** AGENTS, README (v1.16.0), app/reference/README.

## 1.15.1 · 19 Nov 2026

Patch: no new rule. Reconciles the two lines of the kit so one line on `main` holds both 1.15.0 and 1.14.1.

- **Why:** 1.14.1 (the no-ellipsis rule restated, check AC-13) merged into the repository's GitHub default branch, `claude/beautiful-newton-siixyo`, while `main` moved on to 1.15.0 without it. `tools/check-lock.mjs` checks pins against `main`, so a product pinned to 1.14.1 failed. This release merges that branch into `main`; nothing in 1.14.1 or 1.15.0 changed in substance.
- **1.14.1 stays a valid release** for products pinned to it: its entry and its commits are now on `main`. A product on 1.14.1 gets the tokens of 1.15.0 only by moving to 1.15.0 or later.
- **Adopt:** a product on 1.15.0 reads the 1.14.1 entry below (AC-13, `tools/check-actions.mjs`) and moves its pin to 1.15.1.
- **Recommended to the owner:** set the GitHub default branch back to `main` (Settings, Branches), so new clones and the branch list agree with the rule in AGENTS.md.

## 1.15.0 · 11 Nov 2026

Minor: something new to adopt. The brand kit snapshot moves to tokens 1.15.0 (owner, 11 Nov 2026, from the Nalar and Tiko options board: "AwanGan should be cloud and orbit. for palettes use rec. tiko use H2", then "rec for the rest, then merge"; brand kit guide/10, PR #44).

- **Brand kit tokens 1.15.0** (commit `a95b0af`, the merge of brand kit PR #44): AwanGan and BumiNyata have palettes (AwanGan in Nalar gold, acting in `#8D6C01`; BumiNyata in clay `#8A5A2E`), so `app/tokens.css` has shell slots for `data-product="awangan"` and `"buminyata"`, light and dark, and `astryx/themes/` has an `awangan` and a `buminyata` theme. Tiko's secondary is Tide pink `#E9579D` in place of REKA orange, which changes its secondary scale. AwanGan's own mark is the cloud in orbit, BumiNyata's two peaks over the ground, and Tiko's Tiko Classic's head (brand kit `assets/product-logos/`); Nalar's BaTech is sky and ground. Tiko's text, status and figures follow the shared core. No AXLE value changed; `axle/tokens.css` changes only in its source line.
- `brand/` synced; every Astryx theme regenerated: AwanGan's and BumiNyata's are new, and the others change only their source line (Tiko's theme does not use its secondary).
- **Pointers:** README (v1.15.0), BRIEF, `astryx/SPEC.md` §4.

## 1.14.1 · 19 Nov 2026

Patch: wording and a tool only (owner, 19 Nov 2026, restating the 26 Oct 2026 decision; brand kit guide/10).

- **The rule already stood** (app SPEC §11b, axle SPEC §14.2, project SPEC §8a, 1.10.0): no button, menu item, link, tab or placeholder ends in "…" or "...". The owner restated it on 19 Nov 2026 after Tinara was found with about 176 such labels ("Switch Briefs off…", "Change…", "Remove…"): a label names the action, and the dialog it opens says what comes next. No new exceptions: CSS truncation, the "⋯" button, ellipses in example or quoted text, and busy words while an action runs ("Saving…", actions/SPEC.md §3) stay as §11b has them.
- **actions/SPEC.md 1.2: AC-13**, "no action label ends in an ellipsis", joins the bare minimum (§1), and §7 and §9 point to it. app SPEC §11b says where a product finds its labels.
- **`tools/check-actions.mjs` gains AC-13:** scans source for a `<button>`, `<a>`, `<Button>`, `<Link>`, `<MenuItem>`, `<Tab>` or `role="menuitem"` whose text ends in "…" or "...", and for `label`, `aria-label`, `placeholder` and `title` values that do. It fails the run (exit 1), like AC-01 and AC-04. A busy label whose first word ends in "-ing" ("Saving…") is let through. `check-shell.mjs` still reports the same on a running page.
- **Mocks:** scanned `app/mock` and `axle/mock`; no action label ends in an ellipsis, so no mock or render changes.
- **Pointers:** AGENTS (AC-01 to AC-13), README (v1.14.1).

## 1.14.0 · 11 Nov 2026

Minor: something new to adopt, and the brand kit snapshot moves to tokens 1.14.0 (owner, 11 Nov 2026: "go do all", after the kit audit of that day; brand kit guide/10).

- **practice/SPEC.md v1.0, a new standard: shared practice.** What several products had each worked out on their own, now one rule each, with the product it came from as the reference:
  - **§1 AntaraX email:** one call, the template ids (`auth.*.v1`, `team.invitation.v1`, `onboarding.welcome.v1`, `system.action_required.v1`, `system.export_ready.v1`, `system.announcement.v1`, `notice.v1`, `digest.v1`), reading the send's status, Supabase Auth's email and its send-email hook, sender houses with "‹Tool› by REKA, powered by AntaraX" for REKA's own tools and REKA Tech's team for client apps, and the one exception (monitoring alerts by Grafana's own email).
  - **§2 Legal text** from REKA's legal repository, pinned in `legal.lock.json` with a test; the personal-data rules and their shared cases.
  - **§3 One part per job, one word per thing, one tone per meaning** (YaraOne docs/24, `lint-parts.mjs`, `words.ts`, `status.ts`).
  - **§4 Who sees money**, by role, on the server; billing is Owners only.
  - **§5 Waiting and AI thinking**, with AX Frame's and Tinara's loaders as the reference.
  - **§6 Guided tours**, **§7 the deploy check** (`/api/version` against `main`), **§8 how AI usage is shown**, **§9 the kit lock**, **§10 checks run on the machine**, **§11 how to prove it**.
- **`tools/check-lock.mjs`:** fails when a product's `antarax-kit.lock` pins a version or commit that is not on this kit's `main`, or follows a standard the kit doesn't have; reports how far behind it is.
- **app/SPEC.md 1.9:** §15.3 gains who sees money (brand kit 13 §3 points here); §15 points to the practice; §9 lets the assistant in a client's support conversation carry one name from TriageNT's approved list, always saying it is an AI (owner, 11 Nov 2026).
- **yaraone/EMBEDS.md 1.1:** what YaraOne has built (docs/23): the support link, the panel in an app, the developer key with its handoff, the API and webhooks; the words on screen; TriageNT. The back office in AXLE is still the plan.
- **Brand kit tokens 1.14.0** (commit `4caeaba`): Tide's verb is Decide and Loom's is Structure; `color.family.frame` is gone as a family (AX Frame keeps its colours as a product; CSS variables unchanged); the `loom` palette is named Cebis Loom. `brand/` synced; the Astryx themes regenerated (Cebis Loom's theme takes the new name). No value an AXLE or shell uses changed.
- **`tools/sync-brand-kit.py`** finds `../antarax-brand-kit` as well as `../AntaraX-brand-kit`, and `--check` now fails when no brand kit is found, instead of saying "In step" after checking only its own snapshot. `--snapshot-only` checks the snapshot alone; CI passes it when it cannot reach the brand kit.
- **Pointers:** README (v1.14.0, the standards table), BRIEF, AGENTS.

## 1.13.0 · 11 Nov 2026

Minor: a rule tightened and a name changed (owner, 11 Nov 2026; antarax-api decision 0018; brand kit guide/10).

- **axle/SPEC.md 1.8. AXLE Central is now R8, the central console, at `r8.antarax.ai`** (staging `r8-staging.antarax.ai`). `axle.antarax.ai` is kept free; "Shen" is reserved for a future command centre over everything. Each product's R8 mode is unchanged, and the spec says which R8 is meant. Renamed through the spec, the mocks' visible text, BRIEF, README, the inventory, capacity and the gallery; file names such as `CentralEmail.dc.html` stay.
  - **R8's staff on the same ladder** (§5.2): super admin is Owner, admin is Admin, developer is Operator (std M14 Engineering).
  - **Product AXLEs are at `axle-<product>.antarax.ai`** (§1): Cloudflare's free certificate covers one level under `antarax.ai`. Addresses already live stay until that AXLE is reworked.
  - **Staff sign in with Google, or email and a one-time code** (§5.1): a password with an authenticator code, or Cloudflare Access's emailed code. **Never a sign-in link**; AwanGan's and Cebis Loom's AXLEs move off links the next time their sign-in is touched.
  - §20: question 5 (the focus ring on the bars) is settled by the brand kit's `axle.bar-focus`; 24 and 25 record today's decisions.
- **astryx/SPEC.md:** AX Frame's cards are 20px (page 16, cards 20, controls 12), in the spec and in `tools/build-astryx-themes.mjs`; every theme file exports `quietDestructive`, the style for the quiet destructive button in a dense row (app SPEC §11b); Tiko, Cebis Loom, AwanGan and BumiNyata are in the product lists.
- **inventory/README.md:** the products built since the inventory was taken; AX Loom is retired as a name.
- "YARA One" is written YaraOne everywhere outside the verbatim reference copies; BRIEF and the AXLE AI page point at Heuristiks 0.8.0 and REKA's profile.

## 1.12.1 · 11 Nov 2026

Patch: tokens only (drafted 5 Nov 2026 on Tiko's branch, merged 11 Nov). Synced from the brand kit 1.13.0, which registers **Tiko** (`tiko`, private pilot) as a product (owner, 5 Nov 2026; brand kit guide/10 and Tiko's DECISIONS D-040). `app/tokens.css` gains the `.shell-root[data-product="tiko"]` slots, generated from Tiko's palette; `brand/` is the new snapshot. Tiko's text colour stays the shared navy until its open question Q-05 is decided (brand kit open question 31). Nothing else in the kit changes.

## 1.12.0 · 11 Nov 2026

Minor: AXLE Central → Email, restored. Drafted on 18 and 30 Oct 2026 (as 1.6.0, then 1.11.0 and 1.12.0) and merged by the owner as PR #23 on 30 Oct 2026, into a branch that was later reused for the Astryx work, so it never reached main; it is restored here on top of 1.11.0 unchanged in substance, and AXLE spec 1.7 now carries it. Two parts, as drafted.

### Part 1: Teams, Senders and Client domains (30 Oct 2026)

Something new to adopt in AXLE Central. AntaraX email 0.8.0 (antarax-api docs/15 §15.11, built 30 Oct 2026) has provider accounts ("teams"), senders registered as data and domains clients bring, managed only from AXLE Central; this designs its pages, as §15.11 "Still to come" asks.

- **axle/SPEC.md 1.7 (with Part 2), §10.14 In AXLE Central**, four new parts:
  - **Teams** (`GET /internal/axle/v1/email/teams`): each team's sending domain, Ready or Not ready with the secret to add ("Add RESEND_KEY_REKA"), delivery reports, standby (`mailer.antarax.ai` or None), and today's emails against its day's cap with the security reserve. No key value ever appears;
  - **Senders** (`GET /internal/axle/v1/email/senders`): AntaraX's products In code and read only; senders Registered as data, with Edit;
  - **Register a sender** (`PUT /internal/axle/v1/email/senders/{service}`): service id, team, name, address (defaults to service@ the team's domain), origins, action and ground colours, reply-to, byline (optional), legal and support lines. The service's rules are the help text: address on the team's domain or a verified one; https origins only; reply-to a mailbox someone reads. After saving, "Put SVC_KEY_‹SERVICE› on the Worker";
  - **Client domains** (`GET` and `POST /internal/axle/v1/email/domains`, `POST …/domains/{name}/verify`): Add a domain (name and team) returns the DNS records (type, name, value, priority, status, each with Copy); Verify; Pending, Verified and Failed in words, never by colour alone. A team with no key, a team's own domain, another team's domain and the antarax team are refused in words.

  Only Admin registers senders and adds or verifies domains; Operator reads.
- **Mock:** `CentralEmail.dc.html` gains the three sections after The service, with `pe` on reka (`pe@mail.reka.re`, links on `https://pe.reka.re`) just saved, and `mail.client.example` on rekatech with a DKIM TXT, an MX and an SPF TXT. A new tweak, "The rekatech team", steps through no key yet, pending, verified and failed. The service card reads antarax-api 0.8.1. Canvas board 6200px tall.
- **Products figures follow the real limits:** every product shares the antarax team's 80 a day (20 kept for security), so the column reads each product's emails today of the team's 80, and the total row "12 of 80 · 20 kept for security", as on Teams. The example volumes are small (55 in 7 days, 12 today), the open alerts are Tinara's security emails failing and Yara's one spam report, and the cleared ones fit those volumes; the near-limit and bounce-rate examples are gone (a bounce-rate alert needs 20 sent in a day).

### Part 2: AXLE Central → Email (18 and 30 Oct 2026)

A new page to adopt in AXLE Central (owner, 18 Oct 2026; drafted as 1.6.0 on its branch and renumbered when main, at 1.10.0, was merged in; brand kit guide/10, the email look decided on 18 Oct 2026). AntaraX email is live with AXLE Central's operator-only routes (antarax-api 0.7.5, docs/15 §15.10), so Central gets its Email page.

- **axle/SPEC.md 1.7, §10.14 In AXLE Central.** Email across every product, read through `/internal/axle/v1/email/` with Central's own key:
  - the sending line for the whole service;
  - **Needs a person** first: open alerts, worst first, each naming the product, in words, with since when, opening the list filtered to it;
  - a row per product: sent, delivered, bounced, spam, failed, delivery rate, its day's limit used, its alert in a word; Angka as "Deferred: sends its own email";
  - the last 7 days by status as filters, and every email across products with a product column and filter;
  - one email opened, with attempts and provider events, and a link into the product's AXLE;
  - **Is this address blocked?** across every product: **Lift the bounce** only here, Admin rung, the person's request as the reason, audited with the masked address; spam marks listed with their product and lifted in that product's AXLE;
  - the alerts, open and cleared in 7 days, also emailed hourly to the operators;
  - the service: production and staging, Resend, the sending domain, replies, delivery reports last heard.

  The old "AXLE Central (later)" bullet is replaced; product AXLEs are unchanged.
- **Mocks:**
  - new `axle/mock/CentralEmail.dc.html`, on the canvas beside Email. It imports the product sidebar and top bar, as no Central variant exists yet (the mock README says so);
  - `Email.dc.html`: main had already brought its colours to brand tokens (1.7.0); the selected row keeps the orange border with no side stripe (axle/README.md, Never).

Also in this part (drafted as 1.5.1):

- `BRIEF.md`: Email is in what is decided, and the rendered email reference in where things are. AntaraX email is live (antarax-api 0.7.4) and every email now carries the brand kit's layout with the family's BaTech band (brand kit, decisions of 18 Oct 2026). Nothing for a product to change in its AXLE.

## 1.11.0 · 11 Nov 2026

Minor: something new to adopt (owner, 11 Nov 2026; brand kit guide/10). Until now nothing named what AntaraX's own products build their interface with; the checks of 18 Oct 2026 found most failures in hand-built dialogs and toasts.

- **astryx/SPEC.md v1.0, a new standard: building with Astryx.** Every customer app and every AXLE builds new and reworked screens from [Astryx](https://github.com/meta/astryx), Meta's open-source design system (MIT, React 19).
  - **Scope:** new products, new screens, and screens being reworked or fixed for a kit standard. Existing screens move when touched; no rewrite only to adopt it. Client projects keep shadcn/ui. YaraOne goes first.
  - **Version:** pinned exactly at 0.7.13 (still beta), recorded in `antarax-kit.lock` as `"astryx"`. Updates go in a pull request of their own, through `npx astryx upgrade`.
  - **Themes:** generated per product, and for AXLE, from the brand kit snapshot. The generator covers colours (light and dark), Poppins and JetBrains Mono, each product's radii, the AntaraX blue focus ring, 44px controls on touch, and solid destructive buttons. A product copies its file and builds it with `npx astryx theme build`.
  - **§5, where the kit wins:** the product's own loaders, not Astryx's spinners; Level 2 and 3 confirmations; toast timing; buttons and links; words; the shell and the AXLE template; charts; numbers in mono.
  - **§6:** which Astryx component meets which kit rule. **§9:** each product's front end today.
- **`tools/build-astryx-themes.mjs`** writes `astryx/themes/<key>/<key>Theme.ts` for the ten product palettes and AXLE. `--check` fails on drift, and CI now runs it.
- **`astryx/example/`:** a Level 2 confirm, a Level 3 confirm and a progress dialog in YaraOne's theme, built with Astryx 0.7.13 and rendered without errors.
- **Pointers:** app/SPEC.md 1.8 (§11), axle/SPEC.md 1.6, AGENTS.md, README, and `antarax-kit.lock.example` (`"astryx"`).

## 1.10.1 · 3 Nov 2026

Patch: the brand kit snapshot moves to tokens 1.12.0 (owner, 3 Nov 2026, brand kit guide/10). Nalar, the sixth family, has its colour: deep gold `#B48B02`, tint `#F9EED4`, dark `#7E6105` (`color.family.nalar`), and its icon (Cabang). No existing token, spec, mock or size changes.

- `brand/tokens.json` and `brand/brand-kit.lock` updated by `tools/sync-brand-kit.py`; the headers of `axle/tokens.css` and `app/tokens.css` name the new source. Their values are unchanged: the family colours are not in the `axle` or `shell` sections.

## 1.10.0 · 26 Oct 2026

Minor: a rule tightened for every product (owner, 26 Oct 2026; the lead adds it to brand kit guide/10). The owner saw a blue text link reading "Remove…" in a product and asked that an action always be a button and that no label end in "…".

- **The rule, in three specs:**
  - **app/SPEC.md 1.7, new §11b "Buttons and links":** an action is a button in one of the product's button styles (primary, secondary, ghost, destructive), 44px on touch; a link only goes somewhere and always has a real `href`; Remove and Delete are destructive buttons, never coloured link text; no button, menu item, link, tab or placeholder ends in "…" or "...". Text cut short by CSS, the "⋯" button, an ellipsis standing for something left out and a button's busy words ("Saving…") are not affected. Also in §16 Never and §17.
  - **axle/SPEC.md 1.5, new §14.2:** the same in AXLE's button styles, with its destructive button in a dense row (white, `--axle-fault-line`, `--axle-fault-text`). Also in §15 Words, §19 and §20 (23).
  - **project/SPEC.md v1.2, new §8a:** the same in shadcn/ui's terms: `link` only for navigation, Remove and Delete `destructive`. Also in §2 and §9.
  - **actions/SPEC.md 1.1:** §7 Words gains the labels row and points to the rule.
- **`tools/check-shell.mjs`** now also reports, anywhere on the page and in both menus, a control, tab, menu item or placeholder whose label ends in "…" or "...", and any `<a>` with nowhere to go (no `href`, `href="#"`, `javascript:`). Busy controls and CSS truncation are skipped.
- **The kit brought into line:**
  - app mocks: Lists ("Save view" is a menu item; Clear filters a button), Settings ("Delete"), Moments (End session and Mark all as read are buttons), Support (Choose files is a button), AppBar (Sign out is a `<button role="menuitem">`, drawn as before), and every Actions board (Undo, Restore, Cancel, Retry and Download are small outlined buttons, not link text). Renders and values tables updated.
  - AXLE mocks: Start support session is a button on Organisation 360 and Tickets; End session in the support banner is a button; Email's Clear filters is a button; the dots are gone from Find, Suspend, Lock, Transfer ownership, Rotate, Roll back, Run now, Pause, Suppress, Change, Add staff, Switch for ‹organisation›, Start maintenance, Pause AI work, Switch on or off everywhere and Record a restore drill.
  - project mocks: Start support session and Find in its AXLE; the kit's ghost button is no longer underlined; Choose files is a button.
  - `app/reference/`: `.ax-menu-link` is replaced by `.ax-ghost-button` (Switch organisation, Cancel, Clear filters); "Save view" is a plain menu item; the demo's navigation links have real fragments. A product that copied `.ax-menu-link` renames it.
  - `yaraone/EMBEDS.md`: "Start support session".

## 1.9.0 · 25 Oct 2026

Minor: a rule tightened with a recorded way out (owner, 25 Oct 2026; AwanGan decision 0021; brand kit guide/10). A product that still holds its own keys stays as it is, recorded watch only.

- **AGENTS.md, "AI, APIs and data":** who owns what. AI follows Heuristiks, and its keys, models and routing are AwanGan's; API keys, tenants, scopes and usage rows are Lapisan's; data a business hands over goes to Cebis Loom; RESAM maps which framework governs what. A client's own system comes through AwanGan only with its written agreement.
- **axle/SPEC.md 1.4, §10.6:** the AI pages show the product's own share of AwanGan.
  - **Models & keys** is read only: the product's keys (last four only) and each feature's route as AwanGan holds them, with Open Routing in AwanGan. Before the product comes through AwanGan, the keys it still holds, marked watch only. No test or rotate in the product; Test provider stays in R8 → Providers.
  - **AI usage** reads Lapisan's usage rows for product `ai`: calls, errors, latency, cost by organisation, feature and model; budgets with alerts at 80% and 100%.
  - **Live trace** puts the verdict first, then the five steps (Asked, Allowed, Answered, Checked, Decided). A prompt, input or answer appears only where the agreement keeps it, masked, and opening one is recorded.
  - §5.2, §7.3, §7.4, §10.6.1 and §10.11 follow; §19 updates the AI check and adds Live trace; §20 records the decision (21) and asks how AI usage reads while a product is watch only (22).
- **Mocks:** `ModelsKeys.dc.html` is read only, with a tweak for Through AwanGan or Watch only; `LiveTrace.dc.html` shows the five steps and the rule for bodies; `Providers.dc.html` and `Configuration.dc.html` point keys to AwanGan, and Configuration lists the gateway address and the AntaraX key for product `ai`.
- **BRIEF.md:** a row for AI, APIs and data and one for their owners; the versions brought up to date (app spec 1.6, AXLE spec 1.4, tokens 1.11.0).

## 1.8.0 · 18 Oct 2026

Minor: something new to adopt (owner, 18 Oct 2026; brand kit guide/10).

- **actions/SPEC.md v1.0, a new standard for acting:** what happens when a person presses a button, in every customer app and every AXLE.
  - **§1, the bare minimum:** AC-01 to AC-12. No browser pop-ups; buttons that name the action and the thing; a visible busy state with no double submit; a result for every action; written errors with Retry; "Discard changes?"; accessible dialogs; bulk actions that report each item.
  - **§2, three levels of confirmation:**
    - undoable: no question, Undo for 8 seconds, Trash for 30 days;
    - consequential: a dialog;
    - irreversible: type the name and ask again for the password or a code; in AXLE, a second person too; more than 50 at once types the count.
  - **§3, by how long it takes:** the button under 2 seconds, a progress dialog with a count or steps over 2 seconds, a background job with a jobs panel over 30 seconds, and a way out after 10 seconds.
  - **§4–§7:** the result, dialogs, unsaved changes, the words.
  - **§10:** what each product and AXLE does today, read from the code on 18 Oct 2026, including the actions that destroy something with no question and the places where the screen says one thing and the code does another.
  - **§11:** what each product changes, in order.
- **New pieces:**
  - `app/reference/`: `ConfirmDialog.jsx` (Level 2 and 3), `ProgressDialog.jsx` and `useAction.js`, with styles in `shell.css`;
  - `tools/check-actions.mjs`: finds browser pop-ups, OK/Yes buttons and raw error messages.
- **Mocks:** `app/mock/ActionsScreens.dc.html` draws 22 states. Eight boards, `Actions<Product>.dc.html`, show it in each product's colours with its own records; renders and values tables are included.
- **app/SPEC.md 1.6:** §11 points to the new standard. **axle/SPEC.md 1.3:** §14 points to it, and irreversible actions ask again for the password or a code.

## 1.7.0 · 18 Oct 2026

Minor: something new to adopt (owner, 18 Oct 2026; brand kit guide/10).

- **getting-in/SPEC.md v1.0, a new standard for getting in.** It covers signing in, passwords, sign-in links, two-step sign-in, sessions and account changes, for every customer app and every AXLE.
  - **§1, the bare minimum:** GI-01 to GI-20. It includes Forgot your password, Show (reachable by keyboard), passwords of 12 to 64 characters with a breach check and no composition rules, a strength meter in words, the Caps Lock warning, `autocomplete`, never revealing whether an account exists, and slowing down then pausing after failed attempts. Also:
    - two-step for Owners and Admins, and for staff;
    - Email me a sign-in link in customer apps, never in AXLE;
    - links that expire and work once;
    - asking again before sensitive changes;
    - `/account`, and emails when a password or address changes;
    - no one chooses another person's password;
    - Sign out on this device only;
    - a session that ends says why.
  - **What it holds:** every screen with its words, links and lifetimes, two-step and recovery, protection, the account page, the AntaraX email template for each email, the words, accessibility, and how to switch each rule on in Supabase, Appwrite or your own auth.
  - **§14:** what each product had on 18 Oct 2026, read from its code.
  - **§15:** what each product changes.
- **app/SPEC.md:** §6 points to the new standard, and §15.1 moves there.
- **axle/SPEC.md:** §5.1.1 points to it for everything beyond the page's look.
- **`app/reference/PasswordField.jsx`:** Show, Caps Lock, `autocomplete`, the 64-character and 72-byte limit, and the meter in words (pass zxcvbn-ts). Its styles are in `shell.css`.
- **`tools/check-signin.mjs`:** checks a running product's sign-in, reset and sign-up screens: Forgot your password, Show and its tab order, `autocomplete`, paste, Caps Lock, the sign-in link (and its absence in AXLE), Continue with Google, and the words. With `--submit`, it also reads the reset reply.
- **Mock:** `app/mock/GettingIn.dc.html` shows the screens a product most often lacks, with its render and values table.
- **Every screen, per product:** `app/mock/GettingIn‹Product›.dc.html` for Yara, YaraOne, AX Frame, Janka, PLExyz Grid, PLExyz Crowd, Angka and Tinara. Each draws, in its own palette and shape, every screen and email of §3 (25 to 29 per product): signing in, Email me a sign-in link and its email, Forgot your password and its emails, two-step, joining and leaving, Create an account where the product has sign-up, and Yara's workers. All come from one component, `GettingInScreens.dc.html`, and each has a render and a values table. YaraOne's palette (jade `#087F5B`) is now in the brand kit and synced here: `app/tokens.css` has its shell slots.
- **AXLE:** `axle/mock/SignInScreens.dc.html` holds every AXLE sign-in screen and email, on the AXLE canvas.
- **Fix:** the AXLE Sign in and Email mocks (1.5.0, 1.6.0) used colours that aren't brand tokens, so `sync-brand-kit.py --check` failed. They now use tokens; the Google G is drawn in one colour, as AX Frame draws it.

## 1.6.0 · 18 Oct 2026

Minor: something new to adopt (owner, 18 Oct 2026; brand kit guide/10).

- **axle/SPEC.md v1.2, §5.1.1: the sign-in page every AXLE shares.** It is built from AX Frame's: the navy ground with the dotted blueprint, one card, the AntaraX A and `AXLE`, and "‹Product› · REKA staff console". Staff sign in with Continue with Google (REKA's company accounts, with Google's 2-Step Verification required) or with email and password followed by a six-digit code. The one Sign in is **AntaraX blue `#0459F7`**, the only place in AXLE whose main action is not orange.

  From Yara's page the standard keeps:
  - **Wrong door:** someone who isn't staff is signed out at once and pointed to the product's own sign-in.
  - **Links:** Help, Privacy and Terms.

  The words are fixed:
  - Sign in, never Log in or Enter AXLE;
  - Authorised, never Authorized.
- **Also in the AXLE spec:**
  - §4's accent row names the exception;
  - §5.1 states both ways in and the wrong-door rule;
  - §19 has a Sign-in check;
  - §20 records the decision.
- **Mock:** new `axle/mock/SignIn.dc.html`, with tweaks for the product and the starting state (sign in, two-step, wrong door). It is the first board on the AXLE canvas.

## 1.5.0 · 17 Oct 2026

Minor: something new to adopt (owner, 17 Oct 2026; brand kit guide/10, "Every product sends email through AntaraX email"). Every product sends its email through AntaraX email (`email.antarax.ai`, antarax-api docs/15, decision 0014), behind a switch; Angka is deferred.

- **axle/SPEC.md v1.1, §10.14 Watch → Email.** This is a new standard page, shown once a product's switch is on. It is read from AntaraX email through the product's server and holds:
  - the sending line;
  - the last 7 days by status, as filters;
  - every email, with a masked address and its template's class;
  - one email opened, with its attempts and what the provider reported;
  - **Is this address blocked?** A spam mark can be lifted by Support, with the person's request as the reason; a shared bounce cannot be lifted here;
  - the templates, read only.

  Never a body, subject, link, code or whole address.
- **Also in AXLE:**
  - **Needs a person** counts sign-in and service emails that did not arrive.
  - **Organisation 360** gains an Email tab, and Branding no longer offers a sender name.
  - **Platform → Settings** no longer holds email templates or the sender.
  - **R8 → Providers** has one AntaraX email row; Test provider is a dry run.
  - **R8 → Capacity** has two `messages` resources.
  - **R8 → Configuration** shows the two settings as set or missing.
  - §19 has an Email check, and §20 records the decision.
- **app/SPEC.md v1.4, §8.**
  - Email comes from `<Product> <product@mail.antarax.ai>` and replies go to `support@go.antarax.ai`.
  - `/account` → **Emails you get** lists only activity emails, each with a switch that the email's one-click unsubscribe also turns off.
  - Security and service emails cannot be turned off.
  - A bouncing address is shown beside the email.
  - §17 has an Email check.
- **capacity/:**
  - The README gains "Email, through AntaraX email", the two plans and resources every product copies.
  - The Janka example uses them.
- **Mocks:**
  - new `axle/mock/Email.dc.html`;
  - the sidebar and phone drawer gain Watch → Email (the drawer's stale "Feedback" is now Tickets);
  - Organisation 360 gains its Email tab, and the sender line is fixed;
  - Capacity shows AntaraX email's day's limit and the shared Resend plan;
  - published to the AXLE canvas.

## 1.4.0 · 16 Oct 2026

The AI framework's finished work, brought into the kit. The framework is at 0.5.0, built in its own session; its `main` still awaits the fast-forward.

- **axle/SPEC.md §10.6.1, R8 → AI flow** gains what framework 0.4 and 0.5 add, from the manifest and call records only:
  - free first;
  - where answers came from (model, cache, shared);
  - traffic and turn-aways as a scaling signal;
  - rollouts with Roll back;
  - alerts, retrieval freshness, and where the AI runs.
  
  §19's AI flow check counts reused and shared answers. The AIFlow mock draws all of it in "How it runs".
- **app/SPEC.md §9:** AI anywhere in a customer app uses the shared pieces in brand kit 13 §6b, "AI in the interface", with a new §17 check.

## 1.3.0 · 16 Oct 2026

Minor: something new to adopt (owner, 16 Oct 2026; brand kit guide/10).

- **Named saved views on every long list** (`app/SPEC.md` §11a, v1.3). A person saves the list as it is (search, filters, sort, group and view) under a name and picks it again from a Views menu beside search; "All ‹records›" comes first and cannot be deleted. Per person, renamed or deleted from the same menu, never in Settings. This completes the owner's list baseline: search, filters, sort and saved views.
- **Updated to match:** the Lists mock, with its render and values table; `reference/ListToolbar` takes `savedViews`, and `reference/useListState.js` adds `useSavedViews`; the demo saves and picks views; Before you ship (`app/README.md`).
- **For products:** adopt saved views on each long list when you next pin the kit.

## 1.2.1 · 16 Oct 2026

Resync with YaraOne (`1949e49`: its roadmap, docs/22; the start of AX Frame's side, docs/21 §7).

- **Four plain steps in the front office** (`yaraone/EMBEDS.md`, The words). The customer follows Received · Looking into it · Working on it · Done. Each request has a plain label and one sentence, and "Needs your answer" marks the customer's turn. These are the words of YaraOne's built portal. The team and the AXLE back office keep the seven states.
- **Updated to match:** app/SPEC.md §10 and the Support mock, with its render and values table.
- **The first embed host** is one REKA client app, before any AntaraX product (YaraOne roadmap Phase 2).

## 1.2.0 · 16 Oct 2026

Customer apps are checked against the kit, not read from it. A product built to `app/SPEC.md` v1.1 still did not look like the family; these close the gaps.

- **app/SPEC.md v1.2:**
  - §2.2: the floating bar is the default, with every value in a table. A product that differs records the value in the brand kit and the reason in its `antarax-kit.lock`. Tinara's flat bar is confirmed. PLExyz Grid floats (the mock had drawn it flat).
  - §2.5: the current navigation item is the product's subtle tint with on-tint text, never the same as hover. Navigation's shape stays the product's own.
  - §11a: a baseline for every long list, a customer version of AXLE §9.
  - §17: new checks: the bar measured, where you are, lists, pinned.
- **`app/tokens.css`**, generated from the brand kit's `shell` section (tokens 1.11.0) by `tools/sync-brand-kit.py`. It covers sizes, every product's colour slots, the recorded exceptions and dark mode, and is checked on every push.
- **`app/reference/`**: AppBar, BrandPill, RoundControl, HelpMenu, AccountMenu and ListToolbar in plain React and CSS variables, with a demo.
- **`tools/render-mocks.mjs`**: every shell mock rendered to PNG in `app/mock/renders/`, including the top bar in six products, wide and phone, light and dark. A values table sits beside each mock, and `--check` in CI fails when either is older than its mock.
- **`tools/check-shell.mjs`**: it measures a running product's bar against the tokens and saves its screenshot beside the reference PNG. `app/README.md` has a before-you-ship list.
- **AGENTS.md:** a gap table against the closest product's mock and the spec comes before any customer-app plan.
- **Mocks:**
  - the AppBar mock gained dark mode and a floating PLExyz Grid;
  - the current item follows §2.5 on every board;
  - a new Lists board.

## 1.1.0 · 16 Oct 2026

Merged as pull requests #1 to #9.

- AXLE: support sessions in every product, with the organisation's consent (§11).
- AXLE: R8 → AI flow, drawn from each product's AI manifest (§10.6.1).
- AXLE: R8 → Capacity and `capacity/`, every limit from any infrastructure (§10.13).
- **YaraOne embeds** (`yaraone/EMBEDS.md` v1.0): tickets and feedback live in YaraOne. The front office sits in each customer app and the back office in each AXLE.
- **The REKA project template** (`project/`, v1.1): the third dashboard, for client projects, with the client branding SOP.
- "Powered by" names a separate tool; never "Powered by AntaraX".

## 1.0.0 · 15 Oct 2026

- **AXLE v1.0** (`axle/`): the standard and template for every product's staff console. Its tokens are generated from the brand kit.
- **The AntaraX shell v1.1** (`app/`), for every customer app:
  - the top bar, the account and Help;
  - the standard pages, getting in and the shared moments;
  - animated waits, the customer admin area, Built right and Never.
