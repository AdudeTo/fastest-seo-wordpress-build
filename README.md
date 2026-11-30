# ⚡ 100% Optimized WordPress Website: From Scratch to Production

![Lighthouse Performance](https://img.shields.io/badge/Performance-100-brightgreen?style=flat-square)
![Lighthouse Accessibility](https://img.shields.io/badge/Accessibility-100-brightgreen?style=flat-square)
![Lighthouse Best Practices](https://img.shields.io/badge/Best%20Practices-100-brightgreen?style=flat-square)
![Lighthouse SEO](https://img.shields.io/badge/SEO-100-brightgreen?style=flat-square)
![Mobile LCP](https://img.shields.io/badge/Mobile%20LCP-0.8s%20(Slow%204G)-blue?style=flat-square)

An open-source, **#BuildInPublic** engineering masterclass documenting how to architect, configure, and ship a production WordPress website from bare metal up—achieving **4×100 on Google PageSpeed Insights** without bloated page builders, external font payloads, or fake desktop screenshots.

🔗 **Live Site:** [https://vichev.art](https://vichev.art)  
📊 **Verify Live on Mobile:** [Run Google PageSpeed Insights](https://pagespeed.web.dev/analysis?url=https%3A%2F%2Fvichev.art%2F&form_factor=mobile)

---

## 🎯 Engineering Principles

* **Zero Bloat by Default:** Every byte must justify its existence. No CSS frameworks, no heavy JS bundles, no render-blocking assets.
* **Real Mobile Throttling:** All benchmarks are validated against **Emulated Moto G Power on Slow 4G (`150ms` RTT)**—where `0.8s` FCP/LCP is the physical floor of the network stack.
* **Privacy-First Telemetry:** Analytics (`GA4`) and custom event tracking (`navigator.sendBeacon`) are completely dormant until explicit user consent, keeping initial Total Blocking Time at `0 ms`.
* **Full-Stack Ownership:** Performance isn't fixed with a caching plugin—it starts at the OS, Nginx, PHP-FPM, and database layer.

---

## 🗺️ Roadmap: From Bare Metal to Final Phase

| Phase | Milestone | Key Technical Deliverables | Target / Status |
| :--- | :--- | :--- | :---: |
| **Phase 1** | **The Physical Ceiling (Baseline)** | Pure semantic HTML5, fluid `clamp()` CSS, inline SVG favicon, zero-CLS floating consent card & lazy-injected GA4 (`beacon` events). | ✅ **Done (`0.8s` / 4×100)** |
| **Phase 2** | **Server & Edge Hardening** | Bare-metal Linux + Nginx tuning, HTTP/3 (QUIC), Brotli + Gzip static pre-compression, immutable cache headers & edge bot/AI crawler telemetry. | 🔄 **Next** |
| **Phase 3** | **Lean WordPress Core** | Clean WP installation, stripping legacy overhead (`wp-emoji`, oEmbed, XML-RPC, unused REST endpoints), PHP 8.3+ JIT/OPcache & Redis object cache. | ⏳ **Planned** |
| **Phase 4** | **Custom Zero-Dependency Theme** | Bespoke block/PHP theme with critical inline CSS, responsive `<picture>` AVIF/WebP pipeline, and zero frontend JavaScript on static views. | ⏳ **Planned** |
| **Phase 5** | **Technical SEO & Final Audit** | Automated Schema.org `@graph` JSON-LD, semantic HTML5 landmarks, dynamic XML sitemaps, security headers (`CSP`, `HSTS`) & final 4×100 production verification. | ⏳ **Planned** |

---

## 📂 Repository Structure

```text
.
├── index.html          # Phase 1: 4x100 baseline + GDPR-gated GA4 event tracker
├── LICENSE             # MIT License
└── README.md           # Architecture roadmap & live benchmarks
