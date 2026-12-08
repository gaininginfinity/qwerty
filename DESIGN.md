# CoreCoast design system

Site: https://corecoastcorp.com, a B2B exporter of Indian spices and agri-produce
(tea, coffee, natural rubber, coconut, Ayurvedic herbs) that ships by air and by sea. Visitors are importers, wholesalers and procurement teams who
want to check that the exporter is real, see the range and grades, and request
a quote.

Tokens live in `tokens.css`. Pages use the token names and never raw values.

## Direction: "the trade desk"

The live site already has a clear, specific look, so this system keeps it and
tightens it:

- **Navy ink and saffron.** Navy carries the text and structure. Saffron marks
  the one action that matters (request a quote) and the "you are here" states.
- **Trade data looks like a trade document.** HS codes, licence numbers,
  eyebrows and data labels are set in monospace caps, with dashed rules like a
  printed form. Use this only for data, never for running text.
- **A working port in miniature.** The isometric 3D hub is the hero and the
  site's signature. The content bands below it stay calm, flat and white.

Light only. The page sets `color-scheme: light`, and the 3D scene is lit for a
daytime look.

## Color

All text pairs below pass WCAG AA (ratio measured against `--bg`, the darker of
the two light backgrounds).

| Token | Value | Role |
|---|---|---|
| `--ink` | `#0B2545` | Headings, body text, solid buttons, selected tab, focus ring (13.7:1) |
| `--ink-hover` | `#1B3A63` | Hover on solid ink buttons |
| `--muted` | `#55657A` | Secondary text, captions, data labels (5.3:1) |
| `--border-strong` | `#738499` | Borders of inputs, selects and radio pills (3.4:1, meets the 3:1 rule for UI parts) |
| `--line` | `#D9E1EA` | Card borders and dividers. Decorative only, never the only edge of a control |
| `--bg` | `#EEF2F6` | Page background; input fill on white |
| `--surface` | `#FFFFFF` | Cards, header bar, form, white bands |
| `--saffron` | `#F4A300` | **Primary action fill** ("Request a quote"), number badges, final step, active tab number. Never used as text or as a thin line on light backgrounds |
| `--saffron-hover` | `#FFB627` | Hover on saffron fills |
| `--saffron-deep` | `#8F5B00` | Saffron as **text**: links, the highlighted word in headings, nav hover (5.1:1). Replaces `#C98200`, which was 2.8:1 |
| `--saffron-tint` | `#FDEBC2` | Highlight fills: placeholder chips, selected rows |
| `--success` | `#1F7A4D` | Sent and confirmed states (4.7:1) |
| `--warning` | `#8A5A00` | Needs attention (5.3:1) |
| `--error` | `#B42318` | Field errors and failed sends (5.8:1) |

Ink on saffron is 7.4:1, so CTA text on saffron is always `--ink`, never white.
Remove `--sky` and `--teal`, which nothing on the page uses. Set
`<meta name="theme-color">` to `#EEF2F6` so it matches `--bg`.

## Typography

| Family | Token | Use | Weights |
|---|---|---|---|
| Bricolage Grotesque | `--font-display` | h1–h3 only | 600 |
| Figtree | `--font-body` | Body text, UI, buttons, form labels | 400, 600, 700 |
| JetBrains Mono | `--font-mono` | Trade data only: eyebrows, `dt` labels, HS codes, licence IDs, step numbers | 400, 600 |

Load only those weights:
`https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,600&family=Figtree:wght@400;600;700&family=JetBrains+Mono:wght@400;600&display=swap`

The current link also loads Bricolage 500 and 800, Figtree 500 and DM Serif
Display. Nothing in the CSS uses those; DM Serif appears only on 3D container
signage (see the open decisions).

| Token | Size | Line height | Use |
|---|---|---|---|
| `--fs-display` | clamp(36px → 56px) | 1.05, tracking −0.02em | Section headings (h2) |
| `--fs-h1` | clamp(22px → 30px) | 1.1 | Hero card title |
| `--fs-h3` | 24px | 1.15 | Card titles (desks, spices) |
| `--fs-h4` | 19px | 1.2 | Step and registration titles |
| `--fs-body` | 16px | 1.6 | Body text. Never smaller for running text |
| `--fs-body-sm` | 15px | 1.55 | Card descriptions |
| `--fs-small` | 14px | 1.5 | Data values, buttons, form labels, footer, hero card text on phones |
| `--fs-label` | 12px | 1.4, caps, tracking 0.12em | Mono labels. 12px is the floor: no 11px or 12.5px text |

Lines of text stay between 45 and 70 characters (`max-width: 46ch` on intros).

## Spacing and layout

- Scale (4px base): `--space-1` 4 · `-2` 8 · `-3` 12 · `-4` 16 · `-5` 24 ·
  `-6` 32 · `-7` 48 · `-8` 64 · `-9` 96.
- Section padding: `--section-y` clamp(64px → 112px).
- Content width: `--wrap` 1200px. Side gutter 16px on phones, 24px from 760px up.
- Card padding `--space-5`; grid gap `--space-4`; heading block to grid `--space-6`.
- Anchored sections get `scroll-margin-top: var(--header-offset)` (88px) so the
  fixed header never covers a section's eyebrow after a nav jump.

## Shape and depth

- Radius: `--radius-xs` 6px (badges, chips), `--radius-sm` 10px (inputs, tabs,
  popovers, notice boxes), `--radius-lg` 16px (cards, header bar, hero card,
  form, lightbox image), `--radius-pill` 999px (buttons, radio pills).
- Shadows, two only:
  - `--shadow-1` `0 2px 10px rgb(11 37 69 / .10)`: small raised parts over the
    3D scene (tabs, the hint chip).
  - `--shadow-2` `0 10px 32px rgb(11 37 69 / .16)`: floating layers (header bar,
    hero card, pins, popover, lightbox image).
- Content cards in the bands are flat: a 1px `--line` border and no shadow.
- Frosted glass (`backdrop-filter`) is allowed only on the hero card over the
  3D scene.

## Components

**Buttons.** Pill-shaped, Figtree 600 at `--fs-small`, `min-height: 44px`,
padding `0 20px`, icon gap 8px.
- *Primary (saffron)*: `--saffron` fill, `--ink` text. Only for "Request a
  quote" and the form's "Send enquiry". At most one per screen.
- *Solid (ink)*: `--ink` fill, white text; hover `--ink-hover`. Other main
  actions ("Desk details", "Close").
- *Ghost*: `rgb(11 37 69 / .07)` fill, `--ink` text. Secondary choices (Gmail,
  Outlook, Copy text).
- *Quiet*: text only in `--saffron-deep`, underline on hover. In-card actions
  ("Show in the model ↑"). The hit area is still 44px tall, padded vertically.
- *States*: hover lifts by 1px. Focus shows `outline: 3px solid var(--ink)` with
  a 3px offset. Disabled uses opacity .45, `cursor: not-allowed` and no lift.
  Pressed has no lift.

**Links.** `--saffron-deep`. Underlined inside running text; underline on hover
only in the nav and footer.

**Inputs and selects.** `min-height: 44px`, `--bg` fill, 1px `--border-strong`,
`--radius-sm`, Figtree 15px `--ink`, placeholder `--muted`. Label above, 14px
600. Focus sets the border to `--ink` and adds the standard focus ring. Error
sets the border to `--error` and shows a 14px message in `--error` below the
field, starting with what to fix.

**Radio pills** (Ship by, Incoterm). Pill, 1px `--border-strong`, mono 14px,
`min-height: 40px`. Checked: `--ink` border with a `--bg` fill.

**Cards** (desks, spices, registrations). `--surface` on `--bg` bands, and
`--bg` on white bands. 1px `--line`, `--radius-lg`, padding `--space-5`. Order
inside: number badge and icon, title, description, then a data list under a
dashed rule.

**Data list.** Two columns. Label in mono `--fs-label` caps `--muted`, value in
`--fs-small` `--ink`. Dashed `--line` rule above.

**Number badge.** 28px square, `--radius-xs`, `--saffron` fill, mono 12px 600
in `--ink`.

**Header bar.** Floats 12px from the top and sides. `--surface`,
`--radius-lg`, `--shadow-2`, 60px tall. Logo at left, nav links in Figtree 15px
600, and the saffron "Request a quote" block at right. **Below 880px there must
be a menu button** (44×44, opens the five section links), not just a hidden nav.

**Hero card** (over the 3D model). `--surface` at 92% with blur,
`--radius-lg`, `--shadow-2`. Eyebrow, h1, at most three lines of text, two
buttons. **On phones the headline and one line of text are visible on first
load**; the "i" button can collapse the card, but the card is not hidden by
default.

**Steps.** 42px `--ink` circles with mono numbers, joined by a dashed line; the
last step is `--saffron`. Six across, then three, then one.

**Notice box** (after sending). Dashed 1.5px border in `--saffron-deep`,
`--radius-sm`, padding `--space-4`.

**Footer.** Top border `--line`, `--fs-small` `--muted`, company name in `--ink`.

## Imagery and icons

- **Photos**: close-ups of the produce itself (spices, tea, coffee beans, rubber
  sheet, coconut, herbs), filling the frame, cropped 760:520. Replace the
  Wikimedia Commons stand-ins with your own lot photos when you have them, and
  keep the credit list in the footer for any photo that needs one. Serve with `srcset` (480, 800, 1200, 1600) in WebP or AVIF, so phones
  don't download the 1600px JPEGs (currently 130–390 KB each).
- **Logo**: use an SVG (the current PNG is 100 KB for a 46px-tall mark). Keep
  the "Trade without borders" tagline out of the header; at 46px it's unreadable.
- **Icons**: the existing inline line icons, 18px, 1.75px stroke,
  `currentColor`. No emoji.
- **3D scene**: only CoreCoast and invented shipping lines (Coral Bay, Malabar
  Line, Konkan Lines, Seacrest). No real carrier names, logos or vessel names.

## Motion

Hover and press take 150ms. Card and tab changes take 250–400ms of opacity.
Under `prefers-reduced-motion: reduce`, turn off the pin pulse, the smooth scroll
and the camera fly-through (jump straight to each stop).

## Don't

- Use saffron as text or thin lines on white or `--bg`.
- Use more than one saffron button per screen.
- Add gradients, gradient text, or glass outside the hero card.
- Set running text in mono, or any text below 12px.
- Add a fourth font family, or new shadows or radii outside the scales above.
