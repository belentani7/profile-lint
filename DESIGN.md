# DESIGN.md — profile-lint (04_plataforma)
**Domain:** 04_plataforma | **Vibe:** technical, developer-focused, MCP/agent infrastructure
**Generated:** 2026-12-11

## Design Tokens
| Token | Value |
|-------|-------|
| color-primary | #0E0E12 |
| color-accent | #00E5A0 |
| color-bg | #08080C |
| color-surface | #101018 |
| color-text | #EAEAEF |
| color-muted | #7A7A8C |
| font-family | 'JetBrains Mono', 'Fira Code', monospace |
| border-radius | 0.375rem |
| box-shadow | 0 4px 20px -4px rgba(0,229,160,0.25) |

## Typography Scale
- Display: 3.5rem / 1.1 / 700
- H1: 2.5rem / 1.2 / 600
- H2: 1.875rem / 1.3 / 600
- H3: 1.5rem / 1.4 / 500
- Body: 1rem / 1.6 / 400
- Small: 0.875rem / 1.5 / 400

## Spacing Scale (rem)
- xs: 0.25 | sm: 0.5 | md: 1 | lg: 1.5 | xl: 2 | 2xl: 3 | 3xl: 4

## Component States
- Default: surface bg, primary text, accent border (focus)
- Hover: surface + 10% brightness, accent text
- Active: surface - 10% brightness, accent bg
- Disabled: 40% opacity, cursor not-allowed
- Focus: 2px solid accent, outline-offset 2px
- Loading: skeleton pulse with accent at 20% opacity

## Motion
- Duration: 150ms (micro), 250ms (standard), 400ms (macro)
- Easing: cubic-bezier(0.4, 0, 0.2, 1)
- Reduced-motion: respect prefers-reduced-motion

## Responsive Breakpoints
- Mobile: < 640px
- Tablet: 640px - 1024px
- Desktop: 1024px - 1440px
- Wide: > 1440px

## Accessibility (WCAG 2.2 AA)
- Contrast: >= 4.5:1 text, >= 3:1 UI
- Focus: visible, 2px solid accent
- Keyboard: all interactive reachable
- ARIA: labels, roles, states on all custom components

## Domain-Specific Rules
- Monospace-first for code/technical content
- MCP server status indicators
- Developer dashboard patterns
- API-first documentation style
