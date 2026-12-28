---
name: frontend-unslop
description: >-
  Audit, design, and polish frontend interfaces (landing pages, dashboards, web apps, and documentation)
  to eliminate common AI-generated UI slop. Use whenever building new views, refactoring
  components, reviewing frontend PRs, or cleaning up forms, lists, dashboards, tables,
  modals, and loading states.
---

# Frontend Unslop

40 practical UI hygiene rules distilled from *How to unslop your UI (Parts 1–4)* (`@gkurttech`). Apply these when building, refactoring, or reviewing any frontend surface—especially dashboards, tables, forms, and landing pages.

---

## 1. Layout, Alignment & Motion

### 1. Study real apps
- **Avoid:** Inventing awkward layouts for solved flows (e.g., putting a checkout `Total` at the top detached from `Place order` at the bottom).
- **Do:** Follow proven real-world conventions matching user muscle memory (keep summaries immediately above the commit button).

### 2. Make it feel like one app
- **Avoid:** Sibling screens/cards with mismatched card radii, heading sizes/alignments (centered vs left), row heights, time formats (`18:00` vs `Tue, 6:00 PM`), button shapes (pill vs rounded vs square), button widths, and label casing (`Book Class` vs `Add booking`).
- **Do:** Enforce one shared system across every view—consistent card radii, heading scale/alignment, spacing, formats, button geometry, and sentence-case labels (`Book class`, `Add booking`, `Edit profile`).

### 3. Keep every page the same width
- **Avoid:** Letting content containers jump between narrow, medium, and wide `max-w-*` widths when switching tabs or peer routes (`Overview`, `Cards`, `Settings`).
- **Do:** Lock one consistent container width and horizontal padding across sibling pages and tabs.

### 4. Align everything exactly
- **Avoid:** Letting headings, labels, inputs, and buttons drift by a few pixels off the shared left edge.
- **Do:** Snap headings, field labels, input edges, and primary buttons onto one exact grid axis.

### 5. Match nested corners
- **Avoid:** Mixing mismatched corner radii inside a rounded card (e.g., sharp `0px` image corners, square-ish secondary button, and full-pill primary button inside a rounded container).
- **Do:** Keep nested corners concentric (`innerRadius = outerRadius - padding`, or consistent matched radius tokens) across the card, embedded media, and inner buttons.

### 6. Use fewer borders
- **Avoid:** Nesting boxes inside boxes inside boxes (bordered section → bordered row → bordered value pill).
- **Do:** Group with whitespace, section headings, and clean alignment; only add a border or divider where structure truly requires it.

### 7. Never nest modals
- **Avoid:** Stacking dialogs on top of dialogs (*New event* → *Add guests* → *Create group* → *Discard?*).
- **Do:** Handle sub-tasks inline inside the current modal (token/combobox input, expandable block) or move multi-step workflows to a dedicated page/route.

### 8. No layout shift
- **Avoid:** Letting late-loading images, charts, or async banners shove primary buttons downward mid-click.
- **Do:** Reserve exact geometry up front (`aspect-ratio`, explicit `width`/`height`, fixed slot heights) for zero CLS.

### 9. Fix your scrollbar
- **Avoid:** Scrollbars popping in on expand (`Show all`) and shifting the page horizontally, or awkward inner scroll rails inside cramped cards.
- **Do:** Prevent layout jump with `scrollbar-gutter: stable` (or natural page scrolling instead of nested scroll boxes) and keep scroll chrome unobtrusive.

### 10. Stop fading everything in
- **Avoid:** Scroll-triggered opacity fades that hide headings, lists, and sections until the user scrolls past them—making pages feel sluggish and empty.
- **Do:** Render primary content immediately at full opacity; don't gate basic readability behind entrance animations.

### 11. Number only real steps
- **Avoid:** Putting decorative `01 / 02 / 03` numbers on unordered benefit or feature lists (*Why Boxwood*).
- **Do:** Leave unordered lists unnumbered; reserve step numbers strictly for true sequential workflows (*How it works: 1 Pick a date → 2 Pack your boxes → 3 We carry them*).

---

## 2. Visual Restraint, Color & Imagery

### 12. No glows or gradients
- **Avoid:** Neon glows, rainbow/purple-pink gradient cards, gradient headline text, and glowing gradient CTA buttons.
- **Do:** Use clean flat surfaces, restrained contrast, solid readable text, and crisp solid buttons.

### 13. No grid backgrounds
- **Avoid:** Generic decorative CSS graph-paper / faint grid backgrounds behind hero sections and marketing blocks.
- **Do:** Use a clean solid surface so typography and CTAs carry the hierarchy.

### 14. Use color only for meaning
- **Avoid:** Decorative rainbow icon tiles, multicolored metadata tags, and pastel status pills on every row when nothing is wrong.
- **Do:** Default to neutral monochrome surfaces, icons, and text; apply semantic color only when it communicates real meaning (action due today, error, destructive state).

### 15. No colored left borders
- **Avoid:** Thick multicolored left accent stripes (`border-l-4` in blue/amber/green/purple/red) on every card or list item.
- **Do:** Use uniform rows/cards where typography, spacing, and alignment create hierarchy.

### 16. Badges are for exceptions
- **Avoid:** Putting colored status pills on every row (`Delivered`, `On time`, `Active`, `Normal`), burying actual problems in noise.
- **Do:** Leave normal/expected states unbadged; render a colored badge **only** for exceptions (`Delayed`, `Failed`, `Overdue`, `Water today`).

### 17. No fake live dots
- **Avoid:** Putting pulsing green radar dots or a `• Live` pill on scheduled, future, or static items.
- **Do:** Show a live indicator **only** on items genuinely active right now (prefer a clean static dot over noisy pulsing rings).

### 18. No eyebrow labels
- **Avoid:** Decorative pill eyebrow tags above hero headlines (`• POTTERY, REIMAGINED`).
- **Do:** Delete the eyebrow pill; let the headline, concise subcopy, and CTA carry the section.

### 19. Emoji are not icons
- **Avoid:** Using OS emojis (`💰`, `🚀`, `🔥`, `📈`, `🎉`, `⚙️`) as UI/navigation icons.
- **Do:** Use one consistent monochrome vector icon set (e.g., Lucide) with uniform stroke width and optical size.

### 20. Never use the sparkles icon
- **Avoid:** Slapping `✨` sparkles on AI or productivity actions (`✨ Summarize`, `✨ Improve`, `✨ Shorten`).
- **Do:** Use plain text labels (`Summarize`, `Improve`, `Shorten`) or a literal functional icon when helpful.

### 21. Don't draw your photos
- **Avoid:** Fake SVG/CSS gradient "illustrations" (sun + hills shapes) standing in for real photos on cards or landing previews.
- **Do:** Use real photography, authentic screenshots, or real product assets.

---

## 3. Copy, Typography & Data Formatting

### 22. Delete extra text
- **Avoid:** Obvious helper sentences under modal titles, field labels, and submit buttons (*"Clicking this button will start your export..."*).
- **Do:** Keep only the heading, self-explanatory labels, inputs, and action button.

### 23. Write plain copy
- **Avoid:** Cutesy or vague labels in product UI (*"Your files, finally free"* → **Files**, *"Let's go!"* → **Upload files**, *"Room to breathe"* → **Storage**, *"Sleep well tonight"* → **Backups**, *"Goodbye, clutter!"* → **Deleted files**).
- **Do:** Use literal nouns for sections and clear verb + object copy for actions.

### 24. Use words customers know
- **Avoid:** Internal engineering jargon, system IDs, or overly robotic phrasing (*"Unit-01"*, *"Umbilical cable: DISCONNECTED"*, *"Internal battery: 04:59"*, *"Initiate retrieval"*).
- **Do:** Use natural customer-domain language (*"Living room vacuum"*, *"Charger: Unplugged"*, *"Battery: 5 minutes left"*, *"Blocked by: A chair"*, *"Send home"*).

### 25. Delete AI words
- **Avoid:** LLM marketing clichés: *seamlessly, unlock, effortless, game-changing, supercharge, elevate, cutting-edge, reimagined, empower, harness, next-generation*.
  - *"Seamlessly plan the week"* → **Plan the week**
  - *"Unlock effortless shift swaps / Staff trade shifts in a game-changing way"* → **Shift swaps / Staff trade shifts**
  - *"Supercharge your time off / Approve requests seamlessly from your phone"* → **Time off / Approve from your phone**
  - *"Elevate your payroll / Export hours with cutting-edge precision"* → **Payroll / Export hours**
- **Do:** Strip every filler adverb/adjective and state directly what the feature does.

### 26. Avoid unusual characters
- **Avoid:** Pilcrows (`¶`), section symbols (`§ 1`), gratuitous em-dashes (`—`), trailing ellipses (`…`), and unnecessary quotes around UI button names (`Press "Return"`).
- **Do:** Write clean, standard punctuation (`Press Return next to your order`, `On your card in 3 days, often sooner`).

### 27. Say what went wrong
- **Avoid:** Generic dead-end errors (*"Oops! Something went wrong — Please try again later."*) paired with a useless `Try again` button.
- **Do:** Highlight the failing field/item, state the exact reason and remedy (*"Your card expired in November — Pay with another card."*), and make the CTA perform the real fix (`Change card`).

### 28. Don't invent numbers
- **Avoid:** Fabricated vanity social-proof counters (`9,949+ Happy customers`, `99.4% Uptime`, `10x Faster`).
- **Do:** Show real product proof (a live/realistic preview of the product doing its job) or only verified, truthful metrics.

### 29. Use fewer font sizes
- **Avoid:** Using 6–7 arbitrary font sizes on a single card or panel.
- **Do:** Restrict each view to a disciplined 2–3 size scale (heading, primary body, muted metadata) and use weight/color for subtle hierarchy.

### 30. Write dates and numbers one way
- **Avoid:** Mixing formats across rows (`Jan 4, 2027`, `01/05/27`, `2027-01-06`, `7th of January`, `Friday`; or `$1,250.00`, `980 USD`, `$1.4k`, `2310$`, `$ 615`).
- **Do:** Centralize formatting through shared helpers (`Intl.DateTimeFormat`, `Intl.NumberFormat`) with uniform precision and currency placement.

### 31. Line up your numbers
- **Avoid:** Left-aligned proportional figures in tables, invoices, and ledgers where decimal points and digit columns don't align vertically.
- **Do:** Right-align numeric columns and apply `font-variant-numeric: tabular-nums` (`tabular-nums`) so decimals, commas, and totals align cleanly down the column.

---

## 4. Controls, Components & States

### 32. One primary button
- **Avoid:** Styling `Edit`, `Download`, `Duplicate`, and `Send invoice` all as solid primary filled buttons.
- **Do:** Allow at most **one** primary solid button per view/modal (`Send invoice`); style all secondary actions as neutral/ghost/outline buttons.

### 33. Buttons name the action
- **Avoid:** Generic labels (`Submit`, `OK`, `Confirm`).
- **Do:** Name the exact outcome (`Send invite`, `Create term`, `Archive class`).

### 34. No arrows on buttons
- **Avoid:** Appending `→` to regular action buttons (`Book now →`, `Get a quote →`, `Visit our shop →`).
- **Do:** Keep button labels clean (`Book now`, `Get a quote`). Keep chevrons (`>`) for navigable list rows, and reserve an external arrow (`↗`) only for plain external links (`Visit our shop ↗`).

### 35. Reuse components
- **Avoid:** Mixing different controls for the same type of input on one screen (e.g., switch + checkbox + `Yes` dropdown + `On/Off` segmented toggle all for boolean settings).
- **Do:** Pick one shared component per interaction type and use it consistently across the app.

### 36. Make the full row clickable
- **Avoid:** Tiny underlined `"View"` links on the far right of list/table rows.
- **Do:** Make the whole row a single interactive target (`<a>`/`<button>` or stretched link) with a subtle trailing chevron (`>`). Stop event propagation cleanly on any nested inline controls.

### 37. Highlight rows on hover
- **Avoid:** Clickable rows with zero hover response.
- **Do:** Give every interactive row a subtle, consistent hover fill (`hover:bg-muted/50` or neutral tint) plus keyboard focus-visible styling.

### 38. No toast for the obvious
- **Avoid:** Firing stacked `"Success! Setting updated successfully."` toasts when toggling switches or performing actions whose new state is already visibly reflected in place.
- **Do:** Let the visible state change be the confirmation; only surface feedback/alerts when an action fails or completes non-obviously out of view.

### 39. Use one skeleton
- **Avoid:** Flashing mismatched loading states (`2x2` card grid → false `"No messages yet"` empty state → generic bars → real rows).
- **Do:** Render **one** geometry-matched skeleton mirroring the real layout (avatar + text lines + right timestamp) and transition directly to real content (or genuine empty state only after fetch settles).

### 40. Critique it, then delete more
- **Avoid:** Stopping after the first pass while leaving generic greetings (*"Welcome back, Sam..."*), vanity KPI cards above a list, unneeded filter pill bars, and low-signal row sublines (*"Booked 3 days ago on the website"*).
- **Do:** Run **two** deletion passes—cut obvious filler first, then critique what survived and delete everything not essential to the user's task.

---

## Two-Pass Audit Workflow

1. **Before coding:**
   - Check real-app references for the flow (Rule 1), match existing app tokens/radii/width (Rules 2, 3, 5), and reuse shared components & formatters (Rules 30, 31, 35).
2. **Pass 1 — Strip Visual & Copy Slop:**
   - Remove glows/gradients, grid backgrounds, eyebrow pills, sparkles, emojis-as-icons, fake live dots, colored left borders, routine-state badges, nested borders, decorative step numbers, button arrows, extra helper text, jargon, AI buzzwords, unusual punctuation, and invented numbers.
3. **Pass 2 — Critique & Delete More:**
   - Look at what remains and cut again: greetings, vanity KPI rows, extra filter pills, redundant sublines, extra font sizes, extra primary buttons, obvious-action toasts, and unnecessary scroll-fade animations.
4. **Interaction, Error & Loading Verification:**
   - Verify exact alignment, concentric corners, right-aligned `tabular-nums`, zero layout shift, stable scrollbars, full-row clickability + hover states, zero nested modals, specific actionable errors, and one geometry-matched skeleton per async view.

## Quick Pre-PR Checklist

- [ ] **Layout & Motion:** Proven real-app pattern, consistent system/page width across views, exact alignment, concentric nested corners, minimal borders, zero nested modals, zero CLS, stable scrollbar, no gratuitous scroll fades, numbers only on real steps
- [ ] **Visuals:** No glows/gradients or grid backgrounds, color used only for meaning, no colored left borders, badges only on exceptions, no fake live dots, no eyebrow pills, monochrome vector icons (no emojis / no sparkles), real images (no drawn pseudo-photos)
- [ ] **Copy & Data:** No filler helper text, plain customer-facing language, zero AI buzzwords, clean punctuation, specific actionable errors, no invented stats, 2–3 font sizes max, uniform date/currency formatters, right-aligned `tabular-nums`
- [ ] **Controls & States:** One primary button per view, verb+object labels with no decorative arrows, reused consistent components, full-row clickable targets with hover/focus highlights, no toasts for obvious state changes, one matched skeleton with no empty-state flash, second deletion pass completed
