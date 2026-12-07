# GITA Design System

**Status:** Proposed in GITA-PHASE-01. Awaiting owner approval.
**Visual demonstration:** [design/brand-demo.html](design/brand-demo.html). Open this file in any web browser.

## What a design system is

A design system is a shared rulebook for how a product looks and behaves. It holds the colours, fonts, spacing and reusable parts (buttons, cards, forms) in one place. Analogy: a uniform policy for a school. Every student wears the same colours and crest, so the school is recognisable everywhere, and nobody has to decide from scratch what to wear each day.

Why it matters for GITA: every page, dashboard and email will be built from the same tokens and components. Change the navy blue once, and it changes everywhere.

## Design tokens

A *token* is a named value, such as `brand-navy`, stored once and used everywhere. If the value changes, every page using the token updates automatically.

### Colour palette

| Token | Role | Hex (proposed) | Source in brief |
|---|---|---|---|
| `brand-navy` | Primary: headers, main text on light backgrounds, footer | `#0B1F4B` | Deep Navy Blue |
| `brand-royal` | Secondary: links, primary buttons, highlights | `#1F4FD1` | Royal Blue |
| `brand-gold` | Accent: decorative lines, badges, focus highlights on dark backgrounds | `#C9A227` | Elegant Gold |
| `surface-white` | Main page background | `#FFFFFF` | White |
| `surface-grey` | Alternate section background, cards | `#F3F4F6` | Light neutral grey |
| `text-body` | Body text on light backgrounds | `#1F2937` | Derived from navy, for readability |
| `text-muted` | Secondary text | `#4B5563` | Derived, for readability |

These hex values are **proposals**. The brief names the colours but gives no codes, so the owner should confirm or adjust them.

### Accessibility: contrast

Contrast is how much a text colour stands out from its background. The brief asks for accessible contrast, which means meeting WCAG 2.2 AA. For normal text that means at least 4.5 : 1.

| Pairing | Contrast | Result |
|---|---|---|
| Navy text on white | about 16 : 1 | Pass |
| Body text on white | about 14 : 1 | Pass |
| Royal blue text on white | about 6.8 : 1 | Pass |
| White text on royal blue button | about 6.8 : 1 | Pass |
| White text on navy | about 16 : 1 | Pass |
| Gold text on navy | about 6.6 : 1 | Pass |
| Gold text on white | about 2.4 : 1 | **Fail. Never use gold for text on white.** |

Rule: gold is for decoration and for text only on navy backgrounds.

### Typography

- **Headings:** Plus Jakarta Sans, bold. Modern and professional.
- **Body text:** Inter, regular. Designed for screen readability.
- **Scale:** a single step sequence (for example 14, 16, 20, 24, 32, 40 px) so sizes stay consistent.

### Spacing

Spacing follows a 4 px base unit: 4, 8, 12, 16, 24, 32, 48, 64. Every margin and padding uses one of these values, so layouts line up.

### Radius and shadow

- Radius: 8 px for cards and inputs, 999 px for pill-shaped badges.
- Shadow: one soft shadow for raised cards. Avoid heavy shadows, which look dated.

## Components

These are the reusable parts. Each will be built as a React component in Phase 02, so the demonstration below shows the design only.

| Component | Purpose | Key states |
|---|---|---|
| Button | Actions (Explore Courses, Start Learning) | Default, hover, focus, disabled |
| Card | Course and department previews | Default, hover |
| Form field | Registration, enquiries | Default, focus, error, disabled |
| Navigation | Header and mobile menu | Default, active link, open menu on mobile |
| Badge | Labels such as "Self-paced" or "Live" | Four learning models, each with its own tint |

Focus outlines: every interactive element shows a visible outline when reached by keyboard. Removing outlines is not allowed.

## Responsive layout

Breakpoints (the widths at which the layout changes):

| Name | Width | Typical device |
|---|---|---|
| Mobile | below 640 px | Android and iPhone |
| Tablet | 640 to 1023 px | Tablets |
| Desktop | 1024 px and up | Laptops and desktops |

Mobile-first means designing the small layout first, then adding space and columns for larger screens.

## Rules

1. Use tokens, not raw colours. A page never contains a hard-coded hex value.
2. Meet WCAG 2.2 AA contrast for every text and background pairing.
3. Gold is never used for text on white.
4. Any new colour or font needs a decision entry in DECISION-LOG.md.
