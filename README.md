<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Miles of Dreams Foundation — Lighting Brighter Futures</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400;1,500&family=Outfit:wght@200;300;400;500;600;700&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<style>
:root {
  --night-deep: #060a1f;
  --night: #0a0e27;
  --night-mid: #131841;
  --night-light: #1c2356;
  --gold: #f4d35e;
  --gold-bright: #ffd966;
  --gold-warm: #fcb045;
  --gold-deep: #c8961f;
  --cream: #fef9e7;
  --moon: #f5f1d8;
  --star: #fff8d6;
  --teal: #4a9b8e;
}

* { box-sizing: border-box; }
html { scroll-behavior: smooth; }

body {
  margin: 0;
  font-family: 'Outfit', sans-serif;
  background: var(--night-deep);
  color: var(--cream);
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}

::-webkit-scrollbar { width: 10px; }
::-webkit-scrollbar-track { background: var(--night-deep); }
::-webkit-scrollbar-thumb { background: var(--gold-deep); border-radius: 5px; }
::-webkit-scrollbar-thumb:hover { background: var(--gold); }
::selection { background: var(--gold); color: var(--night-deep); }

/* ============ NAV ============ */
.nav {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  padding: 1.5rem 3rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  transition: all 0.4s ease;
}
.nav.scrolled {
  background: rgba(6, 10, 31, 0.88);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  padding: 1rem 3rem;
  border-bottom: 1px solid rgba(244, 211, 94, 0.12);
}
.nav-logo {
  display: flex;
  align-items: center;
  gap: 0.7rem;
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.5rem;
  color: var(--cream);
  font-weight: 500;
  text-decoration: none;
  letter-spacing: 0.01em;
}
.nav-logo .star-icon {
  color: var(--gold);
  font-size: 1rem;
  filter: drop-shadow(0 0 8px rgba(244, 211, 94, 0.6));
}
.nav-logo em { color: var(--gold); font-style: italic; }
.nav-menu {
  display: flex;
  gap: 2.5rem;
  align-items: center;
}
.nav-menu a {
  color: rgba(254, 249, 231, 0.82);
  text-decoration: none;
  font-size: 0.82rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  font-weight: 400;
  position: relative;
  transition: color 0.3s ease;
}
.nav-menu a::after {
  content: '';
  position: absolute;
  bottom: -6px;
  left: 0;
  width: 0;
  height: 1px;
  background: var(--gold);
  transition: width 0.3s ease;
}
.nav-menu a:hover { color: var(--gold); }
.nav-menu a:hover::after { width: 100%; }
.nav-cta {
  background: var(--gold);
  color: var(--night-deep);
  padding: 0.65rem 1.5rem;
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.78rem;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  text-decoration: none;
  transition: all 0.3s ease;
  border: 1px solid var(--gold);
}
.nav-cta:hover {
  background: var(--gold-bright);
  transform: translateY(-1px);
  box-shadow: 0 8px 24px rgba(244, 211, 94, 0.35);
}
.menu-toggle {
  display: none;
  background: none;
  border: none;
  color: var(--cream);
  font-size: 1.3rem;
  cursor: pointer;
}
@media (max-width: 900px) {
  .nav, .nav.scrolled { padding: 1rem 1.5rem; }
  .nav-menu { display: none; }
  .nav-cta { display: none; }
  .menu-toggle { display: block; }
}

/* ============ HERO ============ */
.hero {
  min-height: 100vh;
  position: relative;
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  overflow: hidden;
  align-items: stretch;
}
@media (max-width: 900px) {
  .hero { 
    grid-template-columns: 1fr; 
    grid-template-rows: 60vh auto; 
  }
}
.night-scene {
  position: relative;
  background:
    radial-gradient(ellipse at 70% 18%, rgba(74, 89, 167, 0.18), transparent 55%),
    radial-gradient(ellipse at 30% 80%, rgba(28, 35, 86, 0.6), transparent 60%),
    linear-gradient(180deg, #050818 0%, #0a0e27 30%, #131841 60%, #1c2356 85%, #0a1428 100%);
  overflow: hidden;
  min-height: 100vh;
}
@media (max-width: 900px) {
  .night-scene { min-height: 60vh; }
}
#starfield {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
}
.moon {
  position: absolute;
  top: 13%;
  right: 16%;
  width: 120px;
  height: 120px;
  border-radius: 50%;
  background: radial-gradient(circle at 35% 35%, #fffef0 0%, #f5f1d8 38%, #e8dca5 70%, #c8b878 100%);
  box-shadow:
    0 0 60px rgba(245, 241, 216, 0.55),
    0 0 130px rgba(245, 241, 216, 0.28),
    0 0 220px rgba(244, 211, 94, 0.18),
    inset -12px -12px 24px rgba(0,0,0,0.18);
  animation: moonFloat 8s ease-in-out infinite;
  z-index: 2;
}
.moon::before {
  content: '';
  position: absolute;
  top: 28%;
  left: 32%;
  width: 20px;
  height: 20px;
  border-radius: 50%;
  background: rgba(180, 165, 110, 0.4);
}
.moon::after {
  content: '';
  position: absolute;
  top: 58%;
  left: 56%;
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: rgba(180, 165, 110, 0.32);
}
@keyframes moonFloat {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-12px); }
}
.water {
  position: absolute;
  bottom: 0;
  left: 0;
  right: 0;
  height: 36%;
  background: linear-gradient(180deg,
    rgba(28, 35, 86, 0.35) 0%,
    rgba(10, 20, 40, 0.7) 50%,
    rgba(6, 10, 31, 0.96) 100%);
  overflow: hidden;
}
.water-line {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(244, 211, 94, 0.5), rgba(245, 241, 216, 0.35), rgba(244, 211, 94, 0.5), transparent);
}
.water::before {
  content: '';
  position: absolute;
  top: 0;
  left: -50%;
  width: 200%;
  height: 2px;
  background: linear-gradient(90deg, transparent, rgba(244, 211, 94, 0.35), transparent);
  animation: waterShimmer 5s ease-in-out infinite;
}
.moon-reflection {
  position: absolute;
  top: 5%;
  right: 12%;
  width: 90px;
  height: 80%;
  background: radial-gradient(ellipse at top, rgba(245, 241, 216, 0.22), rgba(245, 241, 216, 0.06) 50%, transparent 80%);
  filter: blur(6px);
  animation: moonReflect 6s ease-in-out infinite;
  transform-origin: top;
}
@keyframes waterShimmer {
  0%, 100% { transform: translateX(0); opacity: 0.5; }
  50% { transform: translateX(15%); opacity: 1; }
}
@keyframes moonReflect {
  0%, 100% { transform: scaleY(1) scaleX(1); opacity: 0.7; }
  50% { transform: scaleY(1.15) scaleX(0.95); opacity: 1; }
}
.water-waves {
  position: absolute;
  inset: 0;
  background-image:
    repeating-linear-gradient(180deg, transparent 0px, transparent 18px, rgba(244, 211, 94, 0.04) 19px, rgba(244, 211, 94, 0.04) 20px);
  animation: waveShift 8s linear infinite;
}
@keyframes waveShift {
  0% { background-position: 0 0; }
  100% { background-position: 0 20px; }
}

/* Hero foundation name */
.hero-name {
  position: absolute;
  bottom: 22%;
  left: 0;
  right: 0;
  text-align: center;
  z-index: 5;
  padding: 0 2rem;
  pointer-events: none;
}
.hero-name .tag {
  font-size: 0.78rem;
  letter-spacing: 0.45em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 1.2rem;
  opacity: 0.9;
  font-weight: 400;
}
.hero-name h1 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.8rem, 6vw, 5.5rem);
  font-weight: 500;
  line-height: 0.95;
  color: var(--cream);
  margin: 0;
  letter-spacing: -0.015em;
  text-shadow: 0 4px 30px rgba(6, 10, 31, 0.6);
}
.hero-name h1 .accent {
  font-style: italic;
  color: var(--gold);
  font-weight: 400;
}
.hero-name .sub {
  margin-top: 1.4rem;
  font-size: 0.82rem;
  letter-spacing: 0.35em;
  text-transform: uppercase;
  color: rgba(254, 249, 231, 0.65);
}

/* Right purpose panel */
.purpose-panel {
  position: relative;
  background:
    radial-gradient(circle at 120% 30%, rgba(244, 211, 94, 0.08), transparent 60%),
    linear-gradient(135deg, #0a0e27 0%, #131841 100%);
  display: flex;
  flex-direction: column;
  justify-content: center;
  padding: 4rem 3.5rem;
  border-left: 1px solid rgba(244, 211, 94, 0.15);
  min-height: 100vh;
  box-sizing: border-box;
}
@media (max-width: 900px) {
  .purpose-panel { 
    padding: 4rem 1.8rem; 
    border-left: none; 
    border-top: 1px solid rgba(244, 211, 94, 0.15); 
    min-height: auto; 
  }
}
.purpose-panel .label {
  font-size: 0.72rem;
  letter-spacing: 0.45em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 1.6rem;
  display: flex;
  align-items: center;
  gap: 1rem;
  font-weight: 500;
}
.purpose-panel .label::before {
  content: '';
  width: 32px;
  height: 1px;
  background: var(--gold);
}
.purpose-panel h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(1.85rem, 3vw, 2.7rem);
  font-weight: 400;
  line-height: 1.18;
  color: var(--gold);
  margin: 0 0 2rem 0;
  letter-spacing: -0.005em;
}
.purpose-panel h2 em {
  color: var(--cream);
  font-style: italic;
}
.purpose-panel p {
  font-size: 1rem;
  line-height: 1.85;
  color: rgba(254, 249, 231, 0.78);
  margin-bottom: 1.2rem;
}
.purpose-actions {
  margin-top: 2.5rem;
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}
.btn-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  background: var(--gold);
  color: var(--night-deep);
  padding: 1rem 1.9rem;
  border-radius: 999px;
  font-weight: 600;
  font-size: 0.88rem;
  letter-spacing: 0.06em;
  text-decoration: none;
  border: 1px solid var(--gold);
  transition: all 0.3s ease;
  cursor: pointer;
  font-family: inherit;
}
.btn-primary:hover {
  background: var(--gold-bright);
  transform: translateY(-2px);
  box-shadow: 0 12px 32px rgba(244, 211, 94, 0.35);
}
.btn-ghost {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  background: transparent;
  color: var(--cream);
  padding: 1rem 1.9rem;
  border-radius: 999px;
  font-weight: 500;
  font-size: 0.88rem;
  letter-spacing: 0.06em;
  text-decoration: none;
  border: 1px solid rgba(254, 249, 231, 0.3);
  transition: all 0.3s ease;
  cursor: pointer;
  font-family: inherit;
}
.btn-ghost:hover {
  border-color: var(--gold);
  color: var(--gold);
}

/* ============ SECTIONS ============ */
.section {
  padding: 8rem 3rem;
  position: relative;
}
@media (max-width: 900px) {
  .section { padding: 5rem 1.5rem; }
}
.section-tag {
  font-size: 0.72rem;
  letter-spacing: 0.4em;
  text-transform: uppercase;
  color: var(--gold);
  display: inline-flex;
  align-items: center;
  gap: 1rem;
  margin-bottom: 1.5rem;
  font-weight: 500;
}
.section-tag::before {
  content: '';
  width: 32px;
  height: 1px;
  background: var(--gold);
}
.section-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.2rem, 4.5vw, 4rem);
  font-weight: 400;
  line-height: 1.1;
  margin: 0 0 1.5rem 0;
  color: var(--cream);
  letter-spacing: -0.02em;
}
.section-title em {
  font-style: italic;
  color: var(--gold);
}

/* ABOUT */
.about {
  background: linear-gradient(180deg, var(--night-deep) 0%, var(--night) 100%);
  position: relative;
  overflow: hidden;
}
.about::before {
  content: '';
  position: absolute;
  top: 10%;
  right: -5%;
  width: 400px;
  height: 400px;
  background: radial-gradient(circle, rgba(244, 211, 94, 0.06), transparent 70%);
  pointer-events: none;
}
.about-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: center;
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}
@media (max-width: 900px) {
  .about-grid { grid-template-columns: 1fr; gap: 3rem; }
}
.about-text p {
  font-size: 1.05rem;
  line-height: 1.85;
  color: rgba(254, 249, 231, 0.78);
  margin-bottom: 1.2rem;
}
.about-text p strong {
  color: var(--gold);
  font-weight: 500;
}
.about-visual {
  position: relative;
  aspect-ratio: 4/5;
  max-height: 650px;
  width: 100%;
  border-radius: 6px;
  overflow: hidden;
}
@media (max-width: 900px) {
  .about-visual {
    aspect-ratio: 16/10;
    max-height: 400px;
  }
}
.about-visual::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(135deg, transparent 50%, rgba(244, 211, 94, 0.12) 100%);
  z-index: 2;
  pointer-events: none;
}
.about-visual::after {
  content: '';
  position: absolute;
  inset: 0;
  box-shadow: inset 0 0 80px rgba(6, 10, 31, 0.6);
  z-index: 2;
  pointer-events: none;
}
.about-visual img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: brightness(0.88) saturate(1.05);
  transition: transform 1s ease;
}
.about-visual:hover img {
  transform: scale(1.06);
}
.about-visual .frame-deco {
  position: absolute;
  bottom: -20px;
  right: -20px;
  width: 130px;
  height: 130px;
  border-right: 1px solid var(--gold);
  border-bottom: 1px solid var(--gold);
  z-index: 3;
}
.about-visual .frame-deco-2 {
  position: absolute;
  top: -20px;
  left: -20px;
  width: 130px;
  height: 130px;
  border-left: 1px solid var(--gold);
  border-top: 1px solid var(--gold);
  z-index: 3;
}
.about-stats {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  margin-top: 3rem;
  padding-top: 3rem;
  border-top: 1px solid rgba(244, 211, 94, 0.15);
}
@media (max-width: 600px) {
  .about-stats { grid-template-columns: 1fr; gap: 1.5rem; }
}
.about-stat .num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 2.6rem;
  color: var(--gold);
  font-weight: 500;
  line-height: 1;
}
.about-stat .num span { font-size: 1.4rem; color: var(--gold-warm); }
.about-stat .label {
  font-size: 0.78rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(254, 249, 231, 0.6);
  margin-top: 0.6rem;
}

/* PROGRAMS */
.programs {
  background: var(--night);
  position: relative;
}
.programs-bg {
  position: absolute;
  inset: 0;
  background:
    radial-gradient(circle at 20% 30%, rgba(244, 211, 94, 0.06), transparent 50%),
    radial-gradient(circle at 80% 70%, rgba(74, 155, 142, 0.06), transparent 50%);
  pointer-events: none;
}
.programs-header {
  text-align: center;
  max-width: 800px;
  margin: 0 auto 5rem;
  position: relative;
  z-index: 2;
}
.programs-header .section-tag { justify-content: center; }
.programs-header p {
  color: rgba(254, 249, 231, 0.72);
  font-size: 1.1rem;
  line-height: 1.7;
  max-width: 600px;
  margin: 1rem auto 0;
}
.programs-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}
@media (max-width: 900px) {
  .programs-grid { grid-template-columns: 1fr; }
}
.program-card {
  position: relative;
  padding: 3rem 2.5rem;
  background: linear-gradient(180deg, rgba(28, 35, 86, 0.4) 0%, rgba(10, 14, 39, 0.6) 100%);
  border: 1px solid rgba(244, 211, 94, 0.1);
  border-radius: 4px;
  overflow: hidden;
  transition: all 0.5s ease;
}
.program-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background: linear-gradient(90deg, transparent, var(--gold), transparent);
  transform: scaleX(0);
  transition: transform 0.5s ease;
}
.program-card:hover {
  transform: translateY(-8px);
  border-color: rgba(244, 211, 94, 0.35);
  background: linear-gradient(180deg, rgba(28, 35, 86, 0.6) 0%, rgba(10, 14, 39, 0.8) 100%);
}
.program-card:hover::before { transform: scaleX(1); }
.program-icon {
  width: 64px;
  height: 64px;
  border-radius: 50%;
  background: rgba(244, 211, 94, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--gold);
  font-size: 1.6rem;
  margin-bottom: 2rem;
  border: 1px solid rgba(244, 211, 94, 0.25);
  transition: all 0.4s ease;
}
.program-card:hover .program-icon {
  background: var(--gold);
  color: var(--night-deep);
  transform: rotate(8deg) scale(1.05);
  box-shadow: 0 8px 24px rgba(244, 211, 94, 0.35);
}
.program-card h3 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 2rem;
  font-weight: 500;
  color: var(--cream);
  margin: 0 0 1rem 0;
}
.program-card p {
  color: rgba(254, 249, 231, 0.72);
  line-height: 1.75;
  font-size: 0.96rem;
  margin-bottom: 1.5rem;
}
.program-list {
  list-style: none;
  padding: 0;
  margin: 0 0 2rem 0;
}
.program-list li {
  padding: 0.55rem 0;
  color: rgba(254, 249, 231, 0.72);
  font-size: 0.88rem;
  display: flex;
  align-items: center;
  gap: 0.8rem;
  border-bottom: 1px dashed rgba(244, 211, 94, 0.12);
}
.program-list li::before {
  content: '✦';
  color: var(--gold);
  font-size: 0.78rem;
}
.program-link {
  color: var(--gold);
  text-decoration: none;
  font-size: 0.82rem;
  letter-spacing: 0.15em;
  text-transform: uppercase;
  font-weight: 500;
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  transition: gap 0.3s ease;
}
.program-link:hover { gap: 1rem; }

/* IMPACT */
.impact {
  background: linear-gradient(180deg, var(--night) 0%, var(--night-deep) 100%);
  position: relative;
  overflow: hidden;
}
.impact-bg-stars {
  position: absolute;
  inset: 0;
  opacity: 0.6;
  pointer-events: none;
}
.impact-content {
  max-width: 1400px;
  margin: 0 auto;
  position: relative;
  z-index: 2;
}
.impact-intro {
  text-align: center;
  max-width: 800px;
  margin: 0 auto;
}
.impact-intro .section-tag { justify-content: center; }
.impact-intro p {
  color: rgba(254, 249, 231, 0.72);
  font-size: 1.1rem;
  line-height: 1.7;
}
.impact-stats {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2rem;
  margin-top: 4.5rem;
}
@media (max-width: 900px) {
  .impact-stats { grid-template-columns: repeat(2, 1fr); }
}
.impact-stat {
  text-align: center;
  padding: 2.8rem 1.5rem;
  border: 1px solid rgba(244, 211, 94, 0.15);
  background: rgba(10, 14, 39, 0.45);
  border-radius: 4px;
  position: relative;
  transition: all 0.4s ease;
  backdrop-filter: blur(6px);
}
.impact-stat::before {
  content: '';
  position: absolute;
  top: -1px;
  left: 50%;
  transform: translateX(-50%);
  width: 40px;
  height: 2px;
  background: var(--gold);
  opacity: 0;
  transition: opacity 0.4s ease;
}
.impact-stat:hover {
  border-color: rgba(244, 211, 94, 0.45);
  background: rgba(10, 14, 39, 0.75);
  transform: translateY(-5px);
}
.impact-stat:hover::before { opacity: 1; }
.impact-stat .num {
  font-family: 'Cormorant Garamond', serif;
  font-size: 3.6rem;
  font-weight: 500;
  color: var(--gold);
  line-height: 1;
  margin-bottom: 0.6rem;
}
.impact-stat .label {
  font-size: 0.78rem;
  letter-spacing: 0.18em;
  text-transform: uppercase;
  color: rgba(254, 249, 231, 0.7);
}

/* STORIES */
.stories {
  background: var(--night-deep);
  position: relative;
}
.stories-header {
  text-align: center;
  max-width: 800px;
  margin: 0 auto 5rem;
}
.stories-header .section-tag { justify-content: center; }
.stories-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 2rem;
  max-width: 1400px;
  margin: 0 auto;
}
@media (max-width: 900px) {
  .stories-grid { grid-template-columns: 1fr; }
}
.story-card {
  position: relative;
  background: rgba(10, 14, 39, 0.5);
  border: 1px solid rgba(244, 211, 94, 0.1);
  border-radius: 4px;
  overflow: hidden;
  transition: all 0.4s ease;
}
.story-card:hover {
  border-color: rgba(244, 211, 94, 0.35);
  transform: translateY(-5px);
}
.story-img {
  aspect-ratio: 16/10;
  overflow: hidden;
  position: relative;
}
.story-img img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.8s ease;
  filter: brightness(0.9);
}
.story-card:hover .story-img img {
  transform: scale(1.06);
  filter: brightness(1);
}
.story-img::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, transparent 50%, rgba(10, 14, 39, 0.85) 100%);
}
.story-content { padding: 2rem; }
.story-tag {
  font-size: 0.7rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--gold);
  margin-bottom: 0.8rem;
  font-weight: 500;
}
.story-content h4 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.55rem;
  font-weight: 500;
  color: var(--cream);
  margin: 0 0 0.9rem 0;
  line-height: 1.3;
}
.story-content p {
  color: rgba(254, 249, 231, 0.72);
  font-size: 0.92rem;
  line-height: 1.7;
  margin-bottom: 1.2rem;
}
.story-meta {
  display: flex;
  align-items: center;
  gap: 0.8rem;
  padding-top: 1rem;
  border-top: 1px solid rgba(244, 211, 94, 0.12);
}
.story-meta .author {
  font-size: 0.85rem;
  color: var(--cream);
  font-weight: 500;
}
.story-meta .date {
  font-size: 0.75rem;
  color: rgba(254, 249, 231, 0.5);
  margin-left: auto;
}

/* CTA */
.cta {
  background: linear-gradient(135deg, var(--night) 0%, var(--night-mid) 100%);
  position: relative;
  overflow: hidden;
  padding: 7rem 3rem;
}
.cta::before {
  content: '';
  position: absolute;
  top: -50%;
  left: -10%;
  width: 60%;
  height: 200%;
  background: radial-gradient(ellipse, rgba(244, 211, 94, 0.12), transparent 60%);
  pointer-events: none;
}
.cta::after {
  content: '';
  position: absolute;
  bottom: -50%;
  right: -10%;
  width: 60%;
  height: 200%;
  background: radial-gradient(ellipse, rgba(74, 155, 142, 0.1), transparent 60%);
  pointer-events: none;
}
.cta-content {
  max-width: 900px;
  margin: 0 auto;
  text-align: center;
  position: relative;
  z-index: 2;
}
.cta-content .section-tag { justify-content: center; }
.cta-content h2 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(2.5rem, 5vw, 4.5rem);
  font-weight: 400;
  line-height: 1.1;
  color: var(--cream);
  margin: 0 0 1.5rem 0;
  letter-spacing: -0.02em;
}
.cta-content h2 em {
  font-style: italic;
  color: var(--gold);
}
.cta-content > p {
  font-size: 1.1rem;
  color: rgba(254, 249, 231, 0.78);
  line-height: 1.75;
  margin: 0 auto 3rem;
  max-width: 600px;
}
.donate-options {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 1rem;
  max-width: 820px;
  margin: 0 auto 2rem;
}
@media (max-width: 700px) {
  .donate-options { grid-template-columns: repeat(2, 1fr); }
}
.donate-amount {
  padding: 1.3rem 1rem;
  border: 1px solid rgba(244, 211, 94, 0.2);
  background: rgba(10, 14, 39, 0.55);
  color: var(--cream);
  border-radius: 4px;
  cursor: pointer;
  transition: all 0.3s ease;
  text-align: center;
  font-family: 'Cormorant Garamond', serif;
}
.donate-amount .currency {
  font-size: 0.85rem;
  color: rgba(254, 249, 231, 0.5);
  vertical-align: super;
  margin-right: 2px;
}
.donate-amount .value {
  font-size: 1.9rem;
  color: var(--gold);
  font-weight: 500;
}
.donate-amount .impact-text {
  display: block;
  font-family: 'Outfit', sans-serif;
  font-size: 0.74rem;
  color: rgba(254, 249, 231, 0.6);
  margin-top: 0.5rem;
  letter-spacing: 0.04em;
  line-height: 1.4;
}
.donate-amount:hover, .donate-amount.active {
  border-color: var(--gold);
  background: rgba(244, 211, 94, 0.12);
  transform: translateY(-3px);
}
.donate-amount.active .impact-text { color: rgba(254, 249, 231, 0.85); }
.cta-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
  margin-top: 1rem;
}

/* FOOTER */
.footer {
  background: var(--night-deep);
  border-top: 1px solid rgba(244, 211, 94, 0.1);
  padding: 5rem 3rem 2rem;
  position: relative;
}
@media (max-width: 900px) { .footer { padding: 4rem 1.5rem 2rem; } }
.footer-content {
  max-width: 1400px;
  margin: 0 auto;
  display: grid;
  grid-template-columns: 2fr 1fr 1fr 1.5fr;
  gap: 3rem;
  margin-bottom: 4rem;
}
@media (max-width: 900px) {
  .footer-content { grid-template-columns: 1fr 1fr; gap: 2.5rem; }
}
@media (max-width: 600px) {
  .footer-content { grid-template-columns: 1fr; }
}
.footer-brand h3 {
  font-family: 'Cormorant Garamond', serif;
  font-size: 1.85rem;
  color: var(--cream);
  margin: 0 0 1rem 0;
  font-weight: 500;
}
.footer-brand h3 .accent { color: var(--gold); font-style: italic; }
.footer-brand p {
  color: rgba(254, 249, 231, 0.62);
  line-height: 1.7;
  font-size: 0.92rem;
  margin-bottom: 1.5rem;
  max-width: 400px;
}
.footer-social { display: flex; gap: 0.8rem; }
.footer-social a {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  border: 1px solid rgba(244, 211, 94, 0.22);
  display: flex;
  align-items: center;
  justify-content: center;
  color: rgba(254, 249, 231, 0.7);
  text-decoration: none;
  transition: all 0.3s ease;
  font-size: 0.9rem;
}
.footer-social a:hover {
  border-color: var(--gold);
  background: var(--gold);
  color: var(--night-deep);
  transform: translateY(-3px);
}
.footer-col h4 {
  font-size: 0.78rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--gold);
  margin: 0 0 1.5rem 0;
  font-weight: 500;
}
.footer-col ul { list-style: none; padding: 0; margin: 0; }
.footer-col ul li { margin-bottom: 0.85rem; }
.footer-col ul a {
  color: rgba(254, 249, 231, 0.7);
  text-decoration: none;
  font-size: 0.92rem;
  transition: color 0.3s ease;
}
.footer-col ul a:hover { color: var(--gold); }
.footer-newsletter p {
  color: rgba(254, 249, 231, 0.62);
  font-size: 0.92rem;
  line-height: 1.65;
  margin-bottom: 1.2rem;
}
.newsletter-form {
  display: flex;
  background: rgba(10, 14, 39, 0.65);
  border: 1px solid rgba(244, 211, 94, 0.22);
  border-radius: 999px;
  overflow: hidden;
}
.newsletter-form input {
  flex: 1;
  background: transparent;
  border: none;
  outline: none;
  padding: 0.85rem 1.2rem;
  color: var(--cream);
  font-family: 'Outfit', sans-serif;
  font-size: 0.88rem;
  min-width: 0;
}
.newsletter-form input::placeholder { color: rgba(254, 249, 231, 0.4); }
.newsletter-form button {
  background: var(--gold);
  color: var(--night-deep);
  border: none;
  padding: 0 1.4rem;
  cursor: pointer;
  transition: background 0.3s ease;
  font-size: 0.85rem;
}
.newsletter-form button:hover { background: var(--gold-bright); }
.footer-bottom {
  max-width: 1400px;
  margin: 0 auto;
  padding-top: 2rem;
  border-top: 1px solid rgba(244, 211, 94, 0.1);
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
  gap: 1rem;
}
.footer-bottom p {
  color: rgba(254, 249, 231, 0.5);
  font-size: 0.85rem;
  margin: 0;
}
.footer-bottom .links { display: flex; gap: 2rem; flex-wrap: wrap; }
.footer-bottom .links a {
  color: rgba(254, 249, 231, 0.5);
  text-decoration: none;
  font-size: 0.85rem;
  transition: color 0.3s ease;
}
.footer-bottom .links a:hover { color: var(--gold); }

/* Reveal animation */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 1s ease, transform 1s ease;
}
.reveal.in-view { opacity: 1; transform: translateY(0); }

/* Mobile menu */
.mobile-menu {
  position: fixed;
  top: 0;
  right: -100%;
  width: 80%;
  max-width: 350px;
  height: 100vh;
  background: var(--night-deep);
  z-index: 200;
  padding: 5rem 2rem 2rem;
  transition: right 0.4s ease;
  border-left: 1px solid rgba(244, 211, 94, 0.18);
}
.mobile-menu.open { right: 0; }
.mobile-menu a {
  display: block;
  color: var(--cream);
  text-decoration: none;
  padding: 1rem 0;
  font-size: 1.15rem;
  font-family: 'Cormorant Garamond', serif;
  border-bottom: 1px solid rgba(244, 211, 94, 0.1);
  transition: color 0.3s ease;
}
.mobile-menu a:hover { color: var(--gold); }
.mobile-menu-close {
  position: absolute;
  top: 1.5rem;
  right: 1.5rem;
  background: none;
  border: none;
  color: var(--cream);
  font-size: 1.5rem;
  cursor: pointer;
}
.menu-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.65);
  z-index: 150;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.4s ease;
}
.menu-overlay.open { opacity: 1; pointer-events: auto; }

/* Toast */
.toast {
  position: fixed;
  bottom: 30px;
  left: 50%;
  transform: translateX(-50%) translateY(120px);
  background: var(--gold);
  color: var(--night-deep);
  padding: 1rem 2rem;
  border-radius: 999px;
  font-weight: 500;
  font-size: 0.9rem;
  z-index: 1000;
  transition: transform 0.4s cubic-bezier(0.34, 1.56, 0.64, 1);
  box-shadow: 0 12px 32px rgba(244, 211, 94, 0.4);
  max-width: 90%;
  text-align: center;
}
.toast.show { transform: translateX(-50%) translateY(0); }

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
</head>
<body>

<!-- NAV -->
<nav class="nav" id="nav">
  <a href="#home" class="nav-logo">
    <i class="fas fa-star star-icon"></i>
    <span>Miles of <em>Dreams</em></span>
  </a>
  <div class="nav-menu">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#programs">Programs</a>
    <a href="#impact">Impact</a>
    <a href="#stories">Stories</a>
    <a href="#contact">Contact</a>
  </div>
  <a href="#donate" class="nav-cta">Donate</a>
  <button class="menu-toggle" id="menuToggle" aria-label="Open menu"><i class="fas fa-bars"></i></button>
</nav>

<!-- MOBILE MENU -->
<div class="menu-overlay" id="menuOverlay"></div>
<aside class="mobile-menu" id="mobileMenu">
  <button class="mobile-menu-close" id="menuClose" aria-label="Close menu"><i class="fas fa-times"></i></button>
  <a href="#home">Home</a>
  <a href="#about">About</a>
  <a href="#programs">Programs</a>
  <a href="#impact">Impact</a>
  <a href="#stories">Stories</a>
  <a href="#contact">Contact</a>
  <a href="#donate" style="color: var(--gold); font-weight: 600;">Donate Now</a>
</aside>

<!-- HERO -->
<section class="hero" id="home">
  <div class="night-scene">
    <canvas id="starfield"></canvas>
    <div class="moon"></div>
    <div class="water">
      <div class="water-line"></div>
      <div class="water-waves"></div>
      <div class="moon-reflection"></div>
    </div>
    <div class="hero-name">
      <div class="tag">— A Foundation of Hope —</div>
      <h1>Miles of<br><span class="accent">Dreams</span> Foundation</h1>
      <div class="sub">Lighting the way to brighter futures</div>
    </div>
  </div>
  <div class="purpose-panel">
    <div class="label">Our Purpose</div>
    <h2>Every family, every child, every creature deserves <em>a chance to dream</em> — and the means to live those dreams.</h2>
    <p>We walk alongside families, children, and animals in need, providing the essential support that turns survival into hope, and hope into a brighter tomorrow.</p>
    <p>From warm meals and safe shelter to education, healing, and lifelong care — every mile we journey together brings a dream closer to home.</p>
    <div class="purpose-actions">
      <a href="#donate" class="btn-primary">
        <i class="fas fa-heart"></i>
        Become a Dream Maker
      </a>
      <a href="#about" class="btn-ghost">
        Our Story
        <i class="fas fa-arrow-right"></i>
      </a>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section class="section about" id="about">
  <div class="about-grid">
    <div class="about-text reveal">
      <div class="section-tag">Who We Are</div>
      <h2 class="section-title">A small wish, a <em>miles-long</em> journey of hope.</h2>
      <p>Founded in 2014, <strong>Miles of Dreams Foundation</strong> began with a single belief: that no distance is too great when love leads the way. What started as one family's mission to feed five children in their village has grown into a global movement of compassion.</p>
      <p>Today, we work across <strong>27 communities</strong> on three continents, weaving a safety net for those who fall through the cracks — families facing hardship, children without advocates, and animals without voices.</p>
      <p>We don't just provide aid. We provide presence. We provide dignity. We provide the quiet reassurance that someone, somewhere, cares enough to stay.</p>
      <div class="about-stats">
        <div class="about-stat">
          <div class="num">11<span>+</span></div>
          <div class="label">Years of Service</div>
        </div>
        <div class="about-stat">
          <div class="num">27</div>
          <div class="label">Communities</div>
        </div>
        <div class="about-stat">
          <div class="num">180<span>k</span></div>
          <div class="label">Lives Touched</div>
        </div>
      </div>
    </div>
    <div class="about-visual reveal">
      <div class="frame-deco-2"></div>
      <img src="https://picsum.photos/seed/dreams-charity-family/800/1000.jpg" alt="A family supported by the foundation sharing a moment of hope">
      <div class="frame-deco"></div>
    </div>
  </div>
</section>

<!-- PROGRAMS -->
<section class="section programs" id="programs">
  <div class="programs-bg"></div>
  <div class="programs-header reveal">
    <div class="section-tag">What We Do</div>
    <h2 class="section-title">Three pillars, <em>one shared horizon</em>.</h2>
    <p>Our work flows from a simple conviction: every living being deserves warmth, safety, and the chance to flourish. We focus our care where it matters most.</p>
  </div>
  <div class="programs-grid">
    <article class="program-card reveal">
      <div class="program-icon"><i class="fas fa-house-chimney-heart"></i></div>
      <h3>Families</h3>
      <p>Walking with families through hardship — because no parent should face the night alone.</p>
      <ul class="program-list">
        <li>Emergency food &amp; shelter</li>
        <li>Job training &amp; placement</li>
        <li>Utility &amp; rent assistance</li>
        <li>Holiday meals &amp; gifts</li>
      </ul>
      <a href="#" class="program-link">Support Families <i class="fas fa-arrow-right"></i></a>
    </article>
    <article class="program-card reveal">
      <div class="program-icon"><i class="fas fa-child-reaching"></i></div>
      <h3>Children</h3>
      <p>Nurturing young dreamers with the tools, love, and safety they need to rise.</p>
      <ul class="program-list">
        <li>Education &amp; scholarships</li>
        <li>Mentorship programs</li>
        <li>Health &amp; wellness care</li>
        <li>After-school enrichment</li>
      </ul>
      <a href="#" class="program-link">Empower Children <i class="fas fa-arrow-right"></i></a>
    </article>
    <article class="program-card reveal">
      <div class="program-icon"><i class="fas fa-paw"></i></div>
      <h3>Animals</h3>
      <p>Protecting the silent ones — providing rescue, sanctuary, and lifelong care.</p>
      <ul class="program-list">
        <li>Rescue &amp; rehabilitation</li>
        <li>Adoption networks</li>
        <li>Sanctuary for seniors</li>
        <li>Spay &amp; neuter clinics</li>
      </ul>
      <a href="#" class="program-link">Help Animals <i class="fas fa-arrow-right"></i></a>
    </article>
  </div>
</section>

<!-- IMPACT -->
<section class="section impact" id="impact">
  <canvas class="impact-bg-stars" id="impactStars"></canvas>
  <div class="impact-content">
    <div class="impact-intro reveal">
      <div class="section-tag">Our Impact</div>
      <h2 class="section-title">Miles walked, <em>dreams realized</em>.</h2>
      <p>Every number here is a story. A family that ate tonight. A child who returned to school. A dog who learned to trust again.</p>
    </div>
    <div class="impact-stats">
      <div class="impact-stat reveal">
        <div class="num" data-count="84320">0</div>
        <div class="label">Meals Served</div>
      </div>
      <div class="impact-stat reveal">
        <div class="num" data-count="2147">0</div>
        <div class="label">Children Sponsored</div>
      </div>
      <div class="impact-stat reveal">
        <div class="num" data-count="1856">0</div>
        <div class="label">Animals Rescued</div>
      </div>
      <div class="impact-stat reveal">
        <div class="num" data-count="412">0</div>
        <div class="label">Families Housed</div>
      </div>
    </div>
  </div>
</section>

<!-- STORIES -->
<section class="section stories" id="stories">
  <div class="stories-header reveal">
    <div class="section-tag">Voices of the Journey</div>
    <h2 class="section-title">Stories written in <em>starlight</em>.</h2>
  </div>
  <div class="stories-grid">
    <article class="story-card reveal">
      <div class="story-img">
        <img src="https://picsum.photos/seed/story-maria-family/800/500.jpg" alt="Maria and her children">
      </div>
      <div class="story-content">
        <div class="story-tag">Family Story</div>
        <h4>Maria found a home before Christmas.</h4>
        <p>After losing her job and her apartment in the same week, Maria and her two children had nowhere to turn. Our rapid-response team stepped in within 48 hours.</p>
        <div class="story-meta">
          <span class="author">Maria G.</span>
          <span class="date">March 2024</span>
        </div>
      </div>
    </article>
    <article class="story-card reveal">
      <div class="story-img">
        <img src="https://picsum.photos/seed/story-amir-school/800/500.jpg" alt="A child at school">
      </div>
      <div class="story-content">
        <div class="story-tag">Child Story</div>
        <h4>Amir's first day of school, at last.</h4>
        <p>At nine years old, Amir had never held a pencil. Today, he's the top of his class and dreams of becoming a doctor who returns to heal his village.</p>
        <div class="story-meta">
          <span class="author">Amir K.</span>
          <span class="date">January 2024</span>
        </div>
      </div>
    </article>
    <article class="story-card reveal">
      <div class="story-img">
        <img src="https://picsum.photos/seed/story-bruno-dog/800/500.jpg" alt="A rescued dog">
      </div>
      <div class="story-content">
        <div class="story-tag">Animal Story</div>
        <h4>Bruno learned to trust again.</h4>
        <p>Found abandoned and afraid, Bruno spent four months in our sanctuary. Today he sleeps at the foot of a child's bed — and never flinches at a gentle hand.</p>
        <div class="story-meta">
          <span class="author">Bruno &amp; Family</span>
          <span class="date">November 2023</span>
        </div>
      </div>
    </article>
  </div>
</section>

<!-- CTA / DONATE -->
<section class="section cta" id="donate">
  <div class="cta-content reveal">
    <div class="section-tag">Be a Dream Maker</div>
    <h2>Walk a mile with us. <em>Change a life forever.</em></h2>
    <p>Your gift becomes warm meals, safe beds, opened books, and healed hearts. Choose your mile — every step carries a dream forward.</p>
    <div class="donate-options">
      <button class="donate-amount" data-amount="25">
        <span class="currency">$</span><span class="value">25</span>
        <span class="impact-text">Feeds a family for a day</span>
      </button>
      <button class="donate-amount active" data-amount="50">
        <span class="currency">$</span><span class="value">50</span>
        <span class="impact-text">School supplies for a child</span>
      </button>
      <button class="donate-amount" data-amount="100">
        <span class="currency">$</span><span class="value">100</span>
        <span class="impact-text">Vet care for a rescue animal</span>
      </button>
      <button class="donate-amount" data-amount="250">
        <span class="currency">$</span><span class="value">250</span>
        <span class="impact-text">Shelters a family for a week</span>
      </button>
    </div>
    <div class="cta-actions">
      <button class="btn-primary" id="donateBtn">
        <i class="fas fa-heart"></i>
        Donate $50 Now
      </button>
      <a href="#contact" class="btn-ghost">
        Volunteer With Us
        <i class="fas fa-arrow-right"></i>
      </a>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer class="footer" id="contact">
  <div class="footer-content">
    <div class="footer-brand">
      <h3>Miles of <span class="accent">Dreams</span></h3>
      <p>Walking alongside families, children, and animals in need — one mile, one dream, one brighter future at a time.</p>
      <div class="footer-social">
        <a href="#" aria-label="Facebook"><i class="fab fa-facebook-f"></i></a>
        <a href="#" aria-label="Instagram"><i class="fab fa-instagram"></i></a>
        <a href="#" aria-label="Twitter"><i class="fab fa-twitter"></i></a>
        <a href="#" aria-label="YouTube"><i class="fab fa-youtube"></i></a>
      </div>
    </div>
    <div class="footer-col">
      <h4>Explore</h4>
      <ul>
        <li><a href="#about">Our Story</a></li>
        <li><a href="#programs">Programs</a></li>
        <li><a href="#impact">Impact</a></li>
        <li><a href="#stories">Stories</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Get Involved</h4>
      <ul>
        <li><a href="#donate">Donate</a></li>
        <li><a href="#">Volunteer</a></li>
        <li><a href="#">Partner With Us</a></li>
        <li><a href="#">Careers</a></li>
      </ul>
    </div>
    <div class="footer-newsletter">
      <h4>Dream Letter</h4>
      <p>Receive stories of hope, impact updates, and ways to help — once a month, never more.</p>
      <form class="newsletter-form" id="newsletterForm">
        <input type="email" placeholder="Your email address" required aria-label="Email address">
        <button type="submit" aria-label="Subscribe"><i class="fas fa-paper-plane"></i></button>
      </form>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2024 Miles of Dreams Foundation. A 501(c)(3) non-profit organization.</p>
    <div class="links">
      <a href="#">Privacy</a>
      <a href="#">Terms</a>
      <a href="#">Annual Report</a>
    </div>
  </div>
</footer>

<!-- TOAST -->
<div class="toast" id="toast" role="status" aria-live="polite">Thank you for joining the journey of dreams.</div>

<script>
// ============ STARFIELD (Hero) ============
const canvas = document.getElementById('starfield');
const ctx = canvas.getContext('2d');
let stars = [];
let shootingStars = [];

function resizeCanvas() {
  const rect = canvas.parentElement.getBoundingClientRect();
  canvas.width = Math.max(1, rect.width);
  canvas.height = Math.max(1, rect.height);
  initStars();
}

function initStars() {
  stars = [];
  const count = Math.floor((canvas.width * canvas.height) / 3800);
  for (let i = 0; i < count; i++) {
    stars.push({
      x: Math.random() * canvas.width,
      y: Math.random() * canvas.height * 0.7,
      size: Math.random() * 1.5 + 0.3,
      opacity: Math.random() * 0.8 + 0.2,
      twinkleSpeed: Math.random() * 0.02 + 0.005,
      twinklePhase: Math.random() * Math.PI * 2,
      color: Math.random() > 0.85 ? '#f4d35e' : (Math.random() > 0.5 ? '#fff8d6' : '#e8dfff')
    });
  }
}

function drawStars() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // Nebula glow
  const nebula = ctx.createRadialGradient(
    canvas.width * 0.72, canvas.height * 0.22, 0,
    canvas.width * 0.72, canvas.height * 0.22, Math.max(1, canvas.width * 0.6)
  );
  nebula.addColorStop(0, 'rgba(74, 89, 167, 0.18)');
  nebula.addColorStop(0.5, 'rgba(74, 155, 142, 0.06)');
  nebula.addColorStop(1, 'rgba(0, 0, 0, 0)');
  ctx.fillStyle = nebula;
  ctx.fillRect(0, 0, canvas.width, canvas.height);

  // Stars
  stars.forEach(s => {
    s.twinklePhase += s.twinkleSpeed;
    const twinkle = (Math.sin(s.twinklePhase) + 1) / 2;
    const op = s.opacity * (0.4 + twinkle * 0.6);

    ctx.beginPath();
    ctx.arc(s.x, s.y, Math.max(0.1, s.size), 0, Math.PI * 2);
    ctx.fillStyle = s.color;
    ctx.globalAlpha = op;
    ctx.fill();

    // Glow for brighter stars
    if (s.size > 1) {
      const r = Math.max(0.5, s.size * 3);
      const glow = ctx.createRadialGradient(s.x, s.y, 0, s.x, s.y, r);
      glow.addColorStop(0, s.color);
      glow.addColorStop(1, 'rgba(0,0,0,0)');
      ctx.beginPath();
      ctx.arc(s.x, s.y, r, 0, Math.PI * 2);
      ctx.fillStyle = glow;
      ctx.globalAlpha = op * 0.4;
      ctx.fill();
    }
  });
  ctx.globalAlpha = 1;

  // Shooting stars
  for (let i = shootingStars.length - 1; i >= 0; i--) {
    const ss = shootingStars[i];
    ss.x += ss.vx;
    ss.y += ss.vy;
    ss.life--;

    if (ss.life <= 0 || ss.x > canvas.width || ss.y > canvas.height) {
      shootingStars.splice(i, 1);
      continue;
    }

    const tailX = ss.x - ss.vx * 15;
    const tailY = ss.y - ss.vy * 15;
    const grad = ctx.createLinearGradient(ss.x, ss.y, tailX, tailY);
    grad.addColorStop(0, 'rgba(255, 248, 214, 1)');
    grad.addColorStop(1, 'rgba(255, 248, 214, 0)');
    ctx.strokeStyle = grad;
    ctx.lineWidth = 1.5;
    ctx.beginPath();
    ctx.moveTo(ss.x, ss.y);
    ctx.lineTo(tailX, tailY);
    ctx.stroke();

    ctx.beginPath();
    ctx.arc(ss.x, ss.y, 1.6, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(255, 248, 214, 1)';
    ctx.fill();
  }

  requestAnimationFrame(drawStars);
}

function spawnShootingStar() {
  if (Math.random() > 0.35) return;
  shootingStars.push({
    x: Math.random() * canvas.width * 0.55,
    y: Math.random() * canvas.height * 0.3,
    vx: 4 + Math.random() * 3,
    vy: 1.5 + Math.random() * 1.5,
    life: 70
  });
}

resizeCanvas();
window.addEventListener('resize', resizeCanvas);
drawStars();
setInterval(spawnShootingStar, 3500);

// ============ IMPACT SECTION STARS ============
const impactCanvas = document.getElementById('impactStars');
const ictx = impactCanvas.getContext('2d');
let impactStars = [];

function resizeImpact() {
  const rect = impactCanvas.parentElement.getBoundingClientRect();
  impactCanvas.width = Math.max(1, rect.width);
  impactCanvas.height = Math.max(1, rect.height);
  impactStars = [];
  const count = Math.floor((impactCanvas.width * impactCanvas.height) / 7500);
  for (let i = 0; i < count; i++) {
    impactStars.push({
      x: Math.random() * impactCanvas.width,
      y: Math.random() * impactCanvas.height,
      size: Math.random() * 1.2 + 0.2,
      opacity: Math.random() * 0.6 + 0.2,
      phase: Math.random() * Math.PI * 2,
      speed: Math.random() * 0.015 + 0.003
    });
  }
}

function drawImpactStars() {
  ictx.clearRect(0, 0, impactCanvas.width, impactCanvas.height);
  impactStars.forEach(s => {
    s.phase += s.speed;
    const op = s.opacity * ((Math.sin(s.phase) + 1) / 2 * 0.7 + 0.3);
    ictx.beginPath();
    ictx.arc(s.x, s.y, Math.max(0.1, s.size), 0, Math.PI * 2);
    ictx.fillStyle = `rgba(244, 211, 94, ${op})`;
    ictx.fill();
  });
  requestAnimationFrame(drawImpactStars);
}

resizeImpact();
window.addEventListener('resize', resizeImpact);
drawImpactStars();

// ============ NAV scroll ============
const nav = document.getElementById('nav');
window.addEventListener('scroll', () => {
  if (window.scrollY > 50) nav.classList.add('scrolled');
  else nav.classList.remove('scrolled');
});

// ============ MOBILE MENU ============
const menuToggle = document.getElementById('menuToggle');
const menuClose = document.getElementById('menuClose');
const mobileMenu = document.getElementById('mobileMenu');
const menuOverlay = document.getElementById('menuOverlay');

function openMobileMenu() {
  mobileMenu.classList.add('open');
  menuOverlay.classList.add('open');
  document.body.style.overflow = 'hidden';
}
function closeMobileMenu() {
  mobileMenu.classList.remove('open');
  menuOverlay.classList.remove('open');
  document.body.style.overflow = '';
}

menuToggle.addEventListener('click', openMobileMenu);
menuClose.addEventListener('click', closeMobileMenu);
menuOverlay.addEventListener('click', closeMobileMenu);
mobileMenu.querySelectorAll('a').forEach(a => a.addEventListener('click', closeMobileMenu));

// ============ REVEAL on scroll + COUNTERS ============
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('in-view');
      if (entry.target.classList.contains('impact-stat')) {
        const numEl = entry.target.querySelector('.num');
        if (numEl && !numEl.dataset.animated) {
          numEl.dataset.animated = 'true';
          animateCount(numEl);
        }
      }
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

function animateCount(el) {
  const target = parseInt(el.dataset.count);
  const duration = 2200;
  const start = performance.now();
  function step(now) {
    const elapsed = now - start;
    const progress = Math.min(elapsed / duration, 1);
    const eased = 1 - Math.pow(1 - progress, 3);
    const val = Math.floor(target * eased);
    el.innerHTML = val.toLocaleString();
    if (progress < 1) requestAnimationFrame(step);
  }
  requestAnimationFrame(step);
}

// ============ DONATE amount selection ============
const donateAmounts = document.querySelectorAll('.donate-amount');
const donateBtn = document.getElementById('donateBtn');

donateAmounts.forEach(btn => {
  btn.addEventListener('click', () => {
    donateAmounts.forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    const amt = btn.dataset.amount;
    donateBtn.innerHTML = `<i class="fas fa-heart"></i> Donate $${amt} Now`;
  });
});

donateBtn.addEventListener('click', () => {
  const active = document.querySelector('.donate-amount.active');
  const amt = active ? active.dataset.amount : '50';
  showToast(`Thank you. Your $${amt} gift will help a dream find its way home.`);
});

// ============ NEWSLETTER ============
document.getElementById('newsletterForm').addEventListener('submit', (e) => {
  e.preventDefault();
  showToast("You're on the Dream Letter list. Thank you for walking with us.");
  e.target.reset();
});

// ============ TOAST ============
const toast = document.getElementById('toast');
let toastTimer;
function showToast(msg) {
  toast.textContent = msg;
  toast.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toast.classList.remove('show'), 3800);
}

// ============ Smooth anchor scroll (offset for fixed nav) ============
document.querySelectorAll('a[href^="#"]').forEach(a => {
  a.addEventListener('click', (e) => {
    const href = a.getAttribute('href');
    if (href === '#' || href.length < 2) return;
    const target = document.querySelector(href);
    if (target) {
      e.preventDefault();
      const offset = 70;
      const top = target.getBoundingClientRect().top + window.pageYOffset - offset;
      window.scrollTo({ top, behavior: 'smooth' });
    }
  });
});
</script>

</body>
</html>
