# Component Templates

Copy-paste starting points for every section component.
All assume design tokens from `design-system.md` are in place.

---

## Table of Contents

1. [Navigation](#navigation)
2. [Hero — Plain Gradient](#hero--plain-gradient)
3. [Hero — Dark Atmospheric (Memorial Garden)](#hero--dark-atmospheric)
4. [Features Grid](#features-grid)
5. [Stats with Count-Up](#stats-with-count-up)
6. [Testimonials](#testimonials)
7. [Pricing](#pricing)
8. [CTA / Quote Section](#cta--quote-section)
9. [Footer](#footer)
10. [Shared Hooks](#shared-hooks)

---

## Navigation

```tsx
import React, { useState, useEffect } from 'react';
import styled from 'styled-components';
import { X } from 'lucide-react';
import { cardFloat } from '../../styles/animations';

const Nav = styled.nav<{ $scrolled: boolean }>`
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  height: 66px; display: flex; align-items: center; justify-content: space-between;
  padding: 0 44px;
  background: ${p => p.$scrolled
    ? 'rgba(var(--nav-rgb, 3,1,12), 0.92)'
    : 'rgba(var(--nav-rgb, 3,1,12), 0.72)'};
  backdrop-filter: blur(22px);
  border-bottom: 1px solid rgba(var(--primary-rgb), 0.09);
  transition: background 0.3s;
  @media (max-width: 768px) { padding: 0 22px; }
`;

const BrandMark = styled.div`
  width: 36px; height: 36px; border-radius: 10px;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-weight: 700; font-size: 15px;
  color: var(--bg-primary);
  box-shadow: 0 0 18px rgba(var(--primary-rgb), 0.38);
  animation: ${cardFloat} 6s ease-in-out infinite;
`;

const NavLink = styled.a`
  font-family: var(--font-ui); font-size: 13px;
  color: var(--text-secondary); text-decoration: none; transition: color 0.2s;
  &:hover { color: var(--secondary-color); }
`;

const ShinyBtn = styled.a`
  /* See design-system.md § Shiny gradient button */
`;

export const Navigation: React.FC = () => {
  const [scrolled, setScrolled] = useState(false);
  const [open, setOpen] = useState(false);
  useEffect(() => {
    const fn = () => setScrolled(window.scrollY > 20);
    window.addEventListener('scroll', fn, { passive: true });
    return () => window.removeEventListener('scroll', fn);
  }, []);
  return (
    <Nav $scrolled={scrolled} role="navigation" aria-label="Main navigation">
      {/* Brand mark + links + CTA */}
    </Nav>
  );
};
```

---

## Hero — Plain Gradient

```tsx
import React from 'react';
import styled from 'styled-components';
import { fadeInUp, shimmer, gradientShift, pulseDot } from '../../styles/animations';

const HeroSection = styled.section`
  min-height: 100vh; display: flex; align-items: center; justify-content: center;
  padding: clamp(5rem, 10vw, 8rem) clamp(1rem, 5vw, 3rem) clamp(3rem, 6vw, 5rem);
  position: relative; overflow: hidden;
  background: linear-gradient(135deg, var(--bg-primary) 0%, var(--bg-secondary) 50%, var(--bg-primary) 100%);
  background-size: 400% 400%;
  animation: ${gradientShift} 15s ease infinite;
  &::before {
    content: '';
    position: absolute; inset: 0; pointer-events: none;
    background:
      radial-gradient(circle at 20% 50%, rgba(var(--primary-rgb),0.12) 0%, transparent 50%),
      radial-gradient(circle at 80% 80%, rgba(var(--primary-rgb),0.08) 0%, transparent 50%);
  }
`;

const Content = styled.div`
  max-width: 720px; text-align: center; position: relative; z-index: 1;
  animation: ${fadeInUp} 0.9s ease 0.2s both;
`;

const Eyebrow = styled.div`
  display: inline-flex; align-items: center; gap: 9px;
  font-family: var(--font-ui); font-size: 11px; font-weight: 700;
  letter-spacing: 0.18em; text-transform: uppercase; color: var(--primary-color);
  background: rgba(var(--primary-rgb),0.06); border: 1px solid rgba(var(--primary-rgb),0.2);
  padding: 7px 18px; border-radius: 20px; backdrop-filter: blur(10px); margin-bottom: 22px;
`;

const Pulse = styled.span`
  width: 7px; height: 7px; border-radius: 50%; display: inline-block;
  background: var(--primary-color); box-shadow: 0 0 10px rgba(var(--primary-rgb),0.9);
  animation: ${pulseDot} 2.2s ease-in-out infinite;
`;

const Title = styled.h1`
  font-family: var(--font-display);
  font-size: clamp(42px, 7.5vw, 88px); font-weight: 600; line-height: 1.06;
  color: var(--text-primary); margin-bottom: 26px;
`;

const TitleAccent = styled.em`
  display: block; font-style: italic;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color), #fff, var(--secondary-color), var(--primary-color));
  background-size: 200% auto;
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
  animation: ${shimmer} 4.5s linear infinite;
`;

const Sub = styled.p`
  font-family: var(--font-body);
  font-size: clamp(14px, 1.9vw, 19px); color: var(--text-secondary); line-height: 1.78;
  max-width: 540px; margin: 0 auto 38px;
`;

const Actions = styled.div`
  display: flex; gap: 14px; justify-content: center; flex-wrap: wrap;
  animation: ${fadeInUp} 1s ease 0.6s both;
`;

export const Hero: React.FC = () => (
  <HeroSection aria-label="Hero section">
    <Content>
      <Eyebrow><Pulse /> Your Tagline Here</Eyebrow>
      <Title>
        Main Headline<br />
        <TitleAccent>Memorable Sub-headline</TitleAccent>
      </Title>
      <Sub>One or two sentences that explain the product value clearly and warmly.</Sub>
      <Actions>
        {/* ShinyBtn and GlassBtn from design-system.md */}
      </Actions>
    </Content>
  </HeroSection>
);
```

---

## Hero — Dark Atmospheric

For the full cemetery SVG + firefly implementation, see the Memorial Garden
source in `react-landing-page-generator/src/components/sections/Hero.tsx`.

Key additions on top of the plain gradient hero:

```tsx
// 1. Cemetery/scene SVG — position: absolute; inset: 0; z-index: 0
// 2. Vignette overlay  — position: absolute; inset: 0; z-index: 1
// 3. Particle field    — position: absolute; inset: 0; z-index: 3
// 4. Moonbeam div      — z-index: 1; animation: moonbeam
// 5. Ground fog div    — position: absolute; bottom: 0; z-index: 2
// 6. HeroContent       — z-index: 5

const Vignette = styled.div`
  position: absolute; inset: 0; z-index: 1; pointer-events: none;
  background:
    radial-gradient(ellipse 80% 60% at 50% 50%, transparent 20%, rgba(var(--bg-rgb),0.55) 100%),
    linear-gradient(to bottom, rgba(var(--bg-rgb),0.25) 0%, transparent 20%, transparent 55%, rgba(var(--bg-rgb),0.94) 100%);
`;
```

Firefly pattern:
```tsx
const Firefly = styled.div<{ $d: number; $dur: number }>`
  position: absolute; width: 4px; height: 4px; border-radius: 50%;
  background: #c8f070;
  box-shadow: 0 0 6px 2px rgba(148,230,70,0.9), 0 0 16px 5px rgba(180,255,90,0.4);
  opacity: 0;
  animation: ${fireflyAnim} ${p => p.$dur}s ease-in-out ${p => p.$d}s infinite;
`;
```

---

## Features Grid

```tsx
import React from 'react';
import styled from 'styled-components';
import { useScrollAnimation } from '../../hooks/useScrollAnimation';

const Section = styled.section`
  padding: clamp(60px,8vw,100px) clamp(24px,5vw,48px);
  position: relative;
`;

const Grid = styled.div`
  display: grid; grid-template-columns: repeat(3,1fr); gap: 24px;
  max-width: 1000px; margin: 0 auto;
  @media (max-width: 900px) { grid-template-columns: 1fr 1fr; }
  @media (max-width: 560px) { grid-template-columns: 1fr; }
`;

const Card = styled.div<{ $visible: boolean; $delay: number }>`
  background: var(--card-bg); backdrop-filter: blur(18px);
  border: 1px solid var(--border-color); border-radius: 18px; padding: 28px 24px;
  opacity: ${p => p.$visible ? 1 : 0};
  transform: ${p => p.$visible ? 'translateY(0)' : 'translateY(24px)'};
  transition: opacity 0.6s ease ${p => p.$delay}ms, transform 0.6s ease ${p => p.$delay}ms;
  position: relative; overflow: hidden;
  &::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 1px;
    background: linear-gradient(90deg, transparent, rgba(var(--primary-rgb),0.45), transparent);
  }
  &:hover { border-color: rgba(var(--primary-rgb),0.32); transform: translateY(-4px); }
`;

const Icon = styled.div`
  width: 48px; height: 48px; border-radius: 14px; font-size: 22px;
  background: rgba(var(--primary-rgb),0.08); border: 1px solid rgba(var(--primary-rgb),0.15);
  display: flex; align-items: center; justify-content: center; margin-bottom: 18px;
`;

const FEATURES = [
  { icon: '🚀', title: 'Fast Setup',    desc: 'Get running in minutes with zero config.' },
  { icon: '🔒', title: 'Secure',        desc: 'Enterprise-grade security out of the box.' },
  { icon: '📊', title: 'Analytics',     desc: 'Real-time dashboards for every metric.' },
  { icon: '🌍', title: 'Global CDN',    desc: 'Sub-100ms latency worldwide.' },
  { icon: '🤝', title: 'Integrations',  desc: 'Connects with 200+ tools you already use.' },
  { icon: '♾️', title: 'Scalable',      desc: 'Grows from startup to enterprise effortlessly.' },
];

export const Features: React.FC = () => {
  const { ref, isVisible } = useScrollAnimation(0.1);
  return (
    <Section aria-label="Features">
      {/* SectionTag + SectionTitle + SectionSub from design-system.md */}
      <Grid ref={ref}>
        {FEATURES.map((f, i) => (
          <Card key={f.title} $visible={isVisible} $delay={i * 80}>
            <Icon>{f.icon}</Icon>
            <h3 style={{ fontFamily: 'var(--font-display)', fontSize: '17px', color: 'var(--text-primary)', marginBottom: '10px' }}>{f.title}</h3>
            <p style={{ fontFamily: 'var(--font-body)', fontSize: '13px', lineHeight: '1.75', color: 'var(--text-muted)' }}>{f.desc}</p>
          </Card>
        ))}
      </Grid>
    </Section>
  );
};
```

---

## Stats with Count-Up

```tsx
import React, { useEffect, useState } from 'react';
import styled from 'styled-components';
import { useScrollAnimation } from '../../hooks/useScrollAnimation';
import { statReveal } from '../../styles/animations';

const useCountUp = (end: number, start: boolean) => {
  const [count, setCount] = useState(0);
  useEffect(() => {
    if (!start) return;
    let startTime: number | null = null; let raf: number;
    const animate = (ts: number) => {
      if (!startTime) startTime = ts;
      const p = Math.min((ts - startTime) / 2000, 1);
      setCount(Math.floor((1 - Math.pow(1 - p, 4)) * end));
      if (p < 1) raf = requestAnimationFrame(animate);
    };
    raf = requestAnimationFrame(animate);
    return () => cancelAnimationFrame(raf);
  }, [end, start]);
  return count;
};

const Item = styled.div<{ $delay: string }>`
  text-align: center;
  animation: ${statReveal} 0.6s ease ${p => p.$delay} forwards; opacity: 0;
`;

const Value = styled.p`
  font-family: var(--font-display); font-size: 34px; font-weight: 700; margin-bottom: 5px;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
`;

const Label = styled.p`
  font-family: var(--font-ui); font-size: 11px; text-transform: uppercase;
  letter-spacing: 0.1em; color: var(--text-muted);
`;

const Stat: React.FC<{ icon: string; end: number; suffix: string; label: string; delay: string }> = ({
  icon, end, suffix, label, delay,
}) => {
  const { ref, isVisible } = useScrollAnimation();
  const count = useCountUp(end, isVisible);
  return (
    <Item ref={ref} $delay={delay}>
      <div style={{ fontSize: '22px', marginBottom: '12px' }}>{icon}</div>
      <Value>{count}{suffix}</Value>
      <Label>{label}</Label>
    </Item>
  );
};

export const Stats: React.FC = () => (
  <section style={{ padding: '56px 48px', maxWidth: '1000px', margin: '0 auto' }}>
    <div style={{ display: 'grid', gridTemplateColumns: 'repeat(4,1fr)', gap: '28px' }}>
      <Stat icon="📈" end={50000}  suffix="+"  label="Users"        delay="0s"   />
      <Stat icon="⭐" end={4.9}    suffix="/5" label="Rating"       delay="0.1s" />
      <Stat icon="🚀" end={99}     suffix="%"  label="Uptime"       delay="0.2s" />
      <Stat icon="🌍" end={120}    suffix="+"  label="Countries"    delay="0.3s" />
    </div>
  </section>
);
```

---

## Testimonials

```tsx
import React from 'react';
import styled from 'styled-components';

const Card = styled.div`
  background: var(--card-bg); backdrop-filter: blur(18px);
  border: 1px solid var(--border-color); border-radius: 18px; padding: 28px 24px;
  position: relative; overflow: hidden;
  &::before {
    content: ''; position: absolute; top: 0; left: 0; right: 0; height: 1px;
    background: linear-gradient(90deg, transparent, rgba(var(--primary-rgb),0.4), transparent);
  }
`;

const Quote = styled.p`
  font-family: var(--font-body); font-size: 13.5px; line-height: 1.8;
  color: var(--text-secondary); font-style: italic; margin-bottom: 22px;
  padding-left: 14px; border-left: 2px solid rgba(var(--primary-rgb),0.3);
`;

const Avatar = styled.div`
  width: 40px; height: 40px; border-radius: 50%; flex-shrink: 0;
  background: linear-gradient(135deg, var(--primary-color), var(--secondary-color));
  display: flex; align-items: center; justify-content: center;
  font-family: var(--font-display); font-weight: 700; font-size: 14px; color: var(--bg-primary);
`;

const TESTIMONIALS = [
  { quote: 'This product changed how we work.', name: 'Jane D.', role: 'CTO', init: 'JD' },
  { quote: 'Best investment we made this year.', name: 'Mark R.', role: 'Founder', init: 'MR' },
  { quote: 'Setup was painless. Results were instant.', name: 'Priya S.', role: 'Engineer', init: 'PS' },
  { quote: 'The team loved it from day one.', name: 'Carlos M.', role: 'PM', init: 'CM' },
  { quote: 'Incredible support and great DX.', name: 'Aisha N.', role: 'Developer', init: 'AN' },
  { quote: 'We scaled 10x without a hitch.', name: 'Tom W.', role: 'COO', init: 'TW' },
];

export const Testimonials: React.FC = () => (
  <section style={{ padding: '80px 48px' }}>
    {/* Header */}
    <div style={{ display: 'grid', gridTemplateColumns: 'repeat(3,1fr)', gap: '24px', maxWidth: '1000px', margin: '0 auto' }}>
      {TESTIMONIALS.map(t => (
        <Card key={t.name}>
          <Quote>"{t.quote}"</Quote>
          <div style={{ display: 'flex', alignItems: 'center', gap: '12px' }}>
            <Avatar>{t.init}</Avatar>
            <div>
              <p style={{ fontFamily: 'var(--font-ui)', fontSize: '13px', fontWeight: 600, color: 'var(--text-primary)' }}>{t.name}</p>
              <p style={{ fontFamily: 'var(--font-ui)', fontSize: '11px', color: 'var(--primary-color)' }}>{t.role}</p>
            </div>
          </div>
        </Card>
      ))}
    </div>
  </section>
);
```

---

## Pricing

```tsx
import React, { useState } from 'react';
import styled from 'styled-components';
import { shimmer } from '../../styles/animations';

const PLANS = [
  {
    name: 'Free', price: { monthly: 0, annual: 0 },
    features: ['Up to 3 projects', 'Basic analytics', 'Community support'],
    cta: 'Get Started', highlight: false,
  },
  {
    name: 'Pro', price: { monthly: 29, annual: 19 },
    features: ['Unlimited projects', 'Advanced analytics', 'Priority support', 'Custom domain'],
    cta: 'Start Free Trial', highlight: true,
  },
  {
    name: 'Enterprise', price: { monthly: 99, annual: 79 },
    features: ['Everything in Pro', 'SSO / SAML', 'SLA', 'Dedicated CSM', 'Audit logs'],
    cta: 'Contact Sales', highlight: false,
  },
];

export const Pricing: React.FC = () => {
  const [annual, setAnnual] = useState(false);
  return (
    <section style={{ padding: '80px 48px' }}>
      {/* Toggle, then cards */}
      <div style={{ display: 'flex', justifyContent: 'center', marginBottom: '48px' }}>
        <button onClick={() => setAnnual(false)}>Monthly</button>
        <button onClick={() => setAnnual(true)}>Annual (save 35%)</button>
      </div>
      <div style={{ display: 'grid', gridTemplateColumns: 'repeat(3,1fr)', gap: '24px', maxWidth: '900px', margin: '0 auto' }}>
        {PLANS.map(plan => (
          <div key={plan.name} style={{
            background: 'var(--card-bg)',
            border: `1px solid ${plan.highlight ? 'rgba(var(--primary-rgb),0.5)' : 'var(--border-color)'}`,
            borderRadius: '18px', padding: '32px 24px',
          }}>
            <h3 style={{ fontFamily: 'var(--font-display)', color: 'var(--text-primary)' }}>{plan.name}</h3>
            <p style={{ fontFamily: 'var(--font-display)', fontSize: '42px', color: 'var(--text-primary)', margin: '16px 0' }}>
              ${annual ? plan.price.annual : plan.price.monthly}
              <span style={{ fontSize: '16px', color: 'var(--text-muted)' }}>/mo</span>
            </p>
            {plan.features.map(f => (
              <p key={f} style={{ fontFamily: 'var(--font-body)', fontSize: '13px', color: 'var(--text-secondary)', marginBottom: '8px' }}>✓ {f}</p>
            ))}
          </div>
        ))}
      </div>
    </section>
  );
};
```

---

## CTA / Quote Section

```tsx
import React from 'react';
import styled from 'styled-components';
import { shimmer } from '../../styles/animations';

const Section = styled.section`
  padding: 80px 40px; text-align: center; max-width: 800px; margin: 0 auto;
`;

const Deco = styled.div`
  font-size: 26px; color: rgba(var(--primary-rgb),0.35); margin-bottom: 28px;
  text-shadow: 0 0 24px rgba(var(--primary-rgb),0.3);
`;

const Quote = styled.blockquote`
  font-family: var(--font-display); font-size: clamp(22px, 3.2vw, 36px);
  font-style: italic; font-weight: 400;
  color: var(--text-secondary); line-height: 1.62; margin-bottom: 22px;
`;

const Attr = styled.cite`
  font-family: var(--font-body); font-size: 13px;
  color: rgba(var(--primary-rgb),0.62); font-style: italic; display: block; margin-bottom: 48px;
`;

export const CTA: React.FC = () => (
  <Section>
    <Deco>✦</Deco>
    <Quote>"A great quote that reflects your brand voice."</Quote>
    <Attr>— Attribution</Attr>
    <div style={{ display: 'flex', gap: '16px', justifyContent: 'center', flexWrap: 'wrap' }}>
      {/* ShinyBtn + GlassBtn */}
    </div>
  </Section>
);
```

---

## Footer

```tsx
import React from 'react';
import styled from 'styled-components';

const FooterEl = styled.footer`
  border-top: 1px solid var(--border-color);
  padding: 64px 64px 32px;
  background: rgba(var(--bg-rgb, 2,1,8),0.7);
  @media (max-width: 768px) { padding: 48px 24px 28px; }
`;

const LINKS = {
  Product:  ['Features', 'Pricing', 'Changelog', 'Docs'],
  Company:  ['About', 'Blog', 'Careers', 'Contact'],
  Legal:    ['Privacy', 'Terms', 'Security'],
};

export const Footer: React.FC = () => (
  <FooterEl>
    <div style={{ display: 'flex', justifyContent: 'space-between', flexWrap: 'wrap', gap: '40px', marginBottom: '48px' }}>
      {/* Brand column */}
      <div style={{ maxWidth: '280px' }}>
        <p style={{ fontFamily: 'var(--font-display)', fontSize: '15px', fontWeight: 600, color: 'var(--text-primary)', marginBottom: '12px' }}>
          YourBrand
        </p>
        <p style={{ fontFamily: 'var(--font-body)', fontSize: '13px', color: 'var(--text-muted)', lineHeight: '1.75' }}>
          Your tagline or mission statement. One or two lines about who you are.
        </p>
      </div>

      {/* Link columns */}
      <div style={{ display: 'flex', gap: '48px', flexWrap: 'wrap' }}>
        {Object.entries(LINKS).map(([cat, links]) => (
          <div key={cat} style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>
            <p style={{ fontFamily: 'var(--font-ui)', fontSize: '10px', fontWeight: 700, letterSpacing: '0.14em', textTransform: 'uppercase', color: 'rgba(var(--primary-rgb),0.56)', marginBottom: '4px' }}>{cat}</p>
            {links.map(l => (
              <a key={l} href="#" style={{ fontFamily: 'var(--font-ui)', fontSize: '13px', color: 'var(--text-muted)', textDecoration: 'none' }}>{l}</a>
            ))}
          </div>
        ))}
      </div>
    </div>

    <div style={{ borderTop: '1px solid var(--border-color)', paddingTop: '20px', textAlign: 'center' }}>
      <p style={{ fontFamily: 'var(--font-ui)', fontSize: '12px', color: 'var(--text-muted)' }}>
        © {new Date().getFullYear()} YourBrand. All rights reserved.
      </p>
    </div>
  </FooterEl>
);
```

---

## Shared Hooks

### `src/hooks/useDarkMode.ts`

```ts
import { useState, useEffect } from 'react';

export const useDarkMode = (defaultDark = true) => {
  const [darkMode, setDarkMode] = useState(defaultDark);
  useEffect(() => {
    const mq = window.matchMedia('(prefers-color-scheme: dark)');
    setDarkMode(mq.matches);
    const h = (e: MediaQueryListEvent) => setDarkMode(e.matches);
    mq.addEventListener('change', h);
    return () => mq.removeEventListener('change', h);
  }, []);
  return { darkMode, setDarkMode };
};
```

### `src/hooks/useScrollAnimation.ts`

See `references/architecture.md § useScrollAnimation`.

---

## TypeScript Gotchas

```tsx
// ✅ Correct transient prop syntax (single angle bracket)
const Box = styled.div<{ $active: boolean }>`
  color: ${p => p.$active ? 'red' : 'blue'};
`;

// ❌ Wrong (double bracket — TS parse error)
const Box = styled.div<<{ $active: boolean }>``;

// ✅ Typed keyframes interpolation
const MyComp = styled.div<{ $dur: number }>`
  animation: ${myKeyframe} ${p => p.$dur}s ease infinite;
`;

// ✅ Unused imports cause TS6133 errors in strict mode — remove them
// ❌  import { unusedExport } from '../../styles/animations';
```