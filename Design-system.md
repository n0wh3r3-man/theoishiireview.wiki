# Design system

An editorial guide, printed on paper, that happens to be on a phone. No cards,
no boxes, no shadows, no rounded corners, no gradients except where a
photograph dissolves into the page.

## Colour

One committed theme. **No dark mode** — every colour is painted explicitly so
the system appearance cannot leak in and half-invert the page.

| Role | Hex |
| --- | --- |
| Ground / paper | `#D4CFC4` |
| Secondary surface (map) | `#CAC4B7` |
| Ink | `#0C0B09` |
| Secondary text | `#565247` |
| Hairline rules | `#B6B0A2` |
| Accent (vermilion) | `#C0381A` |
| Accent, small text | `#A32E15` |
| Open | `#4E6135` |

### Measured contrast

Two of the specified colours failed AA for body text, so the brand values are
kept for large text and darkened variants are used for small.

| On the ground | Ratio | Body 4.5:1 | Large 3:1 |
| --- | --- | --- | --- |
| ink `#0C0B09` | 12.67:1 | pass | pass |
| secondary `#6A655B` as specified | 3.73:1 | **fail** | pass |
| secondary `#565247` as used | 5.02:1 | pass | pass |
| accent `#C0381A` as specified | 3.54:1 | **fail** | pass |
| accent `#A32E15` for small text | 4.57:1 | pass | pass |
| open `#4E6135` | 4.38:1 | fail | pass |

`open` is only ever a filled dot, never text, so the 3:1 bar for graphical
objects applies and it passes.

## Type

Two faces, strictly divided, both bundled under the SIL Open Font License.

- **Instrument Serif** — the wordmark, city and place names, the verdict,
  every score, the pull quote.
- **DM Mono** — everything else: labels, meta lines, times, buttons, status,
  hours, fine print, and the write-up body.

Display type is sized as a **fraction of the screen's width** — 16.4% for a
city heading, 13.6% for a place name on a hero, 6.6% for a verdict — because
fixed point sizes broke on narrow screens.

**Display type does not respond to Dynamic Type; everything read does.** This
matters: `Font.custom(_:size:)` scales with Dynamic Type, so a heading already
sized by screen width scales twice. At the largest accessibility size a place
name filled the screen and pushed the article off it. Display type uses
`fixedSize:`; mono passes `relativeTo:`.

## The moves

- **The fade.** The bottom 44% of every photograph is a gradient to the ground
  colour, and the place's name sits inside it — half on the image, half on the
  paper. This is the characteristic move; everything else is restraint.
- **Photographs are full-bleed**, 3:4, no radius, no border, ever.
- **Sections are divided by 1px hairlines**, never by boxes. The single
  exception is the map's floating card, which has to lift off the map.
- **The status glyph** is a small circle before a short mono label: filled
  green for open, an outline with its right half filled for soon, filled
  vermilion for closed. Colour never carries the meaning alone — the text
  beside it says the same thing.
- Side margin 22pt everywhere except photographs. 40pt between cards, 34pt
  between sections on a place screen.

## Motion

Motion adds arrival; it never gates information. With Reduce Motion on, every
screen is instantly and completely readable. The masked reveal, the photograph
fade, the score count-up, the tab underline and the map pin spring all check
`accessibilityReduceMotion` and render in place when it is set.
