# UI review — sarai-keestra.com

2026-12-08 · full critique of every section, component switchout candidates, and motion proposals · **applied 2026-12-08**: everything except #13 (captions need `.vtt` files) and switchout B (optional). Rendered in headless Chrome at 1280 and 375px. Supersedes the 2026-11-26 review (in git history).

## 1. Scope and system

- **Scope:** the single generated page, `scripts/build-site.mjs` (markup and inline JS) and `theme/*.css`. Three parallel passes: (a) the page frame: hero, chapter menu, section heads, About, Background, footer; (b) the listings: News, Research, Writing, the video player, Publications, permalinks; (c) motion.
- **Stack:** Node string templates and four plain CSS layers, no framework.
- **Design system:** sparse (`theme/00-tokens.css`). It defines colour, the type pair, radii, one shadow, gutter and space. It defines no type scale, spacing scale, motion durations or easing, or press state.
- **Motion now:** literal durations only (0.15s, 0.2s, 0.35s, 2.4s glow) with `ease` or `ease-out`. Reduced motion covers smooth scroll, link transitions, the chapter menu and the target glow.
- **Rendered vs read:** source only. Everything marked *unverified* below needs a render.

## 2. Still open from 2026-11-26

| Old # | Issue | Where |
| --- | --- | --- |
| 1 | `--muted` contrast is 4.30:1 on the page and 3.80:1 in the chip well | `00-tokens.css:24` |
| 2 | Footer "Built" line has `opacity: .7`: 2.56:1 | `20-layout.css:82` |
| 3 | Phone "Show all" drops focus to `<body>` | `build-site.mjs:648` |
| 4, 5 | Selected chip and active chapter pill are shown by fill only | `30-sections.css:87`, `:271` |

## 3. Findings (all confirmed, ranked)

| # | Rule | Component | Evidence | Problem | Smallest fix |
| --- | --- | --- | --- | --- | --- |
| 1 | `13-focus-visible/01` · WCAG 2.4.7 | Player buttons | `30-sections.css:147` | The icon `mask` is on the button itself, so it clips the focus outline and keyboard focus is invisible. `.permalink` already avoids this by masking `::before`. | Move the mask to `.player-bar button::before` (`position:absolute; inset:0; background:currentColor; mask:var(--i) …`). Use `outline-color:#fff` inside the bar. |
| 2 | `22-starting/02` · robustness | About clamp | `build-site.mjs:300`, `30-sections.css:73` | The markup ships with `is-clamped` and only JS removes it. If the script fails, About stays cut off and "Read more" does nothing. | `.js .prose.is-clamped`. Add `document.documentElement.classList.add("js")` at the top of the script. Add `html:not(.js) .read-more{display:none}`. |
| 3 | `12-target-size/04` | `.permalink`, paused-player controls | `30-sections.css:289,294,156` | Both are `opacity:0` but still clickable. On touch, a tap in a row's top-right corner copies a link without any visible sign instead of opening the row. A tap low on a paused video hits invisible Mute or Full screen buttons. | Add `pointer-events:none` while hidden and `auto` in the existing reveal selectors. Add `@media (hover:none){.permalink{display:none}}` (or switchout B). |
| 4 | ux §5.4 Selected | Chapter scroll spy | `build-site.mjs:597–602` | Only chapter targets are observed. Scrolling from About back up into News leaves "About" active, with `aria-current` still set. | `spy.observe(document.getElementById("news"))`. Its id matches no link, so the existing loop clears every pill. |
| 5 | `20-navbars/application-top-navbar` | Chapter menu on phones | `30-sections.css:268` | The strip is about 430px wide, scrolls with no scrollbar and no edge cue, and the active pill is never scrolled into view. *Width estimated, unverified.* | Right-edge `mask-image` fade. In the spy, when `on`, bring the active link into view horizontally. Use `menu.scrollTo({left:…})`, not `scrollIntoView`, which can scroll the page on iOS. |
| 6 | `15-press-feedback/02` · ux §4 | Copy link | `build-site.mjs:668–674` | Success changes only the icon and `title`, so screen readers announce nothing. A failed copy is silent. Timers stack: a second click is reset by the first click's 1.6s timeout. | One `role="status"` sr-only node with "Link copied" or "Could not copy link". Call `clearTimeout(b._t)` before `b._t = setTimeout(…)`. |
| 7 | `06-hierarchy/04` · `12-target-size/04` | Citation and Altmetric `.stat` | `build-site.mjs:679–682`, `30-sections.css:210,217` | Screen readers hear bare numbers. The explanatory `title` never shows, because the row link's `::after` covers it. | Add an sr-only " citations" / " Altmetric score" span in `addStat`. Add `.pub-stats{position:relative;z-index:1}`. |
| 8 | `10-forms/07` | `.p-seek` | `build-site.mjs:351,713` | Screen readers announce "237" on a 0–1000 scale. `step=1` moves 0.1% per arrow press. | Set `aria-valuetext` to "1:23 of 4:10" in `timeupdate`. Use `step="10"`. |
| 9 | `04-target-bounds` rule 3 · ux §4.2 | `button.pub-authors` | `30-sections.css:209,233` | Hovering the authors turns the title rose ("opens the paper"), but a click expands the list. | `.pub:has(button.pub-authors:hover, .venue a:hover) .pub-link{color:var(--ink)}` and `button.pub-authors:hover{color:var(--ink)}` |
| 10 | `12-target-size/04` | Education rows' copy mark | `30-sections.css:183,289` | The mark sits on the institution logo (same top-right corner). | `.step > .permalink{top:auto;bottom:.35rem}` |
| 11 | `06-hierarchy/05` | Page outline | `build-site.mjs:762,447` | News has no heading. Research-post institution names are `<p>`, so they are missing from the outline. | `<h2 class="sr-only">News</h2>`. Make `p.inst-name` an `h4` with the same font. |
| 12 | ux §3.15 Similarity | Research posts | `build-site.mjs:445` | Education rows have permalinks; research-post groups don't. | Add `${permalink(g.institution)}` to `li.inst`. |
| 13 | WCAG 1.2.2 | Both videos | `build-site.mjs:348` | No captions track. | Content task: one `.vtt` per video plus `<track kind="captions" srclang="nl">`. |
| 14 | ux §4 states | Player buttons, Read more | `30-sections.css:147,78` | No hover state. "Read more ↓" announces the arrow. | Hover: `::before` fill `--rose-soft` (after #1), and an underline on `.read-more`. Use `content:" ↓" / ""`. |
| 15 | state naming | `.p-full`, `.m-more` | `build-site.mjs:704,390` | Full screen keeps its name while in fullscreen. "Show all" gives no count, and its `aria-expanded` never turns true. | Toggle the label on `fullscreenchange`. Use "Show all N" and drop `aria-expanded` (or switchout A). |

Cleanups (one line each):
- `.section-head` sets `gap` twice, and the h1 and h2 sizes are each declared twice (`20-layout.css:17,19,20`; `10-base.css:21–22`; `30-sections.css:9`).
- The `details summary` rules have no `<details>` to style (`30-sections.css:190–193`).
- The hero badges' `title` repeats the label.

**Already working:**
- Chip filter model and `aria-pressed`.
- Row focus raised to `.pub`.
- Permalink reveal through the filter and the phone collapse.
- Tabular numerals.
- Visible badge labels.
- Chapter menu hidden from the tab order until shown.
- The Read-more focus hand-off.
- Footer stacking on phones.
- Section heads share one size and one gap.

## 4. Switchouts

| | Replace | With | Why | Verdict |
| --- | --- | --- | --- | --- |
| A | Writing cards' 28rem scroll boxes (`30-sections.css:127`), plus the separate phone-only reveal | One collapse at every width: the first 6 rows (1 on phones), then a centred chip-styled "Show all 20 appearances" / "Show all 16 articles" that moves focus to the first new row | Nothing shows the list goes on, and the wheel gets trapped inside the card. Two reveal mechanisms become one. Also closes old #3 and #15. Source: `ui-components/44-…/default-card-grid-with-filter-buttons` (show-more below the list). | **Recommended** |
| B | 78 hover-only copy-link buttons | The year cell becomes the permalink (`<a class="year" href="#id">`). Clicking sets the hash, and the existing target glow is the feedback. | Works on touch, needs no clipboard permission, and drops 78 Tab stops. It loses one-click copying, so News cards keep the button. | Only if sharing from a phone matters. Otherwise patches #3 and #6 are enough. |
| — | Chapter menu → hamburger; Background → timeline widget; Read more → `<details>` | — | Rejected. Five short links don't need a menu behind a button. The year column already does a timeline marker's job. `<details>` would lose the faded preview. | Rejected |

## 5. Motion proposals (additive, ranked)

First add tokens at the end of `:root` (`00-tokens.css:66`, all `upstream`), and in the reduced-motion block set `--dur-move: 0ms` so travel switches off in one place and fades stay:

```css
--dur-fast: 150ms; --dur-base: 220ms; --dur-move: 300ms;
--ease-out: cubic-bezier(0.16, 1, 0.3, 1); --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
```

| # | Moment | Pattern (source) | Animates | Reduced motion | Effort |
| --- | --- | --- | --- | --- | --- |
| 1 | Copy link gives no clear "it worked" | Tick pops in only after the copy succeeds (`micro/01-buttons/07`) | `::before` opacity and scale .5→1, `--dur-fast` | Instant swap | S, with fix #6 |
| 2 | The filter chip narrows the publication list | Returning rows and the topic text fade up 4px; the chip itself stays instant (`anim/list-items/list-fade`, `18-…/04-instant-selection`) | opacity and translate via `@starting-style`, scoped to `.is-filtered` so nothing plays on load | Fade only | S |
| 3 | The video takes a second or more to start (`preload="none"`) | A short loading segment runs along the bar's lower edge (`anim/progress-bars/line-draw-on`) | translateX, 1.1s linear. Cleared on `playing`, `pause` and `error`. | Static dimmed play mark | S/M |
| 4 | Read more and Show all jump open | Height grows to `auto`, with the mask fade driven by `@property` (`micro/09-lists/01`) | height via `interpolate-size` (Chromium; other browsers keep the instant jump) | Instant | S |
| 5 | Citation stats arrive asynchronously | Plain fade, no count-up (`anim/numbers/fade-number`) | opacity, `--dur-base` | Fade | S |
| 6 | The active chapter changes while scrolling | One shared pill glides between links (`anim/tabs/ease-out`) | translate and width, `--dur-move` | Snaps | M |

Also: give the player bar reveal and the badge hover background a `--dur-fast` fade, and move the existing literal durations onto the tokens.

**Rejected:**
- Counting citations up from 0: it implies growth that didn't happen.
- Skeleton shimmer for stats: many papers resolve to nothing.
- Scroll-reveal on the Background timeline, or animating the author expand: decoration that slows reading.
- FLIP-sliding filtered rows: they would jump across grid columns.

## 6. Upstream values

| Role | Value | Source |
| --- | --- | --- |
| Motion durations and curves | 150 / 220 / 300ms, `cubic-bezier(.16,1,.3,1)` | `ui-foundations/17-animation-principles/05-easing`, `08-timing` |
| Show-all placement | centred below the list (padding from the project's `.chip`) | `ui-components/44-…/default-card-grid-with-filter-buttons` |
| Copy confirmation | check glyph plus "Copied" message | `ui-components/43-…/payment-details-with-copy-to-clipboard` |

Choices that are not from TypeUI: the seek step of 1%, k = 6 collapsed rows.

## 7. Unverified

- The masked focus outline in Safari and Firefox (#1); focus-ring contrast over video frames.
- The real chapter strip width on 360–414px phones (#5).
- The copy mark overlapping long titles at the right edge.
- Layout shift when async stats make `.pub-side` taller.
- How much the h1/h2 size ratio (1.14 at ≥960px) actually reads.
- The feel of every motion proposal: nothing was rendered.
