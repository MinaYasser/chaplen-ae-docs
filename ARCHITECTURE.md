# Architecture & Technical Overview — Chaplin Group Website

This document outlines the technical architecture, design system, interactive workflows, SEO/security configuration, and deployment model for **[chaplen-ae.online](https://chaplen-ae.online/)**.

> Documentation only — source code is stored privately in a separate repository.

---

## 1. High-Level Architecture

The website is built as a **zero-build, client-side static web application** using semantic HTML5, modern CSS3, and vanilla JavaScript (ES6+). This eliminates runtime server overhead, maximizes mobile performance, and keeps hosting simple and portable across CDNs.

```mermaid
flowchart TD
    U["Visitor (Mobile / Desktop)"] --> CDN["Static CDN (Netlify / Vercel / Cloudflare Pages / Hostinger)"]
    CDN --> HTML["index.html (RTL Arabic + SEO + JSON-LD)"]
    HTML --> CSS["css/style.css (Design System + Animations + Mobile Overrides)"]
    HTML --> JS["js/main.js (Scroll Progress + Reveals + Customizer + WA Routing)"]
    HTML --> ASSETS["assets/ (SVG Emblem + Optimized Product & Factory Photography)"]
    JS --> WA["WhatsApp Click-to-Chat API (Pre-filled Lead Messages)"]
    HTML --> QR["Dynamic QR Code Image (Points to chaplen-ae.online)"]
```

---

## 2. Page Section Flow

1. **Top Scroll Progress Bar & Ambient Glow Layer** — Real-time reading progress indicator and soft floating radial gradients.
2. **Sticky Glassmorphic Header** — HTML/CSS + SVG bowler-hat brand emblem, active section tracker, phone CTA, and RTL mobile slide-in drawer.
3. **Hero (`#home`)** — Full-bleed hospitality background, RTL headline, shimmer CTAs, and floating trust badges.
4. **Animated Stats Strip** — IntersectionObserver-triggered counters synchronized with official company figures (10M EGP capital, 70+ staff, 2018 founding year, 250+ equipped venues).
5. **About & Corporate Credentials (`#about`)** — Founder/Chairman profile card, establishment summary, and 6-card legal credentials grid alongside factory imagery.
6. **Industrial Activity & Production Lines (`#activity`)** — 6-card showcase covering manufacturing lines, digital embroidery, warehousing, hospitality, bridal bedding, and blackout curtains.
7. **Core Supply Categories (`#products`)** — 7 wholesale supply categories, each wired to a context-aware WhatsApp inquiry CTA.
8. **Blankets Quality Gallery (`#gallery`)** — 4 real product photographs paired with B2B wholesale quality highlights.
9. **Why Choose Us (`#why-us`)** — 3 core value-proposition cards (guaranteed GSM/weight, custom logo embroidery, 100% natural cotton).
10. **Interactive Logo Customizer (`#customizer`)** — Live text input rendered over a simulated fabric canvas with 4 selectable hotel fabric colors and ripple feedback.
11. **Contact & Quote Request (`#contact`)** — Direct contact cards + structured form that compiles user inputs into a formatted WhatsApp message.
12. **Footer & QR Code** — Brand emblem, scannable QR code redirecting to `https://chaplen-ae.online`, quick links, contact details, and Minova Enterprise credit.
13. **Persistent Mobile Action Bar & Desktop WhatsApp Widget** — One-tap Call and WhatsApp actions always accessible.

---

## 3. Design System & Typography

| Token / Element | Value | Purpose |
| :--- | :--- | :--- |
| Primary Background | `#0a0a0c` | Matte luxury charcoal surface |
| Secondary Background | `#121216` / dark glass | Card & alternate section contrast |
| Primary Accent | `#f27a30` | Chaplin Group brand orange |
| Foreground Text | `#ffffff` / muted grays | High-contrast dark-mode readability |
| Arabic Font | `Cairo` (300–900) | Clean geometric RTL display & body type |
| English / Numerals Font | `Poppins` (400–900) | Wordmark & numeric stat clarity |
| Layout Direction | `dir="rtl"`, `lang="ar"` | Native Arabic reading & drawer direction |

### Key Mobile Stability Decisions
- **Global Horizontal Lock**: `overflow-x: hidden; max-width: 100%; width: 100%;` applied on both `html` and `body` to prevent decorative blobs or closed drawers from expanding viewport width.
- **Hidden Drawer State**: Closed mobile `.nav-links` drawer uses `visibility: hidden` so it never creates sideways scroll leakage.
- **Resilient Brand Logo**: Wordmark is rendered as standard HTML/CSS text with an inline SVG bowler-hat graphic rather than SVG `<text>` nodes, preventing fallback font overlap on mobile browsers.
- **Flexible Card Heights**: Mobile product cards use `height: auto; min-height: 420px;` so Arabic descriptions never clip on narrow viewports.
- **Strict RTL Alignment**: Hero copy, badge, and stacked full-width CTAs align naturally to the right on phones.

---

## 4. Client-Side Interaction Modules

- **Scroll Engine**: Updates sticky header state, scroll progress bar width (`0–100%`), and active navigation link highlighting.
- **Mobile Drawer Controller**: Opens/closes the RTL navigation drawer and automatically closes on link selection.
- **Staggered Reveal System**: Assigns incremental `animation-delay` offsets (`0.15s` steps) and activates sections via `IntersectionObserver`.
- **Interactive Customizer**: Mirrors input text onto the fabric mockup in real time and triggers a CSS ripple transition when switching fabric swatches.
- **Dynamic Stat Counters**: Smoothly increments numerical targets over ~2 seconds when scrolled into view.
- **WhatsApp Lead Router**: Builds URL-encoded Arabic inquiry messages from product cards, gallery cards, hero/floating buttons, and the full quote request form.

---

## 5. SEO, Geo-Targeting & Security

### SEO & Local Visibility
- Semantic Arabic `<title>`, `<meta name="description">`, keywords, and canonical URL.
- Open Graph and Twitter Card tags with high-resolution preview imagery.
- Geo-targeting meta tags (`EG-C`, Cairo/Giza coordinates).
- Schema.org `LocalBusiness` JSON-LD including business identity, founder, founding date, tax ID, employee count, contact details, address, and opening hours.
- `robots.txt` and `sitemap.xml` configured for search indexing.

### HTTP Security Headers (Netlify `_headers`)
- `Strict-Transport-Security` (1 year, `includeSubDomains`, `preload`)
- `X-Frame-Options: DENY`
- `X-Content-Type-Options: nosniff`
- `Referrer-Policy: strict-origin-when-cross-origin`
- `Permissions-Policy` disabling camera, microphone, geolocation, and FLoC
- `Content-Security-Policy` restricting scripts, styles, fonts, images, connections, and framing

> **Deployment Note on CSP & QR Code**: If deploying with strict `_headers` CSP, ensure `https://api.qrserver.com` is permitted under `img-src` so the dynamic footer QR code image is not blocked by the browser.

---

## 6. Deployment & Hosting Compatibility

Because the site has no build step or backend runtime, it deploys cleanly to:
- **Vercel** (fast direct routing in Egypt, recommended zero-config option)
- **Cloudflare Pages** (global edge network with low latency in Cairo)
- **Hostinger** (direct upload to `public_html` when paired with domain hosting)
- **Netlify** (supported via `_headers`; when local Egyptian ISPs drop direct Netlify routing, place Cloudflare Proxy in front of the custom domain)

---

Built by **[Minova Enterprise](https://minovaenterprise.com/)**.
