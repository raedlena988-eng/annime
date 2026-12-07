<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Anime Addicts — Curated Anime Collectibles</title>
<meta name="description" content="Anime Addicts is a curated shop for anime figures, apparel, accessories and wall art. Authentic pieces, chosen by hand and shipped worldwide.">
<meta name="theme-color" content="#07070a">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' fill='%2307070a'/%3E%3Ctext x='16' y='23' font-family='Georgia,serif' font-size='19' fill='%23d7b77a' text-anchor='middle'%3EA%3C/text%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;1,300;1,400&family=Jost:wght@300;400;500&display=swap" rel="stylesheet">

<style>
/* ============================================================
   ANIME ADDICTS — design system
   Obsidian black · champagne gold · ivory · faint violet
   ============================================================ */

:root {
  --ink: #07070a;
  --ink-soft: #0b0b10;
  --surface: #121218;
  --surface-2: #17171f;
  --line: rgba(231, 207, 155, 0.16);
  --line-soft: rgba(245, 242, 234, 0.08);
  --gold: #d7b77a;
  --gold-bright: #f0dcb0;
  --gold-deep: #a9833f;
  --ivory: #f5f2ea;
  --muted: #9a97a6;
  --violet: #7c5ce0;

  --serif: "Cormorant Garamond", "Times New Roman", serif;
  --sans: "Jost", "Helvetica Neue", Arial, sans-serif;

  --wrap: 1240px;
  --pad: clamp(18px, 4vw, 44px);
  --section: clamp(64px, 9vw, 130px);
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}

*, *::before, *::after { box-sizing: border-box; }

html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }

body {
  margin: 0;
  background: var(--ink);
  color: var(--ivory);
  font-family: var(--sans);
  font-weight: 300;
  font-size: 16px;
  line-height: 1.65;
  letter-spacing: 0.01em;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

body.no-scroll { overflow: hidden; }
[hidden] { display: none !important; }

img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button { font: inherit; color: inherit; background: none; border: 0; cursor: pointer; }

::selection { background: rgba(215, 183, 122, 0.3); }
:focus-visible { outline: 1px solid var(--gold); outline-offset: 3px; }

/* ---------- typography ---------- */

h1, h2, h3, h4 {
  font-family: var(--serif);
  font-weight: 300;
  line-height: 1.08;
  margin: 0;
  letter-spacing: -0.01em;
}

h1 { font-size: clamp(2.6rem, 7vw, 5.4rem); }
h2 { font-size: clamp(2rem, 4.2vw, 3.4rem); }
h3 { font-size: clamp(1.3rem, 2vw, 1.7rem); }
p { margin: 0; }

.eyebrow {
  font-size: 0.68rem;
  letter-spacing: 0.34em;
  text-transform: uppercase;
  color: var(--gold);
  font-weight: 400;
  display: flex;
  align-items: center;
  gap: 12px;
}

.eyebrow::before {
  content: "";
  width: 34px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--gold));
}

.eyebrow.is-center { justify-content: center; }
.eyebrow.is-center::after {
  content: "";
  width: 34px;
  height: 1px;
  background: linear-gradient(270deg, transparent, var(--gold));
}

.lede {
  color: var(--muted);
  font-size: clamp(0.98rem, 1.2vw, 1.08rem);
  max-width: 56ch;
}

.gold-text {
  background: linear-gradient(100deg, var(--gold-deep), var(--gold-bright) 45%, var(--gold) 75%);
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

/* ---------- layout ---------- */

.wrap {
  width: 100%;
  max-width: var(--wrap);
  margin-inline: auto;
  padding-inline: var(--pad);
}

.section { padding-block: var(--section); }
.section--tight { padding-block: clamp(44px, 6vw, 78px); }

.section-head {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: 24px;
  margin-bottom: clamp(32px, 4vw, 56px);
}

.section-head p { color: var(--muted); max-width: 46ch; }

/* ---------- buttons ---------- */

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 15px 32px;
  font-size: 0.72rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  font-weight: 500;
  color: #17120a;
  background: linear-gradient(100deg, var(--gold-deep), var(--gold) 55%, var(--gold-bright));
  border: 1px solid transparent;
  transition: transform 0.45s var(--ease), box-shadow 0.45s var(--ease), filter 0.35s;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 34px -14px rgba(215, 183, 122, 0.55);
  filter: brightness(1.05);
}

.btn--ghost {
  background: transparent;
  color: var(--ivory);
  border-color: var(--line);
}

.btn--ghost:hover {
  border-color: var(--gold);
  color: var(--gold-bright);
  box-shadow: none;
}

.btn--wide { width: 100%; }
.btn[disabled] { opacity: 0.45; pointer-events: none; }

.link-arrow {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 0.72rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--gold);
  border-bottom: 1px solid transparent;
  padding-bottom: 4px;
  transition: gap 0.4s var(--ease), border-color 0.4s;
}
.link-arrow:hover { gap: 16px; border-color: var(--line); }

/* ---------- header ---------- */

.site-header {
  position: fixed;
  inset: 0 0 auto;
  z-index: 90;
  transition: background 0.45s, border-color 0.45s;
  border-bottom: 1px solid transparent;
}

.site-header.is-stuck {
  background: rgba(7, 7, 10, 0.82);
  backdrop-filter: blur(18px) saturate(1.2);
  border-bottom-color: var(--line-soft);
}

.header-inner {
  max-width: var(--wrap);
  margin-inline: auto;
  padding: 20px var(--pad);
  display: flex;
  align-items: center;
  gap: 22px;
  transition: padding 0.45s var(--ease);
}

.site-header.is-stuck .header-inner { padding-block: 13px; }

.brand {
  font-family: var(--serif);
  font-size: 1.28rem;
  letter-spacing: 0.26em;
  text-transform: uppercase;
  white-space: nowrap;
  display: flex;
  align-items: baseline;
  gap: 0.3em;
  margin-right: auto;
}

.brand b { font-weight: 400; color: var(--ivory); }
.brand span {
  font-weight: 300;
  font-size: 0.72em;
  letter-spacing: 0.34em;
  color: var(--gold);
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 34px;
  font-size: 0.7rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.main-nav a {
  position: relative;
  padding-block: 6px;
  color: rgba(245, 242, 234, 0.78);
  transition: color 0.35s;
}

.main-nav a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 1px;
  background: var(--gold);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.45s var(--ease);
}

.main-nav a:hover { color: var(--gold-bright); }
.main-nav a:hover::after,
.main-nav a[aria-current="page"]::after { transform: scaleX(1); }
.main-nav a[aria-current="page"] { color: var(--gold-bright); }

.header-actions { display: flex; align-items: center; gap: 8px; }

.cart-btn {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 10px 16px;
  border: 1px solid var(--line);
  font-size: 0.68rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  transition: border-color 0.35s, color 0.35s;
}

.cart-btn:hover { border-color: var(--gold); color: var(--gold-bright); }

.cart-count {
  min-width: 20px;
  height: 20px;
  display: inline-grid;
  place-items: center;
  padding-inline: 5px;
  background: var(--gold);
  color: #15100a;
  font-size: 0.66rem;
  font-weight: 600;
  letter-spacing: 0;
  border-radius: 999px;
}
.cart-count[data-empty="true"] { background: rgba(245, 242, 234, 0.14); color: var(--ivory); }

.nav-toggle {
  display: none;
  width: 42px;
  height: 42px;
  border: 1px solid var(--line);
  place-items: center;
}

.nav-toggle span {
  display: block;
  width: 16px;
  height: 1px;
  background: var(--ivory);
  position: relative;
}
.nav-toggle span::before,
.nav-toggle span::after {
  content: "";
  position: absolute;
  left: 0;
  width: 16px;
  height: 1px;
  background: var(--ivory);
}
.nav-toggle span::before { top: -5px; }
.nav-toggle span::after { top: 5px; }

/* ---------- hero ---------- */

.hero {
  position: relative;
  min-height: 100svh;
  display: flex;
  align-items: flex-end;
  padding-block: 150px clamp(52px, 8vw, 96px);
  overflow: hidden;
  isolation: isolate;
}

.hero__bg {
  position: absolute;
  inset: -12%;
  z-index: -2;
  background:
    radial-gradient(58% 52% at 76% 20%, rgba(124, 92, 224, 0.30), transparent 62%),
    radial-gradient(46% 44% at 16% 8%, rgba(215, 183, 122, 0.18), transparent 66%),
    radial-gradient(70% 60% at 50% 108%, rgba(7, 7, 10, 0.96), #07070a 70%),
    linear-gradient(180deg, #0b0b11, #07070a 62%, #07070a);
  animation: drift 26s ease-in-out infinite alternate;
}

@keyframes drift {
  from { transform: scale(1.02) translate3d(0, 0, 0); }
  to { transform: scale(1.08) translate3d(0, -1.4%, 0); }
}

.hero__bg::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(114deg, transparent 41.7%, rgba(215, 183, 122, 0.14) 42%, transparent 42.35%),
    linear-gradient(99deg, transparent 57%, rgba(215, 183, 122, 0.09) 57.25%, transparent 57.7%),
    linear-gradient(126deg, transparent 68%, rgba(215, 183, 122, 0.07) 68.3%, transparent 68.8%),
    linear-gradient(72deg, transparent 78%, rgba(245, 242, 234, 0.05) 78.2%, transparent 78.6%);
}

.hero__bg::after {
  content: "";
  position: absolute;
  inset: 0;
  opacity: 0.05;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='160' height='160'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3'/%3E%3C/filter%3E%3Crect width='160' height='160' filter='url(%23n)'/%3E%3C/svg%3E");
}

.hero__rings { position: absolute; inset: 0; z-index: -1; pointer-events: none; }

.hero__rings::before,
.hero__rings::after {
  content: "";
  position: absolute;
  border: 1px solid rgba(215, 183, 122, 0.16);
  border-radius: 50%;
}

.hero__rings::before {
  width: 74vw;
  height: 74vw;
  max-width: 900px;
  max-height: 900px;
  right: -18vw;
  top: -16vw;
}

.hero__rings::after {
  width: 46vw;
  height: 46vw;
  max-width: 560px;
  max-height: 560px;
  right: -2vw;
  top: 10vw;
  border-color: rgba(245, 242, 234, 0.07);
}

.hero__inner { display: grid; gap: clamp(22px, 3vw, 34px); max-width: 820px; }
.hero h1 { letter-spacing: -0.02em; }

.hero h1 em {
  display: block;
  font-style: italic;
  font-weight: 300;
  color: var(--gold);
}

.hero__actions { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 10px; }

.hero__meta {
  display: flex;
  flex-wrap: wrap;
  gap: clamp(18px, 4vw, 46px);
  margin-top: clamp(20px, 4vw, 40px);
  padding-top: 22px;
  border-top: 1px solid var(--line-soft);
  font-size: 0.68rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.hero__meta span { display: flex; align-items: center; gap: 9px; }
.hero__meta span::before {
  content: "";
  width: 4px;
  height: 4px;
  background: var(--gold);
  transform: rotate(45deg);
}

.scroll-hint {
  position: absolute;
  right: var(--pad);
  bottom: clamp(52px, 8vw, 96px);
  writing-mode: vertical-rl;
  font-size: 0.6rem;
  letter-spacing: 0.36em;
  text-transform: uppercase;
  color: var(--muted);
  display: flex;
  align-items: center;
  gap: 14px;
}

.scroll-hint::after {
  content: "";
  width: 1px;
  height: 52px;
  background: linear-gradient(var(--gold), transparent);
  animation: hintPulse 2.4s ease-in-out infinite;
}

@keyframes hintPulse {
  0%, 100% { opacity: 0.3; transform: scaleY(0.6); transform-origin: top; }
  50% { opacity: 1; transform: scaleY(1); transform-origin: top; }
}

/* ---------- marquee ---------- */

.marquee {
  border-block: 1px solid var(--line);
  background: linear-gradient(180deg, rgba(215, 183, 122, 0.05), transparent);
  overflow: hidden;
  padding-block: 15px;
}

.marquee__track {
  display: flex;
  width: max-content;
  animation: marquee 34s linear infinite;
}

.marquee:hover .marquee__track { animation-play-state: paused; }

.marquee__track span {
  display: inline-flex;
  align-items: center;
  gap: 46px;
  padding-right: 46px;
  font-size: 0.66rem;
  letter-spacing: 0.3em;
  text-transform: uppercase;
  color: rgba(245, 242, 234, 0.6);
  white-space: nowrap;
}

.marquee__track span::after {
  content: "";
  width: 4px;
  height: 4px;
  background: var(--gold);
  transform: rotate(45deg);
}

@keyframes marquee {
  from { transform: translate3d(0, 0, 0); }
  to { transform: translate3d(-50%, 0, 0); }
}

/* ---------- categories ---------- */

.cat-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(210px, 1fr));
  gap: 1px;
  background: var(--line-soft);
  border: 1px solid var(--line-soft);
}

.cat-card {
  position: relative;
  background: var(--ink);
  padding: clamp(24px, 3vw, 34px) clamp(20px, 2.4vw, 28px);
  min-height: 240px;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 30px;
  transition: background 0.5s var(--ease);
  overflow: hidden;
}

.cat-card::before {
  content: "";
  position: absolute;
  inset: auto 0 0 0;
  height: 0;
  background: linear-gradient(180deg, transparent, rgba(215, 183, 122, 0.11));
  transition: height 0.6s var(--ease);
}

.cat-card:hover { background: var(--surface); }
.cat-card:hover::before { height: 100%; }

.cat-card__num {
  font-size: 0.62rem;
  letter-spacing: 0.28em;
  color: var(--gold-deep);
}

.cat-card h3 { position: relative; }
.cat-card p {
  position: relative;
  color: var(--muted);
  font-size: 0.86rem;
  margin-top: 8px;
}

.cat-card__go {
  position: relative;
  font-size: 0.64rem;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--gold);
  display: inline-flex;
  gap: 8px;
  transition: gap 0.4s var(--ease);
}
.cat-card:hover .cat-card__go { gap: 14px; }

/* ---------- product grid ---------- */

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(236px, 1fr));
  gap: clamp(18px, 2.6vw, 32px);
}

.product-card {
  position: relative;
  display: flex;
  flex-direction: column;
  background: var(--surface);
  border: 1px solid var(--line-soft);
  transition: border-color 0.5s var(--ease), transform 0.5s var(--ease);
}

.product-card:hover { border-color: var(--line); transform: translateY(-4px); }

.product-card__media {
  position: relative;
  display: block;
  aspect-ratio: 4 / 5;
  overflow: hidden;
  background: radial-gradient(120% 100% at 50% 0%, #1c1c26, #0c0c12);
}

.product-card__media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.9s var(--ease);
}

.product-card:hover .product-card__media img { transform: scale(1.06); }

.product-card__ph {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  font-family: var(--serif);
  font-size: 2.6rem;
  color: rgba(215, 183, 122, 0.22);
  letter-spacing: 0.1em;
}

.badge {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 2;
  padding: 6px 10px;
  font-size: 0.58rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  background: rgba(7, 7, 10, 0.72);
  border: 1px solid var(--line);
  color: var(--gold-bright);
  backdrop-filter: blur(6px);
}

.badge--sold { color: #ffd9d9; border-color: rgba(255, 120, 120, 0.4); }

.product-card__quick {
  position: absolute;
  left: 12px;
  right: 12px;
  bottom: 12px;
  z-index: 2;
  padding: 12px;
  font-size: 0.62rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  background: rgba(245, 242, 234, 0.94);
  color: #14100a;
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 0.4s var(--ease), transform 0.4s var(--ease), background 0.3s;
}

.product-card:hover .product-card__quick { opacity: 1; transform: translateY(0); }
.product-card__quick:hover { background: var(--gold-bright); }
.product-card__quick[disabled] { opacity: 1; transform: none; background: rgba(245, 242, 234, 0.35); color: #2a2218; }

.product-card__body {
  padding: 16px 16px 20px;
  display: flex;
  flex-direction: column;
  gap: 6px;
  flex: 1;
}

.product-card__cat {
  font-size: 0.58rem;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--gold-deep);
}

.product-card__name {
  font-family: var(--serif);
  font-size: 1.12rem;
  line-height: 1.25;
  color: var(--ivory);
}

.product-card__price {
  margin-top: auto;
  padding-top: 8px;
  display: flex;
  align-items: baseline;
  gap: 10px;
  font-size: 0.9rem;
  color: var(--gold-bright);
}

.product-card__price s { color: var(--muted); font-size: 0.78rem; }

/* ---------- empty state ---------- */

.product-grid > .empty { grid-column: 1 / -1; }

.empty {
  border: 1px solid var(--line);
  background:
    radial-gradient(80% 120% at 50% 0%, rgba(215, 183, 122, 0.07), transparent 65%),
    var(--ink-soft);
  padding: clamp(46px, 8vw, 96px) clamp(22px, 5vw, 60px);
  text-align: center;
  display: grid;
  gap: 18px;
  justify-items: center;
}

.empty__mark {
  font-family: var(--serif);
  font-size: 2.2rem;
  color: var(--gold);
  letter-spacing: 0.2em;
}

.empty h3 { font-size: clamp(1.5rem, 3vw, 2.1rem); }
.empty p { color: var(--muted); max-width: 48ch; }

/* ---------- editorial split ---------- */

.split {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  align-items: center;
  gap: clamp(30px, 6vw, 84px);
}

.split__body { display: grid; gap: 20px; }

.scene {
  position: relative;
  aspect-ratio: 4 / 3.2;
  overflow: hidden;
  border: 1px solid var(--line-soft);
  background: linear-gradient(180deg, #101017, #07070a 72%);
}

.scene__glow {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(58% 44% at 50% 8%, rgba(215, 183, 122, 0.22), transparent 72%),
    radial-gradient(42% 38% at 84% 26%, rgba(124, 92, 224, 0.20), transparent 72%);
}

.scene__pedestal {
  position: absolute;
  bottom: 24%;
  width: 16%;
  height: 31%;
  border-radius: 2px 2px 0 0;
  background: linear-gradient(90deg, #14141b, #262633 42%, #101016);
  box-shadow: 0 18px 40px -14px rgba(215, 183, 122, 0.28);
}

.scene__pedestal::before {
  content: "";
  position: absolute;
  bottom: 100%;
  left: 50%;
  transform: translateX(-50%);
  width: 130%;
  height: 230px;
  background: linear-gradient(180deg, rgba(215, 183, 122, 0.24), rgba(215, 183, 122, 0));
  clip-path: polygon(44% 0, 56% 0, 100% 100%, 0 100%);
  filter: blur(2px);
}

.scene__pedestal:nth-of-type(2) { left: 12%; }
.scene__pedestal:nth-of-type(3) { left: 42%; height: 35%; }
.scene__pedestal:nth-of-type(4) { left: 72%; }

.feature-list { display: grid; margin-top: 6px; padding: 0; }

.feature-list li {
  list-style: none;
  display: grid;
  grid-template-columns: auto 1fr;
  gap: 18px;
  padding-block: 16px;
  border-top: 1px solid var(--line-soft);
  color: var(--muted);
  font-size: 0.92rem;
}

.feature-list li:last-child { border-bottom: 1px solid var(--line-soft); }

.feature-list b {
  font-family: var(--serif);
  font-size: 1.1rem;
  font-weight: 400;
  color: var(--gold);
}

.feature-list strong {
  display: block;
  font-weight: 400;
  color: var(--ivory);
  font-size: 0.95rem;
  margin-bottom: 2px;
  letter-spacing: 0.02em;
}

/* ---------- CTA band ---------- */

.cta-band {
  position: relative;
  overflow: hidden;
  border-block: 1px solid var(--line);
  background:
    radial-gradient(70% 140% at 50% 0%, rgba(124, 92, 224, 0.16), transparent 70%),
    linear-gradient(180deg, var(--surface), var(--ink));
  text-align: center;
  padding-block: clamp(56px, 8vw, 104px);
}

.cta-band h2 { max-width: 22ch; margin-inline: auto; }
.cta-band p { color: var(--muted); max-width: 52ch; margin: 18px auto 0; }
.cta-band .btn { margin-top: 32px; }

/* ---------- footer ---------- */

.site-footer {
  border-top: 1px solid var(--line-soft);
  background: var(--ink-soft);
  padding-block: clamp(48px, 6vw, 78px) 30px;
}

.footer-grid {
  display: grid;
  grid-template-columns: 1.4fr repeat(3, minmax(0, 1fr));
  gap: clamp(28px, 4vw, 54px);
}

.footer-brand { display: grid; gap: 16px; align-content: start; }
.footer-brand .brand { margin: 0; }
.footer-brand p { color: var(--muted); font-size: 0.9rem; max-width: 34ch; }

.footer-col h4 {
  font-family: var(--sans);
  font-size: 0.64rem;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 16px;
}

.footer-col ul { list-style: none; margin: 0; padding: 0; display: grid; gap: 11px; }
.footer-col a { color: var(--muted); font-size: 0.88rem; transition: color 0.3s; }
.footer-col a:hover { color: var(--gold-bright); }

.footer-bottom {
  margin-top: clamp(34px, 5vw, 58px);
  padding-top: 22px;
  border-top: 1px solid var(--line-soft);
  display: flex;
  flex-wrap: wrap;
  gap: 14px;
  justify-content: space-between;
  font-size: 0.72rem;
  letter-spacing: 0.06em;
  color: var(--muted);
}

/* ---------- cart drawer ---------- */

.cart-layer { position: fixed; inset: 0; z-index: 120; pointer-events: none; }

.cart-scrim {
  position: absolute;
  inset: 0;
  background: rgba(4, 4, 7, 0.72);
  backdrop-filter: blur(4px);
  opacity: 0;
  transition: opacity 0.45s;
}

.cart-drawer {
  position: absolute;
  inset: 0 0 0 auto;
  width: min(430px, 100%);
  background: var(--ink-soft);
  border-left: 1px solid var(--line);
  display: flex;
  flex-direction: column;
  transform: translateX(100%);
  transition: transform 0.55s var(--ease);
  box-shadow: -30px 0 80px -40px rgba(0, 0, 0, 0.9);
}

.cart-layer.is-open { pointer-events: auto; }
.cart-layer.is-open .cart-scrim { opacity: 1; }
.cart-layer.is-open .cart-drawer { transform: translateX(0); }

.cart-head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 22px 18px;
  border-bottom: 1px solid var(--line-soft);
}

.cart-head h3 { font-size: 1.4rem; }

.icon-close {
  width: 36px;
  height: 36px;
  display: grid;
  place-items: center;
  border: 1px solid var(--line);
  color: var(--muted);
  transition: color 0.3s, border-color 0.3s;
}
.icon-close:hover { color: var(--gold-bright); border-color: var(--gold); }

.cart-items { flex: 1; overflow-y: auto; padding: 8px 22px; }

.cart-line {
  display: grid;
  grid-template-columns: 72px 1fr;
  gap: 14px;
  padding-block: 18px;
  border-bottom: 1px solid var(--line-soft);
}

.cart-line__media {
  aspect-ratio: 4 / 5;
  background: var(--surface-2);
  overflow: hidden;
  border: 1px solid var(--line-soft);
  display: grid;
  place-items: center;
  font-family: var(--serif);
  color: rgba(215, 183, 122, 0.4);
}

.cart-line__media img { width: 100%; height: 100%; object-fit: cover; }
.cart-line__body { display: grid; gap: 10px; align-content: start; }
.cart-line__name { font-family: var(--serif); font-size: 1.02rem; line-height: 1.25; }
.cart-line__meta { font-size: 0.72rem; color: var(--muted); }

.qty {
  display: inline-flex;
  align-items: center;
  border: 1px solid var(--line-soft);
  width: fit-content;
}

.qty button {
  width: 28px;
  height: 28px;
  display: grid;
  place-items: center;
  color: var(--muted);
  transition: color 0.25s, background 0.25s;
}
.qty button:hover { color: var(--ivory); background: rgba(255, 255, 255, 0.05); }
.qty span { min-width: 30px; text-align: center; font-size: 0.82rem; }

.cart-line__foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}

.cart-line__price { font-size: 0.86rem; color: var(--gold-bright); }

.cart-remove {
  font-size: 0.62rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--muted);
  border-bottom: 1px solid transparent;
  justify-self: start;
}
.cart-remove:hover { color: #ff9c9c; border-color: rgba(255, 156, 156, 0.4); }

.cart-foot {
  padding: 18px 22px 24px;
  border-top: 1px solid var(--line);
  display: grid;
  gap: 14px;
  background: linear-gradient(180deg, transparent, rgba(215, 183, 122, 0.04));
}

.cart-foot:empty { display: none; }

.cart-total {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  font-size: 0.72rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.cart-total strong {
  font-family: var(--serif);
  font-size: 1.5rem;
  letter-spacing: 0;
  color: var(--ivory);
  font-weight: 400;
}

.cart-note { font-size: 0.72rem; color: var(--muted); line-height: 1.5; }

.cart-empty {
  display: grid;
  gap: 14px;
  place-items: center;
  text-align: center;
  padding: 60px 20px;
  color: var(--muted);
}

.cart-empty .empty__mark { font-size: 1.6rem; }

/* ---------- toast ---------- */

.toast {
  position: fixed;
  left: 50%;
  bottom: 28px;
  z-index: 200;
  transform: translate(-50%, 130%);
  background: rgba(18, 18, 26, 0.96);
  border: 1px solid var(--line);
  color: var(--ivory);
  padding: 13px 22px;
  font-size: 0.78rem;
  letter-spacing: 0.06em;
  transition: transform 0.5s var(--ease);
  max-width: calc(100% - 32px);
  text-align: center;
  backdrop-filter: blur(10px);
}

.toast.is-on { transform: translate(-50%, 0); }

/* ---------- page header ---------- */

.page-head {
  padding-top: clamp(120px, 16vw, 190px);
  padding-bottom: clamp(28px, 5vw, 54px);
  border-bottom: 1px solid var(--line-soft);
  background:
    radial-gradient(60% 120% at 80% 0%, rgba(124, 92, 224, 0.14), transparent 65%),
    var(--ink);
}

.page-head h1 { font-size: clamp(2.3rem, 5.4vw, 4rem); margin-top: 14px; }
.page-head p { color: var(--muted); margin-top: 14px; max-width: 58ch; }

.crumbs {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  font-size: 0.64rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--muted);
  margin-top: 22px;
}
.crumbs a:hover { color: var(--gold); }
.crumbs span { color: rgba(245, 242, 234, 0.3); }

/* ---------- shop toolbar ---------- */

.toolbar {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
  padding-block: 26px;
  border-bottom: 1px solid var(--line-soft);
  margin-bottom: clamp(28px, 4vw, 44px);
}

.filters { display: flex; flex-wrap: wrap; gap: 8px; }

.chip {
  padding: 9px 17px;
  font-size: 0.64rem;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  border: 1px solid var(--line-soft);
  color: var(--muted);
  transition: color 0.3s, border-color 0.3s, background 0.3s;
}
.chip:hover { color: var(--ivory); border-color: var(--line); }
.chip.is-active { color: #16110a; background: var(--gold); border-color: var(--gold); }

.toolbar__right { display: flex; align-items: center; gap: 16px; }
.count { font-size: 0.68rem; letter-spacing: 0.16em; text-transform: uppercase; color: var(--muted); }

.select {
  appearance: none;
  background: transparent;
  border: 1px solid var(--line-soft);
  color: var(--ivory);
  padding: 9px 34px 9px 14px;
  font: inherit;
  font-size: 0.66rem;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  background-image: linear-gradient(45deg, transparent 50%, var(--gold) 50%), linear-gradient(135deg, var(--gold) 50%, transparent 50%);
  background-position: calc(100% - 16px) 52%, calc(100% - 11px) 52%;
  background-size: 5px 5px;
  background-repeat: no-repeat;
  cursor: pointer;
}
.select option { background: var(--surface); color: var(--ivory); }

/* ---------- product detail ---------- */

.pdp {
  display: grid;
  grid-template-columns: 1.05fr 1fr;
  gap: clamp(28px, 5vw, 70px);
  align-items: start;
  padding-block: clamp(30px, 5vw, 60px) var(--section);
}

.pdp > .empty { grid-column: 1 / -1; }

.pdp__gallery { display: grid; gap: 12px; position: sticky; top: 96px; }

.pdp__main {
  position: relative;
  aspect-ratio: 4 / 5;
  overflow: hidden;
  border: 1px solid var(--line-soft);
  background: radial-gradient(120% 100% at 50% 0%, #1b1b25, #0b0b11);
  display: grid;
  place-items: center;
}

.pdp__main img { width: 100%; height: 100%; object-fit: cover; }

.pdp__thumbs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }

.pdp__thumbs button {
  aspect-ratio: 1;
  overflow: hidden;
  border: 1px solid var(--line-soft);
  opacity: 0.55;
  transition: opacity 0.3s, border-color 0.3s;
}
.pdp__thumbs button:hover,
.pdp__thumbs button.is-active { opacity: 1; border-color: var(--gold); }

.pdp__thumbs img { width: 100%; height: 100%; object-fit: cover; }

.pdp__info { display: grid; gap: 18px; }
.pdp__info h1 { font-size: clamp(2rem, 3.6vw, 3rem); }

.pdp__price {
  display: flex;
  align-items: baseline;
  gap: 14px;
  font-family: var(--serif);
  font-size: 1.9rem;
  color: var(--gold-bright);
}
.pdp__price s { font-family: var(--sans); font-size: 0.95rem; color: var(--muted); }

.pdp__desc { color: var(--muted); }

.spec { display: grid; margin: 4px 0 6px; }
.spec div {
  display: grid;
  grid-template-columns: 130px 1fr;
  gap: 14px;
  padding-block: 12px;
  border-top: 1px solid var(--line-soft);
  font-size: 0.86rem;
}
.spec div:last-child { border-bottom: 1px solid var(--line-soft); }
.spec dt { color: var(--gold-deep); font-size: 0.62rem; letter-spacing: 0.2em; text-transform: uppercase; padding-top: 4px; }
.spec dd { margin: 0; color: rgba(245, 242, 234, 0.82); }

.buy-row { display: flex; flex-wrap: wrap; gap: 14px; align-items: stretch; }
.buy-row .qty { border-color: var(--line); }
.buy-row .qty button { width: 42px; height: 50px; }
.buy-row .qty span { min-width: 40px; }
.buy-row .btn { flex: 1; min-width: 200px; }

.assure { display: grid; gap: 10px; padding-top: 6px; font-size: 0.8rem; color: var(--muted); }
.assure span { display: flex; gap: 10px; align-items: flex-start; }
.assure span::before { content: "—"; color: var(--gold-deep); }

/* ---------- reveal ---------- */

.reveal { opacity: 0; transform: translateY(26px); transition: opacity 0.9s var(--ease), transform 0.9s var(--ease); }
.reveal.is-in { opacity: 1; transform: none; }
.reveal[data-d="1"] { transition-delay: 0.08s; }
.reveal[data-d="2"] { transition-delay: 0.16s; }
.reveal[data-d="3"] { transition-delay: 0.24s; }

/* ============================================================
   VIBRANT LAYER — aurora, falling petals, neon gold
   ============================================================ */

:root {
  --ink: #06060e;
  --ink-soft: #0a0917;
  --surface: #12101f;
  --surface-2: #171327;
  --gold: #f1cf8d;
  --gold-bright: #fff4d6;
  --gold-deep: #c79a4a;
  --magenta: #e14b8b;
  --cyan: #4ad9e6;
  --violet: #8b5cf6;
  --line: rgba(241, 207, 141, 0.24);
}

html { background: #06060e; }
body { background: transparent; }

body::before {
  content: "";
  position: fixed;
  inset: -20%;
  z-index: -1;
  pointer-events: none;
  filter: blur(30px);
  background:
    radial-gradient(34% 30% at 82% 8%, rgba(139, 92, 246, 0.48), transparent 62%),
    radial-gradient(28% 26% at 6% 2%, rgba(225, 75, 139, 0.32), transparent 64%),
    radial-gradient(32% 30% at 94% 72%, rgba(74, 217, 230, 0.20), transparent 68%),
    radial-gradient(42% 34% at 20% 98%, rgba(241, 207, 141, 0.20), transparent 70%);
  animation: auroraDrift 24s ease-in-out infinite alternate;
}

@keyframes auroraDrift {
  0% { transform: translate3d(-2%, -1%, 0) scale(1); }
  50% { transform: translate3d(3%, 2%, 0) scale(1.09); }
  100% { transform: translate3d(-1%, 3%, 0) scale(1.03); }
}

.gold-text {
  background: linear-gradient(100deg, var(--gold-deep), #fff4d6 26%, var(--gold) 50%, #efa9ff 72%, var(--gold-bright));
  background-size: 220% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: goldShimmer 9s linear infinite;
  filter: drop-shadow(0 0 22px rgba(241, 207, 141, 0.25));
}

@keyframes goldShimmer { to { background-position: 220% 0; } }

.brand b { color: #fff8e8; text-shadow: 0 0 26px rgba(241, 207, 141, 0.5); }
.brand span { color: var(--gold); text-shadow: 0 0 18px rgba(139, 92, 246, 0.5); }

.site-header.is-stuck {
  background: linear-gradient(180deg, rgba(6, 6, 14, 0.95), rgba(10, 7, 20, 0.8));
  border-bottom-color: rgba(139, 92, 246, 0.4);
  box-shadow: 0 20px 44px -30px rgba(139, 92, 246, 0.95);
}

.btn {
  position: relative;
  overflow: hidden;
  box-shadow: 0 12px 34px -16px rgba(241, 207, 141, 0.9), inset 0 0 0 1px rgba(255, 255, 255, 0.2);
}

.btn::after {
  content: "";
  position: absolute;
  inset: 0;
  background: linear-gradient(110deg, transparent 18%, rgba(255, 255, 255, 0.6) 50%, transparent 82%);
  transform: translateX(-130%);
  transition: transform 0.95s var(--ease);
}

.btn:hover::after { transform: translateX(130%); }
.btn:hover { box-shadow: 0 18px 46px -14px rgba(241, 207, 141, 1), inset 0 0 0 1px rgba(255, 255, 255, 0.28); }

.btn--ghost { box-shadow: none; backdrop-filter: blur(6px); }
.btn--ghost:hover {
  border-color: rgba(139, 92, 246, 0.8);
  color: #fff;
  background: linear-gradient(100deg, rgba(139, 92, 246, 0.24), rgba(225, 75, 139, 0.18));
  box-shadow: 0 18px 44px -24px rgba(139, 92, 246, 1);
}

/* hero */
.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background: radial-gradient(360px 360px at var(--mx, 60%) var(--my, 42%), rgba(241, 207, 141, 0.16), transparent 70%);
  transition: background 0.18s linear;
}

.hero::after {
  content: "アニメ・アディクト";
  position: absolute;
  right: calc(var(--pad) + 18px);
  top: 26%;
  writing-mode: vertical-rl;
  font-size: 0.74rem;
  letter-spacing: 0.6em;
  color: rgba(241, 207, 141, 0.4);
  text-shadow: 0 0 20px rgba(139, 92, 246, 0.6);
  z-index: 0;
  pointer-events: none;
}

.hero__bg {
  background:
    radial-gradient(54% 48% at 80% 18%, rgba(139, 92, 246, 0.45), transparent 62%),
    radial-gradient(38% 34% at 62% 6%, rgba(225, 75, 139, 0.28), transparent 66%),
    radial-gradient(30% 28% at 24% 2%, rgba(74, 217, 230, 0.18), transparent 68%),
    radial-gradient(46% 44% at 12% 22%, rgba(241, 207, 141, 0.22), transparent 66%),
    radial-gradient(70% 60% at 50% 108%, rgba(6, 6, 14, 0.96), #06060e 72%),
    linear-gradient(180deg, #0d0a19, #080612 58%, #06060e);
}

.hero__rings::before {
  border-color: rgba(241, 207, 141, 0.22);
  box-shadow: 0 0 90px -20px rgba(139, 92, 246, 0.55);
}
.hero__rings::after { border-color: rgba(225, 75, 139, 0.22); }

.hero h1 em {
  font-style: italic;
  font-weight: 300;
  background: linear-gradient(100deg, #ffd9ec 0%, var(--magenta) 26%, var(--violet) 56%, var(--cyan) 82%, var(--gold-bright) 100%);
  background-size: 200% 100%;
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
  animation: heroShine 12s ease-in-out infinite alternate;
  filter: drop-shadow(0 6px 34px rgba(139, 92, 246, 0.45));
}

@keyframes heroShine {
  from { background-position: 0% 0; }
  to { background-position: 100% 0; }
}

.petal {
  position: absolute;
  top: -6%;
  display: block;
  border-radius: 62% 4% 62% 4%;
  background: radial-gradient(circle at 32% 28%, #ffe3f1, var(--magenta) 58%, #b2327f);
  box-shadow: 0 0 12px rgba(225, 75, 139, 0.55);
  z-index: -1;
  pointer-events: none;
  animation-name: petalFall, petalSway;
  animation-timing-function: linear, ease-in-out;
  animation-iteration-count: infinite, infinite;
  animation-direction: normal, alternate;
}

@keyframes petalFall {
  to { transform: translate3d(var(--drift, 40px), 118vh, 0) rotate(620deg); }
}

@keyframes petalSway {
  from { margin-left: -18px; }
  to { margin-left: 24px; }
}

/* marquee */
.marquee {
  border-block-color: rgba(139, 92, 246, 0.35);
  background: linear-gradient(90deg, rgba(225, 75, 139, 0.14), rgba(139, 92, 246, 0.16), rgba(74, 217, 230, 0.12));
}
.marquee__track span { color: rgba(255, 246, 226, 0.85); }
.marquee__track span::after { background: var(--magenta); box-shadow: 0 0 12px var(--magenta); }

/* categories */
.cat-card { background: linear-gradient(180deg, rgba(20, 17, 36, 0.92), rgba(8, 7, 16, 0.96)); }
.cat-card::before {
  background: linear-gradient(180deg, transparent, rgba(139, 92, 246, 0.22) 48%, rgba(225, 75, 139, 0.2));
}
.cat-card:hover {
  box-shadow: inset 0 0 0 1px rgba(241, 207, 141, 0.35), 0 34px 66px -44px rgba(139, 92, 246, 1);
}
.cat-card h3 { text-shadow: 0 0 26px rgba(139, 92, 246, 0.45); }

/* products */
.product-card {
  background: linear-gradient(180deg, rgba(20, 17, 36, 0.88), rgba(8, 7, 16, 0.96));
  transition: border-color 0.5s var(--ease), transform 0.5s var(--ease), box-shadow 0.5s var(--ease);
}
.product-card:hover {
  border-color: rgba(241, 207, 141, 0.55);
  transform: translateY(-6px);
  box-shadow: 0 38px 76px -44px rgba(139, 92, 246, 1), 0 0 0 1px rgba(241, 207, 141, 0.16);
}
.product-card__media { background: radial-gradient(120% 100% at 50% 0%, #221a3d, #0a0814); }

/* scene */
.scene {
  box-shadow: inset 0 0 120px rgba(139, 92, 246, 0.22), 0 44px 96px -60px rgba(225, 75, 139, 0.85);
  border-color: rgba(139, 92, 246, 0.3);
}
.scene__glow {
  background:
    radial-gradient(58% 44% at 50% 8%, rgba(241, 207, 141, 0.3), transparent 70%),
    radial-gradient(44% 40% at 84% 22%, rgba(139, 92, 246, 0.34), transparent 72%),
    radial-gradient(40% 36% at 14% 30%, rgba(225, 75, 139, 0.22), transparent 72%);
}
.scene__pedestal { box-shadow: 0 18px 42px -12px rgba(241, 207, 141, 0.42); }

/* cta band */
.cta-band {
  border-block-color: rgba(139, 92, 246, 0.4);
  background:
    radial-gradient(60% 120% at 18% 0%, rgba(225, 75, 139, 0.22), transparent 70%),
    radial-gradient(70% 140% at 82% 10%, rgba(74, 217, 230, 0.16), transparent 70%),
    radial-gradient(70% 140% at 50% 0%, rgba(139, 92, 246, 0.26), transparent 72%),
    linear-gradient(180deg, #100c20, #06060e);
}

.site-footer {
  background: linear-gradient(180deg, #0a0817, #05050c);
  border-top-color: rgba(139, 92, 246, 0.35);
}

/* ---------- responsive ---------- */

@media (max-width: 980px) {
  .split { grid-template-columns: 1fr; }
  .pdp { grid-template-columns: 1fr; }
  .pdp__gallery { position: static; }
  .footer-grid { grid-template-columns: 1fr 1fr; }
  .footer-brand { grid-column: 1 / -1; }
  .scroll-hint { display: none; }
}

@media (max-width: 820px) {
  .nav-toggle { display: grid; }
  .brand { margin-right: 0; margin-inline: auto; }
  .header-actions { order: 3; }

  .main-nav {
    position: fixed;
    inset: 0;
    flex-direction: column;
    justify-content: center;
    gap: 26px;
    background: rgba(6, 6, 9, 0.97);
    backdrop-filter: blur(20px);
    font-size: 0.95rem;
    letter-spacing: 0.24em;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.4s;
    z-index: 95;
  }
  .main-nav a { font-size: 1rem; }
  .main-nav.is-open { opacity: 1; pointer-events: auto; }
  .nav-toggle { position: relative; z-index: 96; }
  .header-inner { gap: 12px; }
  .hero { min-height: 92svh; }
}

@media (max-width: 560px) {
  .footer-grid { grid-template-columns: 1fr; }
  .product-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
  .product-card__body { padding: 12px 12px 16px; }
  .product-card__name { font-size: 0.98rem; }
  .product-card__quick { display: none; }
  .cat-grid { grid-template-columns: 1fr 1fr; }
  .cat-card { min-height: 190px; padding: 18px; }
  .cat-card h3 { font-size: 1.1rem; }
  .toolbar__right { width: 100%; justify-content: space-between; }
  .spec div { grid-template-columns: 1fr; gap: 4px; }
  .hero__meta { gap: 14px 22px; font-size: 0.6rem; }
}

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  *, *::before, *::after { animation-duration: 0.001ms !important; transition-duration: 0.001ms !important; }
  .reveal { opacity: 1; transform: none; }
}
</style>
</head>
<body>

<!-- ==================== HEADER ==================== -->
<header class="site-header" id="siteHeader">
  <div class="header-inner">
    <button class="nav-toggle" id="navToggle" aria-label="Open menu" aria-expanded="false"><span></span></button>
    <a class="brand" href="#/home"><b>Anime</b><span>Addicts</span></a>
    <nav class="main-nav" id="mainNav" aria-label="Main">
      <a href="#/shop" data-nav="shop">Shop</a>
      <a href="#/home" data-scroll="collections">Collections</a>
      <a href="#/home" data-scroll="about">Our Standard</a>
      <a href="#/home" data-scroll="contact">Contact</a>
    </nav>
    <div class="header-actions">
      <button class="cart-btn" id="openCart" aria-label="Open bag">
        <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.3" aria-hidden="true">
          <path d="M6 8h12l-1.2 12H7.2L6 8Z"/><path d="M9 8V6a3 3 0 0 1 6 0v2"/>
        </svg>
        Bag <span class="cart-count" data-empty="true">0</span>
      </button>
    </div>
  </div>
</header>

<main>
  <!-- ==================== HOME ==================== -->
  <div id="view-home">
    <section class="hero">
      <div class="hero__bg" aria-hidden="true"></div>
      <div class="hero__rings" aria-hidden="true"></div>

      <div class="wrap hero__inner">
        <span class="eyebrow reveal">The Collector's Atelier</span>
        <h1 class="reveal" data-d="1">Anime Addicts <em>for the devoted.</em></h1>
        <p class="lede reveal" data-d="2">
          A small, deliberately chosen collection of figures, apparel and objects —
          sourced from Asia, checked one by one, and shipped to collectors worldwide.
        </p>
        <div class="hero__actions reveal" data-d="3">
          <a class="btn" href="#/shop">Enter the shop</a>
          <a class="btn btn--ghost" href="#/home" data-scroll="collections">Explore collections</a>
        </div>
        <div class="hero__meta reveal" data-d="3">
          <span>Authentic imports</span>
          <span>Worldwide tracked shipping</span>
          <span>New drops weekly</span>
        </div>
      </div>

      <span class="scroll-hint" aria-hidden="true">Scroll</span>
    </section>

    <div class="marquee" aria-hidden="true">
      <div class="marquee__track">
        <span>Authentic imports only</span>
        <span>Worldwide tracked shipping</span>
        <span>Collector-grade packaging</span>
        <span>New drops every week</span>
        <span>Authentic imports only</span>
        <span>Worldwide tracked shipping</span>
        <span>Collector-grade packaging</span>
        <span>New drops every week</span>
      </div>
    </div>

    <section class="section" id="collections">
      <div class="wrap">
        <div class="section-head reveal">
          <div>
            <span class="eyebrow">Collections</span>
            <h2 style="margin-top:16px">Four ways to <span class="gold-text">collect.</span></h2>
          </div>
          <p>No bulk stock and no random filler. Every piece earns its place on the shelf before it makes it into the shop.</p>
        </div>
        <div class="cat-grid" id="catGrid"></div>
      </div>
    </section>

    <section class="section section--tight">
      <div class="wrap">
        <div class="section-head reveal">
          <div>
            <span class="eyebrow">The shop</span>
            <h2 style="margin-top:16px">Latest pieces</h2>
          </div>
          <a class="link-arrow" href="#/shop">View all pieces <span aria-hidden="true">→</span></a>
        </div>
        <div class="product-grid" id="homeProducts"></div>
      </div>
    </section>

    <section class="section" id="about">
      <div class="wrap split">
        <div class="reveal">
          <div class="scene" role="img" aria-label="A dark collector gallery with three gold-lit stone pedestals">
            <div class="scene__glow"></div>
            <div class="scene__pedestal"></div>
            <div class="scene__pedestal"></div>
            <div class="scene__pedestal"></div>
          </div>
        </div>
        <div class="split__body reveal" data-d="1">
          <span class="eyebrow">Our standard</span>
          <h2>Bought from the source.<br><span class="gold-text">Chosen by hand.</span></h2>
          <p class="lede">
            Anime Addicts started the way most collections do — with one piece you cannot stop
            looking at. We keep the shop small on purpose: fewer pieces, better pieces,
            and a real person answering your messages.
          </p>
          <ul class="feature-list">
            <li><b>01</b><div><strong>Sourced with care</strong>Figures and goods picked from trusted suppliers, never drop-shipped blind.</div></li>
            <li><b>02</b><div><strong>Checked before shipping</strong>Every order is inspected, photographed and packed for safe transit.</div></li>
            <li><b>03</b><div><strong>Tracked worldwide</strong>Shipping is quoted in your DM so you always know the final price.</div></li>
            <li><b>04</b><div><strong>One collector to another</strong>Questions about a piece? You are talking to the person who chose it.</div></li>
          </ul>
        </div>
      </div>
    </section>

    <section class="cta-band" id="contact">
      <div class="wrap">
        <span class="eyebrow is-center">Weekly drops</span>
        <h2 style="margin-top:18px">The next drop lands <span class="gold-text">on Instagram.</span></h2>
        <p>New pieces are announced first in our stories and DMs — figures sell out fast. Follow the store, or message us for a specific character you are hunting.</p>
        <a class="btn" data-ig data-ig-handle href="#">Follow the drops</a>
      </div>
    </section>
  </div>

  <!-- ==================== SHOP ==================== -->
  <div id="view-shop">
    <section class="page-head">
      <div class="wrap">
        <span class="eyebrow">The shop</span>
        <h1>All pieces</h1>
        <p>The full collection — figures, apparel, accessories and art. Each piece is available in limited numbers, so the list changes often.</p>
        <div class="crumbs"><a href="#/home">Home</a><span>/</span><span>Shop</span></div>
      </div>
    </section>

    <section class="section" style="padding-top:clamp(20px,3vw,34px)">
      <div class="wrap">
        <div class="toolbar">
          <div class="filters" id="filterRow"></div>
          <div class="toolbar__right">
            <span class="count" id="resultCount">0 pieces</span>
            <select class="select" id="sortSelect" aria-label="Sort pieces">
              <option value="featured">Featured</option>
              <option value="price-asc">Price: low to high</option>
              <option value="price-desc">Price: high to low</option>
              <option value="name">Name: A–Z</option>
            </select>
          </div>
        </div>
        <div class="product-grid" id="shopGrid"></div>
      </div>
    </section>
  </div>

  <!-- ==================== PRODUCT ==================== -->
  <div id="view-product">
    <div class="wrap" style="padding-top:clamp(100px,14vw,160px)">
      <div class="crumbs">
        <a href="#/home">Home</a><span>/</span>
        <a href="#/shop">Shop</a><span>/</span>
        <span id="pdpCrumb">Piece</span>
      </div>
    </div>

    <div class="wrap">
      <div class="pdp" id="pdp"></div>
    </div>

    <section class="section section--tight" id="related">
      <div class="wrap">
        <div class="section-head">
          <div>
            <span class="eyebrow">You may also like</span>
            <h2 style="margin-top:16px">More from the collection</h2>
          </div>
        </div>
        <div class="product-grid" id="relatedGrid"></div>
      </div>
    </section>
  </div>
</main>

<!-- ==================== FOOTER ==================== -->
<footer class="site-footer">
  <div class="wrap">
    <div class="footer-grid">
      <div class="footer-brand">
        <a class="brand" href="#/home"><b>Anime</b><span>Addicts</span></a>
        <p id="footerTagline">Curated anime collectibles for the devoted. Hand-picked pieces, imported and shipped worldwide.</p>
        <a class="link-arrow" data-ig data-ig-handle href="#">Follow us</a>
      </div>
      <div class="footer-col">
        <h4>Shop</h4>
        <ul id="footerCats"><li><a href="#/shop">All pieces</a></li></ul>
      </div>
      <div class="footer-col">
        <h4>Support</h4>
        <ul>
          <li><a href="#/home" data-scroll="about">Shipping &amp; returns</a></li>
          <li><a href="#/home" data-scroll="about">How we source</a></li>
          <li><a href="#/home" data-scroll="contact">Contact us</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Follow</h4>
        <ul>
          <li><a data-ig data-ig-handle href="#">Instagram</a></li>
          <li><a data-ig href="#">Message the shop</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span id="footerCopy">© Anime Addicts. All rights reserved.</span>
      <span>Every order is confirmed personally on Instagram.</span>
    </div>
  </div>
</footer>

<!-- ==================== CART ==================== -->
<div class="cart-layer" id="cartLayer" aria-hidden="true">
  <div class="cart-scrim" data-close-cart></div>
  <aside class="cart-drawer" role="dialog" aria-modal="true" aria-label="Your bag">
    <div class="cart-head">
      <h3>Your bag</h3>
      <button class="icon-close" data-close-cart aria-label="Close bag">✕</button>
    </div>
    <div class="cart-items" id="cartItems"></div>
    <div class="cart-foot" id="cartFoot"></div>
  </aside>
</div>

<script>
/* ============================================================
   ANIME ADDICTS — everything in one file
   ------------------------------------------------------------
   ① STORE    → store name, Instagram handle, currency.
   ② PRODUCTS → add one block per product (example below).

   Product fields:
     id          unique slug, no spaces      e.g. "gojo-figure-01"
     name        product title
     category    an id from categories below
     price       number only                 e.g. 89  or 89.5
     compareAt   optional "was" price (number)
     image       photo link: a file you upload to the repo
                 (e.g. "img/gojo.jpg") or any https image link
     images      optional extra photos (array)
     badge       optional label: "New" / "Limited" / "Last piece"
     soldOut     true to show Sold out
     description short paragraph for the product page
     details     optional spec rows: { "Scale": "1/6", ... }
   ============================================================ */

const STORE = {
  name: "Anime Addicts",
  tagline: "Curated anime collectibles for the devoted.",
  instagram: "anime_addictsss",        /* the store account — WITHOUT the @ */
  currencySymbol: "$",
  categories: [
    { id: "figures", name: "Figures", note: "Scale statues & limited pieces" },
    { id: "apparel", name: "Apparel", note: "Heavyweight tees & hoodies" },
    { id: "accessories", name: "Accessories", note: "Bags, charms & keychains" },
    { id: "art", name: "Wall Art", note: "Prints & framed artwork" }
  ]
};

const PRODUCTS = [
  /*
  {
    id: "satoru-gojo-01",
    name: "Satoru Gojo — Unlimited Void",
    category: "figures",
    price: 89,
    compareAt: 110,
    image: "img/gojo.jpg",
    images: ["img/gojo-2.jpg"],
    badge: "Limited",
    soldOut: false,
    description: "Hand-finished 1/6 scale figure with a custom base. Ships in collector-grade packaging.",
    details: { Scale: "1/6", Height: "28 cm", Material: "PVC / ABS", Origin: "Authentic import" }
  },
  */
];

(function () {
  "use strict";

  /* ---------- helpers ---------- */
  const $ = (s, r) => (r || document).querySelector(s);
  const $$ = (s, r) => Array.from((r || document).querySelectorAll(s));
  const esc = (v) => String(v == null ? "" : v).replace(/[&<>"']/g, (c) =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const money = (n) => STORE.currencySymbol +
    (Number(n) || 0).toLocaleString("en-US", { minimumFractionDigits: 0, maximumFractionDigits: 2 });
  const catLabel = (id) => {
    const hit = STORE.categories.find((c) => c.id === id);
    return hit ? hit.name : String(id || "");
  };
  const findProduct = (id) => PRODUCTS.find((p) => p && String(p.id) === String(id));
  const initial = (name) => esc(String(name || "?").trim().charAt(0).toUpperCase());

  const IG = String(STORE.instagram || "anime_addictsss").replace(/^@/, "");
  const IG_DM = "https://ig.me/m/" + IG;
  const CART_KEY = "animeaddicts_cart";

  /* ---------- storefront chrome ---------- */
  $$("[data-ig]").forEach((el) => {
    el.href = IG_DM;
    el.target = "_blank";
    el.rel = "noopener";
    if (el.hasAttribute("data-ig-handle")) el.textContent = "@" + IG;
  });
  $("#footerCats").innerHTML = '<li><a href="#/shop">All pieces</a></li>' +
    STORE.categories.map((c) =>
      `<li><a href="#/shop?category=${encodeURIComponent(c.id)}">${esc(c.name)}</a></li>`).join("");
  $("#footerCopy").textContent = "© " + new Date().getFullYear() + " " + STORE.name + ". All rights reserved.";

  /* ---------- cart ---------- */
  let cart = loadCart();

  function loadCart() {
    try {
      const raw = JSON.parse(localStorage.getItem(CART_KEY) || "[]");
      return Array.isArray(raw)
        ? raw.map((l) => ({ id: String(l && l.id), qty: Math.max(1, parseInt(l && l.qty, 10) || 1) }))
             .filter((l) => findProduct(l.id))
        : [];
    } catch (e) { return []; }
  }

  function saveCart() {
    try { localStorage.setItem(CART_KEY, JSON.stringify(cart)); } catch (e) {}
    paintCart();
  }

  const cartCount = () => cart.reduce((n, l) => n + l.qty, 0);
  const cartTotal = () => cart.reduce((s, l) => {
    const p = findProduct(l.id);
    return s + (p ? Number(p.price) || 0 : 0) * l.qty;
  }, 0);

  function addToCart(id, qty) {
    const product = findProduct(id);
    if (!product || product.soldOut) { toast("This piece is sold out"); return; }
    const amount = Math.max(1, parseInt(qty, 10) || 1);
    const line = cart.find((l) => l.id === String(id));
    if (line) line.qty += amount;
    else cart.push({ id: String(id), qty: amount });
    saveCart();
    openCart();
    toast("Added to your bag");
  }

  function setQty(id, qty) {
    const line = cart.find((l) => l.id === String(id));
    if (!line) return;
    const next = parseInt(qty, 10) || 0;
    if (next <= 0) cart = cart.filter((l) => l.id !== line.id);
    else line.qty = next;
    saveCart();
  }

  function removeLine(id) {
    cart = cart.filter((l) => l.id !== String(id));
    saveCart();
    toast("Removed from bag");
  }

  function paintCart() {
    const n = cartCount();
    $$(".cart-count").forEach((el) => {
      el.textContent = n;
      el.setAttribute("data-empty", n === 0 ? "true" : "false");
    });

    const items = $("#cartItems");
    const foot = $("#cartFoot");

    if (!cart.length) {
      items.innerHTML = `
        <div class="cart-empty">
          <span class="empty__mark">◇</span>
          <p>Your bag is empty.<br>The collection is waiting for you.</p>
          <a class="btn btn--ghost" href="#/shop" data-close-cart style="margin-top:6px">Browse the shop</a>
        </div>`;
      foot.innerHTML = "";
      return;
    }

    items.innerHTML = cart.map((line) => {
      const p = findProduct(line.id) || {};
      const href = "#/product?id=" + encodeURIComponent(line.id);
      const media = p.image
        ? `<img src="${esc(p.image)}" alt="${esc(p.name)}" loading="lazy">`
        : initial(p.name);
      return `
        <article class="cart-line">
          <a class="cart-line__media" href="${href}">${media}</a>
          <div class="cart-line__body">
            <a class="cart-line__name" href="${href}">${esc(p.name)}</a>
            <span class="cart-line__meta">${esc(catLabel(p.category))}</span>
            <div class="cart-line__foot">
              <div class="qty">
                <button data-qty="-1" data-id="${esc(line.id)}" aria-label="Decrease quantity">−</button>
                <span>${line.qty}</span>
                <button data-qty="1" data-id="${esc(line.id)}" aria-label="Increase quantity">+</button>
              </div>
              <span class="cart-line__price">${money((Number(p.price) || 0) * line.qty)}</span>
            </div>
            <button class="cart-remove" data-remove="${esc(line.id)}">Remove</button>
          </div>
        </article>`;
    }).join("");

    foot.innerHTML = `
      <div class="cart-total"><span>Total</span><strong>${money(cartTotal())}</strong></div>
      <button class="btn btn--wide" id="checkoutBtn">Complete order on Instagram</button>
      <p class="cart-note">Shipping is calculated in the DM. Your order summary is copied automatically — paste it in the chat and we confirm stock and delivery within a few hours.</p>`;
  }

  function openCart() {
    $("#cartLayer").classList.add("is-open");
    $("#cartLayer").setAttribute("aria-hidden", "false");
    document.body.classList.add("no-scroll");
  }

  function closeCart() {
    $("#cartLayer").classList.remove("is-open");
    $("#cartLayer").setAttribute("aria-hidden", "true");
    document.body.classList.remove("no-scroll");
  }

  function checkout() {
    if (!cart.length) return;
    const lines = cart.map((l) => {
      const p = findProduct(l.id) || {};
      return "• " + p.name + " × " + l.qty + " — " + money((Number(p.price) || 0) * l.qty);
    });
    const message =
      "Hi " + STORE.name + "! I'd like to order:\n\n" + lines.join("\n") +
      "\n\nTotal: " + money(cartTotal()) + "\n\nName:\nFull address:\nCountry:\nPayment method:";

    const go = () => {
      toast("Order summary copied — paste it in the DM");
      window.open(IG_DM, "_blank", "noopener");
    };

    if (navigator.clipboard && navigator.clipboard.writeText) {
      navigator.clipboard.writeText(message).then(go, () => window.open(IG_DM, "_blank", "noopener"));
    } else {
      window.open(IG_DM, "_blank", "noopener");
    }
  }

  /* ---------- toast ---------- */
  let toastTimer;
  function toast(text) {
    let node = $(".toast");
    if (!node) {
      node = document.createElement("div");
      node.className = "toast";
      document.body.appendChild(node);
    }
    node.textContent = text;
    requestAnimationFrame(() => node.classList.add("is-on"));
    clearTimeout(toastTimer);
    toastTimer = setTimeout(() => node.classList.remove("is-on"), 2600);
  }

  /* ---------- markup pieces ---------- */
  function productCard(p) {
    const href = "#/product?id=" + encodeURIComponent(p.id);
    const media = p.image
      ? `<img src="${esc(p.image)}" alt="${esc(p.name)}" loading="lazy">`
      : `<span class="product-card__ph">${initial(p.name)}</span>`;
    const badge = p.soldOut
      ? `<span class="badge badge--sold">Sold out</span>`
      : p.badge ? `<span class="badge">${esc(p.badge)}</span>` : "";
    const compare = p.compareAt && Number(p.compareAt) > Number(p.price)
      ? `<s>${money(p.compareAt)}</s>` : "";
    const quick = p.soldOut
      ? `<button class="product-card__quick" disabled>Sold out</button>`
      : `<button class="product-card__quick" data-add="${esc(p.id)}">Add to bag</button>`;

    return `
      <article class="product-card">
        <a class="product-card__media" href="${href}" aria-label="${esc(p.name)}">
          ${media}${badge}
        </a>
        ${quick}
        <div class="product-card__body">
          <span class="product-card__cat">${esc(catLabel(p.category))}</span>
          <a class="product-card__name" href="${href}">${esc(p.name)}</a>
          <div class="product-card__price">${money(p.price)}${compare}</div>
        </div>
      </article>`;
  }

  function emptyState(o) {
    o = o || {};
    return `
      <div class="empty">
        <span class="empty__mark">${esc(o.mark || "◇")}</span>
        <h3>${esc(o.title || "The first drop is being curated")}</h3>
        <p>${esc(o.text || "New pieces land every week. Follow the store on Instagram to see them the moment they drop.")}</p>
        <a class="btn" href="${IG_DM}" target="_blank" rel="noopener">Follow the drops</a>
      </div>`;
  }

  /* ---------- views ---------- */
  const views = { home: $("#view-home"), shop: $("#view-shop"), product: $("#view-product") };

  function renderCategories() {
    $("#catGrid").innerHTML = STORE.categories.map((c, i) => `
      <a class="cat-card reveal" data-d="${Math.min(i, 3)}" href="#/shop?category=${encodeURIComponent(c.id)}">
        <span class="cat-card__num">${String(i + 1).padStart(2, "0")}</span>
        <div><h3>${esc(c.name)}</h3><p>${esc(c.note || "")}</p></div>
        <span class="cat-card__go">View collection <span aria-hidden="true">→</span></span>
      </a>`).join("");
  }

  function renderHome() {
    $("#homeProducts").innerHTML = PRODUCTS.length
      ? PRODUCTS.slice(0, 8).map(productCard).join("")
      : emptyState({
          text: "Figures, apparel and art are on their way. Follow @" + IG + " to catch the opening drop first."
        });
  }

  let shopState = { cat: "all", sort: "featured" };

  function renderShop(category) {
    if (category) shopState.cat = category;
    if (shopState.cat !== "all" && !STORE.categories.some((c) => c.id === shopState.cat)) shopState.cat = "all";

    const chips = [{ id: "all", name: "All" }].concat(STORE.categories);
    $("#filterRow").innerHTML = chips.map((c) =>
      `<button class="chip${c.id === shopState.cat ? " is-active" : ""}" data-cat="${esc(c.id)}">${esc(c.name)}</button>`).join("");

    let list = PRODUCTS.filter((p) => shopState.cat === "all" || p.category === shopState.cat);
    if (shopState.sort === "price-asc") list = list.slice().sort((a, b) => (Number(a.price) || 0) - (Number(b.price) || 0));
    if (shopState.sort === "price-desc") list = list.slice().sort((a, b) => (Number(b.price) || 0) - (Number(a.price) || 0));
    if (shopState.sort === "name") list = list.slice().sort((a, b) => String(a.name).localeCompare(String(b.name)));

    $("#shopGrid").innerHTML = list.length
      ? list.map(productCard).join("")
      : PRODUCTS.length
        ? emptyState({ title: "Nothing here yet", text: "This collection is still being assembled. Try another category — or follow the drops to see pieces first." })
        : emptyState({ text: "Figures, apparel and art are on their way. Follow the drops to catch the opening pieces first." });

    $("#resultCount").textContent = list.length + (list.length === 1 ? " piece" : " pieces");
  }

  function renderProduct(id) {
    const root = $("#pdp");
    const relatedSection = $("#related");
    const product = findProduct(id);

    if (!product) {
      root.innerHTML = emptyState({
        title: "This piece is not available",
        text: "It may have sold out or the link is out of date. Browse the full collection to find your next one."
      });
      relatedSection.hidden = true;
      document.title = "Piece — " + STORE.name;
      $("#pdpCrumb").textContent = "Piece";
      return;
    }

    const images = [product.image].concat(Array.isArray(product.images) ? product.images : []).filter(Boolean);
    const main = images[0]
      ? `<img src="${esc(images[0])}" alt="${esc(product.name)}" id="pdpMainImg">`
      : `<span class="empty__mark" style="font-size:3rem">${initial(product.name)}</span>`;

    const thumbs = images.length > 1
      ? `<div class="pdp__thumbs">${images.map((src, i) => `
          <button type="button" data-thumb="${esc(src)}" class="${i === 0 ? "is-active" : ""}" aria-label="View image ${i + 1}">
            <img src="${esc(src)}" alt="" loading="lazy">
          </button>`).join("")}</div>`
      : "";

    const specs = product.details && typeof product.details === "object"
      ? Object.keys(product.details).map((key) =>
          `<div><dt>${esc(key)}</dt><dd>${esc(product.details[key])}</dd></div>`).join("")
      : "";

    const compare = product.compareAt && Number(product.compareAt) > Number(product.price)
      ? `<s>${money(product.compareAt)}</s>` : "";

    const badge = product.soldOut
      ? `<span class="badge badge--sold">Sold out</span>`
      : product.badge ? `<span class="badge">${esc(product.badge)}</span>` : "";

    root.innerHTML = `
      <div class="pdp__gallery">
        <div class="pdp__main">${main}${badge}</div>
        ${thumbs}
      </div>
      <div class="pdp__info">
        <span class="eyebrow">${esc(catLabel(product.category))}</span>
        <h1>${esc(product.name)}</h1>
        <div class="pdp__price">${money(product.price)} ${compare}</div>
        <p class="pdp__desc">${esc(product.description || "Sourced and inspected before it ships. Ask us anything about this piece in the DMs.")}</p>
        <dl class="spec">${specs}</dl>
        <div class="buy-row">
          <div class="qty">
            <button data-pdp-qty="-1" aria-label="Decrease quantity">−</button>
            <span id="pdpQty">1</span>
            <button data-pdp-qty="1" aria-label="Increase quantity">+</button>
          </div>
          <button class="btn" id="pdpAdd"${product.soldOut ? " disabled" : ""}>${product.soldOut ? "Sold out" : "Add to bag"}</button>
        </div>
        <div class="assure">
          <span>Authentic pieces, checked before dispatch.</span>
          <span>Worldwide tracked shipping, packed for collectors.</span>
          <span>Order confirmed personally on Instagram within hours.</span>
        </div>
      </div>`;

    document.title = product.name + " — " + STORE.name;
    $("#pdpCrumb").textContent = product.name;

    let qty = 1;
    const qtyLabel = $("#pdpQty");
    $$("[data-pdp-qty]").forEach((btn) => btn.addEventListener("click", () => {
      qty = Math.min(99, Math.max(1, qty + Number(btn.getAttribute("data-pdp-qty"))));
      qtyLabel.textContent = qty;
    }));
    $("#pdpAdd").addEventListener("click", () => addToCart(product.id, qty));
    $$("[data-thumb]").forEach((btn) => btn.addEventListener("click", () => {
      $("#pdpMainImg").src = btn.getAttribute("data-thumb");
      $$("[data-thumb]").forEach((b) => b.classList.toggle("is-active", b === btn));
    }));

    const related = PRODUCTS.filter((p) => p.category === product.category && p.id !== product.id).slice(0, 4);
    if (related.length) {
      relatedSection.hidden = false;
      $("#relatedGrid").innerHTML = related.map(productCard).join("");
    } else {
      relatedSection.hidden = true;
    }
  }

  /* ---------- routing ---------- */
  function parseRoute() {
    const raw = (location.hash || "#/home").replace(/^#\/?/, "").split("?");
    const path = (raw[0] || "home").replace(/\/+$/, "") || "home";
    return { path, query: new URLSearchParams(raw[1] || "") };
  }

  function scrollToId(id) {
    const el = document.getElementById(id);
    if (!el) return;
    const top = el.getBoundingClientRect().top + window.scrollY - 76;
    window.scrollTo({ top: top, behavior: "smooth" });
  }

  function router() {
    const { path, query } = parseRoute();
    const view = path === "shop" || path === "product" ? path : "home";

    Object.keys(views).forEach((k) => { views[k].hidden = k !== view; });
    document.body.setAttribute("data-view", view);

    $$("[data-nav]").forEach((a) => {
      if (a.getAttribute("data-nav") === (view === "product" ? "shop" : view)) a.setAttribute("aria-current", "page");
      else a.removeAttribute("aria-current");
    });

    if (view === "shop") renderShop(query.get("category"));
    if (view === "product") renderProduct(query.get("id"));
    if (view === "home") document.title = STORE.name + " — Curated Anime Collectibles";

    $("#mainNav").classList.remove("is-open");
    $("#navToggle").setAttribute("aria-expanded", "false");
    document.body.classList.remove("no-scroll");
    window.scrollTo(0, 0);
    reveal();
  }

  /* ---------- reveal on scroll ---------- */
  let observer;
  function reveal() {
    const nodes = $$(".reveal:not(.is-in)").filter((n) => n.offsetParent !== null);
    if (!nodes.length) return;
    if (!("IntersectionObserver" in window)) {
      nodes.forEach((n) => n.classList.add("is-in"));
      return;
    }
    if (!observer) {
      observer = new IntersectionObserver((entries) => {
        entries.forEach((e) => {
          if (e.isIntersecting) {
            e.target.classList.add("is-in");
            observer.unobserve(e.target);
          }
        });
      }, { rootMargin: "0px 0px -8% 0px", threshold: 0.08 });
    }
    nodes.forEach((n) => observer.observe(n));
  }

  /* ---------- events ---------- */
  const header = $("#siteHeader");
  const nav = $("#mainNav");
  const navToggle = $("#navToggle");

  window.addEventListener("scroll", () => {
    header.classList.toggle("is-stuck", window.scrollY > 24);
  }, { passive: true });

  navToggle.addEventListener("click", () => {
    const open = nav.classList.toggle("is-open");
    navToggle.setAttribute("aria-expanded", open ? "true" : "false");
  });

  $$("#mainNav a").forEach((a) => a.addEventListener("click", () => {
    nav.classList.remove("is-open");
    navToggle.setAttribute("aria-expanded", "false");
  }));

  document.addEventListener("click", (e) => {
    const scrollLink = e.target.closest("[data-scroll]");
    if (scrollLink) {
      e.preventDefault();
      const id = scrollLink.getAttribute("data-scroll");
      if (parseRoute().path === "home") scrollToId(id);
      else {
        location.hash = "#/home";
        setTimeout(() => scrollToId(id), 140);
      }
      return;
    }

    if (e.target.closest("[data-close-cart]")) { closeCart(); return; }

    const add = e.target.closest("[data-add]");
    if (add) { addToCart(add.getAttribute("data-add"), 1); return; }

    const qtyBtn = e.target.closest("[data-qty]");
    if (qtyBtn) {
      const line = cart.find((l) => l.id === qtyBtn.getAttribute("data-id"));
      if (line) setQty(line.id, line.qty + Number(qtyBtn.getAttribute("data-qty")));
      return;
    }

    const remove = e.target.closest("[data-remove]");
    if (remove) { removeLine(remove.getAttribute("data-remove")); return; }

    const cat = e.target.closest("[data-cat]");
    if (cat) {
      shopState.cat = cat.getAttribute("data-cat");
      $$(".chip").forEach((c) => c.classList.toggle("is-active", c === cat));
      renderShop();
      reveal();
      return;
    }

    if (e.target.closest("#checkoutBtn")) checkout();
  });

  $("#openCart").addEventListener("click", openCart);

  $("#sortSelect").addEventListener("change", (e) => {
    shopState.sort = e.target.value;
    renderShop();
    reveal();
  });

  document.addEventListener("keydown", (e) => {
    if (e.key === "Escape") closeCart();
  });

  window.addEventListener("hashchange", router);

  /* ---------- hero life: petals + gold spotlight ---------- */
  const hero = $(".hero");
  if (hero) {
    const frag = document.createDocumentFragment();
    for (let i = 0; i < 18; i++) {
      const size = 6 + Math.random() * 10;
      const petal = document.createElement("i");
      petal.className = "petal";
      petal.style.left = (Math.random() * 100).toFixed(2) + "%";
      petal.style.width = size.toFixed(1) + "px";
      petal.style.height = size.toFixed(1) + "px";
      petal.style.opacity = (0.35 + Math.random() * 0.5).toFixed(2);
      petal.style.setProperty("--drift", (Math.random() * 220 - 90).toFixed(0) + "px");
      petal.style.animationDuration = (13 + Math.random() * 13).toFixed(1) + "s, " + (3 + Math.random() * 3).toFixed(1) + "s";
      petal.style.animationDelay = "-" + (Math.random() * 22).toFixed(1) + "s, 0s";
      frag.appendChild(petal);
    }
    hero.appendChild(frag);

    hero.addEventListener("pointermove", (e) => {
      const box = hero.getBoundingClientRect();
      hero.style.setProperty("--mx", (e.clientX - box.left) + "px");
      hero.style.setProperty("--my", (e.clientY - box.top) + "px");
    }, { passive: true });
  }

  /* ---------- boot ---------- */
  renderCategories();
  renderHome();
  paintCart();
  router();
})();
</script>
</body>
</html>
