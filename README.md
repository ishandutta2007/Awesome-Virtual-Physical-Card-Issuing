# Awesome-Virtual-Physical-Card-Issuing

# Top Virtual & Physical Card Issuing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Card Program Management, Issuing APIs & Embedded Finance*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Virtual & Physical Card Issuing**. These tools let fintechs, neobanks, and platforms create and manage payment cards—virtual, physical, or single-use—with spending controls, real-time authorization, and ledger integration, without becoming a card issuer or holding a BIN sponsorship directly.

**Examples** include Stripe Issuing, Marqeta, Lithic, Galileo, Adyen Issuing, Highnote, Unit, Wallester, Enfuce, Nium, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has **no production-grade open-source equivalent** to commercial card issuing platforms. The open-source landscape is either **demos** (showing how to integrate with Stripe or Lithic APIs), **simulators** (sandbox-only environments with no real BIN or card network connection), or **experimental/pre-release projects** with self-declared gaps in card network adapters. Issuing real cards requires BIN sponsorship, card network certification (Visa/Mastercard), KYC/AML compliance, and fund custody—regulated activities that open-source software alone cannot provide.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Stripe Issuing](https://stripe.com/issuing)**  
  Card issuing API with instant virtual card creation, real-time authorization webhooks, MCC-based spending controls, and integration with Stripe Connect for platform models. The most accessible entry point for developers; no minimum volume or BIN sponsorship required .

- **[Marqeta](https://www.marqeta.com/)**  
  Enterprise card issuing platform with granular card product configuration (card lifecycle, service codes, expiration offsets, fulfillment BIN prefixes, digital wallet tokenization); sandbox environments for public evaluation and private customer integration . Powers many large fintech and neobank programs.

- **[Lithic](https://www.lithic.com/)**  
  Developer-first card issuing API with a clean REST interface; virtual cards can be created in a single request and used immediately. Sandbox and production environments with API keys; the `lithic` Node.js SDK provides typed methods for card creation and management .

- **[Galileo (SoFi)](https://www.galileo-ft.com/)**  
  Payments processing and card issuing platform offering program management, ledger, and risk services; often used by neobanks and fintechs needing a full-stack processor relationship.

- **[Adyen Issuing](https://www.adyen.com/issuing)**  
  Card issuing within Adyen's unified payments platform; enables platforms to create virtual and physical cards for payouts, expense management, and embedded finance use cases.

- **[Highnote](https://www.highnote.com/)**  
  Modern card issuing and program management platform with a focus on developer experience and embedded finance; offers APIs for card creation, spending controls, and ledger management.

- **[Unit](https://www.unit.co/)**  
  Banking-as-a-service platform with card issuing alongside deposit accounts and lending; targets fintechs building embedded banking products.

- **[Wallester](https://wallester.com/)**  
  European card issuing and expense management platform; offers Visa card programs with white-label options for businesses.

- **[Enfuce](https://enfuce.com/)**  
  Nordic card issuing and processing platform with a focus on sustainability and compliance; provides Visa and Mastercard programs for fintechs and enterprises.

- **[Nium](https://www.nium.com/)**  
  Global payments and card issuing platform with cross-border capabilities; supports virtual card issuance for payouts, travel, and expense use cases across multiple regions.

## Open-Source GitHub Projects

- **[TPT Pay (tpt-solutions/tpt-payments)](https://github.com/tpt-solutions/tpt-payments)**  
  MIT/Apache-2.0 dual-licensed, self-hostable payment platform positioned as an open-source Stripe alternative. Includes a **`CardNetworkAdapter` interface** with a `SandboxAdapter` for testing; `BankSponsorAdapter` and `DirectAcquiringAdapter` are **planned, not built**. Project status is **pre-release**: payment intents are "in progress," API compatibility is "planned," and the credit chain is a simulator with no consensus or networking . **Not production-ready**—useful as a reference architecture for ledger and adapter design, not as a card issuing platform.

- **[CardBank (messaoudsoufiane)](https://github.com/messaoudsoufiane/CardBank)**  
  Academic Spring Boot project (Java 17) for managing bank accounts and **physical/virtual cards**; generates card numbers, CVCs, creation/expiration dates, and supports JWT authentication. **Explicitly academic**, not production software—no card network integration, BIN management, or real authorization flows .

- **[Cards402 (CTX-com)](https://github.com/CTX-com/Cards402)**  
  Open-source backend for issuing **virtual Visa cards to AI agents** funded via USDC/XLM on Stellar. Includes Soroban smart contract, policy engine (spend limits, approval flows), and TypeScript SDK with MCP server. **Caveat**: The fulfillment engine that actually obtains cards from upstream providers is a **separate private service** not included in the repository. This is a proxy/orchestration layer, not a card issuer .

- **[Elia CLI (@eliahq/cli)](https://www.npmjs.com/package/@eliahq/cli)**  
  MIT-licensed command-line interface for Elia Pay (a commercial card issuing platform). Supports listing, creating, suspending, and canceling virtual/physical cards in **sandbox and live environments**. This is a **client SDK for a SaaS provider**, not a self-hosted issuing platform .

- **[Stripe Platform Issuing Demo (kater-stripe)](https://github.com/kater-stripe/platform-issuing)**  
  MIT-licensed demo application showcasing **Stripe Connect + Issuing** integration for virtual card creation, MCC-based spending controls, real-time authorization webhooks, and transaction monitoring. **A demonstration, not an issuing platform**—it requires a Stripe account with Issuing enabled and delegates all card issuing to Stripe .

### Additional Strong Open-Source Options

- **Pagocards PHP Laravel SDK** — Official SDK for the commercial Pagocards platform (Mastercard/Visa creation, funding, blocking). A **client library**, not a self-hosted issuer .
- **Shatale MCP Server** — MCP server for Shatale's AI agent payment infrastructure with virtual card purchasing. **Client/agent tooling**, not a card issuing backend .

**Frameworks for building custom systems**: There is **no open-source stack** that can issue real payment cards end-to-end. The closest patterns are: **TPT Pay** for a reference architecture on ledger design and card network adapter abstraction (with the caveat that its production adapters are unbuilt) , and **Cards402** for the pattern of proxying card purchases from upstream providers (with the caveat that the fulfillment engine is private) . For developers who want to build *on top of* an issuer, the **Stripe Platform Issuing Demo** and **Elia CLI** demonstrate integration patterns. Anyone seeking to issue cards without a commercial partner should understand that BIN sponsorship, card network certification, and regulatory compliance are not solvable with open-source code alone.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source card issuing platform exists. Card issuing requires BIN sponsorship, card network certification (Visa/Mastercard), KYC/AML programs, and fund custody—regulated activities that software alone cannot provide. Open-source projects listed here are demos, simulators, client SDKs, or pre-release experiments; none can issue real cards independently.
- **TPT Pay** is explicitly **pre-release**: payment intents are "in progress," production card network adapters are "planned," and the API compatibility is not yet green . Do not deploy it as a card issuing solution.
- **CardBank** is an **academic project** with no card network integration, BIN management, or real authorization flows .
- **Cards402** depends on a **private fulfillment engine** not included in the open-source repository; the open code is a proxy/orchestration layer, not an issuer .
- SaaS platforms listed assume varying degrees of regulatory and compliance liability; verify contractual terms, BIN sponsorship arrangements, and jurisdictional coverage before committing.

---

**Made for fintech developers, product leads, and engineers evaluating card issuing infrastructure.**  
Let's be clear about where open-source ends and regulated card issuing begins.
