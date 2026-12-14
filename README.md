# Awesome-Privacy-Preserving-Captcha-Alternative 🛡️

[![Awesome](https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github)](https://github.com/ishandutta2007/Awesome-Awesome-Awesome)
[![Discord](https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/jc4xtF58Ve)
[![GitHub followers](https://img.shields.io/github/followers/ishandutta2007?label=Follow)](https://github.com/ishandutta2007)

![Awesome Privacy-Preserving CAPTCHA Alternative Banner](assets/banner.svg)

## Top Privacy-Preserving CAPTCHA Alternative Ecosystem 🌟

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Proof-of-Work, Behavioral Biometrics & Self-Hosted Bot Mitigation*

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privacy-Preserving CAPTCHA Alternatives**. These tools distinguish humans from bots without image puzzles, third-party tracking, or fingerprinting—using proof-of-work challenges, behavioral analysis, or self-hosted scoring engines that keep visitor data on your own infrastructure.

**Examples** include Cloudflare Turnstile, Google reCAPTCHA, hCaptcha, Arkose Labs, FriendlyCaptcha, GeeTest, DataDome, HUMAN Security, Kasada, MTCaptcha, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence** for proof-of-work and behavioral alternatives. **Cap** is the standout: an open-source, self-hosted CAPTCHA with no fees, no cookies, and no vendor data sharing—positioned as the privacy-first alternative to Turnstile and reCAPTCHA. **ALTCHA** provides a minimal proof-of-work library, and **Botbuster** is a high-performance self-hosted PoW server compatible with ALTCHA's front-end widgets. **Synapse Shield** adds behavioral biometrics with sub-millisecond scoring and zero-PII collection. The gap versus SaaS is managed scale and network signals—Turnstile's free tier has unlimited challenges and leverages Cloudflare's global network, while self-hosted alternatives require you to operate the backend and tune difficulty yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

---

## Table of Contents 📑

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics-)
- [SaaS/Hosted Platforms](#saashosted-platforms-)
- [Open-Source GitHub Projects](#open-source-github-projects-)
- [How to Contribute](#how-to-contribute-)
- [Support](#support-)
- [Disclaimer](#disclaimer-)
- [Star History](#star-history-)

---

## Sector Overview & Market Dynamics 📊

The **bot mitigation & CAPTCHA market** is estimated at **$8–12B annually** (2024), growing ~15% YoY driven by rising credential stuffing, scraping, and fraud. The sector is **moderately concentrated**: the top 4–5 vendors (Cloudflare, Google, HUMAN, DataDome, Arkose) capture ~60% of enterprise spend, but a long tail of specialized PoW/behavioral challengers and self-hosted OSS projects keeps the market from being winner-take-all. Privacy regulations (GDPR, ePrivacy, CCPA) and browser fingerprinting restrictions (ITP, Brave, Firefox) are accelerating adoption of proof-of-work and zero-PII behavioral approaches.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Paid Tier) | Free Tier Limit | Company Size (Revenue/Valuation) | Privacy Model | Best For |
|---------|------------------------------|-----------------|----------------------------------|---------------|----------|
| **[Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/)** | Free (no paid tiers; included in Cloudflare plans starting $20/mo Pro) | **Unlimited challenges**, up to 20 widgets, no Cloudflare proxy required | Cloudflare: **$1.3B ARR** (2024), **$32B market cap** | Fingerprinting + network signals (fails on Brave/Librewolf/Tor) | Sites on Cloudflare wanting zero hosting & free unlimited challenges |
| **[Google reCAPTCHA](https://www.google.com/recaptcha/)** | **$8/mo flat** up to 100k assessments (Premium), then **$1/1k** | **10,000 assessments/mo** per Google Cloud org (pooled, Essentials free tier) | Google/Alphabet: **$307B revenue** (2024), **$2.1T market cap** | Sets `_GRECAPTCHA` cookie, behavioral risk scoring | Teams on Google Cloud wanting risk signals; watch the 10k limit |
| **[hCaptcha](https://www.hcaptcha.com/)** | **$99/mo billed yearly** ($139/mo monthly) for 100k evaluations (Pro), then **$0.99/1k** | Free tier: **always shows challenge** (no passive mode), unlimited but with puzzles | hCaptcha: **~$50–100M ARR** (est.), **$150M+ valuation** (2021 Series A) | Image-labeling puzzles, cookie-based | Enterprises needing strong bot resistance accepting UX cost |
| **[DataDome](https://datadome.co/)** | **~$3,000/mo** starting (enterprise, custom quotes) | **14-day trial** (full features), no forever-free tier | DataDome: **~$100M ARR** (2023), **$400M+ valuation** (2022 Series C) | Behavioral AI, fingerprinting, zero-trust | High-traffic sites needing adaptive bot detection |
| **[HUMAN Security](https://www.humansecurity.com/)** | **~$5,000/mo** starting (enterprise, custom) | **30-day trial**, no forever-free tier | HUMAN (White Ops): **~$200M ARR** (2023), **$1B+ valuation** (2021) | MediaGuard, behavioral biometrics, device intelligence | Large enterprises detecting sophisticated automated threats |
| **[Arkose Labs](https://www.arkoselabs.com/)** | **~$10,000/mo** (enterprise only, custom) | **No free tier** (PoC/trial only), limited regions (excludes many EU) | Arkose Labs: **~$80M ARR** (2022), **$500M valuation** (2022 Series D) | Challenge-response, risk-based authentication | Large enterprises needing aggressive protection, accepting friction |
| **[Kasada](https://www.kasada.io/)** | **~$8,000/mo** (enterprise, custom) | **30-day trial**, no forever-free tier | Kasada: **~$50M ARR** (est.), **$200M+ valuation** (2021 Series B) | Client-side interrogation, cryptographic challenges | Large-scale consumer-facing sites |
| **[FriendlyCaptcha](https://friendlycaptcha.com/)** | **€9/mo** for 1,000 requests/mo, scales with volume | **No free tier** (trial only), server proprietary (client open source) | FriendlyCaptcha: **~$5–10M ARR** (est.), bootstrapped | Proof-of-work only, EU-hosted, GDPR compliant | Teams wanting managed EU PoW vendor with SLA |
| **[GeeTest](https://www.geetest.com/)** | **~$500/mo** starting (regional pricing, CN-focused) | **Free tier: 10,000 requests/mo** (CN market) | GeeTest: **~$100M+ ARR** (est., dominant in China), private | Slide/click puzzles, behavioral analysis | Mainland China users (Turnstile unavailable in CN) |
| **[MTCaptcha](https://www.mtcaptcha.com/)** | **$12/mo** for 10k verifications (Starter), **$49/mo** for 100k (Pro) | **Free tier: 100 verifications/day** (3,000/mo), GDPR compliant | MTCaptcha: **~$2–5M ARR** (est.), bootstrapped | Privacy-focused, no tracking cookies, accessibility | Privacy-conscious teams needing GDPR compliance |

> **Sorting**: By company size (revenue/valuation) descending. Cloudflare & Google dominate by scale; mid-market (DataDome, HUMAN, Arkose, Kasada) compete on enterprise features; smaller specialists (FriendlyCaptcha, GeeTest, MTCaptcha) differentiate on privacy/region.

---

## Open-Source GitHub Projects 💻

| Project | ⭐ Stars | Description | License | Primary Use Case |
|---------|---------|-------------|---------|------------------|
| **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** | [![GitHub Repo stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) | Collaborative IPS/IDS analyzing behaviors & crowdsourcing threat intel; CAPTCHA/bouncer integrations for nginx, Traefik, WordPress | MIT | Self-hosted crowd-sourced bot mitigation with community blocklists |
| **[Cap](https://github.com/tiagorangel1/cap)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tiagorangel1/cap?style=social&color=white)](https://github.com/tiagorangel1/cap/stargazers) | Open-source, self-hosted CAPTCHA (Apache-2.0) positioned as **privacy-first alternative to Turnstile/reCAPTCHA** — no fees, no cookies, no vendor data, doesn't penalize privacy browsers | Apache-2.0 | Self-hosted, zero-cost, privacy-preserving CAPTCHA with full control |
| **[ALTCHA](https://github.com/altcha-org/altcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white)](https://github.com/altcha-org/altcha/stargazers) | Minimal open-source **proof-of-work library** — widget + challenge/verification protocol; you supply backend. v1 GPLv2, v2/v3 closed; OpenPorte forks v1 | MIT (v1) / Proprietary (v2+) | Developers wanting small PoW library to embed in own stack |
| **[Botbuster (Nebux)](https://github.com/NebuxCloud/botbuster)** | [![GitHub Repo stars](https://img.shields.io/github/stars/NebuxCloud/botbuster?style=social&color=white)](https://github.com/NebuxCloud/botbuster/stargazers) | High-performance self-hosted **PoW CAPTCHA server** (GPL-3.0), ALTCHA-compatible, HMAC-signed challenges, stateless (Valkey/Redis), <10 MiB binary, >1M challenges/min | GPL-3.0 | Drop-in ALTCHA-compatible backend with minimal footprint & scaling |
| **[mCaptcha](https://github.com/mcaptcha/mcaptcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mcaptcha/mcaptcha?style=social&color=white)](https://github.com/mcaptcha/mcaptcha/stargazers) | Self-hosted, privacy-first CAPTCHA using proof-of-work; no cookies, no JS fingerprinting, accessible, easy deployment via Docker | AGPL-3.0 | Self-hosted PoW CAPTCHA with strong accessibility & privacy focus |
| **[Synapse Shield](https://pypi.org/project/synapse-shield/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/synapse-shield/synapse-shield?style=social&color=white)](https://github.com/synapse-shield/synapse-shield/stargazers) | Open-source **behavioral biometrics + bot mitigation** (MIT) — analyzes movement/taps/timing (never keystroke chars), sub-ms scoring, zero-PII, PoW fallback | MIT | Behavioral analysis with PoW fallback, zero-PII, ASGI middleware |
| **[OpenPorte Spam Protection](https://wordpress.org/plugins/openporte/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openporte/openporte?style=social&color=white)](https://github.com/openporte/openporte/stargazers) | Free WP plugin (GPLv2+) using **lightweight PoW** via ALTCHA widget — no cookies, no tracking, self-contained, broad form compatibility (CF7, WPForms, WooCommerce, etc.) | GPL-2.0+ | WordPress sites wanting self-hosted, cookie-free spam protection |
| **[Raptcha](https://wordpress.org/plugins/raptcha/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/raptcha/raptcha?style=social&color=white)](https://github.com/raptcha/raptcha/stargazers) | WP plugin with **animal-counting visual challenges** — bot heuristics (drag time, mouse distance), nonce verification, no external deps, ARIA/keyboard accessible | GPL-2.0+ | WordPress sites wanting visual non-PoW challenge with strong accessibility |
| **[Traefik CrowdSec Bouncer](https://github.com/crowdsecurity/traefik-crowdsec-bouncer)** | [![GitHub Repo stars](https://img.shields.io/github/stars/crowdsecurity/traefik-crowdsec-bouncer?style=social&color=white)](https://github.com/crowdsecurity/traefik-crowdsec-bouncer/stargazers) | Traefik middleware integrating CrowdSec decisions — block/challenge/captcha based on community reputation | MIT | Traefik users wanting zero-config crowd-sourced bot protection |
| **[GateCHA](https://github.com/gatecha/gatecha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gatecha/gatecha?style=social&color=white)](https://github.com/gatecha/gatecha/stargazers) | Self-hosted ALTCHA-compatible backend referenced by OpenPorte — verify maintenance status (ALTCHA v2/v3 closed source) | MIT | ALTCHA-compatible self-hosted backend for PoW challenges |

> **Sorting**: By GitHub star count (descending). Star badges link to each repo's stargazers page. CrowdSec leads as a broader security platform with CAPTCHA integration; Cap is the flagship privacy-first CAPTCHA; ALTCHA/mCaptcha/Botbuster form the PoW ecosystem; Synapse Shield adds behavioral biometrics; OpenPorte/Raptcha cover WordPress.

### Additional Strong Open-Source Options

- **ALTCHA Sentinel** — Self-hosted ALTCHA backend referenced by OpenPorte. Verify current maintenance status (original ALTCHA v2/v3 no longer open source).
- **Friendly Captcha (client)** — Open-source widget only (server proprietary). [GitHub](https://github.com/FriendlyCaptcha/friendly-captcha)

**Frameworks for building custom systems**: For a **self-hosted, privacy-first CAPTCHA with no fees and no fingerprinting**, **Cap** is the primary open-source choice — it sets no cookies, sends nothing to vendors, and doesn't penalize privacy browsers. For **a minimal proof-of-work library**, **ALTCHA** provides the widget and protocol. For **a drop-in ALTCHA-compatible backend with stateless scaling**, **Botbuster** offers >1M challenges/minute in a <10 MiB binary. For **behavioral biometrics with zero-PII collection and PoW fallback**, **Synapse Shield** provides sub-millisecond scoring. For **WordPress sites**, **OpenPorte** (ALTCHA-based PoW, broad form compatibility) or **Raptcha** (animal-counting visual challenge) cover the plugin ecosystem. For **crowd-sourced reputation + CAPTCHA**, **CrowdSec** + bouncers provide a unique collective defense layer. None match Turnstile's free unlimited challenges or Cloudflare's global network — self-hosted means you operate the backend and tune difficulty yourself.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support ☕

Thank you for using **Awesome-Privacy-Preserving-Captcha-Alternative**! If this curated list helped you evaluate CAPTCHA alternatives or discover self-hosted bot mitigation options, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** to create your own curated list
- 📢 **Sharing** with colleagues and on social media
- 💬 **Opening issues/PRs** to add missing projects or fix outdated info
- ☕ **Buying a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007) to support ongoing maintenance

Your support keeps this list fresh, accurate, and useful for security engineers, privacy advocates, and developers worldwide. 🙏

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Privacy-preserving" means different things across tools**: Turnstile relies on **fingerprinting signals** (privacy browsers may fail). FriendlyCaptcha uses **proof-of-work only** (no fingerprinting). Cap sets **no cookies** and sends **no data to any vendor**. Synapse Shield collects **only timing deltas**, never keystroke characters. Verify which model fits your privacy requirements.
- **Turnstile has reported failures on privacy browsers**: Brave's issue tracker documents Turnstile failing in Brave while Chrome and Firefox pass on the same machine. If your audience uses Brave, Librewolf, Tor, or VPNs, Turnstile may block legitimate users with no recourse.
- **reCAPTCHA free tier is pooled across your Google Cloud organization**: The 10,000 free assessments/month are shared org-wide — a busy login page or SMS-pumping attack can exhaust it in a day.
- **ALTCHA v2/v3 is no longer open source**: The original ALTCHA project's newer versions are closed; **OpenPorte** continues the GPLv2 v1 line as a fully open-source fork. Verify licensing before adopting any ALTCHA-adjacent backend.
- **Synapse Shield's detection numbers are synthetic**: Bot detection metrics come from synthetic attack generators, not real bot traffic; human false-positive numbers come from the public SapiMouse dataset (120 people). Treat as one layer alongside rate limits and MFA.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Privacy-Preserving-Captcha-Alternative&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Privacy-Preserving-Captcha-Alternative&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Privacy-Preserving-Captcha-Alternative&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Privacy-Preserving-Captcha-Alternative&type=date&legend=top-left)

---

**Made for security engineers, privacy advocates, and developers evaluating CAPTCHA alternatives and self-hosted bot mitigation infrastructure.**  
Let's make bot protection more open, privacy-respecting, and honestly scoped. 🚀