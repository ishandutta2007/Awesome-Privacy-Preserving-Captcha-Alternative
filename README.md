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

The **bot mitigation & CAPTCHA market** is estimated at **$8–12B annually** (2024), growing ~15% YoY driven by rising credential stuffing, scraping, and fraud. The sector is **moderately concentrated**: the top 5 vendors (Cloudflare, Google, HUMAN, DataDome, Arkose) capture ~60% of enterprise spend, but a long tail of specialized PoW/behavioral challengers and self-hosted OSS projects keeps the market from being winner-take-all. Privacy regulations (GDPR, ePrivacy, CCPA) and browser fingerprinting restrictions (ITP, Brave, Firefox) are accelerating adoption of proof-of-work and zero-PII behavioral approaches.

**Market split**: Freemium/self-serve (Cloudflare Turnstile, Google reCAPTCHA, hCaptcha, FriendlyCaptcha, MTCaptcha) vs. Enterprise-only custom pricing (DataDome, HUMAN, Arkose, Kasada) vs. Regional quote-based (GeeTest). Turnstile uniquely offers **truly unlimited free challenges**; reCAPTCHA's free tier was cut 99% (1M → 10k/mo) in April 2024. Enterprise entry points range from **$3,830/mo (DataDome Essentials)** to **$10,000–50,000+/mo (HUMAN/Arkose/Kasada)**.

---

## SaaS/Hosted Platforms 🏢

| Product | Pricing (Starting Paid Tier) | Free Tier Limit | Company Size (Revenue/Valuation) | Privacy Model | Best For |
|---------|------------------------------|-----------------|----------------------------------|---------------|----------|
| **[Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/)** | Free (no paid tiers; Enterprise custom) | **Unlimited challenges**, up to 20 widgets, 10 hostnames/widget, 7-day analytics | Cloudflare (NET): **$3.1B ARR** (Q3 2024), **$29B market cap** | Fingerprinting + network signals (fails on Brave/Librewolf/Tor) | Sites on Cloudflare wanting zero hosting & free unlimited challenges |
| **[Google reCAPTCHA](https://www.google.com/recaptcha/)** | **$1/1k assessments** (Essentials, billing enabled) | **10,000 assessments/mo** per Google Cloud org (Essentials free tier, pooled) | Alphabet (GOOGL): **$307B revenue** (2023), **$2.1T market cap** | Sets `_GRECAPTCHA` cookie, behavioral risk scoring | Teams on Google Cloud wanting risk signals; watch the 10k limit |
| **[hCaptcha](https://www.hcaptcha.com/)** | **Pro: $99/mo billed yearly** ($139/mo monthly) for 100k evals, then **$0.99/1k** | **Free Basic: Unlimited** requests, basic bot mitigation, community support | Intuition Machines: **~$50–100M ARR** (est.), **$300M+ valuation** (last funding) | Image-labeling puzzles, cookie-based | Enterprises needing strong bot resistance accepting UX cost |
| **[DataDome](https://datadome.co/)** | **Essentials: $3,830/mo** ($45,960/yr) → Enterprise: $13,270+/mo | **No free plan** — **90-day free trial** (full features), then paid | DataDome: **$100M+ ARR** (2024), **$400M+ valuation** (2023 Series C) | Behavioral AI, fingerprinting, zero-trust | High-traffic sites needing adaptive bot detection |
| **[HUMAN Security](https://www.humansecurity.com/)** | **Custom/Enterprise only** — typically **$10,000–50,000+/mo** | **No free tier** — Pilot/POC only, then annual contract | HUMAN (White Ops): **~$150–200M ARR** (est. 2024), **$500M+ valuation** (2021) | MediaGuard, behavioral biometrics, device intelligence | Large enterprises detecting sophisticated automated threats |
| **[Arkose Labs](https://www.arkoselabs.com/)** | **Custom/Enterprise only** — typically **$5,000–15,000+/mo** | **No free tier** — 14–30 day trial only, then contract required | Arkose Labs: **~$50–80M ARR** (est. 2024), **$300M+ valuation** (2022 Series C) | Challenge-response, risk-based authentication | Large enterprises needing aggressive protection, accepting friction |
| **[Kasada](https://www.kasada.io/)** | **Custom/Enterprise only** — typically **$5,000–20,000+/mo** | **No free tier** — Trial/POC only | Kasada: **~$30–50M ARR** (est.), **$300M valuation** (Dec 2025, AFR) | Client-side interrogation, cryptographic challenges | Large-scale consumer-facing sites |
| **[FriendlyCaptcha](https://friendlycaptcha.com/)** | **€9/mo** (Starter, 1 domain) → €49/mo (Growth) → €199/mo (Business) | **Free: 1,000 requests/month**, 1 domain | Friendly Captcha GmbH: **~$5–10M ARR** (est.), **~$30–50M valuation** (bootstrapped/seed) | Proof-of-work only, EU-hosted, GDPR compliant | Teams wanting managed EU PoW vendor with SLA |
| **[GeeTest](https://www.geetest.com/)** | **Custom/quote-based** — typically **$3,000–10,000+/mo** | **Free tier: ~10,000–50,000 requests/mo** (varies by region, limited features) | GeeTest (GeeSecurity): **~$20–40M ARR** (est.), **~$50–100M valuation** (China-focused) | Slide/click puzzles, behavioral analysis | Mainland China users (Turnstile unavailable in CN) |
| **[MTCaptcha](https://www.mtcaptcha.com/)** | **Pro: $29/mo** → Business: $99/mo → Enterprise: Custom | **Free: 10,000 evaluations/month**, basic invisible widget, standard support | MTCaptcha (private): **~$1–5M ARR** (est.), **~$10–20M valuation** (bootstrapped/small team) | Privacy-focused, no tracking cookies, accessibility | Privacy-conscious teams needing GDPR compliance |

> **Sorting**: By company size (revenue/valuation) descending. Cloudflare & Google dominate as public companies ($3.1B/$307B ARR); mid-market enterprise-only (DataDome $100M+, HUMAN $150M+, Arkose $50M+, Kasada $30M+); smaller specialists (FriendlyCaptcha $5M+, GeeTest $20M+, MTCaptcha $1M+).

> **Free tier split**: Freemium/self-serve (Turnstile, reCAPTCHA, hCaptcha, FriendlyCaptcha, MTCaptcha, GeeTest) vs. Enterprise-only with trial only (DataDome 90-day, HUMAN POC, Arkose 14–30 day, Kasada trial). Turnstile uniquely offers truly unlimited free challenges.

---

## Open-Source GitHub Projects 💻

| Project | ⭐ GitHub_Stars | Description | License | Primary Use Case |
|---------|---------|-------------|---------|------------------|
| **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** | [![GitHub Repo stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) | Collaborative IPS/IDS analyzing behaviors & crowdsourcing threat intel; CAPTCHA/bouncer integrations for nginx, Traefik, WordPress | MIT | Self-hosted crowd-sourced bot mitigation with community blocklists |
| **[mCaptcha](https://github.com/mCaptcha/mCaptcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mCaptcha/mCaptcha?style=social&color=white)](https://github.com/mCaptcha/mCaptcha/stargazers) | Rust-based, self-hosted PoW CAPTCHA backend with seamless UX; no cookies, no fingerprinting, no vendor data sharing; >1M challenges/min | AGPL-3.0 | High-performance self-hosted PoW CAPTCHA for privacy-focused teams wanting full control |
| **[FCaptcha](https://github.com/WebDecoy/FCaptcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/WebDecoy/FCaptcha?style=social&color=white)](https://github.com/WebDecoy/FCaptcha/stargazers) | Self-hosted, invisible CAPTCHA detecting AI agents driving real browsers; GDPR/WCAG 2.2 AA/EAA compliant; no cookies, no third-party data, no puzzles; includes false-positive budget in CI | MIT | Invisible bot detection with behavioral analysis + PoW fallback for AI agent detection |
| **[Prosopo CAPTCHA](https://github.com/prosopo/captcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/prosopo/captcha?style=social&color=white)](https://github.com/prosopo/captcha/stargazers) | Open-source, frictionless CAPTCHA and bot defense; privacy-focused alternative to reCAPTCHA/hCaptcha with proof-of-work challenges | Apache-2.0 | Privacy-preserving, frictionless CAPTCHA with PoW for general web forms |
| **[Cap](https://github.com/tiagorangel1/cap)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tiagorangel1/cap?style=social&color=white)](https://github.com/tiagorangel1/cap/stargazers) | Open-source, self-hosted CAPTCHA (Apache-2.0) positioned as **privacy-first alternative to Turnstile/reCAPTCHA** — no fees, no cookies, no vendor data, doesn't penalize privacy browsers | Apache-2.0 | Self-hosted, zero-cost, privacy-preserving CAPTCHA with full control |
| **[ALTCHA](https://github.com/altcha-org/altcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/altcha-org/altcha?style=social&color=white)](https://github.com/altcha-org/altcha/stargazers) | Minimal open-source **proof-of-work library** — widget + challenge/verification protocol; you supply backend. v1 GPLv2, v2/v3 closed; OpenPorte forks v1 | MIT (v1) / Proprietary (v2+) | Developers wanting small PoW library to embed in own stack |
| **[Botbuster (Nebux)](https://github.com/NebuxCloud/botbuster)** | [![GitHub Repo stars](https://img.shields.io/github/stars/NebuxCloud/botbuster?style=social&color=white)](https://github.com/NebuxCloud/botbuster/stargazers) | High-performance self-hosted **PoW CAPTCHA server** (GPL-3.0), ALTCHA-compatible, HMAC-signed challenges, stateless (Valkey/Redis), <10 MiB binary, >1M challenges/min | GPL-3.0 | Drop-in ALTCHA-compatible backend with minimal footprint & scaling |
| **[Synapse Shield](https://pypi.org/project/synapse-shield/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/synapse-shield/synapse-shield?style=social&color=white)](https://github.com/synapse-shield/synapse-shield/stargazers) | Open-source **behavioral biometrics + bot mitigation** (MIT) — analyzes movement/taps/timing (never keystroke chars), sub-ms scoring, zero-PII, PoW fallback | MIT | Behavioral analysis with PoW fallback, zero-PII, ASGI middleware |
| **[Dots](https://github.com/oss-invisible/dots)** | [![GitHub Repo stars](https://img.shields.io/github/stars/oss-invisible/dots?style=social&color=white)](https://github.com/oss-invisible/dots/stargazers) | Invisible dots: open-source, self-hosted alternative to OpenAI Dots/Grok Bot; built to be undetectable by anti-bot systems; uses stealth browser automation techniques | MIT | Anti-bot evasion testing and self-hosted invisible challenge system |
| **[GateCHA](https://github.com/gatecha-org/gatecha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/gatecha-org/gatecha?style=social&color=white)](https://github.com/gatecha-org/gatecha/stargazers) | Free, open-source ALTCHA-compatible CAPTCHA server with API keys, multi-site support, and statistics dashboard; lighter alternative to ALTCHA Sentinel | MIT | Teams wanting a lightweight, managed PoW backend compatible with ALTCHA widgets |
| **[OpenPorte Spam Protection](https://wordpress.org/plugins/openporte/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/openporte/openporte?style=social&color=white)](https://github.com/openporte/openporte/stargazers) | Free WP plugin (GPLv2+) using **lightweight PoW** via ALTCHA widget — no cookies, no tracking, self-contained, broad form compatibility (CF7, WPForms, WooCommerce, etc.) | GPL-2.0+ | WordPress sites wanting self-hosted, cookie-free spam protection |
| **[Raptcha](https://wordpress.org/plugins/raptcha/)** | [![GitHub Repo stars](https://img.shields.io/github/stars/raptcha/raptcha?style=social&color=white)](https://github.com/raptcha/raptcha/stargazers) | WP plugin with **animal-counting visual challenges** — bot heuristics (drag time, mouse distance), nonce verification, no external deps, ARIA/keyboard accessible | GPL-2.0+ | WordPress sites wanting visual non-PoW challenge with strong accessibility |
| **[Traefik CrowdSec Bouncer](https://github.com/crowdsecurity/traefik-crowdsec-bouncer)** | [![GitHub Repo stars](https://img.shields.io/github/stars/crowdsecurity/traefik-crowdsec-bouncer?style=social&color=white)](https://github.com/crowdsecurity/traefik-crowdsec-bouncer/stargazers) | Traefik middleware integrating CrowdSec decisions — block/challenge/captcha based on community reputation | MIT | Traefik users wanting zero-config crowd-sourced bot protection |
| **[Cerno](https://github.com/PlawIO/cerno)** | [![GitHub Repo stars](https://img.shields.io/github/stars/PlawIO/cerno?style=social&color=white)](https://github.com/PlawIO/cerno/stargazers) | Maze-trace CAPTCHA with behavioral biometrics — invisible to humans, impenetrable to AI agents; uses maze tracing and behavioral analysis | NOASSERTION | Behavioral biometrics-based bot detection with maze challenges |
| **[MentaCAPTCHA](https://github.com/livrasand/mentacaptcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/livrasand/mentacaptcha?style=social&color=white)](https://github.com/livrasand/mentacaptcha/stargazers) | Free privacy-first, self-hosted CAPTCHA for the modern web; no Google, no telemetry, no visual puzzles; GDPR-compliant proof-of-work based (Python) | Apache-2.0 | Lightweight privacy-first self-hosted PoW CAPTCHA (Python-based) |
| **[Nawa CAPTCHA](https://github.com/oriebalzyuot96/nawa-captcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/oriebalzyuot96/nawa-captcha?style=social&color=white)](https://github.com/oriebalzyuot96/nawa-captcha/stargazers) | Self-hosted, accessible puzzle CAPTCHA with 38 challenge types, audio challenge, 3D themes; open-source reCAPTCHA/hCaptcha/Turnstile alternative for React, Vue, Svelte, Angular & HTML | MIT | Accessible visual puzzle CAPTCHA with broad framework support |
| **[Shield CAPTCHA](https://github.com/ildrm/shield-captcha)** | [![GitHub Repo stars](https://img.shields.io/github/stars/ildrm/shield-captcha?style=social&color=white)](https://github.com/ildrm/shield-captcha/stargazers) | Privacy-first, self-hosted CAPTCHA with 100 challenge types, adaptive risk scoring, SHA-256 PoW, audio CAPTCHA, single-use tokens, lightweight JS widget without tracking cookies | GPL-2.0 | Feature-rich self-hosted CAPTCHA with multiple challenge types and risk scoring |

> **Sorting**: By GitHub Stars_Count (descending). Stars_Badges link to each repo's stargazers page. CrowdSec (16K+) leads as a broader security platform; mCaptcha (2.5K+) is the top dedicated PoW CAPTCHA; FCaptcha (312), Prosopo (304), Cap, ALTCHA, Botbuster form the PoW ecosystem; Synapse Shield, Cerno add behavioral biometrics; Dots, GateCHA, MentaCAPTCHA, Nawa, Shield CAPTCHA offer specialized approaches; OpenPorte/Raptcha cover WordPress; Traefik CrowdSec Bouncer provides infrastructure integration.

### Additional Notable Projects

- **FuckCaptcha** — Open field guide to 40+ CAPTCHA types: identification signals, bypass methods, and paid alternatives. [GitHub](https://github.com/vsmutok/FuckCaptcha) (214⭐, CC0-1.0) — *reference guide, not an implementation*
- **ALTCHA Sentinel** — Self-hosted ALTCHA backend referenced by OpenPorte. Verify maintenance status (original ALTCHA v2/v3 no longer open source).
- **Friendly Captcha (client)** — Open-source widget only (server proprietary). [GitHub](https://github.com/FriendlyCaptcha/friendly-captcha)

**Frameworks for building custom systems**: For a **self-hosted, privacy-first CAPTCHA with no fees and no fingerprinting**, **Cap** is the primary open-source choice — it sets no cookies, sends nothing to vendors, and doesn't penalize privacy browsers. For **a minimal proof-of-work library**, **ALTCHA** provides the widget and protocol. For **a drop-in ALTCHA-compatible backend with stateless scaling**, **Botbuster** offers >1M challenges/minute in a <10 MiB binary. For **high-performance Rust PoW**, **mCaptcha** delivers >1M challenges/min with AGPL-3.0. For **invisible behavioral + PoW AI agent detection**, **FCaptcha** provides GDPR/WCAG-compliant invisible challenges. For **frictionless PoW**, **Prosopo CAPTCHA** offers Apache-2.0 privacy-preserving challenges. For **behavioral biometrics with zero-PII collection and PoW fallback**, **Synapse Shield** provides sub-millisecond scoring. For **maze-trace behavioral CAPTCHA**, **Cerno** offers a unique approach. For **WordPress sites**, **OpenPorte** (ALTCHA-based PoW, broad form compatibility) or **Raptcha** (animal-counting visual challenge) cover the plugin ecosystem. For **crowd-sourced reputation + CAPTCHA**, **CrowdSec** + bouncers provide a unique collective defense layer. For **accessible visual puzzles**, **Nawa CAPTCHA** (38 types) and **Shield CAPTCHA** (100 types, adaptive scoring) offer rich alternatives. None match Turnstile's free unlimited challenges or Cloudflare's global network — self-hosted means you operate the backend and tune difficulty yourself.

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
