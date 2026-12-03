# Themes and Accessibility

## Themes
Five themes share one set of design tokens: **Daylight** (default, light), **Emerald** (dark), **Midnight**, **Sunset** and **Blossom**. Change it in [/settings](https://nawaetu.com/settings).

## Accessibility
- Button text, accent text and status colours meet **WCAG AA** contrast in all five themes, checked by an automated test.
- Visible keyboard focus on interactive elements.
- Layouts are tested down to small phones (300 px wide).

## Design system
- Fonts: **Lora** (display), **Plus Jakarta Sans** (UI), **Amiri** (Arabic).
- Every icon and the OG image are generated from one vector mark (`npm run icons`, `npm run og-image`).
- Tailwind CSS v4 with shadcn/ui on Radix primitives.
