# Stockroom site design standards

These are the shared standards for stockroom.chemistry.rice.edu. The landing page uses them now, and the map redesign should use them too. All tokens and components live in `assets/stockroom.css`.

## File layout

```
/index.html             landing page
/map/index.html         stockroom map and catalogue
/assets/stockroom.css   shared tokens and components (this system)
/CNAME                  custom domain (do not move)
```

Link the stylesheet with a relative path: `assets/stockroom.css` from the root, `../assets/stockroom.css` from `/map/`.

## Fonts

Rice's brand typefaces are Copernicus (serif) and Mallory (sans). On the web we use Rice's official free fallbacks for them:

| Role | Font | Use |
|---|---|---|
| Display | Cormorant Garamond 600 | Page title and panel titles only, at 2rem or larger |
| Text | Lato 400 / 700 | Everything else: body, headings, buttons, labels, map UI |

Put the same `<link>` tags in every page's `<head>` (copy them from `index.html`).

- Cormorant is thin at small sizes, so never use it below 2rem.
- Use sentence case everywhere. Don't use all-caps labels.
- Use `.t-figures` (tabular numbers) for shelf codes, catalog numbers, phone numbers and quantities, so the digits line up.

## Color

| Token | Hex | Use |
|---|---|---|
| `--rice-blue` | #00205B | Brand surfaces, headings |
| `--midnight-blue` | #13133E | Body text |
| `--dark-gray` | #44474F | Secondary text |
| `--rich-blue` | #0A509E | Links and interactive states |
| `--light-blue-gray` | #ADC7DC | Text and lines on Rice Blue |
| `--light-gray` | #E0E2E6 | Rules and borders |
| `--warm-yellow` | #E9A139 | The one accent |
| `--rice-gray` | #7C7E7F | Decoration only (too light for small text) |

Rules:
- Components should use the role tokens (`--color-text`, `--color-link`, `--color-brand` and so on), not the raw colors.
- Warm Yellow is reserved for three things: the main action on a screen, keyboard focus, and highlighting a location. On the map, that means the selected shelf. Don't use it for decoration.
- Never use pure black. Text is Midnight Blue.
- On Rice Blue, use white for titles and Light Blue Gray for supporting text.

## Type scale

The scale steps up by a ratio of 1.25 from a 17px base: `--step--1` (small) through `--step-5` (page title). Body line height is 1.55, and paragraphs are capped at 62 characters wide (`.prose`).

## Space and shape

- Spacing uses a 4px scale: `--space-1` (4px) to `--space-8` (72px).
- Controls (buttons, tags, inputs) get a 3px radius, and panels get 8px. Don't give everything the same radius.
- Prefer 1px rules (`--rule`) for separating content. Avoid cards with shadows.
- Touch targets must be at least 48px tall.

## Components

- **`.btn`** has three variants. `--accent` (yellow) is for the single main action on a screen, `--primary` (blue) is for secondary actions, and `--outline` is for everything else.
- **`.loc-tag`** is the signature element, modeled on a printed shelf label. Use it wherever a physical location appears, such as the room number on the landing page or shelf and cabinet codes in map search results and item details. Put the code itself in `.loc-tag__code`.
- **`.link-list`** gives rows separated by rules, where the whole row is clickable. Each row has a label and a one-line description.
- **`.contact`** holds a name, role, phone, email and room.
- **`.panel-brand`** is a Rice Blue block. Use at most one per screen.

## Accessibility

- Keyboard focus is a 3px Warm Yellow outline, so don't remove it.
- Motion is turned off when the user's system asks for reduced motion.
- Phone numbers use `tel:` links and emails use `mailto:` links.
