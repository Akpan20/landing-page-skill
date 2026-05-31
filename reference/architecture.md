# Architecture Reference

Full boilerplate for the `react-landing-page-generator` project structure.

---

## `src/types/index.ts`

```ts
export interface ThemeConfig {
  primaryColor: string;
  secondaryColor: string;
  backgroundType: 'solid' | 'gradient' | 'image' | 'mesh';
  darkMode: boolean;
}

export interface Breakpoints {
  mobile: string; tablet: string; desktop: string; wide: string;
}

export interface AdvancedFeatures {
  animations: boolean; glassmorphism: boolean;
  threeD: boolean; customCursor: boolean; particleBackground: boolean;
}

export interface LandingPageConfig {
  pageName: string;
  theme: ThemeConfig;
  layoutStructure: SectionType[];
  stylingApproach: 'styled-components' | 'css-modules' | 'tailwind';
  advancedFeatures: AdvancedFeatures;
  breakpoints: Breakpoints;
  accessibilityLevel: 'basic' | 'wcag-aa' | 'wcag-aaa';
  performanceOptimizations: boolean;
}

export type SectionType =
  | 'navigation' | 'hero' | 'features' | 'testimonials'
  | 'pricing' | 'cta' | 'footer' | 'stats' | 'team' | 'faq' | 'newsletter';
```

---

## `src/styles/theme.ts`

```ts
import { ThemeConfig } from '../types';

export const generateThemeVariables = (theme: ThemeConfig): string => {
  const { primaryColor, secondaryColor } = theme;
  // Add your palette here — see design-system.md for examples
  return `
    --primary-color: ${primaryColor};
    --secondary-color: ${secondaryColor};
    /* ... rest of tokens ... */
  `;
};

export const defaultBreakpoints = {
  mobile: '640px', tablet: '768px', desktop: '1024px', wide: '1280px',
};
```

---

## `src/styles/GlobalStyle.ts`

```ts
import { createGlobalStyle as createGlobalStyleBase } from 'styled-components';
import { generateThemeVariables } from './theme';
import { LandingPageConfig } from '../types';

export const createGlobalStyle = (config: LandingPageConfig) =>
  createGlobalStyleBase`
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      ${generateThemeVariables(config.theme)}
      --breakpoint-mobile: ${config.breakpoints.mobile};
      --breakpoint-tablet: ${config.breakpoints.tablet};
      --breakpoint-desktop: ${config.breakpoints.desktop};
      --breakpoint-wide: ${config.breakpoints.wide};
    }

    html { scroll-behavior: smooth; -webkit-font-smoothing: antialiased; }

    body {
      font-family: var(--font-body);
      color: var(--text-primary);
      background: var(--bg-primary);
      overflow-x: hidden;
    }

    :focus-visible {
      outline: 3px solid var(--primary-color);
      outline-offset: 2px; border-radius: 0.25rem;
    }

    .skip-link {
      position: absolute; top: -40px; left: 0;
      background: var(--primary-color); color: white;
      padding: 8px 16px; text-decoration: none; z-index: 100;
      border-radius: 0 0 4px 0;
      &:focus { top: 0; }
    }

    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: var(--bg-secondary); }
    ::-webkit-scrollbar-thumb { background: rgba(var(--primary-rgb),0.3); border-radius: 4px; }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: 0.01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: 0.01ms !important;
      }
    }
  `;
```

---

## `src/hooks/useScrollAnimation.ts`

```ts
import { useEffect, useState, useCallback, useRef } from 'react';

export const useScrollAnimation = (threshold = 0.1) => {
  const [isVisible, setIsVisible] = useState(false);
  const observerRef = useRef<IntersectionObserver | null>(null);

  const ref = useCallback((node: HTMLDivElement | null) => {
    observerRef.current?.disconnect();
    if (node) {
      observerRef.current = new IntersectionObserver(([entry]) => {
        if (entry.isIntersecting) {
          setIsVisible(true);
          observerRef.current?.disconnect();
        }
      }, { threshold });
      observerRef.current.observe(node);
    }
  }, [threshold]);

  useEffect(() => () => { observerRef.current?.disconnect(); }, []);
  return { ref, isVisible };
};
```

---

## `src/LandingPage.tsx`

```tsx
import React from 'react';
import { LandingPageConfig } from './types';
import { createGlobalStyle } from './styles/GlobalStyle';
import { Navigation } from './components/sections/Navigation';
import { Hero } from './components/sections/Hero';
import { Features } from './components/sections/Features';
import { Stats } from './components/sections/Stats';
import { Testimonials } from './components/sections/Testimonials';
import { CTA } from './components/sections/CTA';
import { Footer } from './components/sections/Footer';

const GlobalStyle = createGlobalStyle({
  pageName: 'My Product',
  theme: {
    primaryColor: '#your-primary',
    secondaryColor: '#your-secondary',
    backgroundType: 'gradient',
    darkMode: true,
  },
  layoutStructure: ['navigation','hero','features','stats','testimonials','cta','footer'],
  stylingApproach: 'styled-components',
  advancedFeatures: { animations: true, glassmorphism: true, threeD: false, customCursor: false, particleBackground: false },
  breakpoints: { mobile: '640px', tablet: '768px', desktop: '1024px', wide: '1280px' },
  accessibilityLevel: 'wcag-aa',
  performanceOptimizations: true,
});

export const LandingPage: React.FC = () => (
  <>
    <GlobalStyle />
    <main>
      <a href="#main-content" className="skip-link">Skip to main content</a>
      <div id="main-content">
        <Navigation />
        <Hero />
        <Features />
        <Stats />
        <Testimonials />
        <CTA />
        <Footer />
      </div>
    </main>
  </>
);

export default LandingPage;
```

---

## `src/main.tsx`

```tsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import LandingPage from './LandingPage';

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode><LandingPage /></React.StrictMode>
);
```

---

## `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Page Title</title>
    <meta name="description" content="Page description for SEO." />
    <!-- Replace with your chosen Google Fonts -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400&family=Lora:ital,wght@0,400;1,400&family=DM+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

---

## `vite.config.ts`

```ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({ plugins: [react()] });
```

---

## `package.json` dependencies

```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "styled-components": "^6.1.0",
    "framer-motion": "^10.16.0",
    "lucide-react": "^0.294.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@types/styled-components": "^5.1.34",
    "@vitejs/plugin-react": "^4.0.0",
    "typescript": "^5.0.0",
    "vite": "^5.0.0"
  }
}
```