# Design System Reference

---

## CSS Variables — Token Schema

Define all tokens in `src/styles/theme.ts → generateThemeVariables()`.

### Required tokens (every project)

```css
/* Brand */
--primary-color
--secondary-color

/* Backgrounds (3 levels) */
--bg-primary        /* page background */
--bg-secondary      /* card/panel background */
--bg-tertiary       /* input/hover surface */

/* Text (3 levels) */
--text-primary      /* headings, strong text */
--text-secondary    /* body copy */
--text-muted        /* captions, labels */

/* Structure */
--border-color      /* dividers, card outlines */

/* Typography */
--font-display      /* headings */
--font-body         /* paragraphs */
--font-ui           /* buttons, nav, labels */
```

### Optional accent tokens (add as needed)

```css
--gold              /* luxury accent */
--gold-light
--gold-bright
--card-bg           /* glassmorphic card */
--nav-bg            /* frosted glass nav */
--primary-rgb       /* for rgba() usage: e.g. 201, 168, 76 */
```

---

## Palette A — Memorial Garden (Dark Luxury / Gold)

This is the reference implementation that ships with the project.
Copy the full block into `generateThemeVariables()`.

```ts
return `
  --primary-color: ${primaryColor};    /* #c9a84c */
  --secondary-color: ${secondaryColor}; /* #f0c84a */
  --gold: #c9a84c;
  --gold-light: #f0c84a;
  --gold-bright: #ffe07a;
  --bg-primary: #03010c;
  --bg-secondary: #07041a;
  --bg-tertiary: #12082e;
  --text-primary: #f4eada;
  --text-secondary: rgba(184,168,130,0.82);
  --text-muted: rgba(152,132,94,0.72);
  --border-color: rgba(201,168,76,0.17);
  --card-bg: rgba(16,13,28,0.82);
  --nav-bg: rgba(3,1,12,0.72);
  --font-display: 'Playfair Display', Georgia, serif;
  --font-body: 'Lora', Georgia, serif;
  --font-ui: 'DM Sans', sans-serif;
`;
```

Google Fonts import:
```html
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Lora:ital,wght@0,400;1,400&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

---

## Palette B — Clean SaaS (Light / Indigo)

```ts
return `
  --primary-color: ${primaryColor};    /* #6366f1 */
  --secondary-color: ${secondaryColor}; /* #8b5cf6 */
  --bg-primary: #ffffff;
  --bg-secondary: #f8fafc;
  --bg-tertiary: #e2e8f0;
  --text-primary: #0f172a;
  --text-secondary: #475569;
  --text-muted: #64748b;
  --border-color: #e2e8f0;
  --card-bg: #ffffff;
  --nav-bg: rgba(255,255,255,0.85);
  --font-display: 'Cal Sans', 'Inter', sans-serif;
  --font-body: 'Inter', system-ui, sans-serif;
  --font-ui: 'Inter', system-ui, sans-serif;
`;
```

---

## Palette C — Earthy Startup (Warm / Amber)

```ts
return `
  --primary-color: ${primaryColor};    /* #d97706 */
  --secondary-color: ${secondaryColor}; /* #f59e0b */
  --bg-primary: #faf7f2;
  --bg-secondary: #f0ebe0;
  --bg-tertiary: #e5ddd0;
  --text-primary: #1c1208;
  --text-secondary: #3d2e18;
  --text-muted: #78604a;
  --border-color: rgba(180,140,80,0.2);
  --font-display: 'Fraunces', Georgia, serif;
  --font-body: 'Source Serif 4', Georgia, serif;
  --font-ui: 'DM Sans', sans-serif;
`;
```

---

## Animation Library — `src/styles/animations.ts`

Full export list. Import only what each section uses.

```ts
import { keyframes } from 'styled-components';

// ── Reveal ────────────────────────────────────────────────────
export const fadeInUp = keyframes`
  from { opacity: 0; transform: translateY(28px); }
  to   { opacity: 1; transform: translateY(0); }
`;

export const fadeIn = keyframes`
  from { opacity: 0; }
  to   { opacity: 1; }
`;

// ── Text / gradient ───────────────────────────────────────────
export const shimmer = keyframes`
  0%   { background-position: 200% center; }
  100% { background-position: -200% center; }
`;

export const gradientShift = keyframes`
  0%   { background-position: 0% 50%; }
  50%  { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
`;

// ── Floating / ambient ────────────────────────────────────────
export const cardFloat = keyframes`
  0%,100% { transform: translateY(0); }
  50%     { transform: translateY(-8px); }
`;

export const float = keyframes`
  0%,100% { transform: translateY(0px); }
  50%     { transform: translateY(-20px); }
`;

// ── Pulse / glow ──────────────────────────────────────────────
export const pulseDot = keyframes`
  0%,100% { box-shadow: 0 0 0 0 rgba(var(--primary-rgb),0.75); }
  50%     { box-shadow: 0 0 0 6px rgba(var(--primary-rgb),0); }
`;

export const skeletonPulse = keyframes`
  0%,100% { opacity: 0.4; }
  50%     { opacity: 0.7; }
`;

// ── Motion ────────────────────────────────────────────────────
export const scrollBounce = keyframes`
  0%,100% { transform: translateY(0); }
  50%     { transform: translateY(10px); }
`;

export const statReveal = keyframes`
  from { opacity: 0; transform: translateY(18px); }
  to   { opacity: 1; transform: translateY(0); }
`;

// ── Atmospheric (Memorial Garden) ─────────────────────────────
export const moonbeam = keyframes`
  0%,100% { transform: rotate(-6deg); opacity: 0.06; }
  50%     { transform: rotate(3deg);  opacity: 0.10; }
`;

export const groundFog = keyframes`
  0%,100% { opacity: 0.6; transform: scaleX(1); }
  50%     { opacity: 0.9; transform: scaleX(1.04); }
`;

export const fireflyAnim = keyframes`
  0%   { transform: translate(0,0) scale(1); opacity: 0; }
  14%  { opacity: 1; }
  50%  { transform: translate(20px,-16px) scale(1.4); opacity: 0.9; }
  86%  { opacity: 0.6; }
  100% { transform: translate(-12px,10px) scale(0.7); opacity: 0; }
`;

export const fogDrift1 = keyframes`
  0%,100% { transform: translateX(0) scaleX(1); }
  50%     { transform: translateX(65px) scaleX(1.06); }
`;

export const candleFlicker = keyframes`
  0%,100% { transform: scaleY(1) scaleX(1); opacity: 1; }
  22%     { transform: scaleY(0.96) scaleX(1.06); opacity: 0.84; }
  50%     { transform: scaleY(1.03) scaleX(0.97); opacity: 0.96; }
  75%     { transform: scaleY(0.98) scaleX(1.04); opacity: 0.88; }
`;
```

---

## Reusable Styled Patterns

### Shiny gradient button (gold/luxury)

```tsx
const ShinyBtn = styled.a`
  display: inline-flex; align-items: center; border-radius: 11px; padding: 2px;
  background: linear-gradient(135deg, var(--gold), var(--gold-light), var(--gold-bright), var(--gold-light), var(--gold));
  background-size: 200% auto;
  animation: ${shimmer} 3.5s linear infinite;
  text-decoration: none; cursor: pointer;
  transition: box-shadow 0.25s, transform 0.18s;
  box-shadow: 0 0 22px rgba(201,168,76,0.28);

  span {
    display: inline-flex; align-items: center; gap: 7px;
    padding: 12px 26px; border-radius: 9.5px;
    background: linear-gradient(135deg, var(--bg-primary), var(--bg-secondary));
    font-family: var(--font-ui); font-size: 14px; font-weight: 700;
    color: var(--gold-light); white-space: nowrap;
  }
  &:hover { transform: translateY(-2px); box-shadow: 0 0 36px rgba(201,168,76,0.45); }
`;
```

### Glass button

```tsx
const GlassBtn = styled.a`
  display: inline-flex; align-items: center; gap: 7px;
  padding: 12px 22px; border-radius: 11px;
  background: rgba(255,255,255,0.04);
  border: 1px solid rgba(var(--primary-rgb),0.26);
  color: var(--primary-color);
  font-family: var(--font-ui); font-size: 13px; font-weight: 500;
  text-decoration: none; backdrop-filter: blur(10px);
  transition: all 0.22s;
  &:hover {
    background: rgba(var(--primary-rgb),0.09);
    border-color: rgba(var(--primary-rgb),0.52);
    transform: translateY(-2px);
  }
`;
```

### Section header (tag + title + subtitle)

```tsx
const SectionTag = styled.p`
  font-family: var(--font-ui);
  font-size: 11px; font-weight: 700; letter-spacing: 0.20em; text-transform: uppercase;
  color: var(--primary-color); margin-bottom: 14px;
  display: flex; align-items: center; justify-content: center; gap: 10px;
  &::before, &::after { content: ''; display: inline-block; width: 36px; height: 1px; }
  &::before { background: linear-gradient(to right, transparent, var(--primary-color)); }
  &::after  { background: linear-gradient(to left,  transparent, var(--primary-color)); }
`;

const SectionTitle = styled.h2`
  font-family: var(--font-display);
  font-size: clamp(28px, 4.5vw, 48px); font-weight: 600;
  color: var(--text-primary); margin-bottom: 18px;
`;

const SectionSub = styled.p`
  font-family: var(--font-body); font-size: 14px; line-height: 1.8;
  color: var(--text-muted);
`;
```

### Gold gradient text

```tsx
const GradientText = styled.span`
  background: linear-gradient(135deg, var(--gold), var(--gold-light));
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
`;
```

### Glass card

```tsx
const GlassCard = styled.div`
  background: var(--card-bg);
  backdrop-filter: blur(18px); -webkit-backdrop-filter: blur(18px);
  border: 1px solid var(--border-color); border-radius: 18px; padding: 28px 24px;
  position: relative; overflow: hidden;
  transition: border-color 0.3s, transform 0.3s;
  &::before {
    content: '';
    position: absolute; top: 0; left: 0; right: 0; height: 1px;
    background: linear-gradient(90deg, transparent, rgba(var(--primary-rgb),0.5), transparent);
  }
  &:hover { border-color: rgba(var(--primary-rgb),0.32); transform: translateY(-4px); }
`;
```

---

## Typography Pairing Guide

| Mood | Display | Body | UI |
|------|---------|------|----|
| Dark luxury | Playfair Display | Lora | DM Sans |
| Clean SaaS | Cal Sans / Space Grotesk | Inter | Inter |
| Editorial | Freight Display / Cormorant | Freight Text | Aktiv Grotesk |
| Earthy / warm | Fraunces | Source Serif 4 | DM Sans |
| Bold tech | Syne | Outfit | Outfit |
| Playful | Cabinet Grotesk | Satoshi | Satoshi |

---

## Responsive Breakpoints

```css
/* Mobile-first approach */
@media (max-width: 560px)  { /* small phones  */ }
@media (max-width: 768px)  { /* tablets       */ }
@media (max-width: 900px)  { /* small laptops */ }
@media (min-width: 1280px) { /* wide screens  */ }
```

Fluid type:
```css
font-size: clamp(MIN, PREFERRED_VW, MAX);
/* Examples: */
font-size: clamp(38px, 7.5vw, 92px);  /* hero title */
font-size: clamp(28px, 4.5vw, 48px);  /* section title */
font-size: clamp(14px, 1.9vw, 19px);  /* hero subtitle */
```