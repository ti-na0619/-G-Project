# Design

World: calm Japanese-clinic web style, pinned by the user with three reference sites ("淺藍色也很有淋浴蒸汽的感覺"). White air, pale shower-steam blue, rounded photographs, gentle and trustworthy for a care subject.

## Color
| Token | Value | Use |
|---|---|---|
| --bg | #FFFFFF | page ground |
| --mist | #EEF6FB | mist fields, icon circles, lanes |
| --sky | #5AA9DD | line-icon accents, route line, dividers (never body text) |
| --sky-soft | #D7EAF7 | inactive route, soft fills |
| --blue | #1F5F94 | emphasis text, filled pills, current state |
| --ink / --ink-2 | #2B3540 / #5E6B77 | text / secondary text (cool, never warm grey) |
| --coral / --coral-text / --coral-soft | #E0795B / #B04A2B / #FCEDE7 | pain markers only (and 【請填入】 placeholders) |
| Role colours | A #EAF4D8/#55721C, B #E7E6F8/#5546A0, C #FBE6EC/#A33A5A | nurse / care worker / operator, used consistently in crew cards, filter chips, lanes |
| Problem banners | #1F5F94 and #2F79AE with white text |

## Type
- Noto Sans TC 300/400/500/700; headings 500 with wide tracking (.16–.24em), body 16px / 1.9.
- Vertical (writing-mode: vertical-rl) for the hero title, hero lede, the 問題 tags and the closing speech tag.
- Quicksand 300/500 for latin watermarks (Background, Service Flow, Nano Mist, How Might We, Proposal), figures and step numbers.

## Shape and components
- Radii: 44px large (one oversized corner on photos: 14/44/14/14), 24px cards, 999px pills.
- Line icons: 24/56 viewBox, 1.4–1.6 stroke, ink with one sky accent stroke, inside pale-blue circles (112px sections, 64px lists, 40px inline).
- Buttons: outline pill (1.5px blue) with ▷ triangle; filled deep-blue pill for the primary action and "下一站".
- Section devices: centered tracked heading + faint latin watermark; cloud-scalloped edges around the mist field; grid-paper band behind the service flow; vertical speech tag with a pin.
- Soft shadow only: 0 18px 40px -24px rgba(31,95,148,.35).

## Motion
- Hero steam wisps (slow, 16–22s loops). Van drives along the route (1.1s, turns to face travel on the desktop rail). Count-up figures on first view. Nano-mist 4-step SVG animation. All disabled or settled under prefers-reduced-motion; content is visible by default and on print.

## Layout
- Max width 1180px, 40px gutters (24px ≤980px). Sections 120px vertical (88px mobile).
- Service flow: ≥981px vertical sticky route left + panel right; ≤980px sticky horizontal track above the panel.

## Asset provenance
- All rasters are the team's own field photos (faces blurred) and product renders supplied by the user, embedded as WebP; one tub photo carries a 自由時報 watermark (third-party press image). Icons and the van are authored inline SVG. Photos are 520–900px wide; supply larger originals for a sharper hero.
