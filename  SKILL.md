---
name: landing-page
description: >
  Build production-ready React landing pages. Use when user asks to create,
  design, or generate a landing page, marketing site, hero section, or any
  multi-section promotional React page. Also trigger for "build me a website
  for X", "create a homepage for Y", or converting a design into a React page.

compatibility:
  tools: [bash_tool, create_file, str_replace, view, present_files]
  node: ">=18"
  packages: [react, react-dom, styled-components, framer-motion, vite, typescript]
---

# Landing Page Skill

Produces a complete, production-ready React landing page project using the
`react-landing-page-generator` architecture: styled-components for styling,
a centralized design-token theme, modular section components, and a shared
animation keyframe library.

## Quick Reference

| File | Role |
|------|------|
| `src/styles/theme.ts` | CSS custom properties from config |
| `src/styles/animations.ts` | All `keyframes` exports |
| `src/styles/GlobalStyle.ts` | `createGlobalStyle` factory |
| `src/styles/mixins.ts` | Reusable CSS helpers |
| `src/components/sections/` | One file per page section |
| `src/components/ui/` | Primitive components (Button, Card, …) |
| `src/components/animations/` | FadeIn, FloatingElement, GradientBackground |
| `src/hooks/` | `useScrollAnimation`, `useDarkMode` |
| `src/LandingPage.tsx` | Root component; wires sections together |
| `src/main.tsx` | ReactDOM entry point |
| `index.html` | Font imports + root div |

> Read `references/architecture.md` for the full project scaffold.
> Read `references/design-system.md` for the complete design token system and
> the Memorial Garden dark/gold theme that ships as the reference implementation.
> Read `references/components.md` for copy-paste section component templates.

---

## Workflow

### Step 1 — Gather intent

Before writing any code, extract from the conversation (or ask):

1. **Brand / product name** — used in nav, footer, `<title>`.
2. **Palette direction** — dark/moody, light/clean, vibrant, luxury, etc.
   If none given, pick one that matches the product. The Memorial Garden dark-gold
   palette (in `references/design-system.md`) is an excellent reference for dark luxury.
3. **Sections needed** — default set:
   `navigation → hero → features → stats → testimonials → cta → footer`
   User can add/remove: `pricing`, `team`, `faq`, `newsletter`.
4. **Hero treatment** — plain gradient, SVG illustration, animated background, video, image.
5. **Existing repo or fresh scaffold?** — if fresh, scaffold first (Step 2).

### Step 2 — Scaffold (fresh project only)

```bash
# In the project directory:
npm create vite@latest . -- --template react-ts
npm install styled-components framer-motion lucide-react
npm install -D @types/styled-components
```

Then create the directory tree:
```
src/
  styles/           theme.ts  animations.ts  GlobalStyle.ts  mixins.ts
  components/
    sections/       Navigation  Hero  Features  Stats  Testimonials  CTA  Footer  …
    ui/             Button  Card  Heading  Text  Flex  Grid
    animations/     FadeIn  FloatingElement  GradientBackground
  hooks/            useScrollAnimation.ts  useDarkMode.ts
  types/            index.ts
  LandingPage.tsx
  main.tsx
index.html
```

### Step 3 — Apply the design system

1. Copy the token block from `references/design-system.md § CSS Variables` into `theme.ts`.
2. Copy keyframes from `references/design-system.md § Animations` into `animations.ts`.
3. Write `GlobalStyle.ts` using `createGlobalStyleBase` from styled-components; set
   base font, scroll behavior, focus ring, scrollbar colors from the design tokens.
4. Update `index.html` with the correct Google Fonts `<link>` for the chosen typefaces.

### Step 4 — Build sections

For each section, follow the template in `references/components.md`:

- **Every styled component imports keyframes from `../../styles/animations`** — never
  define keyframes inline.
- **Every color is a CSS variable** — never hard-code hex values in styled-components
  unless they are part of a gradient definition that can't use variables.
- Use `useScrollAnimation` for reveal animations; pass `$visible` prop to trigger
  CSS transitions.
- Carousel / interactive sections: use `useState` + `useCallback` + `useEffect`
  (no external state library needed for landing pages).

### Step 5 — Wire LandingPage.tsx

```tsx
const GlobalStyle = createGlobalStyle({ /* config */ });

export const LandingPage: React.FC = () => (
  <>
    <GlobalStyle />
    <main>
      <a href="#main-content" className="skip-link">Skip to main content</a>
      <div id="main-content">
        <Navigation />
        <Hero />
        {/* … ordered sections … */}
        <Footer />
      </div>
    </main>
  </>
);
```

### Step 6 — Build & verify

```bash
npm run build   # must pass tsc + vite build with zero errors
```

Common errors to watch for:
- **TS6133 unused import** — remove the import or use it.
- **TS2322 missing prop** — check Button/Card props; add `className?: string` if needed.
- Styled-components generic syntax `styled.div<{ $prop: type }>` — single angle brackets,
  not double (`<<`).

---

## Design Principles

1. **CSS variables everywhere.** All colors, font families, and spacing tokens live
   in `:root` via `theme.ts`. Styled-components reference them with `var(--token-name)`.

2. **Keyframes are shared exports.** `animations.ts` exports every `keyframes` object.
   Sections import only what they use. Never define `@keyframes` inside a component file.

3. **`$`-prefixed transient props.** Any styled-component prop that must not reach
   the DOM uses the `$` prefix (e.g. `$visible`, `$delay`, `$scrolled`).

4. **Section = one file.** Each page section lives in its own file under
   `components/sections/`. Shared primitives (Button, Card, Heading) live in `components/ui/`.

5. **Typography trio.** A well-crafted landing page needs three font roles:
   - *Display* — headings, hero titles (serif or expressive sans)
   - *Body* — paragraph text (humanist serif or readable sans)
   - *UI* — labels, buttons, nav (geometric or neutral sans)
   Avoid using the same font for all three.

6. **Mobile-first responsive.** All sections use `clamp()` for fluid type and
   `@media (max-width: Npx)` breakpoints at 560 / 768 / 900 px.

7. **Accessibility.** Skip link, `aria-label` on landmark sections, `aria-hidden`
   on decorative SVGs/particles, focus-visible ring from design tokens.

---

## Reference files

- `references/architecture.md` — Complete file scaffolds and boilerplate
- `references/design-system.md` — Design tokens, color palettes, animation library,
  the Memorial Garden dark-gold theme as a worked example
- `references/components.md` — Copy-paste templates for every section component