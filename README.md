
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<meta name="description" content="YANS - Création de sites web professionnels pour peintres, artistes, photographes, artisans et indépendants. Votre savoir-faire mérite d'être vu." />
<meta name="theme-color" content="#FFFFFF" />
<title>YANS — Création de sites web pour professionnels</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Space+Grotesk:wght@500;600;700&display=swap" rel="stylesheet">
<style>
/* ============ RESET & BASE ============ */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; -webkit-text-size-adjust: 100%; }
:root {
  --blanc: #FFFFFF;
  --rose: #E11D48;
  --rose-light: #FB7185;
  --rose-dark: #BE123C;
  --rose-bg: #FFF1F2;
  --noir: #111111;
  --gris-bg: #FAFAFA;
  --gris-card: #FFFFFF;
  --gris-texte: #6B7280;
  --border: #F3F4F6;
  --radius: 14px;
  --radius-lg: 22px;
  --transition: cubic-bezier(0.22, 1, 0.36, 1);
}
body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--blanc);
  color: var(--noir);
  line-height: 1.6;
  overflow-x: hidden;
  -webkit-font-smoothing: antialiased;
}
img { max-width: 100%; display: block; }
a { color: inherit; text-decoration: none; }
button { font-family: inherit; cursor: pointer; border: none; background: none; color: inherit; }
h1, h2, h3, h4 { font-family: 'Space Grotesk', 'Inter', sans-serif; font-weight: 700; line-height: 1.15; letter-spacing: -0.02em; }

/* ============ UTILITIES ============ */
.container { width: 100%; max-width: 1240px; margin: 0 auto; padding: 0 24px; }
.section { padding: 120px 0; position: relative; }
.section-label {
  display: inline-flex; align-items: center; gap: 10px;
  font-size: 13px; font-weight: 600; letter-spacing: 0.15em;
  text-transform: uppercase; color: var(--rose);
  margin-bottom: 20px;
}
.section-label::before {
  content: ''; width: 28px; height: 2px; background: var(--rose);
}
.section-title {
  font-size: clamp(2rem, 4.5vw, 3.5rem);
  margin-bottom: 20px;
  color: var(--noir);
}
.section-title .accent { color: var(--rose); }
.section-subtitle {
  font-size: clamp(1rem, 1.3vw, 1.15rem);
  color: var(--gris-texte);
  max-width: 640px;
}
.btn {
  display: inline-flex; align-items: center; gap: 10px;
  padding: 16px 28px; border-radius: 100px;
  font-weight: 600; font-size: 15px;
  transition: all 0.4s var(--transition);
  position: relative; overflow: hidden;
  white-space: nowrap;
}
.btn-primary {
  background: var(--rose); color: var(--blanc);
  box-shadow: 0 8px 30px rgba(225, 29, 72, 0.25);
}
.btn-primary:hover {
  background: var(--rose-dark);
  transform: translateY(-2px);
  box-shadow: 0 12px 40px rgba(225, 29, 72, 0.35);
}
.btn-secondary {
  background: transparent; color: var(--noir);
  border: 1px solid var(--border);
}
.btn-secondary:hover {
  border-color: var(--rose);
  color: var(--rose);
  transform: translateY(-2px);
}
.btn svg { width: 16px; height: 16px; transition: transform 0.3s var(--transition); }
.btn:hover svg { transform: translateX(4px); }

/* ============ HEADER / NAV ============ */
.header {
  position: fixed; top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 18px 0;
  transition: all 0.4s var(--transition);
  background: rgba(255, 255, 255, 0);
  backdrop-filter: blur(0px);
}
.header.scrolled {
  background: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid var(--border);
  padding: 14px 0;
}
.nav { display: flex; align-items: center; justify-content: space-between; }
.logo {
  font-family: 'Space Grotesk', sans-serif;
  font-weight: 700; font-size: 24px;
  letter-spacing: -0.03em;
  display: flex; align-items: center; gap: 4px;
  color: var(--noir);
}
.logo-dot {
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--rose);
  box-shadow: 0 0 12px rgba(225, 29, 72, 0.4);
  margin-left: 2px;
}
.nav-links { display: flex; gap: 36px; align-items: center; }
.nav-links a {
  font-size: 14px; font-weight: 500;
  color: var(--gris-texte);
  transition: color 0.3s;
  position: relative;
}
.nav-links a:hover { color: var(--rose); }
.nav-links a::after {
  content: ''; position: absolute; bottom: -6px; left: 0;
  width: 0; height: 2px; background: var(--rose);
  transition: width 0.3s var(--transition);
}
.nav-links a:hover::after { width: 100%; }
.nav-cta { padding: 10px 20px; font-size: 14px; }

/* Mobile menu */
.menu-toggle {
  display: none;
  width: 44px; height: 44px;
  flex-direction: column; justify-content: center; align-items: center;
  gap: 5px;
  z-index: 110;
}
.menu-toggle span {
  display: block; width: 22px; height: 2px;
  background: var(--noir);
  transition: all 0.3s var(--transition);
  border-radius: 2px;
}
.menu-toggle.active span:nth-child(1) { transform: translateY(7px) rotate(45deg); background: var(--rose); }
.menu-toggle.active span:nth-child(2) { opacity: 0; }
.menu-toggle.active span:nth-child(3) { transform: translateY(-7px) rotate(-45deg); background: var(--rose); }

.mobile-menu {
  position: fixed; top: 0; right: 0;
  width: 100%; height: 100vh;
  background: var(--blanc);
  z-index: 105;
  display: flex; flex-direction: column;
  justify-content: center; align-items: center;
  gap: 28px;
  transform: translateX(100%);
  transition: transform 0.5s var(--transition);
  padding: 80px 24px;
}
.mobile-menu.active { transform: translateX(0); }
.mobile-menu a {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 28px; font-weight: 600;
  color: var(--noir);
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.4s var(--transition);
}
.mobile-menu.active a {
  opacity: 1; transform: translateY(0);
}
.mobile-menu.active a:nth-child(1) { transition-delay: 0.1s; }
.mobile-menu.active a:nth-child(2) { transition-delay: 0.15s; }
.mobile-menu.active a:nth-child(3) { transition-delay: 0.2s; }
.mobile-menu.active a:nth-child(4) { transition-delay: 0.25s; }
.mobile-menu.active a:nth-child(5) { transition-delay: 0.3s; }
.mobile-menu.active a:nth-child(6) { transition-delay: 0.35s; }
.mobile-menu a:hover { color: var(--rose); }

/* ============ HERO ============ */
.hero {
  min-height: 100vh;
  padding: 140px 0 80px;
  position: relative;
  display: flex; align-items: center;
  overflow: hidden;
  background: var(--blanc);
}
.hero::before {
  content: '';
  position: absolute; top: 20%; left: 50%;
  width: 600px; height: 600px;
  background: radial-gradient(circle, rgba(225, 29, 72, 0.08) 0%, transparent 70%);
  transform: translateX(-50%);
  filter: blur(60px);
  pointer-events: none;
  z-index: 0;
}
.hero-grid {
  position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(0,0,0,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.03) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse at center, black 30%, transparent 70%);
  pointer-events: none;
}
.hero-content {
  position: relative; z-index: 2;
  text-align: center;
  max-width: 800px; margin: 0 auto;
}
.hero-badge {
  display: inline-flex; align-items: center; gap: 8px;
  padding: 8px 16px;
  background: var(--rose-bg);
  border: 1px solid rgba(225, 29, 72, 0.2);
  border-radius: 100px;
  font-size: 13px; font-weight: 600;
  color: var(--rose);
  margin-bottom: 32px;
  animation: fadeUp 0.8s var(--transition) 0.1s both;
}
.hero-badge .pulse {
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--rose);
  box-shadow: 0 0 0 0 rgba(225, 29, 72, 0.4);
  animation: pulse 2s infinite;
}
@keyframes pulse {
  0% { box-shadow: 0 0 0 0 rgba(225, 29, 72, 0.4); }
  70% { box-shadow: 0 0 0 12px rgba(225, 29, 72, 0); }
  100% { box-shadow: 0 0 0 0 rgba(225, 29, 72, 0); }
}
.hero h1 {
  font-size: clamp(2.2rem, 6vw, 4.8rem);
  font-weight: 800;
  margin-bottom: 24px;
  letter-spacing: -0.03em;
  color: var(--noir);
  animation: fadeUp 0.8s var(--transition) 0.2s both;
}
.hero h1 .gradient {
  background: linear-gradient(135deg, var(--rose) 0%, var(--rose-light) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  display: inline-block;
}
.hero-subtitle {
  font-size: clamp(1rem, 1.5vw, 1.2rem);
  color: var(--gris-texte);
  max-width: 620px;
  margin: 0 auto 40px;
  animation: fadeUp 0.8s var(--transition) 0.3s both;
}
.hero-cta {
  display: flex; gap: 16px; justify-content: center;
  flex-wrap: wrap;
  animation: fadeUp 0.8s var(--transition) 0.4s both;
}
@keyframes fadeUp {
  from { opacity: 0; transform: translateY(30px); }
  to { opacity: 1; transform: translateY(0); }
}

/* ============ WHY SECTION ============ */
.why { background: var(--blanc); }
.why-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 60px;
}
.why-card {
  padding: 32px 28px;
  background: var(--gris-card);
  border-radius: var(--radius);
  border: 1px solid var(--border);
  transition: all 0.4s var(--transition);
  position: relative;
  overflow: hidden;
}
.why-card::before {
  content: '';
  position: absolute; top: 0; left: 0;
  width: 100%; height: 2px;
  background: linear-gradient(90deg, var(--rose), transparent);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.5s var(--transition);
}
.why-card:hover {
  transform: translateY(-6px);
  border-color: rgba(225, 29, 72, 0.3);
  box-shadow: 0 10px 30px rgba(225, 29, 72, 0.08);
}
.why-card:hover::before { transform: scaleX(1); }
.why-icon {
  width: 48px; height: 48px;
  background: var(--rose-bg);
  border-radius: 12px;
  display: flex; align-items: center; justify-content: center;
  margin-bottom: 20px;
  color: var(--rose);
}
.why-icon svg { width: 24px; height: 24px; }
.why-card h3 { font-size: 1.2rem; margin-bottom: 10px; color: var(--noir); }
.why-card p { color: var(--gris-texte); font-size: 0.95rem; }

/* ============ SERVICES ============ */
.services { background: var(--gris-bg); }
.services-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 16px;
  margin-top: 60px;
}
.service-item {
  padding: 28px;
  background: var(--gris-card);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  display: flex; gap: 18px; align-items: flex-start;
  transition: all 0.3s var(--transition);
}
.service-item:hover {
  background: var(--rose-bg);
  border-color: rgba(225, 29, 72, 0.3);
  transform: translateX(4px);
}
.service-number {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 14px; font-weight: 700;
  color: var(--rose);
  min-width: 32px;
  padding-top: 2px;
}
.service-item h3 { font-size: 1.05rem; margin-bottom: 6px; color: var(--noir); }
.service-item p { color: var(--gris-texte); font-size: 0.9rem; }

/* ============ PRICING ============ */
.pricing { background: var(--blanc); position: relative; }
.pricing::before {
  content: '';
  position: absolute; top: 50%; left: 50%;
  width: 800px; height: 800px;
  background: radial-gradient(circle, rgba(225, 29, 72, 0.06) 0%, transparent 60%);
  transform: translate(-50%, -50%);
  filter: blur(80px);
  pointer-events: none;
}
.pricing-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 20px;
  margin-top: 60px;
  position: relative;
  z-index: 2;
}
.price-card {
  background: var(--gris-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 36px 28px;
  display: flex; flex-direction: column;
  position: relative;
  transition: all 0.4s var(--transition);
}
.price-card:hover {
  transform: translateY(-8px);
  border-color: rgba(225, 29, 72, 0.3);
  box-shadow: 0 10px 30px rgba(0,0,0,0.05);
}
.price-card.featured {
  background: linear-gradient(180deg, var(--rose-bg) 0%, var(--blanc) 100%);
  border: 2px solid var(--rose);
  box-shadow: 0 20px 60px rgba(225, 29, 72, 0.15);
  transform: scale(1.03);
}
.price-card.featured:hover {
  transform: scale(1.03) translateY(-8px);
}
.price-badge {
  position: absolute;
  top: -14px; left: 50%;
  transform: translateX(-50%);
  background: var(--rose);
  color: var(--blanc);
  font-size: 11px; font-weight: 700;
  letter-spacing: 0.15em;
  padding: 6px 16px;
  border-radius: 100px;
  text-transform: uppercase;
  box-shadow: 0 4px 20px rgba(225, 29, 72, 0.4);
}
.price-name {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 14px; font-weight: 600;
  letter-spacing: 0.15em;
  color: var(--gris-texte);
  text-transform: uppercase;
  margin-bottom: 16px;
}
.price-card.featured .price-name { color: var(--rose); }
.price-amount {
  display: flex; align-items: baseline; gap: 4px;
  margin-bottom: 8px;
}
.price-amount .value {
  font-family: 'Space Grotesk', sans-serif;
  font-size: 3rem; font-weight: 700;
  line-height: 1;
  color: var(--noir);
}
.price-card.featured .price-amount .value {
  background: linear-gradient(135deg, var(--rose), var(--rose-dark));
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
.price-amount .currency { font-size: 1.3rem; color: var(--gris-texte); }
.price-desc {
  font-size: 0.9rem;
  color: var(--gris-texte);
  margin-bottom: 28px;
  padding-bottom: 28px;
  border-bottom: 1px solid var(--border);
}
.price-features {
  list-style: none;
  display: flex; flex-direction: column;
  gap: 14px;
  margin-bottom: 32px;
  flex: 1;
}
.price-features li {
  display: flex; align-items: flex-start; gap: 10px;
  font-size: 0.92rem;
  color: var(--noir);
}
.price-features li svg {
  width: 16px; height: 16px;
  color: var(--rose);
  flex-shrink: 0;
  margin-top: 3px;
}
.price-card .btn {
  width: 100%;
  justify-content: center;
  padding: 14px 20px;
}

/* ============ FOR WHO ============ */
.forwho { background: var(--gris-bg); }
.forwho-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
  gap: 20px;
  margin-top: 60px;
}
.forwho-card {
  padding: 40px 32px;
  background: var(--gris-card);
  border-radius: var(--radius-lg);
  border: 1px solid var(--border);
  position: relative;
  overflow: hidden;
  transition: all 0.4s var(--transition);
  min-height: 280px;
  display: flex; flex-direction: column; justify-content: flex-end;
}
.forwho-card::before {
  content: '';
  position: absolute;
  top: -50%; right: -50%;
  width: 200%; height: 200%;
  background: radial-gradient(circle at top right, rgba(225, 29, 72, 0.08) 0%, transparent 50%);
  opacity: 0;
  transition: opacity 0.5s var(--transition);
}
.forwho-card:hover { transform: translateY(-6px); border-color: rgba(225, 29, 72, 0.3); }
.forwho-card:hover::before { opacity: 1; }
.forwho-icon {
  width: 64px; height: 64px;
  background: var(--rose-bg);
  border: 1px solid rgba(225, 29, 72, 0.15);
  border-radius: 16px;
  display: flex; align-items: center; justify-content: center;
  color: var(--rose);
  margin-bottom: 24px;
  position: relative; z-index: 2;
}
.forwho-icon svg { width: 32px; height: 32px; }
.forwho-card h3 { font-size: 1.5rem; margin-bottom: 10px; position: relative; z-index: 2; color: var(--noir); }
.forwho-card p { color: var(--gris-texte); font-size: 0.95rem; position: relative; z-index: 2; }

/* ============ ABOUT ============ */
.about { background: var(--blanc); }
.about-wrapper {
  display: grid;
  grid-template-columns: 1fr 1.2fr;
  gap: 80px;
  align-items: center;
  margin-top: 60px;
}
.about-visual {
  aspect-ratio: 1;
  background: linear-gradient(135deg, var(--rose-bg) 0%, var(--blanc) 100%);
  border-radius: var(--radius-lg);
  border: 1px solid rgba(225, 29, 72, 0.15);
  position: relative;
  overflow: hidden;
  display: flex; align-items: center; justify-content: center;
}
.about-visual::before {
  content: '';
  position: absolute; inset: 0;
  background: radial-gradient(circle at 30% 30%, rgba(225, 29, 72, 0.1) 0%, transparent 60%);
}
.about-logo-big {
  font-family: 'Space Grotesk', sans-serif;
  font-size: clamp(4rem, 10vw, 7rem);
  font-weight: 800;
  letter-spacing: -0.05em;
  background: linear-gradient(135deg, var(--rose) 0%, var(--rose-light) 100%);
  -webkit-background-clip: text;
  background-clip: text;
  -webkit-text-fill-color: transparent;
  position: relative; z-index: 2;
}
.about-text h2 { margin-bottom: 24px; }
.about-text p {
  color: var(--gris-texte);
  font-size: 1.05rem;
  margin-bottom: 20px;
  line-height: 1.7;
}
.about-text p strong { color: var(--noir); font-weight: 600; }
.about-values {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 16px;
  margin-top: 32px;
}
.about-value {
  padding: 16px 20px;
  background: var(--gris-bg);
  border-radius: 12px;
  border: 1px solid var(--border);
  display: flex; align-items: center; gap: 12px;
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--noir);
}
.about-value .dot {
  width: 8px; height: 8px;
  background: var(--rose);
  border-radius: 50%;
  flex-shrink: 0;
}

/* ============ CONTACT ============ */
.contact { background: var(--gris-bg); position: relative; }
.contact-wrapper {
  display: grid;
  grid-template-columns: 1fr 1.3fr;
  gap: 60px;
  margin-top: 60px;
}
.contact-info h3 { font-size: 1.8rem; margin-bottom: 20px; color: var(--noir); }
.contact-info p { color: var(--gris-texte); margin-bottom: 32px; font-size: 1.02rem; }
.contact-details { display: flex; flex-direction: column; gap: 20px; }
.contact-detail {
  display: flex; align-items: center; gap: 16px;
  padding: 18px 20px;
  background: var(--gris-card);
  border-radius: 12px;
  border: 1px solid var(--border);
  transition: all 0.3s;
}
.contact-detail:hover { border-color: rgba(225, 29, 72, 0.3); }
.contact-detail-icon {
  width: 40px; height: 40px;
  background: var(--rose-bg);
  border-radius: 10px;
  display: flex; align-items: center; justify-content: center;
  color: var(--rose);
  flex-shrink: 0;
}
.contact-detail-icon svg { width: 18px; height: 18px; }
.contact-detail-text { font-size: 0.85rem; color: var(--gris-texte); margin-bottom: 2px; }
.contact-detail-value { font-weight: 600; color: var(--noir); font-size: 0.95rem; }

.contact-form {
  background: var(--gris-card);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  padding: 40px;
  box-shadow: 0 10px 40px rgba(0,0,0,0.03);
}
.form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
.form-group { margin-bottom: 16px; }
.form-group label {
  display: block; font-size: 0.85rem; font-weight: 600;
  color: var(--noir); margin-bottom: 8px; letter-spacing: 0.02em;
}
.form-group input, .form-group select, .form-group textarea {
  width: 100%; padding: 14px 16px;
  background: var(--gris-bg);
  border: 1px solid var(--border);
  border-radius: 10px;
  color: var(--noir);
  font-family: inherit; font-size: 0.95rem;
  transition: all 0.3s;
}
.form-group input:focus, .form-group select:focus, .form-group textarea:focus {
  outline: none;
  border-color: var(--rose);
  background: var(--blanc);
  box-shadow: 0 0 0 3px rgba(225, 29, 72, 0.1);
}
.form-group textarea { resize: vertical; min-height: 120px; }
.form-group select {
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23E11D48' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='6 9 12 15 18 9'%3E%3C/polyline%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 16px center;
  padding-right: 40px;
}
.form-submit { width: 100%; justify-content: center; margin-top: 8px; }

/* ============ FOOTER ============ */
.footer {
  background: var(--blanc);
  padding: 80px 0 30px;
  border-top: 1px solid var(--border);
}
.footer-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr 1fr 1fr;
  gap: 60px;
  margin-bottom: 60px;
}
.footer-brand p {
  color: var(--gris-texte);
  font-size: 0.95rem;
  margin-top: 20px;
  max-width: 320px;
  line-height: 1.7;
}
.footer-col h4 {
  font-size: 0.85rem; font-weight: 700;
  letter-spacing: 0.15em; text-transform: uppercase;
  color: var(--noir); margin-bottom: 20px;
}
.footer-col ul { list-style: none; display: flex; flex-direction: column; gap: 12px; }
.footer-col a { color: var(--gris-texte); font-size: 0.92rem; transition: color 0.3s; }
.footer-col a:hover { color: var(--rose); }
.footer-bottom {
  padding-top: 30px;
  border-top: 1px solid var(--border);
  display: flex; justify-content: space-between; align-items: center;
  flex-wrap: wrap; gap: 20px;
  font-size: 0.85rem; color: var(--gris-texte);
}
.footer-bottom-links { display: flex; gap: 24px; }
.footer-bottom-links a:hover { color: var(--rose); }

/* ============ SCROLL ANIMATIONS ============ */
.reveal {
  opacity: 0;
  transform: translateY(40px);
  transition: opacity 0.8s var(--transition), transform 0.8s var(--transition);
}
.reveal.visible { opacity: 1; transform: translateY(0); }

/* ============ RESPONSIVE ============ */
@media (max-width: 1100px) {
  .pricing-grid { grid-template-columns: repeat(2, 1fr); }
  .price-card.featured { transform: scale(1); }
  .price-card.featured:hover { transform: translateY(-8px); }
  .footer-grid { grid-template-columns: 1fr 1fr; gap: 40px; }
}
@media (max-width: 900px) {
  .section { padding: 80px 0; }
  .about-wrapper { grid-template-columns: 1fr; gap: 50px; }
  .about-visual { max-width: 400px; margin: 0 auto; }
  .contact-wrapper { grid-template-columns: 1fr; gap: 40px; }
}
@media (max-width: 768px) {
  .container { padding: 0 20px; }
  .section { padding: 70px 0; }
  .nav-links, .nav-cta { display: none; }
  .menu-toggle { display: flex; }
  .hero { padding: 120px 0 60px; min-height: auto; }
  .hero h1 { font-size: clamp(2rem, 8vw, 3rem); }
  .hero-cta { flex-direction: column; width: 100%; }
  .hero-cta .btn { width: 100%; justify-content: center; }
  .why-grid, .services-grid, .pricing-grid, .forwho-grid { grid-template-columns: 1fr; gap: 16px; margin-top: 40px; }
  .price-card { padding: 32px 24px; }
  .price-amount .value { font-size: 2.5rem; }
  .forwho-card { padding: 32px 24px; min-height: auto; }
  .about-values { grid-template-columns: 1fr; }
  .form-row { grid-template-columns: 1fr; gap: 0; }
  .contact-form { padding: 28px 20px; }
  .footer-grid { grid-template-columns: 1fr; gap: 40px; }
  .footer-bottom { flex-direction: column; text-align: center; }
  .footer-bottom-links { justify-content: center; }
}
@media (max-width: 420px) {
  .price-card { padding: 28px 20px; }
  .price-amount .value { font-size: 2.2rem; }
  .btn { padding: 14px 22px; font-size: 14px; }
}
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
</style>
</head>
<body>

<!-- ============ HEADER ============ -->
<header class="header" id="header">
  <div class="container">
    <nav class="nav">
      <a href="#accueil" class="logo">YANS<span class="logo-dot"></span></a>
      <div class="nav-links">
        <a href="#pourquoi">Pourquoi</a>
        <a href="#services">Services</a>
        <a href="#tarifs">Tarifs</a>
        <a href="#pour-qui">Pour qui</a>
        <a href="#about">À propos</a>
      </div>
      <a href="#contact" class="btn btn-primary nav-cta">Me contacter</a>
      <button class="menu-toggle" id="menuToggle" aria-label="Menu">
        <span></span><span></span><span></span>
      </button>
    </nav>
  </div>
</header>

<!-- Mobile menu -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#accueil">Accueil</a>
  <a href="#pourquoi">Pourquoi</a>
  <a href="#services">Services</a>
  <a href="#tarifs">Tarifs</a>
  <a href="#pour-qui">Pour qui</a>
  <a href="#contact">Contact</a>
</div>

<!-- ============ HERO ============ -->
<section class="hero" id="accueil">
  <div class="hero-grid"></div>
  <div class="container">
    <div class="hero-content">
      <div class="hero-badge">
        <span class="pulse"></span>
        Créateur web indépendant
      </div>
      <h1>Faites découvrir votre <span class="gradient">savoir-faire</span> au monde entier.</h1>
      <p class="hero-subtitle">Un site web professionnel pour présenter vos prestations, valoriser votre travail et attirer de nouveaux clients.</p>
      <div class="hero-cta">
        <a href="#tarifs" class="btn btn-primary">
          Découvrir les offres
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
        </a>
        <a href="#contact" class="btn btn-secondary">Me contacter</a>
      </div>
    </div>
  </div>
</section>

<!-- ============ POURQUOI ============ -->
<section class="section why" id="pourquoi">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Pourquoi un site web</div>
      <h2 class="section-title">Votre activité mérite une <span class="accent">vitrine à votre image.</span></h2>
      <p class="section-subtitle">Un site web, c'est bien plus qu'une page en ligne. C'est un outil qui travaille pour vous, 24h/24, 7j/7.</p>
    </div>
    <div class="why-grid">
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><line x1="2" y1="12" x2="22" y2="12"/><path d="M12 2a15.3 15.3 0 0 1 4 10 15.3 15.3 0 0 1-4 10 15.3 15.3 0 0 1-4-10 15.3 15.3 0 0 1 4-10z"/></svg>
        </div>
        <h3>Être visible sur Internet</h3>
        <p>Vos futurs clients vous cherchent en ligne. Un site web, c'est la première porte d'entrée de votre activité.</p>
      </div>
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
        </div>
        <h3>Présent 24h/24</h3>
        <p>Vos prestations sont consultables à tout moment, même quand vous n'êtes pas disponible.</p>
      </div>
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="3" y="3" width="18" height="18" rx="2" ry="2"/><circle cx="8.5" cy="8.5" r="1.5"/><polyline points="21 15 16 10 5 21"/></svg>
        </div>
        <h3>Montrer vos réalisations</h3>
        <p>Une galerie élégante pour mettre en valeur votre travail et convaincre par l'image.</p>
      </div>
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        </div>
        <h3>Inspirer confiance</h3>
        <p>Un site professionnel rassure immédiatement vos futurs clients et renforce votre crédibilité.</p>
      </div>
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
        </div>
        <h3>Faciliter le contact</h3>
        <p>Un formulaire, un email, un téléphone : vos clients vous contactent en un clic.</p>
      </div>
      <div class="why-card reveal">
        <div class="why-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>
        </div>
        <h3>Vous démarquer</h3>
        <p>Sortez du lot avec une présence en ligne soignée, à la hauteur de votre savoir-faire.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ SERVICES ============ -->
<section class="section services" id="services">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Mes services</div>
      <h2 class="section-title">Ce que je crée <span class="accent">pour vous.</span></h2>
      <p class="section-subtitle">Des sites web pensés pour les professionnels : simples, élégants et efficaces.</p>
    </div>
    <div class="services-grid">
      <div class="service-item reveal">
        <div class="service-number">01</div>
        <div>
          <h3>Sites vitrines</h3>
          <p>Une présentation claire et moderne de votre activité.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">02</div>
        <div>
          <h3>Présentation d'activité</h3>
          <p>Mettez en avant vos services et votre savoir-faire.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">03</div>
        <div>
          <h3>Galeries photos</h3>
          <p>Un espace élégant pour exposer vos réalisations.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">04</div>
        <div>
          <h3>Présentation de prestations</h3>
          <p>Détaillez vos offres pour faciliter le choix de vos clients.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">05</div>
        <div>
          <h3>Formulaires de contact</h3>
          <p>Des moyens simples pour recevoir les demandes.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">06</div>
        <div>
          <h3>Design personnalisé</h3>
          <p>Un site à votre image, pensé pour votre métier.</p>
        </div>
      </div>
      <div class="service-item reveal">
        <div class="service-number">07</div>
        <div>
          <h3>Adaptation mobile</h3>
          <p>Un site parfaitement lisible sur téléphone et tablette.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ TARIFS ============ -->
<section class="section pricing" id="tarifs">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Mes tarifs</div>
      <h2 class="section-title">Des offres <span class="accent">claires et accessibles.</span></h2>
      <p class="section-subtitle">Choisissez la formule adaptée à votre activité. Chaque offre est pensée pour vous apporter un résultat concret.</p>
    </div>
    <div class="pricing-grid">

      <!-- START -->
      <div class="price-card reveal">
        <div class="price-name">Start</div>
        <div class="price-amount">
          <span class="value">34,99</span>
          <span class="currency">€</span>
        </div>
        <p class="price-desc">Idéal pour débuter avec une présence en ligne simple.</p>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
        </ul>
        <a href="#contact" class="btn btn-secondary">Choisir Start</a>
      </div>

      <!-- PRO -->
      <div class="price-card reveal">
        <div class="price-name">Pro</div>
        <div class="price-amount">
          <span class="value">54,99</span>
          <span class="currency">€</span>
        </div>
        <p class="price-desc">Pour les professionnels qui veulent se démarquer.</p>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
        </ul>
        <a href="#contact" class="btn btn-secondary">Choisir Pro</a>
      </div>

      <!-- PREMIUM (featured) -->
      <div class="price-card featured reveal">
        <div class="price-badge">Recommandé</div>
        <div class="price-name">Premium</div>
        <div class="price-amount">
          <span class="value">99,99</span>
          <span class="currency">€</span>
        </div>
        <p class="price-desc">L'offre complète pour une image professionnelle aboutie.</p>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
        </ul>
        <a href="#contact" class="btn btn-primary">Choisir Premium</a>
      </div>

      <!-- ELITE -->
      <div class="price-card reveal">
        <div class="price-name">Elite</div>
        <div class="price-amount">
          <span class="value">124,99</span>
          <span class="currency">€</span>
        </div>
        <p class="price-desc">Pour aller plus loin avec un site sur-mesure.</p>
        <ul class="price-features">
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
          <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg><span>Prestation à définir</span></li>
        </ul>
        <a href="#contact" class="btn btn-secondary">Choisir Elite</a>
      </div>

    </div>
  </div>
</section>

<!-- ============ POUR QUI ============ -->
<section class="section forwho" id="pour-qui">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Pour qui ?</div>
      <h2 class="section-title">Un site pensé pour <span class="accent">votre métier.</span></h2>
      <p class="section-subtitle">Je crée des sites adaptés aux besoins réels des professionnels indépendants.</p>
    </div>
    <div class="forwho-grid">
      <div class="forwho-card reveal">
        <div class="forwho-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 17.5 A3.5 3.5 0 0 0 6.5 21 A3.5 3.5 0 0 0 10 17.5 L10 10 L3 10 Z"/><path d="M14 6 L21 6 L21 21 L14 21 Z"/><path d="M10 10 L14 10 L14 21"/></svg>
        </div>
        <h3>Peintres</h3>
        <p>Un site pour présenter ses chantiers, ses services et ses réalisations.</p>
      </div>
      <div class="forwho-card reveal">
        <div class="forwho-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="13.5" cy="6.5" r=".5"/><circle cx="17.5" cy="10.5" r=".5"/><circle cx="8.5" cy="7.5" r=".5"/><circle cx="6.5" cy="12.5" r=".5"/><path d="M12 2C6.5 2 2 6.5 2 12s4.5 10 10 10c.926 0 1.648-.746 1.648-1.688 0-.437-.18-.835-.437-1.125-.29-.289-.438-.652-.438-1.125a1.64 1.64 0 0 1 1.668-1.668h1.996c3.051 0 5.555-2.503 5.555-5.554C21.965 6.012 17.461 2 12 2z"/></svg>
        </div>
        <h3>Artistes</h3>
        <p>Un espace pour exposer ses créations et développer sa visibilité.</p>
      </div>
      <div class="forwho-card reveal">
        <div class="forwho-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M23 19a2 2 0 0 1-2 2H3a2 2 0 0 1-2-2V8a2 2 0 0 1 2-2h4l2-3h6l2 3h4a2 2 0 0 1 2 2z"/><circle cx="12" cy="13" r="4"/></svg>
        </div>
        <h3>Photographes</h3>
        <p>Une galerie élégante pour mettre en valeur ses clichés et ses prestations.</p>
      </div>
      <div class="forwho-card reveal">
        <div class="forwho-icon">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/></svg>
        </div>
        <h3>Artisans</h3>
        <p>Un site pour présenter son savoir-faire et faciliter les demandes de devis.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ ABOUT ============ -->
<section class="section about" id="about">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Qui suis-je ?</div>
    </div>
    <div class="about-wrapper">
      <div class="about-visual reveal">
        <div class="about-logo-big">YANS</div>
      </div>
      <div class="about-text reveal">
        <h2 class="section-title">Un jeune créateur, <span class="accent">passionné par le web.</span></h2>
        <p>YANS, c'est moi : un jeune créateur de sites web indépendant, passionné par le digital et la création de sites modernes.</p>
        <p>Mon objectif est simple : aider les professionnels et indépendants à <strong>mettre en valeur leur savoir-faire</strong> grâce à un site web soigné, clair et efficace.</p>
        <p>Je ne suis pas une agence, je ne suis pas une équipe. Je suis un créateur investi, à l'écoute, qui travaille directement avec vous pour donner vie à votre projet.</p>
        <div class="about-values">
          <div class="about-value"><span class="dot"></span>Sérieux</div>
          <div class="about-value"><span class="dot"></span>Accessible</div>
          <div class="about-value"><span class="dot"></span>Motivé</div>
          <div class="about-value"><span class="dot"></span>À l'écoute</div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section class="section contact" id="contact">
  <div class="container">
    <div class="reveal">
      <div class="section-label">Contact</div>
      <h2 class="section-title">Parlons de <span class="accent">votre projet.</span></h2>
      <p class="section-subtitle">Une idée, une question, une envie ? Envoyez-moi un message, je vous réponds rapidement.</p>
    </div>
    <div class="contact-wrapper">
      <div class="contact-info reveal">
        <h3>Restons en contact.</h3>
        <p>Je réponds personnellement à chaque demande. N'hésitez pas à me préciser votre activité et votre projet pour que je puisse vous orienter au mieux.</p>
        <div class="contact-details">
          <div class="contact-detail">
            <div class="contact-detail-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
            </div>
            <div>
              <div class="contact-detail-text">Email</div>
              <div class="contact-detail-value">tyslag3@gmail.com</div>
            </div>
          </div>
          <div class="contact-detail">
            <div class="contact-detail-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
            </div>
            <div>
              <div class="contact-detail-text">Instagram</div>
              <div class="contact-detail-value"><a href="https://instagram.com/ateliers.marche" target="_blank" rel="noopener noreferrer" style="color: var(--rose); text-decoration: underline;">@ateliers.marche</a></div>
            </div>
          </div>
          <div class="contact-detail">
            <div class="contact-detail-icon">
              <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
            </div>
            <div>
              <div class="contact-detail-text">Disponibilité</div>
              <div class="contact-detail-value">Réponse sous 24-48h</div>
            </div>
          </div>
        </div>
      </div>

      <form class="contact-form reveal" id="contactForm" onsubmit="return handleSubmit(event)">
        <div class="form-row">
          <div class="form-group">
            <label for="name">Nom</label>
            <input type="text" id="name" name="name" required placeholder="Votre nom" />
          </div>
          <div class="form-group">
            <label for="email">E-mail</label>
            <input type="email" id="email" name="email" required placeholder="vous@exemple.com" />
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="activity">Activité</label>
            <input type="text" id="activity" name="activity" placeholder="Ex : Photographe, peintre..." />
          </div>
          <div class="form-group">
            <label for="offer">Offre souhaitée</label>
            <select id="offer" name="offer">
              <option value="">Sélectionnez une offre</option>
              <option value="start">Start — 34,99 €</option>
              <option value="pro">Pro — 54,99 €</option>
              <option value="premium">Premium — 99,99 €</option>
              <option value="elite">Elite — 124,99 €</option>
              <option value="unsure">Je ne sais pas encore</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label for="message">Description du projet</label>
          <textarea id="message" name="message" placeholder="Parlez-moi de votre projet, de vos besoins, de vos idées..."></textarea>
        </div>
        <button type="submit" class="btn btn-primary form-submit">
          Envoyer ma demande
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><line x1="22" y1="2" x2="11" y2="13"/><polygon points="22 2 15 22 11 13 2 9 22 2"/></svg>
        </button>
      </form>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer class="footer">
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#accueil" class="logo">YANS<span class="logo-dot"></span></a>
        <p>Création de sites web professionnels pour peintres, artistes, photographes, artisans et indépendants. Votre savoir-faire mérite d'être vu.</p>
      </div>
      <div class="footer-col">
        <h4>Navigation</h4>
        <ul>
          <li><a href="#accueil">Accueil</a></li>
          <li><a href="#pourquoi">Pourquoi un site</a></li>
          <li><a href="#services">Services</a></li>
          <li><a href="#tarifs">Tarifs</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Activité</h4>
        <ul>
          <li><a href="#pour-qui">Pour qui ?</a></li>
          <li><a href="#about">À propos</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Contact</h4>
        <ul>
          <li><a href="mailto:tyslag3@gmail.com">tyslag3@gmail.com</a></li>
          <li><a href="https://instagram.com/ateliers.marche" target="_blank" rel="noopener noreferrer">@ateliers.marche</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div>© 2026 YANS — Tous droits réservés.</div>
      <div class="footer-bottom-links">
        <a href="#">Mentions légales</a>
        <a href="#">Politique de confidentialité</a>
      </div>
    </div>
  </div>
</footer>

<script>
/* ============ HEADER SCROLL ============ */
const header = document.getElementById('header');
window.addEventListener('scroll', () => {
  if (window.scrollY > 30) header.classList.add('scrolled');
  else header.classList.remove('scrolled');
});

/* ============ MOBILE MENU ============ */
const menuToggle = document.getElementById('menuToggle');
const mobileMenu = document.getElementById('mobileMenu');
menuToggle.addEventListener('click', () => {
  menuToggle.classList.toggle('active');
  mobileMenu.classList.toggle('active');
  document.body.style.overflow = mobileMenu.classList.contains('active') ? 'hidden' : '';
});
document.querySelectorAll('.mobile-menu a').forEach(link => {
  link.addEventListener('click', () => {
    menuToggle.classList.remove('active');
    mobileMenu.classList.remove('active');
    document.body.style.overflow = '';
  });
});

/* ============ SCROLL REVEAL ============ */
const observer = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('visible');
      observer.unobserve(entry.target);
    }
  });
}, { threshold: 0.12, rootMargin: '0px 0px -50px 0px' });
document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

/* ============ FORM ============ */
function handleSubmit(e) {
  e.preventDefault();
  const btn = e.target.querySelector('button[type="submit"]');
  const originalHTML = btn.innerHTML;
  btn.innerHTML = '✓ Demande envoyée';
  btn.style.background = '#10B981';
  setTimeout(() => {
    btn.innerHTML = originalHTML;
    btn.style.background = '';
    e.target.reset();
  }, 3000);
  return false;
}

/* ============ SMOOTH SCROLL OFFSET ============ */
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function (e) {
    const target = document.querySelector(this.getAttribute('href'));
    if (target) {
      e.preventDefault();
      const offset = 80;
      const top = target.getBoundingClientRect().top + window.scrollY - offset;
      window.scrollTo({ top, behavior: 'smooth' });
    }
  });
});
</script>

</body>
</html>
