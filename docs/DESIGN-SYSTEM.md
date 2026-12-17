# Design system

A premium dark theme with one strong accent colour. The same palette runs through the website, the dashboard, the member cards, the receipts and this showcase.

## Colours

| Name | Hex | Use |
|---|---|---|
| Neon Lime | `#C3FF01` | Primary accent |
| Near Black | `#0C1010` | Main background |
| Pure White | `#FFFFFF` | Text and light cards |
| Soft Black | `#141414` | Cards |
| Dark Gray | `#222222` | Tiles |
| Border Gray | `#474743` | Borders |
| Muted Gray | `#8D8D87` | Secondary text |
| Lime Tint | `#F7FFDE` | Soft highlight |

<img src="../assets/design/palette.svg" alt="Colour palette" width="100%">

## Typography

| Role | Font | Used for |
|---|---|---|
| Interface | Inter | Headings, body text, buttons |
| Wordmark | Anton | The TAIGYM wordmark and big titles |
| Numbers | JetBrains Mono | Prices, times, labels, roll numbers |

<img src="../assets/design/typography.svg" alt="Typography" width="100%">

## Principles

1. **One accent.** Lime is used only for what matters: the main action, the key number, the active state.
2. **Dark base, soft cards.** Near black background, slightly lighter cards, thin gray borders.
3. **Big numbers.** Money and counts are large and in a mono font so they are easy to scan.
4. **Rounded shapes.** Cards, pills and buttons use generous corner radius.
5. **Motion with meaning.** Sparklines draw, cards fade in, and nothing moves without a reason.
6. **Phone first.** Every layout starts from a small screen.

## Components

- **Key number card:** icon, label, big value, trend badge and sparkline. The most important card is filled with lime
- **Pills:** status (active, inactive, expires in 4 days) and program (gym, karate)
- **Tabs and chips:** Today, This week, This month, and All, Gym, Karate
- **Fee grid:** 12 month tiles, lime when paid, red outline when unpaid
- **QR card:** PVC size, gym card and karate card with belt colour
- **Receipt:** white paper, number, member, method, total and a PAID stamp

## Showcase aurora colours

The images in this repo add glow colours that are not part of the product: Mint `#19F5A8`, Cyan `#22D3EE` and Violet `#8B5CF6`, plus a lime to mint to cyan gradient. They are used only in showcase images.

## About this showcase

The images in this repo follow the same system. All text in the SVG images is converted to outlines, so they look the same on every device and do not need web fonts. Animations use plain CSS, so they play inside a GitHub README.
