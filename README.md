![Awesome Virtual & Physical Card Issuing Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome-Virtual-Physical-Card-Issuing

## 🌐 Top Virtual & Physical Card Issuing Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Card Program Management, Issuing APIs & Embedded Finance*  

**Last updated: March 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtual & Physical Card Issuing**. These tools let fintechs, neobanks, and platforms create and manage payment cards—virtual, physical, or single-use—with spending controls, real-time authorization, and ledger integration, without becoming a card issuer or holding a BIN sponsorship directly.



**Examples** include Stripe Issuing, Marqeta, Lithic, Galileo, Adyen Issuing, Highnote, Unit, Wallester, Enfuce, Nium, and their open-source equivalents (the category leaders and notable projects).



**Open-source emphasis**: This category has **no production-grade open-source equivalent** to commercial card issuing platforms. The open-source landscape is either **demos** (showing how to integrate with Stripe or Lithic APIs), **simulators** (sandbox-only environments with no real BIN or card network connection), or **experimental/pre-release projects** with self-declared gaps in card network adapters. Issuing real cards requires BIN sponsorship, card network certification (Visa/Mastercard), KYC/AML compliance, and fund custody—regulated activities that open-source software alone cannot provide.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [SaaS/Hosted Platforms](#saas-hosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global virtual card issuing market is valued at **$19.9B–$27.7B in provider/software revenue** (2025–2026, with **$5.2T–$6.4T in gross transaction value**), projected to exceed **$76B in revenue** by the early 2030s. The sector exhibits a **hybrid structure**: **highly concentrated** at the foundational infrastructure and card-network layer (dominated by Visa, Mastercard, and major processors like Marqeta and Adyen), yet **moderately to highly fragmented** at the application and BaaS layer, where numerous specialized fintechs compete across verticals like expense management, travel, and embedded finance.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier Limit | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Stripe Issuing](https://stripe.com/issuing)** | Card issuing API with instant virtual card creation, real-time authorization webhooks, MCC-based spending controls, and Stripe Connect integration. | $0/mo + $0.10/virtual card, $3.50/standard physical card | Free forever Test Mode (unlimited test cards & simulations); $0/mo platform fee | ~$159B–$200B+ valuation (~$6.8B 2025 rev) |
| **[Adyen Issuing](https://www.adyen.com/issuing)** | Card issuing within Adyen's unified payments platform for payouts, expense management, and embedded finance. | Interchange++ + ~$0.10–$0.25/card creation (for Adyen merchants) | Free forever sandbox test environment (unlimited test cards & transactions) | ~$40B+ market cap (€2.36B 2025 net rev) |
| **[Galileo (SoFi)](https://www.galileo-ft.com/)** | Full-stack payments processing and card issuing platform with program management, ledger, and risk services. | Starts ~$2,500–$5,000/mo minimum + per-auth/card fees | Free developer sandbox (unlimited API testing, no time limit; live requires underwriting) | ~$17B–$18B parent market cap ($3.61B 2025 SoFi rev) |
| **[Nium](https://www.nium.com/)** | Global payments and card issuing platform with cross-border capabilities for payouts, travel, and expense programs. | Starts ~$1,000+/mo platform fee + per-card & FX fees | Free sandbox API access upon registration (no time limit; live requires KYB) | $1.4B valuation ($200M+ ARR) |
| **[Marqeta](https://www.marqeta.com/)** | Enterprise card issuing platform with granular card lifecycle configuration, tokenization, and sandbox environments. | Starts ~$2,000+/mo minimum + per-transaction fees | Free forever developer sandbox (unlimited test cards, simulated auths & webhooks) | ~$1.0B–$1.8B market cap ($625M 2025 net rev) |
| **[Unit](https://www.unit.co/)** | Banking-as-a-service platform bundling card issuing with deposit accounts and lending for embedded banking. | Starts ~$1,500–$2,500/mo platform fee + per-account/card fees | Free forever sandbox (up to 100 test customers/cards; live requires bank underwriting) | $1.2B valuation (>$100B annual TPV) |
| **[Lithic](https://www.lithic.com/)** | Developer-first card issuing API with clean REST interface, single-request virtual cards, and typed Node.js SDK. | $0/mo Starter tier + ~$0.10/virtual card | Free forever Sandbox ($0/mo, instant self-serve API, unlimited test cards) | $800M valuation (~$20M est. rev) |
| **[Highnote](https://www.highnote.com/)** | Modern card issuing and program management platform with APIs for card creation, spending controls, and ledgering. | Starts ~$1,000+/mo platform tier + per-card/tokenization fees | Free developer sandbox (unlimited test API calls & simulated programs, no time limit) | $750M–$781M valuation ($150M gross rev run rate) |
| **[Enfuce](https://enfuce.com/)** | Nordic Issuer-as-a-Service (IaaS) platform providing Visa and Mastercard programs with turnkey compliance and BIN sponsorship. | Starts ~€2,000+/mo + setup & per-card fees | Free sandbox demo environment upon request (time-limited POC evaluation) | ~$248M valuation ($10M–$50M est. rev) |
| **[Wallester](https://wallester.com/)** | European card issuing and expense management platform offering Visa card programs with white-label options. | €0/mo Free plan (€0.35/extra virtual card/mo); paid tiers from €199/mo | Free forever plan: up to 300 virtual Visa cards, unlimited physical cards & API access | Private (€17.2M 2025 audited rev) |



## 🛠️ Open-Source GitHub Projects

- **[Stripe Issuing & Treasury Sample (stripe-samples/issuing-treasury)](https://github.com/stripe-samples/issuing-treasury)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe-samples/issuing-treasury?style=social&color=white)](https://github.com/stripe-samples/issuing-treasury/stargazers)  
  Official Stripe sample demonstrating how to build a commercial card issuing and embedded finance platform using Stripe Issuing and Treasury APIs.

- **[Stripe Issuing Real-Time Authorizations (stripe-samples/issuing)](https://github.com/stripe-samples/issuing)** [![GitHub_Stars](https://img.shields.io/github/stars/stripe-samples/issuing?style=social&color=white)](https://github.com/stripe-samples/issuing/stargazers)  
  Official Stripe sample showing how to integrate Stripe Issuing to process real-time card authorization webhooks.

- **[TPT Pay (tpt-solutions/tpt-payments)](https://github.com/tpt-solutions/tpt-payments)** [![GitHub_Stars](https://img.shields.io/github/stars/tpt-solutions/tpt-payments?style=social&color=white)](https://github.com/tpt-solutions/tpt-payments/stargazers)  
  MIT/Apache-2.0 dual-licensed, self-hostable payment platform positioned as an open-source Stripe alternative. Includes a **`CardNetworkAdapter` interface** with a `SandboxAdapter` for testing; `BankSponsorAdapter` and `DirectAcquiringAdapter` are **planned, not built**. **Not production-ready**—useful as a reference architecture for ledger and adapter design, not as a card issuing platform.

- **[Cards402 (CTX-com/Cards402)](https://github.com/CTX-com/Cards402)** [![GitHub_Stars](https://img.shields.io/github/stars/CTX-com/Cards402?style=social&color=white)](https://github.com/CTX-com/Cards402/stargazers)  
  Open-source backend for issuing **virtual Visa cards to AI agents** funded via USDC/XLM on Stellar. Includes Soroban smart contract, policy engine (spend limits, approval flows), and TypeScript SDK with MCP server. **Caveat**: The fulfillment engine that obtains cards from upstream providers is a **separate private service**.

- **[Card Management SDK Android (network-international/card-management-sdk-android)](https://github.com/network-international/card-management-sdk-android)** [![GitHub_Stars](https://img.shields.io/github/stars/network-international/card-management-sdk-android?style=social&color=white)](https://github.com/network-international/card-management-sdk-android/stargazers)  
  Android SDKs to help card issuers consume Network International's card management APIs from mobile applications.

- **[MEET (manu-p-1/meet)](https://github.com/manu-p-1/meet)** [![GitHub_Stars](https://img.shields.io/github/stars/manu-p-1/meet?style=social&color=white)](https://github.com/manu-p-1/meet/stargazers)  
  Structured, plan-based expense management platform powered by Marqeta's modern card issuing API (1st Place Marqeta Payments Hackathon).

- **[CardBank (messaoudsoufiane/CardBank)](https://github.com/messaoudsoufiane/CardBank)** [![GitHub_Stars](https://img.shields.io/github/stars/messaoudsoufiane/CardBank?style=social&color=white)](https://github.com/messaoudsoufiane/CardBank/stargazers)  
  Academic Spring Boot project (Java 17) for managing bank accounts and **physical/virtual cards**; generates card numbers, CVCs, creation/expiration dates, and supports JWT authentication. **Explicitly academic**, not production software—no card network integration, BIN management, or real authorization flows.

- **[Stripe Platform Issuing Demo (kater-stripe/platform-issuing)](https://github.com/kater-stripe/platform-issuing)** [![GitHub_Stars](https://img.shields.io/github/stars/kater-stripe/platform-issuing?style=social&color=white)](https://github.com/kater-stripe/platform-issuing/stargazers)  
  MIT-licensed demo application showcasing **Stripe Connect + Issuing** integration for virtual card creation, MCC-based spending controls, real-time authorization webhooks, and transaction monitoring. **A demonstration, not an issuing platform**.



### Additional Strong Open-Source Options



- **Pagocards PHP Laravel SDK** — Official SDK for the commercial Pagocards platform (Mastercard/Visa creation, funding, blocking). A **client library**, not a self-hosted issuer .

- **Shatale MCP Server** — MCP server for Shatale's AI agent payment infrastructure with virtual card purchasing. **Client/agent tooling**, not a card issuing backend .



**Frameworks for building custom systems**: There is **no open-source stack** that can issue real payment cards end-to-end. The closest patterns are: **TPT Pay** for a reference architecture on ledger design and card network adapter abstraction (with the caveat that its production adapters are unbuilt) , and **Cards402** for the pattern of proxying card purchases from upstream providers (with the caveat that the fulfillment engine is private) . For developers who want to build *on top of* an issuer, the **Stripe Platform Issuing Demo** and **Elia CLI** demonstrate integration patterns. Anyone seeking to issue cards without a commercial partner should understand that BIN sponsorship, card network certification, and regulatory compliance are not solvable with open-source code alone.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- **Critical scope note**: No production-grade open-source card issuing platform exists. Card issuing requires BIN sponsorship, card network certification (Visa/Mastercard), KYC/AML programs, and fund custody—regulated activities that software alone cannot provide. Open-source projects listed here are demos, simulators, client SDKs, or pre-release experiments; none can issue real cards independently.

- **TPT Pay** is explicitly **pre-release**: payment intents are "in progress," production card network adapters are "planned," and the API compatibility is not yet green . Do not deploy it as a card issuing solution.

- **CardBank** is an **academic project** with no card network integration, BIN management, or real authorization flows .

- **Cards402** depends on a **private fulfillment engine** not included in the open-source repository; the open code is a proxy/orchestration layer, not an issuer .

- SaaS platforms listed assume varying degrees of regulatory and compliance liability; verify contractual terms, BIN sponsorship arrangements, and jurisdictional coverage before committing.



## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Virtual-Physical-Card-Issuing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Virtual-Physical-Card-Issuing&type=date&legend=top-left)

## ☕ Support

Thank you for exploring **Awesome-Virtual-Physical-Card-Issuing**! 🙏 If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new entries or updates
- 📢 **Sharing** it with fellow fintech developers and product leads
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

**Made for fintech developers, product leads, and engineers evaluating card issuing infrastructure.**  

Let's be clear about where open-source ends and regulated card issuing begins.
