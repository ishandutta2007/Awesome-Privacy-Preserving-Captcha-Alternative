# Awesome-Privacy-Preserving-Captcha-Alternative

# Top Privacy-Preserving CAPTCHA Alternative Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Proof-of-Work, Behavioral Biometrics & Self-Hosted Bot Mitigation*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Privacy-Preserving CAPTCHA Alternatives**. These tools distinguish humans from bots without image puzzles, third-party tracking, or fingerprinting—using proof-of-work challenges, behavioral analysis, or self-hosted scoring engines that keep visitor data on your own infrastructure.

**Examples** include Cloudflare Turnstile, Google reCAPTCHA, hCaptcha, Arkose Labs, FriendlyCaptcha, GeeTest, DataDome, HUMAN Security, Kasada, MTCaptcha, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence** for proof-of-work and behavioral alternatives. **Cap** is the standout: an open-source, self-hosted CAPTCHA with no fees, no cookies, and no vendor data sharing—positioned as the privacy-first alternative to Turnstile and reCAPTCHA . **ALTCHA** provides a minimal proof-of-work library, and **Botbuster** is a high-performance self-hosted PoW server compatible with ALTCHA's front-end widgets . **Synapse Shield** adds behavioral biometrics with sub-millisecond scoring and zero-PII collection . The gap versus SaaS is managed scale and network signals—Turnstile's free tier has unlimited challenges and leverages Cloudflare's global network , while self-hosted alternatives require you to operate the backend and tune difficulty yourself.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Cloudflare Turnstile](https://developers.cloudflare.com/turnstile/)**  
  Free CAPTCHA replacement running invisible challenges based on Cloudflare's network signals and browser fingerprinting . **Free plan: unlimited challenges, up to 20 widgets**; no Cloudflare proxy required . **Trade-offs**: closed source, no self-hosting, and no override when Cloudflare flags a user as suspicious—widely reported to fail or loop on privacy browsers like Brave and Librewolf because it relies on fingerprinting signals those browsers deliberately break . **Best for**: sites already on Cloudflare wanting zero hosting and free unlimited challenges.

- **[Google reCAPTCHA](https://www.google.com/recaptcha/)**  
  v2 shows a checkbox with image challenges; v3 is invisible and returns a risk score. **Pricing (2026)**: Essentials tier free up to **10,000 assessments/month per Google Cloud organization**; Premium is **$8 flat up to 100,000**, then **$1 per 1,000** . **Trade-offs**: sets `_GRECAPTCHA` cookie for risk analysis; v2 image challenges take 15–26 seconds and are increasingly hard for humans while AI solvers handle them easily . If Google flags a visitor as suspicious (VPN, privacy tools), it may block them entirely or trap them in unsolvable puzzle loops . **Best for**: teams already on Google Cloud wanting risk signals; watch the 10,000 free assessments—a busy login page or SMS-pumping attack can exhaust it in a day .

- **[hCaptcha](https://www.hcaptcha.com/)**  
  reCAPTCHA's main commercial rival, built on image-labeling puzzles. **Free plan always shows a challenge**; Pro adds mostly passive mode ("99.9% passive") at **$139/month (or $99/month billed yearly) with 100,000 evaluations**, then **$0.99 per 1,000**; Enterprise adds no-CAPTCHA mode . **Trade-offs**: image puzzles take 18–32 seconds, with **5–15% drop-off** depending on difficulty . Free tier serves puzzles aggressively to save vendor costs . **Best for**: enterprises needing strong bot resistance and accepting UX cost.

- **[FriendlyCaptcha](https://friendlycaptcha.com/)**  
  Hosted proof-of-work service focused on EU privacy compliance. **Pricing starts at €9/month for 1,000 requests/month** and scales with volume . **Trade-offs**: server is proprietary and cannot be self-hosted; client is open source only . **Best for**: teams wanting a managed EU PoW vendor with contract and SLA.

- **[Arkose Labs](https://www.arkoselabs.com/)**  
  Paid, closed-source service sold mostly to large enterprises. **Trade-offs**: challenges take **18–42 seconds**; operates only in US, Canada, Argentina, India, Israel, and a small set of other countries—**many EU countries excluded** . **Best for**: large enterprises needing aggressive protection and accepting severe UX friction.

- **[GeeTest](https://www.geetest.com/)**  
  CAPTCHA provider commonly used for **mainland China** users—Cloudflare Turnstile is **not supported in mainland China** . Included as the regional alternative when Turnstile is unavailable.

- **[DataDome](https://datadome.co/)**  
  Enterprise bot management platform with CAPTCHA challenge capabilities; positioned for high-traffic sites needing adaptive bot detection.

- **[HUMAN Security](https://www.humansecurity.com/)**  
  Enterprise bot mitigation with challenge mechanisms; focuses on detecting sophisticated automated threats.

- **[Kasada](https://www.kasada.io/)**  
  Enterprise bot defense platform with challenge-based verification; positioned for large-scale consumer-facing sites.

- **[MTCaptcha](https://www.mtcaptcha.com/)**  
  Privacy-focused CAPTCHA service with GDPR compliance claims; included per user reference.

## Open-Source GitHub Projects

- **[Cap](https://github.com/tiagorangel1/cap)**  
  Open-source, self-hosted CAPTCHA (Apache-2.0) positioned as the **privacy-first alternative to Turnstile and reCAPTCHA** . **Key properties**: no fees at any volume (you host it), no cookies, no visitor data sent to any vendor, and **doesn't penalize Brave, Librewolf, Tor, or VPN users** because it doesn't rely on fingerprinting or behavioral profiling . Offers floating and invisible modes that stay deterministic—every real user has a guaranteed path through . **Best for**: teams wanting a self-hosted, zero-cost, privacy-preserving CAPTCHA with full control over difficulty and strictness.

- **[ALTCHA](https://github.com/altcha-org/altcha)**  
  Minimal open-source **proof-of-work library** with nothing else attached . Provides the widget and challenge/verification protocol; you supply the backend. The original ALTCHA Spam Protection WordPress plugin (v1) was GPLv2, but authors released v2/v3 which is **no longer open source** and recommend migration—**OpenPorte** continues the v1 line as a fully open-source fork . **Best for**: developers wanting a small PoW library to embed in their own stack.

- **[Botbuster (Nebux)](https://github.com/NebuxCloud/botbuster)**  
  High-performance, self-hosted **proof-of-work CAPTCHA server** (GPL-3.0) fully compatible with ALTCHA's front-end widget integrations for web (native, React, Vue, Svelte, Solid, Lit, Angular) and mobile (Flutter, React Native) . **Key features**: HMAC-signed challenges, replay/DDoS protection, mandatory expiration, strict CORS; **stateless** (no local persistence, single Valkey/Redis dependency for caching used challenges); single static binary **<10 MiB**, container image **<20 MiB** for ARM64 and AMD64; claims **>1 million challenges/minute** per process without storing data . **Best for**: teams wanting a drop-in ALTCHA-compatible backend with minimal footprint and stateless horizontal scaling.

- **[Synapse Shield](https://pypi.org/project/synapse-shield/)**  
  Open-source **behavioral biometrics and bot mitigation engine** (MIT) positioned as a self-hosted Turnstile alternative . **Key properties**: analyzes how a visitor moves, taps, and types—**never what they type**; every typed character is masked . When unsure, the browser solves a **short proof-of-work in the background** instead of showing a puzzle . Features **sub-millisecond scoring** (<0.5ms async non-blocking SLA), single-use HMAC-SHA256 signed nonces for replay defense, **100% zero-PII** (no keystroke characters or form values collected, only relative millisecond timing deltas), GDPR and KVKK compliant . Drop-in middleware for FastAPI, Django, Flask, Litestar, Sanic, or any ASGI app . **Honest limits**: bot detection numbers come from synthetic attack generators, not real bot traffic; a determined attacker who records real human sessions and replays them with small changes can look human—keep rate limits and MFA . **Best for**: teams wanting behavioral analysis with proof-of-work fallback and zero-PII collection.

- **[OpenPorte Spam Protection](https://wordpress.org/plugins/openporte/)**  
  Free, open-source WordPress plugin (GPLv2+) protecting forms with **lightweight proof-of-work** instead of CAPTCHAs . Built around the ALTCHA widget. **Key properties**: **no cookies, no tracking, no fingerprinting**; fully self-contained within your WordPress installation with no external service; supports self-hosted mode (challenge issued and verified by your own site via REST API) or custom mode pointing at your own ALTCHA-compatible backend . **Compatibility**: Contact Form 7, WPForms, GravityForms, Forminator, Formidable, Ninja Forms, WooCommerce, WordPress login/register/comments . **Background**: forks the original ALTCHA v1 plugin after its authors made v2/v3 closed source . **Best for**: WordPress sites wanting fully self-hosted, cookie-free spam protection with broad form-plugin compatibility.

- **[Raptcha](https://wordpress.org/plugins/raptcha/)**  
  Open-source WordPress plugin using **animal-counting visual challenges** (cats, dogs, birds) with randomized placements and scales . **Key properties**: bot detection heuristics (drag time, mouse distance, focus duration), nonce verification, transients for challenge storage, **no external dependencies or tracking**—images generated on-demand and cached temporarily . **Accessibility**: ARIA labels and keyboard navigation; counting animals is more intuitive than distorted text for users with cognitive or visual differences . **Compatibility**: Contact Form 7, WPForms, Kadence Forms, Fluent Forms, Ninja Forms, Forminator, Formidable Forms, Advanced Forms for ACF . **Best for**: WordPress sites wanting a visual, non-PoW challenge with strong accessibility.

### Additional Strong Open-Source Options

- **GateCHA** — Mentioned in OpenPorte documentation as an example of a self-hosted ALTCHA-compatible backend . Not independently verified in search results.
- **ALTCHA Sentinel** — Self-hosted ALTCHA backend referenced by OpenPorte . Verify current maintenance status—the original ALTCHA project's v2/v3 is no longer open source .

**Frameworks for building custom systems**: For a **self-hosted, privacy-first CAPTCHA with no fees and no fingerprinting**, **Cap** is the primary open-source choice—it sets no cookies, sends nothing to vendors, and doesn't penalize privacy browsers . For **a minimal proof-of-work library**, **ALTCHA** provides the widget and protocol . For **a drop-in ALTCHA-compatible backend with stateless scaling**, **Botbuster** offers >1M challenges/minute in a <10 MiB binary . For **behavioral biometrics with zero-PII collection and PoW fallback**, **Synapse Shield** provides sub-millisecond scoring . For **WordPress sites**, **OpenPorte** (ALTCHA-based PoW, broad form compatibility) or **Raptcha** (animal-counting visual challenge) cover the plugin ecosystem . None of these match Turnstile's free unlimited challenges or Cloudflare's global network signals—self-hosted means you operate the backend and tune difficulty yourself.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Privacy-preserving" means different things across tools**: Turnstile relies on **fingerprinting signals** (privacy browsers may fail) . FriendlyCaptcha uses **proof-of-work only** (no fingerprinting) . Cap sets **no cookies** and sends **no data to any vendor** . Synapse Shield collects **only timing deltas**, never keystroke characters . Verify which model fits your privacy requirements.
- **Turnstile has reported failures on privacy browsers**: Brave's issue tracker documents Turnstile failing in Brave while Chrome and Firefox pass on the same machine . If your audience uses Brave, Librewolf, Tor, or VPNs, Turnstile may block legitimate users with no recourse .
- **reCAPTCHA free tier is pooled across your Google Cloud organization**: The 10,000 free assessments/month are shared org-wide—a busy login page or SMS-pumping attack can exhaust it in a day .
- **ALTCHA v2/v3 is no longer open source**: The original ALTCHA project's newer versions are closed; **OpenPorte** continues the GPLv2 v1 line as a fully open-source fork . Verify licensing before adopting any ALTCHA-adjacent backend.
- **Synapse Shield's detection numbers are synthetic**: Bot detection metrics come from synthetic attack generators, not real bot traffic; human false-positive numbers come from the public SapiMouse dataset (120 people) . Treat as one layer alongside rate limits and MFA.

---

**Made for security engineers, privacy advocates, and developers evaluating CAPTCHA alternatives and self-hosted bot mitigation infrastructure.**  
Let's make bot protection more open, privacy-respecting, and honestly scoped.
