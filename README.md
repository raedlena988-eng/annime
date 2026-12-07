<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Anime Addicts — Anime Collectibles</title>
<meta name="description" content="Anime Addicts. Hand-picked anime rings and collectibles. Order in a DM on Instagram.">
<meta name="theme-color" content="#3b0f7a">
<link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 32 32'%3E%3Crect width='32' height='32' rx='8' fill='%234c1d95'/%3E%3Ctext x='16' y='23' font-family='Georgia,serif' font-size='19' fill='%23ffffff' text-anchor='middle'%3EA%3C/text%3E%3C/svg%3E">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,400&family=Jost:wght@300;400;500;600&display=swap" rel="stylesheet">

<style>
/* ============================================================
   ANIME ADDICTS — violet & white · soft 3D
   ============================================================ */

:root {
  --white: #ffffff;
  --paper: #fbf8ff;
  --paper-2: #f4eeff;
  --ink: #210b45;
  --ink-2: #3c2166;
  --muted: #72628f;

  --violet: #6d28d9;
  --violet-deep: #3b0f7a;
  --violet-dark: #2a0a58;
  --violet-mid: #7c3aed;
  --lavender: #c4b5fd;
  --lilac: #ede4ff;

  --line: rgba(76, 29, 149, 0.12);
  --line-soft: rgba(76, 29, 149, 0.07);

  --serif: "Cormorant Garamond", "Times New Roman", serif;
  --sans: "Jost", "Helvetica Neue", Arial, sans-serif;

  --wrap: 1200px;
  --pad: clamp(18px, 4vw, 48px);
  --section: clamp(56px, 7vw, 96px);

  --r-lg: 30px;
  --r-md: 20px;

  --sh-sm: 0 1px 2px rgba(59, 15, 122, 0.05), 0 10px 24px -14px rgba(59, 15, 122, 0.25);
  --sh-md: 0 2px 4px rgba(59, 15, 122, 0.04), 0 24px 48px -24px rgba(59, 15, 122, 0.3);
  --sh-lg: 0 30px 60px -30px rgba(59, 15, 122, 0.45), 0 80px 110px -70px rgba(59, 15, 122, 0.5);
  --ease: cubic-bezier(0.22, 1, 0.36, 1);
}

*, *::before, *::after { box-sizing: border-box; }

html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }

body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: var(--sans);
  font-weight: 400;
  font-size: 16px;
  line-height: 1.65;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

/* soft violet light in the white */
body::before {
  content: "";
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(48% 38% at 88% 4%, rgba(167, 139, 250, 0.22), transparent 70%),
    radial-gradient(42% 32% at 4% 22%, rgba(196, 181, 253, 0.22), transparent 72%),
    radial-gradient(60% 40% at 50% 108%, rgba(139, 92, 246, 0.14), transparent 70%);
}

body.no-scroll { overflow: hidden; }
[hidden] { display: none !important; }

img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button { font: inherit; color: inherit; background: none; border: 0; cursor: pointer; }
::selection { background: rgba(109, 40, 217, 0.18); }
:focus-visible { outline: 2px solid var(--violet); outline-offset: 3px; }

h1, h2, h3, h4 {
  font-family: var(--serif);
  font-weight: 500;
  line-height: 1.05;
  letter-spacing: -0.01em;
  margin: 0;
  color: var(--ink);
}

h1 { font-size: clamp(2.8rem, 8vw, 6rem); }
h2 { font-size: clamp(1.9rem, 3.8vw, 3rem); }
h3 { font-size: clamp(1.15rem, 1.6vw, 1.45rem); }
p { margin: 0; }
strong { font-weight: 600; }

.wrap {
  width: 100%;
  max-width: var(--wrap);
  margin-inline: auto;
  padding-inline: var(--pad);
}

.section { padding-block: var(--section); }

.eyebrow {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-size: 0.66rem;
  letter-spacing: 0.32em;
  text-transform: uppercase;
  color: var(--violet);
  font-weight: 500;
}

.eyebrow::before {
  content: "";
  width: 26px;
  height: 1px;
  background: linear-gradient(90deg, transparent, var(--violet));
}

/* ---------- 3D buttons ---------- */

.btn {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  padding: 16px 34px;
  border-radius: 999px;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: #fff;
  background: linear-gradient(160deg, #8b5cf6 0%, #6d28d9 42%, #4c1d95 100%);
  box-shadow:
    0 1px 0 rgba(255, 255, 255, 0.5) inset,
    0 -2px 0 rgba(43, 10, 88, 0.45) inset,
    0 14px 26px -12px rgba(76, 29, 149, 0.75),
    0 3px 6px rgba(76, 29, 149, 0.18);
  transition: transform 0.4s var(--ease), box-shadow 0.4s var(--ease);
}

.btn::after {
  content: "";
  position: absolute;
  inset: 1px 1px 45%;
  border-radius: 999px;
  background: linear-gradient(180deg, rgba(255, 255, 255, 0.42), rgba(255, 255, 255, 0));
  pointer-events: none;
}

.btn:hover {
  transform: translateY(-2px);
  box-shadow:
    0 1px 0 rgba(255, 255, 255, 0.5) inset,
    0 -2px 0 rgba(43, 10, 88, 0.45) inset,
    0 20px 34px -14px rgba(76, 29, 149, 0.8),
    0 4px 8px rgba(76, 29, 149, 0.22);
}

.btn--light {
  color: var(--violet-deep);
  background: linear-gradient(170deg, #fff, #f1e9ff 62%, #e5d9ff);
  box-shadow:
    0 1px 0 #fff inset,
    0 -2px 0 rgba(167, 139, 250, 0.35) inset,
    0 14px 26px -14px rgba(16, 4, 40, 0.55);
}

.btn--ghost {
  color: var(--ink);
  background: rgba(255, 255, 255, 0.7);
  border: 1px solid var(--line);
  box-shadow: 0 1px 0 #fff inset, 0 10px 22px -16px rgba(59, 15, 122, 0.6);
}

.btn--ghost:hover { border-color: var(--lavender); }

.btn--wide { width: 100%; }
.btn[disabled] { opacity: 0.4; pointer-events: none; }

/* ---------- header ---------- */

.site-header {
  position: fixed;
  inset: 0 0 auto;
  z-index: 90;
  transition: background 0.4s, box-shadow 0.4s, backdrop-filter 0.4s;
}

.site-header.is-stuck {
  background: rgba(255, 255, 255, 0.82);
  backdrop-filter: blur(18px) saturate(1.4);
  box-shadow: 0 1px 0 var(--line-soft), 0 18px 40px -34px rgba(59, 15, 122, 0.7);
}

.header-inner {
  max-width: var(--wrap);
  margin-inline: auto;
  padding: 20px var(--pad);
  display: flex;
  align-items: center;
  gap: 20px;
  transition: padding 0.4s var(--ease);
}

.site-header.is-stuck .header-inner { padding-block: 12px; }

.brand {
  margin-right: auto;
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: var(--serif);
  font-size: 1.16rem;
  font-weight: 600;
  letter-spacing: 0.24em;
  text-transform: uppercase;
  white-space: nowrap;
  color: var(--ink);
}

.brand__mark {
  width: 30px;
  height: 30px;
  border-radius: 9px;
  display: grid;
  place-items: center;
  font-family: var(--serif);
  font-size: 1rem;
  letter-spacing: 0;
  color: #fff;
  background: linear-gradient(160deg, #8b5cf6, #4c1d95);
  box-shadow:
    0 1px 0 rgba(255, 255, 255, 0.45) inset,
    0 -2px 0 rgba(43, 10, 88, 0.4) inset,
    0 8px 16px -8px rgba(76, 29, 149, 0.8);
}

.main-nav {
  display: flex;
  align-items: center;
  gap: 30px;
  font-size: 0.66rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.main-nav a {
  position: relative;
  padding-block: 5px;
  color: var(--ink-2);
  transition: color 0.3s;
}

.main-nav a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 1px;
  background: var(--violet);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.4s var(--ease);
}

.main-nav a:hover { color: var(--violet); }
.main-nav a:hover::after { transform: scaleX(1); }

.cart-btn {
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 10px 17px;
  border-radius: 999px;
  border: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.75);
  font-size: 0.64rem;
  font-weight: 500;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--ink);
  box-shadow: 0 1px 0 #fff inset, 0 8px 18px -14px rgba(59, 15, 122, 0.8);
  transition: border-color 0.3s, color 0.3s, transform 0.3s;
}

.cart-btn:hover { border-color: var(--lavender); color: var(--violet); transform: translateY(-1px); }

.cart-count {
  min-width: 20px;
  height: 20px;
  display: inline-grid;
  place-items: center;
  padding-inline: 5px;
  border-radius: 999px;
  background: linear-gradient(160deg, #8b5cf6, #4c1d95);
  color: #fff;
  font-size: 0.62rem;
  font-weight: 600;
  letter-spacing: 0;
  box-shadow: 0 2px 6px -2px rgba(76, 29, 149, 0.9);
}

.nav-toggle {
  display: none;
  width: 42px;
  height: 42px;
  border-radius: 12px;
  border: 1px solid var(--line);
  background: rgba(255, 255, 255, 0.8);
  place-items: center;
}

.nav-toggle span { display: block; width: 15px; height: 1.5px; background: var(--ink); position: relative; }
.nav-toggle span::before, .nav-toggle span::after {
  content: ""; position: absolute; left: 0; width: 15px; height: 1.5px; background: var(--ink);
}
.nav-toggle span::before { top: -5px; }
.nav-toggle span::after { top: 5px; }

/* ---------- hero (short on purpose) ---------- */

.hero {
  position: relative;
  overflow: hidden;
  isolation: isolate;
  color: #fff;
  padding-top: clamp(112px, 15vw, 158px);
  padding-bottom: clamp(46px, 6vw, 78px);
  background:
    radial-gradient(60% 90% at 82% 0%, rgba(167, 139, 250, 0.55), transparent 62%),
    radial-gradient(50% 70% at 8% 108%, rgba(139, 92, 246, 0.5), transparent 66%),
    linear-gradient(158deg, #4c1d95 0%, #3b0f7a 48%, #28085a 100%);
}

/* glossy 3D light + soft grid */
.hero::before {
  content: "";
  position: absolute;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(38% 52% at 74% 18%, rgba(255, 255, 255, 0.22), transparent 62%),
    repeating-linear-gradient(90deg, rgba(255, 255, 255, 0.045) 0 1px, transparent 1px 92px);
  mask-image: linear-gradient(180deg, #000 10%, rgba(0, 0, 0, 0.35) 78%, transparent);
  -webkit-mask-image: linear-gradient(180deg, #000 10%, rgba(0, 0, 0, 0.35) 78%, transparent);
}

.hero::after {
  content: "";
  position: absolute;
  right: -10%;
  top: -30%;
  width: 52vw;
  height: 52vw;
  z-index: -1;
  border-radius: 50%;
  border: 1px solid rgba(255, 255, 255, 0.16);
  box-shadow: 0 0 130px 10px rgba(196, 181, 253, 0.25) inset;
  pointer-events: none;
}

.hero__inner { display: grid; gap: 20px; justify-items: center; text-align: center; }

.hero .eyebrow { color: rgba(233, 220, 255, 0.85); }
.hero .eyebrow::before { background: linear-gradient(90deg, transparent, rgba(233, 220, 255, 0.8)); }

.hero h1 {
  color: #fff;
  font-size: clamp(2.9rem, 9vw, 6.4rem);
  font-weight: 500;
  letter-spacing: 0.02em;
  text-shadow: 0 1px 0 rgba(255, 255, 255, 0.35), 0 26px 60px rgba(12, 2, 34, 0.6);
}

.hero h1 em {
  font-style: italic;
  color: #e9dcff;
  text-shadow: 0 18px 40px rgba(12, 2, 34, 0.5);
}

.hero p {
  color: rgba(240, 232, 255, 0.82);
  font-size: clamp(0.92rem, 1.2vw, 1.02rem);
  max-width: 40ch;
}

.hero__actions { display: flex; flex-wrap: wrap; gap: 12px; justify-content: center; margin-top: 4px; }

/* ---------- collection (right after the title) ---------- */

.collection { padding-top: clamp(42px, 5vw, 70px); }

.collection-head {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  justify-content: space-between;
  gap: 18px;
  margin-bottom: clamp(24px, 3vw, 38px);
}

.collection-head h2 { margin-top: 10px; }
.collection-head .meta {
  font-size: 0.66rem;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

/* feature card — big, deep, 3D */
.feature {
  position: relative;
  display: grid;
  grid-template-columns: 1.05fr 0.95fr;
  gap: clamp(20px, 3vw, 44px);
  align-items: stretch;
  padding: clamp(16px, 2vw, 26px);
  border-radius: var(--r-lg);
  background: linear-gradient(180deg, #ffffff 0%, #faf6ff 100%);
  border: 1px solid var(--line);
  box-shadow: var(--sh-md), 0 1px 0 #fff inset;
}

.feature::before {
  content: "";
  position: absolute;
  inset: auto 8% -22px 8%;
  height: 40px;
  border-radius: 50%;
  background: radial-gradient(50% 100% at 50% 0%, rgba(76, 29, 149, 0.22), transparent 72%);
  filter: blur(10px);
  z-index: -1;
}

.feature__media {
  position: relative;
  border-radius: calc(var(--r-lg) - 10px);
  overflow: hidden;
  background: radial-gradient(120% 100% at 50% 0%, #2a0a58, #170432);
  box-shadow:
    0 30px 60px -32px rgba(23, 4, 50, 0.85),
    0 2px 0 rgba(255, 255, 255, 0.4) inset;
  aspect-ratio: 1 / 1;
}

.feature__media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transform: scale(1.02);
  transition: transform 0.9s var(--ease);
}

.feature:hover .feature__media img { transform: scale(1.06); }

.feature__badge {
  position: absolute;
  top: 18px;
  right: 18px;
  z-index: 2;
  padding: 9px 16px;
  border-radius: 999px;
  font-size: 0.58rem;
  font-weight: 600;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: #2a0a58;
  background: linear-gradient(170deg, #fff, #ece2ff);
  box-shadow: 0 1px 0 #fff inset, 0 10px 20px -10px rgba(0, 0, 0, 0.5);
}

.feature__info {
  display: flex;
  flex-direction: column;
  justify-content: center;
  gap: 16px;
  padding: clamp(10px, 2vw, 26px) clamp(4px, 1.5vw, 14px);
}

.feature__info h3 {
  font-size: clamp(1.8rem, 3.2vw, 2.6rem);
  font-weight: 500;
  line-height: 1.04;
}

.feature__info .desc { color: var(--muted); font-size: 0.95rem; max-width: 42ch; }

.price {
  display: flex;
  align-items: baseline;
  gap: 10px;
  font-family: var(--serif);
  font-size: 2rem;
  font-weight: 600;
  color: var(--violet-deep);
}

.price small {
  font-family: var(--sans);
  font-size: 0.6rem;
  font-weight: 500;
  letter-spacing: 0.2em;
  text-transform: uppercase;
  color: var(--muted);
}

.swatch-row { display: flex; flex-wrap: wrap; gap: 8px; }

.tag {
  padding: 7px 13px;
  border-radius: 999px;
  border: 1px solid var(--line);
  background: #fff;
  font-size: 0.58rem;
  font-weight: 500;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--ink-2);
  box-shadow: 0 1px 0 #fff inset, 0 6px 12px -10px rgba(59, 15, 122, 0.7);
}

.feature__actions { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 2px; }
.feature__actions .btn { flex: 1 1 190px; }

.note-line {
  font-size: 0.72rem;
  color: var(--muted);
  display: flex;
  align-items: center;
  gap: 8px;
}

.note-line::before { content: ""; width: 5px; height: 5px; border-radius: 50%; background: var(--violet-mid); }

/* coming next strip */
.next-strip {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 14px;
  margin-top: 20px;
  padding: 18px 22px;
  border-radius: var(--r-md);
  border: 1px dashed rgba(109, 40, 217, 0.3);
  background: rgba(237, 228, 255, 0.4);
  font-size: 0.82rem;
  color: var(--ink-2);
}

.next-strip a { color: var(--violet); font-weight: 500; border-bottom: 1px solid rgba(109, 40, 217, 0.35); }

/* ---------- reviews ---------- */

.reviews {
  padding-top: clamp(30px, 4vw, 56px);
  background: linear-gradient(180deg, transparent, rgba(237, 228, 255, 0.5) 30%, transparent);
}

.reviews-head { text-align: center; display: grid; gap: 12px; justify-items: center; margin-bottom: clamp(28px, 4vw, 46px); }
.reviews-head p { color: var(--muted); max-width: 44ch; }

.reviews-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: clamp(14px, 2vw, 24px);
}

.review {
  position: relative;
  padding: clamp(22px, 2.6vw, 32px);
  border-radius: var(--r-md);
  background: #fff;
  border: 1px solid var(--line);
  box-shadow: var(--sh-sm), 0 1px 0 #fff inset;
  display: grid;
  gap: 14px;
  transition: transform 0.5s var(--ease), box-shadow 0.5s var(--ease);
}

.review:hover { transform: translateY(-4px); box-shadow: var(--sh-md), 0 1px 0 #fff inset; }

.stars { display: flex; gap: 3px; color: #8b5cf6; font-size: 0.9rem; letter-spacing: 1px; }

.review blockquote {
  margin: 0;
  font-family: var(--serif);
  font-size: clamp(1.05rem, 1.5vw, 1.24rem);
  line-height: 1.5;
  color: var(--ink-2);
}

.review figcaption { display: flex; align-items: center; gap: 11px; margin-top: 2px; }

.avatar {
  width: 38px;
  height: 38px;
  flex: 0 0 38px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 0.78rem;
  font-weight: 600;
  color: #fff;
  background: linear-gradient(160deg, #a78bfa, #6d28d9 60%, #4c1d95);
  box-shadow: 0 1px 0 rgba(255, 255, 255, 0.5) inset, 0 8px 16px -10px rgba(76, 29, 149, 0.9);
}

.review__who { font-size: 0.82rem; font-weight: 500; line-height: 1.3; }
.review__who span { display: block; font-size: 0.64rem; letter-spacing: 0.14em; text-transform: uppercase; color: var(--muted); font-weight: 400; }

/* ---------- about ---------- */

.about-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: clamp(28px, 5vw, 70px);
  align-items: center;
}

.about-copy { display: grid; gap: 18px; }
.about-copy h2 { max-width: 18ch; }
.about-copy p { color: var(--muted); max-width: 48ch; }

.values { display: grid; gap: 12px; }

.value {
  display: grid;
  grid-template-columns: 44px 1fr;
  gap: 14px;
  align-items: center;
  padding: 16px 18px;
  border-radius: 16px;
  background: #fff;
  border: 1px solid var(--line);
  box-shadow: var(--sh-sm), 0 1px 0 #fff inset;
}

.value__icon {
  width: 44px;
  height: 44px;
  border-radius: 13px;
  display: grid;
  place-items: center;
  font-size: 1.05rem;
  color: var(--violet);
  background: linear-gradient(170deg, #fff, var(--lilac));
  box-shadow: 0 1px 0 #fff inset, 0 8px 18px -12px rgba(76, 29, 149, 0.8);
}

.value b { display: block; font-size: 0.78rem; letter-spacing: 0.06em; }
.value small { font-size: 0.76rem; color: var(--muted); }

/* ---------- contact ---------- */

.contact-card {
  position: relative;
  overflow: hidden;
  border-radius: var(--r-lg);
  padding: clamp(32px, 5vw, 64px);
  color: #fff;
  text-align: center;
  display: grid;
  gap: 16px;
  justify-items: center;
  background:
    radial-gradient(60% 100% at 80% 0%, rgba(196, 181, 253, 0.45), transparent 62%),
    linear-gradient(158deg, #4c1d95, #2a0a58 70%);
  box-shadow: var(--sh-lg), 0 1px 0 rgba(255, 255, 255, 0.28) inset;
}

.contact-card::before {
  content: "";
  position: absolute;
  inset: 0;
  background: radial-gradient(40% 60% at 18% 100%, rgba(139, 92, 246, 0.5), transparent 70%);
  pointer-events: none;
}

.contact-card > * { position: relative; z-index: 1; }
.contact-card h2 { color: #fff; max-width: 20ch; }
.contact-card p { color: rgba(238, 230, 255, 0.82); max-width: 44ch; }

.handle {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  padding: 10px 20px;
  border-radius: 999px;
  border: 1px solid rgba(255, 255, 255, 0.28);
  background: rgba(255, 255, 255, 0.1);
  backdrop-filter: blur(6px);
  font-size: 0.86rem;
  letter-spacing: 0.08em;
}

.handle b { font-weight: 600; }

/* ---------- footer ---------- */

.site-footer {
  margin-top: clamp(48px, 6vw, 90px);
  border-top: 1px solid var(--line);
  padding-block: 34px;
  background: rgba(255, 255, 255, 0.55);
}

.footer-inner {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  font-size: 0.72rem;
  color: var(--muted);
}

.footer-inner a:hover { color: var(--violet); }
.footer-links { display: flex; gap: 20px; }

/* ---------- cart drawer ---------- */

.scrim {
  position: fixed;
  inset: 0;
  z-index: 150;
  background: rgba(28, 8, 60, 0.42);
  backdrop-filter: blur(4px);
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s;
}
.scrim.is-on { opacity: 1; pointer-events: auto; }

.cart {
  position: fixed;
  top: 0;
  right: 0;
  bottom: 0;
  z-index: 160;
  width: min(420px, 100%);
  display: flex;
  flex-direction: column;
  background: var(--paper);
  box-shadow: -30px 0 80px -40px rgba(28, 8, 60, 0.7);
  transform: translateX(102%);
  transition: transform 0.55s var(--ease);
}

.cart.is-on { transform: none; }

.cart__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 22px 24px;
  border-bottom: 1px solid var(--line);
}

.cart__head h3 { font-size: 1.3rem; }

.icon-btn {
  width: 36px;
  height: 36px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  border: 1px solid var(--line);
  background: #fff;
  color: var(--ink);
  font-size: 1rem;
  line-height: 1;
  transition: border-color 0.3s, color 0.3s;
}
.icon-btn:hover { border-color: var(--lavender); color: var(--violet); }

.cart__body { flex: 1; overflow-y: auto; padding: 18px 24px; display: grid; gap: 14px; align-content: start; }

.cart-item {
  display: grid;
  grid-template-columns: 68px 1fr;
  gap: 14px;
  padding: 12px;
  border-radius: 16px;
  background: #fff;
  border: 1px solid var(--line);
  box-shadow: 0 1px 0 #fff inset, 0 10px 22px -20px rgba(59, 15, 122, 0.8);
}

.cart-item img { width: 68px; height: 68px; border-radius: 11px; object-fit: cover; }
.cart-item__name { font-size: 0.86rem; font-weight: 500; line-height: 1.3; }
.cart-item__price { font-size: 0.76rem; color: var(--muted); margin-top: 2px; }

.qty { display: inline-flex; align-items: center; border: 1px solid var(--line); border-radius: 999px; overflow: hidden; background: #fff; margin-top: 8px; }
.qty button { width: 28px; height: 26px; font-size: 0.9rem; color: var(--ink-2); }
.qty button:hover { color: var(--violet); }
.qty span { min-width: 26px; text-align: center; font-size: 0.76rem; font-weight: 500; }

.cart__foot { padding: 20px 24px 26px; border-top: 1px solid var(--line); display: grid; gap: 14px; background: #fff; }

.cart-total { display: flex; align-items: baseline; justify-content: space-between; font-size: 0.7rem; letter-spacing: 0.2em; text-transform: uppercase; color: var(--muted); }
.cart-total strong { font-family: var(--serif); font-size: 1.6rem; letter-spacing: 0; color: var(--ink); font-weight: 600; }
.cart-note { font-size: 0.72rem; color: var(--muted); text-align: center; }

.cart-empty { display: grid; gap: 12px; place-items: center; text-align: center; padding: 56px 16px; color: var(--muted); font-size: 0.86rem; }
.cart-empty span { font-size: 1.4rem; color: var(--lavender); }

/* ---------- toast ---------- */

.toast {
  position: fixed;
  left: 50%;
  bottom: 26px;
  z-index: 200;
  transform: translate(-50%, 140%);
  padding: 13px 22px;
  border-radius: 999px;
  background: rgba(33, 11, 69, 0.96);
  color: #fff;
  font-size: 0.78rem;
  letter-spacing: 0.04em;
  box-shadow: 0 20px 40px -20px rgba(28, 8, 60, 0.9);
  transition: transform 0.5s var(--ease);
  max-width: calc(100% - 32px);
  text-align: center;
}
.toast.is-on { transform: translate(-50%, 0); }

/* ---------- product page ---------- */

.page { padding-top: clamp(100px, 13vw, 140px); }

.crumbs {
  display: flex;
  flex-wrap: wrap;
  gap: 9px;
  font-size: 0.62rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: var(--muted);
  margin-bottom: 22px;
}
.crumbs a:hover { color: var(--violet); }
.crumbs span { color: rgba(33, 11, 69, 0.3); }

.pdp {
  display: grid;
  grid-template-columns: 1.02fr 0.98fr;
  gap: clamp(24px, 4vw, 60px);
  align-items: start;
  padding-bottom: var(--section);
}

.gallery { display: grid; gap: 12px; position: sticky; top: 96px; }

.gallery__main {
  position: relative;
  aspect-ratio: 1 / 1;
  border-radius: var(--r-lg);
  overflow: hidden;
  background: radial-gradient(120% 100% at 50% 0%, #2a0a58, #140330);
  box-shadow: var(--sh-lg), 0 1px 0 rgba(255, 255, 255, 0.35) inset;
}

.gallery__main img { width: 100%; height: 100%; object-fit: cover; }

.gallery__thumbs { display: grid; grid-template-columns: repeat(4, 1fr); gap: 10px; }

.gallery__thumbs button {
  aspect-ratio: 1;
  border-radius: 13px;
  overflow: hidden;
  border: 1px solid var(--line);
  opacity: 0.6;
  background: #fff;
  transition: opacity 0.3s, border-color 0.3s, transform 0.3s;
}
.gallery__thumbs button:hover { opacity: 0.9; transform: translateY(-2px); }
.gallery__thumbs button.is-active { opacity: 1; border-color: var(--violet); box-shadow: 0 0 0 2px rgba(109, 40, 217, 0.15); }
.gallery__thumbs img { width: 100%; height: 100%; object-fit: cover; }

.pdp__info { display: grid; gap: 16px; }
.pdp__info h1 { font-size: clamp(2rem, 3.6vw, 3rem); }
.pdp__desc { color: var(--muted); }

.spec { display: grid; margin-top: 4px; }
.spec div {
  display: grid;
  grid-template-columns: 132px 1fr;
  gap: 14px;
  padding-block: 11px;
  border-top: 1px solid var(--line-soft);
  font-size: 0.84rem;
}
.spec div:last-child { border-bottom: 1px solid var(--line-soft); }
.spec dt { color: var(--violet); font-size: 0.6rem; letter-spacing: 0.18em; text-transform: uppercase; padding-top: 4px; }
.spec dd { margin: 0; color: var(--ink-2); }

.buy-row { display: flex; flex-wrap: wrap; gap: 12px; align-items: stretch; margin-top: 4px; }
.buy-row .qty { margin: 0; border-radius: 999px; }
.buy-row .qty button { width: 44px; height: 50px; }
.buy-row .qty span { min-width: 34px; font-size: 0.86rem; }
.buy-row .btn { flex: 1 1 200px; }

.assure { display: grid; gap: 8px; font-size: 0.78rem; color: var(--muted); }
.assure span { display: flex; gap: 9px; align-items: flex-start; }
.assure span::before { content: "◆"; color: var(--lavender); font-size: 0.55rem; padding-top: 6px; }

/* ---------- reveal ---------- */

.reveal { opacity: 0; transform: translateY(22px); transition: opacity 0.9s var(--ease), transform 0.9s var(--ease); }
.reveal.is-in { opacity: 1; transform: none; }

@media (prefers-reduced-motion: reduce) {
  html { scroll-behavior: auto; }
  * { animation-duration: 0.001ms !important; transition-duration: 0.001ms !important; }
  .reveal { opacity: 1; transform: none; }
}

/* ---------- responsive ---------- */

@media (max-width: 900px) {
  .feature { grid-template-columns: 1fr; }
  .feature__media { aspect-ratio: 4 / 3.4; }
  .about-grid { grid-template-columns: 1fr; }
  .pdp { grid-template-columns: 1fr; }
  .gallery { position: static; }
  .reviews-grid { grid-template-columns: 1fr; }
}

@media (max-width: 760px) {
  .main-nav { display: none; }
  .main-nav.is-open {
    display: flex;
    position: absolute;
    top: 100%;
    left: 0;
    right: 0;
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
    padding: 14px var(--pad) 22px;
    background: rgba(255, 255, 255, 0.97);
    backdrop-filter: blur(14px);
    border-bottom: 1px solid var(--line);
  }
  .main-nav.is-open a { padding-block: 10px; font-size: 0.72rem; }
  .nav-toggle { display: grid; }
  .brand { font-size: 0.98rem; letter-spacing: 0.18em; }
  .cart-btn span:not(.cart-count) { display: none; }
  .cart-btn { padding: 10px 12px; }
  .hero { padding-top: 104px; }
  .spec div { grid-template-columns: 108px 1fr; }
  .footer-inner { justify-content: center; text-align: center; }
}
</style>
</head>
<body>

<header class="site-header" id="top">
  <div class="header-inner">
    <a class="brand" href="#/home" aria-label="Anime Addicts home">
      <span class="brand__mark">A</span>
      Anime Addicts
    </a>

    <nav class="main-nav" id="nav">
      <a href="#shop">Shop</a>
      <a href="#reviews">Reviews</a>
      <a href="#about">About</a>
      <a href="#contact">Contact</a>
    </nav>

    <div class="header-actions">
      <button class="cart-btn" id="cartBtn" aria-label="Open bag">
        <span>Bag</span>
        <span class="cart-count" id="cartCount" data-empty="true">0</span>
      </button>
      <button class="nav-toggle" id="navToggle" aria-label="Menu" aria-expanded="false"><span></span></button>
    </div>
  </div>
</header>

<main id="home">

  <!-- title only — products come straight after -->
  <section class="hero">
    <div class="wrap hero__inner">
      <span class="eyebrow">Anime Addicts</span>
      <h1>Anime <em>Addicts</em></h1>
      <p>Hand-picked anime pieces, made to be worn.</p>
      <div class="hero__actions">
        <a class="btn btn--light" href="#shop">Shop the drop</a>
      </div>
    </div>
  </section>

  <section class="section collection" id="shop">
    <div class="wrap">
      <div class="collection-head reveal">
        <div>
          <span class="eyebrow">In stock</span>
          <h2>The Collection</h2>
        </div>
        <div class="meta">1 piece · worldwide shipping</div>
      </div>

      <article class="feature reveal">
        <a class="feature__media" href="#/product?id=black-clover-ring" aria-label="Black Clover ring">
          <span class="feature__badge">Best seller</span>
          <img src="img/ring-black-clover.jpg" alt="Black Clover ring with the Black Bulls crest next to Asta" loading="eager">
        </a>

        <div class="feature__info">
          <div class="swatch-row">
            <span class="tag">Black Clover</span>
            <span class="tag">Adjustable</span>
          </div>
          <h3>Black Clover Ring</h3>
          <p class="desc">Silver-tone open band with the Black Bulls crest — the ring Asta would never take off.</p>
          <div class="price">$25 <small>Free DM checkout</small></div>
          <div class="feature__actions">
            <button class="btn" data-add="black-clover-ring">Add to bag</button>
            <a class="btn btn--ghost" href="#/product?id=black-clover-ring">Details</a>
          </div>
          <p class="note-line">Order by DM on Instagram — we reply in minutes.</p>
        </div>
      </article>

      <div class="next-strip reveal">
        <span>More pieces are on the way — figures, jewelry and prints.</span>
        <a href="https://ig.me/m/anime_adictsss" target="_blank" rel="noopener">Follow the drops</a>
      </div>
    </div>
  </section>

  <section class="section reviews" id="reviews">
    <div class="wrap">
      <div class="reviews-head reveal">
        <span class="eyebrow">Reviews</span>
        <h2>What collectors say</h2>
        <p>Real words from people who ordered through our DMs.</p>
      </div>

      <div class="reviews-grid">
        <figure class="review reveal">
          <div class="stars" aria-label="5 out of 5">★★★★★</div>
          <blockquote>“Ordered on a whim and it arrived looking exactly like the photos. It hasn’t left my hand since.”</blockquote>
          <figcaption>
            <span class="avatar">SM</span>
            <div class="review__who">Sara M.<span>Verified order</span></div>
          </figcaption>
        </figure>

        <figure class="review reveal">
          <div class="stars" aria-label="5 out of 5">★★★★★</div>
          <blockquote>“The finish feels way more expensive than $25. The crest is sharp, no cheap detailing at all.”</blockquote>
          <figcaption>
            <span class="avatar">OK</span>
            <div class="review__who">Omar K.<span>Verified order</span></div>
          </figcaption>
        </figure>

        <figure class="review reveal">
          <div class="stars" aria-label="5 out of 5">★★★★★</div>
          <blockquote>“Wrapped beautifully and shipped fast. Already eyeing my next piece from them.”</blockquote>
          <figcaption>
            <span class="avatar">RH</span>
            <div class="review__who">Rania H.<span>Verified order</span></div>
          </figcaption>
        </figure>
      </div>
    </div>
  </section>

  <section class="section" id="about">
    <div class="wrap about-grid">
      <div class="about-copy reveal">
        <span class="eyebrow">The shop</span>
        <h2>Small shop, serious collection.</h2>
        <p>Anime Addicts is a tiny, one-person shop for pieces we would keep for ourselves. Everything is checked by hand before it ships — no random dropship stock.</p>
        <p>New pieces land every couple of weeks. If you want something specific, send a DM and we will try to find it.</p>
      </div>

      <div class="values reveal">
        <div class="value">
          <span class="value__icon">✦</span>
          <div><b>Hand-checked</b><small>Every piece opened, inspected and packed by us.</small></div>
        </div>
        <div class="value">
          <span class="value__icon">✈</span>
          <div><b>Worldwide shipping</b><small>Tracked delivery, packed to survive the trip.</small></div>
        </div>
        <div class="value">
          <span class="value__icon">✉</span>
          <div><b>DM checkout</b><small>Order in one message on Instagram. No account needed.</small></div>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="contact" style="padding-top:0">
    <div class="wrap">
      <div class="contact-card reveal">
        <span class="eyebrow" style="color:#d9c9ff">Contact</span>
        <h2>Order in a DM.</h2>
        <p>Tell us what you want, we confirm the total and shipping, and you are done.</p>
        <span class="handle">Instagram · <b>@anime_adictsss</b></span>
        <a class="btn btn--light" href="https://ig.me/m/anime_adictsss" target="_blank" rel="noopener">Message the shop</a>
      </div>
    </div>
  </section>
</main>

<section class="page" id="productPage" hidden>
  <div class="wrap">
    <nav class="crumbs">
      <a href="#/home">Home</a><span>/</span>
      <a href="#/home">Collection</a><span>/</span>
      <span id="crumbName">Product</span>
    </nav>
    <div id="pdpRoot"></div>
  </div>
</section>

<footer class="site-footer">
  <div class="wrap footer-inner">
    <span>© <span id="year">2026</span> Anime Addicts</span>
    <div class="footer-links">
      <a href="#shop">Shop</a>
      <a href="#reviews">Reviews</a>
      <a href="https://ig.me/m/anime_adictsss" target="_blank" rel="noopener">Instagram</a>
    </div>
  </div>
</footer>

<div class="scrim" id="scrim"></div>

<aside class="cart" id="cart" aria-label="Shopping bag" aria-hidden="true">
  <div class="cart__head">
    <h3>Your bag</h3>
    <button class="icon-btn" id="cartClose" aria-label="Close bag">✕</button>
  </div>
  <div class="cart__body" id="cartBody"></div>
  <div class="cart__foot">
    <div class="cart-total"><span>Total</span><strong id="cartTotal">$0</strong></div>
    <button class="btn btn--wide" id="orderBtn">Order via Instagram</button>
    <p class="cart-note">Your order summary is copied, then Instagram opens in a new tab.</p>
  </div>
</aside>

<div class="toast" id="toast" role="status" aria-live="polite"></div>

<script>
"use strict";

/* ============================================================
   Shop settings
   ============================================================ */
const IG = "anime_adictsss";
const IG_LINK = "https://ig.me/m/" + IG;

/* Products — add new pieces here */
const PRODUCTS = [
  {
    id: "black-clover-ring",
    name: "Black Clover Ring",
    price: 25,
    category: "Jewelry",
    badge: "Best seller",
    blurb: "Silver-tone open band with the Black Bulls crest — the ring Asta would never take off.",
    description:
      "A poseable open-band ring carrying the Black Bulls crest in silver-tone metal with black enamel detailing. The band adjusts, so it sits comfortably on any finger and can be shared.",
    images: [
      "img/ring-black-clover.jpg",
      "img/ring-hand.jpg",
      "img/ring-dark.jpg",
      "img/ring-size.jpg"
    ],
    specs: [
      ["Franchise", "Black Clover"],
      ["Band", "Open / adjustable"],
      ["Inner diameter", "1.8 cm"],
      ["Weight", "1.9 g"],
      ["Finish", "Silver-tone with black enamel"]
    ]
  }
];

const money = (n) => "$" + (Number.isInteger(n) ? n : n.toFixed(2));
const byId = (id) => PRODUCTS.find((p) => p.id === id);

/* ============================================================
   Bag
   ============================================================ */
const CART_KEY = "aa_bag_v2";
let cart = readCart();
let toastTimer;

function readCart() {
  try {
    const raw = JSON.parse(localStorage.getItem(CART_KEY) || "[]");
    if (!Array.isArray(raw)) return [];
    return raw.filter((line) => line && byId(line.id) && line.qty > 0);
  } catch (e) {
    return [];
  }
}

function saveCart() {
  try { localStorage.setItem(CART_KEY, JSON.stringify(cart)); } catch (e) {}
  renderCart();
}

function cartCount() {
  return cart.reduce((sum, line) => sum + line.qty, 0);
}

function cartTotal() {
  return cart.reduce((sum, line) => sum + byId(line.id).price * line.qty, 0);
}

function addToCart(id, qty) {
  const product = byId(id);
  if (!product) return;
  const amount = Math.max(1, Number(qty) || 1);
  const line = cart.find((item) => item.id === id);
  if (line) line.qty += amount;
  else cart.push({ id, qty: amount });
  saveCart();
  toast(product.name + " added to your bag");
}

function changeQty(id, delta) {
  const line = cart.find((item) => item.id === id);
  if (!line) return;
  line.qty += delta;
  if (line.qty < 1) cart = cart.filter((item) => item.id !== id);
  saveCart();
  if (viewing && byId(viewing)) renderProduct(byId(viewing));
}

function renderCart() {
  const body = document.getElementById("cartBody");
  const count = cartCount();

  const badge = document.getElementById("cartCount");
  badge.textContent = count;
  badge.dataset.empty = count === 0 ? "true" : "false";

  document.getElementById("cartTotal").textContent = money(cartTotal());
  document.getElementById("orderBtn").disabled = count === 0;

  if (!count) {
    body.innerHTML =
      '<div class="cart-empty"><span>◇</span><p>Your bag is empty.</p>' +
      '<button class="btn btn--ghost" data-goto-shop>Browse the collection</button></div>';
    return;
  }

  body.innerHTML = cart
    .map((line) => {
      const p = byId(line.id);
      return (
        '<div class="cart-item">' +
        '<img src="' + p.images[0] + '" alt="' + p.name + '">' +
        "<div>" +
        '<div class="cart-item__name">' + p.name + "</div>" +
        '<div class="cart-item__price">' + money(p.price) + " each</div>" +
        '<div class="qty">' +
        '<button data-qty="-1" data-id="' + p.id + '" aria-label="Remove one">−</button>' +
        "<span>" + line.qty + "</span>" +
        '<button data-qty="1" data-id="' + p.id + '" aria-label="Add one">+</button>' +
        "</div></div></div>"
      );
    })
    .join("");
}

function openCart() {
  document.getElementById("cart").classList.add("is-on");
  document.getElementById("cart").setAttribute("aria-hidden", "false");
  document.getElementById("scrim").classList.add("is-on");
  document.body.classList.add("no-scroll");
}

function closeCart() {
  document.getElementById("cart").classList.remove("is-on");
  document.getElementById("cart").setAttribute("aria-hidden", "true");
  document.getElementById("scrim").classList.remove("is-on");
  document.body.classList.remove("no-scroll");
}

function toast(message) {
  const el = document.getElementById("toast");
  el.textContent = message;
  el.classList.add("is-on");
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => el.classList.remove("is-on"), 2600);
}

/* ============================================================
   Order by DM
   ============================================================ */
function orderViaInstagram() {
  if (!cartCount()) return;
  const lines = cart.map((line) => {
    const p = byId(line.id);
    return "• " + p.name + " ×" + line.qty + " — " + money(p.price * line.qty);
  });
  const text =
    "Hi Anime Addicts! I would like to order:\n" +
    lines.join("\n") +
    "\n\nTotal: " + money(cartTotal()) +
    "\n\nMy name:\nMy address:";

  const open = () => window.open(IG_LINK, "_blank", "noopener");
  const copied = copy(text);

  if (copied) {
    toast("Order summary copied — paste it in the DM");
    setTimeout(open, 400);
  } else {
    open();
  }
}

function copy(text) {
  try {
    const area = document.createElement("textarea");
    area.value = text;
    area.setAttribute("readonly", "");
    area.style.position = "fixed";
    area.style.top = "-1000px";
    document.body.appendChild(area);
    area.select();
    const ok = document.execCommand("copy");
    document.body.removeChild(area);
    return ok;
  } catch (e) {
    return false;
  }
}

/* ============================================================
   Product page
   ============================================================ */
let viewing = null;

function renderProduct(product) {
  const root = document.getElementById("pdpRoot");
  document.getElementById("crumbName").textContent = product.name;

  const specRows = (product.specs || [])
    .map((row) => "<div><dt>" + row[0] + "</dt><dd>" + row[1] + "</dd></div>")
    .join("");

  const thumbs = product.images
    .map(
      (src, index) =>
        '<button type="button" class="' + (index === 0 ? "is-active" : "") +
        '" data-thumb="' + src + '" aria-label="Photo ' + (index + 1) + '">' +
        '<img src="' + src + '" alt="' + product.name + ' photo ' + (index + 1) + '"></button>'
    )
    .join("");

  root.innerHTML =
    '<div class="pdp">' +
      '<div class="gallery">' +
        '<div class="gallery__main"><img id="mainImg" src="' + product.images[0] + '" alt="' + product.name + '"></div>' +
        '<div class="gallery__thumbs">' + thumbs + "</div>" +
      "</div>" +
      '<div class="pdp__info">' +
        '<div class="swatch-row"><span class="tag">' + product.category + '</span><span class="tag">' + product.badge + "</span></div>" +
        "<h1>" + product.name + "</h1>" +
        '<div class="price">' + money(product.price) + " <small>Free DM checkout</small></div>" +
        '<p class="pdp__desc">' + product.description + "</p>" +
        '<dl class="spec">' + specRows + "</dl>" +
        '<div class="buy-row">' +
          '<div class="qty">' +
            '<button type="button" id="pQtyMinus" aria-label="Remove one">−</button>' +
            '<span id="pQty">1</span>' +
            '<button type="button" id="pQtyPlus" aria-label="Add one">+</button>' +
          "</div>" +
          '<button class="btn" id="pAdd">Add to bag</button>' +
        "</div>" +
        '<div class="assure">' +
          "<span>Worldwide tracked shipping — quoted in the DM.</span>" +
          "<span>Questions or sizing help? Message @anime_adictsss.</span>" +
        "</div>" +
      "</div>" +
    "</div>";

  let qty = 1;
  const qtyEl = document.getElementById("pQty");

  document.getElementById("pQtyMinus").addEventListener("click", () => {
    qty = Math.max(1, qty - 1);
    qtyEl.textContent = qty;
  });
  document.getElementById("pQtyPlus").addEventListener("click", () => {
    qty = Math.min(20, qty + 1);
    qtyEl.textContent = qty;
  });
  document.getElementById("pAdd").addEventListener("click", () => addToCart(product.id, qty));

  root.querySelectorAll("[data-thumb]").forEach((btn) => {
    btn.addEventListener("click", () => {
      document.getElementById("mainImg").src = btn.dataset.thumb;
      root.querySelectorAll("[data-thumb]").forEach((b) => b.classList.remove("is-active"));
      btn.classList.add("is-active");
    });
  });
}

/* ============================================================
   Router
   ============================================================ */
function route() {
  const hash = window.location.hash || "#/home";
  const match = hash.match(/^#\/product\?id=([\w-]+)/);

  if (match && byId(match[1])) {
    viewing = match[1];
    document.getElementById("home").hidden = true;
    document.getElementById("productPage").hidden = false;
    renderProduct(byId(viewing));
    window.scrollTo(0, 0);
    revealNow();
    return;
  }

  if (hash.startsWith("#/product")) {
    window.location.hash = "#/home";
    return;
  }

  viewing = null;
  document.getElementById("home").hidden = false;
  document.getElementById("productPage").hidden = true;

  const target = hash === "#/home" ? "" : hash.replace(/^#\/?/, "");
  const section = target ? document.getElementById(target) : null;
  if (section) {
    requestAnimationFrame(() => section.scrollIntoView({ behavior: "smooth", block: "start" }));
  }
}

/* ============================================================
   Reveal on scroll
   ============================================================ */
let observer = null;

function setupReveal() {
  const items = document.querySelectorAll(".reveal");
  if (!("IntersectionObserver" in window)) {
    items.forEach((el) => el.classList.add("is-in"));
    return;
  }
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add("is-in");
          observer.unobserve(entry.target);
        }
      });
    },
    { rootMargin: "0px 0px -8% 0px", threshold: 0.08 }
  );
  items.forEach((el) => {
    if (!el.classList.contains("is-in")) observer.observe(el);
  });

  /* safety net: nothing ever stays invisible */
  setTimeout(() => {
    document.querySelectorAll(".reveal").forEach((el) => el.classList.add("is-in"));
  }, 2600);
}

function revealNow() {
  document.querySelectorAll(".reveal").forEach((el) => {
    const box = el.getBoundingClientRect();
    if (box.top < window.innerHeight * 0.92) el.classList.add("is-in");
  });
}

/* ============================================================
   Init
   ============================================================ */
document.getElementById("year").textContent = new Date().getFullYear();

document.getElementById("cartBtn").addEventListener("click", openCart);
document.getElementById("cartClose").addEventListener("click", closeCart);
document.getElementById("scrim").addEventListener("click", closeCart);
document.getElementById("orderBtn").addEventListener("click", orderViaInstagram);

document.addEventListener("keydown", (event) => {
  if (event.key === "Escape") closeCart();
});

document.addEventListener("click", (event) => {
  const addBtn = event.target.closest("[data-add]");
  if (addBtn) {
    addToCart(addBtn.dataset.add, 1);
    openCart();
    return;
  }

  const qtyBtn = event.target.closest("[data-qty]");
  if (qtyBtn) {
    changeQty(qtyBtn.dataset.id, Number(qtyBtn.dataset.qty));
    return;
  }

  if (event.target.closest("[data-goto-shop]")) {
    closeCart();
    document.getElementById("shop").scrollIntoView({ behavior: "smooth" });
    return;
  }

  if (event.target.closest(".main-nav a")) {
    document.getElementById("nav").classList.remove("is-open");
    document.getElementById("navToggle").setAttribute("aria-expanded", "false");
  }
});

document.getElementById("navToggle").addEventListener("click", () => {
  const nav = document.getElementById("nav");
  const open = nav.classList.toggle("is-open");
  document.getElementById("navToggle").setAttribute("aria-expanded", open ? "true" : "false");
});

window.addEventListener("hashchange", route);
window.addEventListener("scroll", () => {
  document.querySelector(".site-header").classList.toggle("is-stuck", window.scrollY > 12);
}, { passive: true });

renderCart();
setupReveal();
route();
requestAnimationFrame(revealNow);
</script>
</body>
</html>
