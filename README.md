# Awesome-Financial-Services-Insurance-Software

## Top Financial Services & Insurance Software Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Cloud Core Banking & Lending Engines, Insurance Policy Administration & Claims Management (PAS), Digital Loan Origination (LOS), Programmable Financial Ledgers, Actuarial/Quant Pricing & ISO 20022 Payment Rails*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Financial Services & Insurance Software**. These core banking platforms, insurance policy administration systems (PAS), loan origination engines, and programmable ledgers power retail/commercial banks, neobanks, credit unions, microfinance institutions, and Property & Casualty (P&C) / Life insurers—managing deposit accounts, loan amortization schedules, underwriting rules, insurance policy lifecycles, claims adjudication, and ISO 20022 payment clearing.



**Examples** include SAP Fioneer, Guidewire InsuranceSuite, Duck Creek Technologies, Temenos, Mambu, nCino, Thought Machine (Vault Core), Fiserv (Finxact / DNA), FIS (Modern Banking Platform), and Blend (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, flagship open-source core banking & loan management suites (Apache Fineract, Mifos X, Mojaloop, Frappe Lending, Odoo Financial Services), open-source insurance policy & claims administration systems (OpenCBS, OpenUnderwriter / Open Insurance, Frappe/ERPNext Insurance customizations), programmable double-entry ledgers & payment rails (TigerBeetle, Formance Ledger, Blnk, Hyperswitch, Moov ISO 20022), and actuarial/underwriting engines (lifelib, QuantLib, GoRules ZEN) — ideal for banking/insurance architects, FinTech/InsurTech founders, core-systems engineers, and actuarial developers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Company Size (Revenue / Valuation) | Starting Price | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[Fiserv (Finxact, DNA & Premier)](https://fiserv.com)** | Global core banking, real-time cloud ledger (Finxact), card processing, and digital banking infrastructure serving thousands of banks and credit unions. | ~$26B–$30B Market Cap (~$20.8B–$21.2B Annual Revenue) | Enterprise subscription + consumption-based (base platform fee + volume/TPS/positions; typically $100K+/yr) | No public free trial; guided PoC / AWS Marketplace sandbox via sales |
| **[FIS (Modern Banking Platform & Insurance Risk Suite)](https://fisglobal.com)** | Enterprise banking, capital markets, and insurance technology provider delivering cloud-native core processing, treasury, and actuarial Prophet risk modeling. | ~$12.9B Market Cap (~$10.7B–$13B Annual Revenue) | Enterprise custom contracts (typically $200K–$1M+/yr depending on modules & transaction volume) | No public free trial; tailored enterprise demo & Azure/sales PoC |
| **[Guidewire (InsuranceSuite & InsuranceNow)](https://guidewire.com)** | Global market-leading Property & Casualty (P&C) insurance cloud uniting PolicyCenter, BillingCenter, ClaimCenter, and predictive analytics for insurers worldwide. | ~$10.8B–$11.0B Market Cap (~$1.5B TTM Revenue) | Enterprise custom-quoted multi-year cloud subscriptions (typically $500K–$1M+/yr + SI fees) | No public free trial; structured enterprise demos & scoped PoC via sales |
| **[Temenos (Temenos Core & Digital)](https://temenos.com)** | Enterprise banking software platform providing composable retail, corporate, wealth, and Islamic core banking, payments, and AI-driven financial crime mitigation. | ~$5.7B Market Cap (~$1.14B Annual Revenue) | Enterprise custom-quoted modular SaaS (tens of thousands/yr for small modules to $1M+/yr for full core) | No public free trial; customized demo & partner PoC via sales |
| **[Mambu](https://mambu.com)** | SaaS cloud banking and lending engine designed on composable architecture allowing banks, lenders, and FinTechs to configure deposit and loan products via APIs. | $5.5B Valuation (~$165M Contracted ARR) | Enterprise SaaS yearly subscription scaled by TPS + variable storage/compute fees (typically $50K–$100K+/yr) | No public free trial; sandbox/PoC access via sales request |
| **[Thought Machine (Vault Core & Vault Payments)](https://thoughtmachine.net)** | Cloud-native core banking and universal payments platform built on Python Smart Contracts enabling institutions to run any retail, commercial, or multi-currency product on a single real-time ledger. | $2.7B Valuation ($100M+ Est. Annual Revenue) | Enterprise multi-year custom contracts scaled by accounts & transactions (typically $500K+/yr) | No public free trial; PoC/sandbox environment via enterprise sales |
| **[Duck Creek Technologies](https://duckcreek.com)** | Cloud-native P&C and general insurance SaaS platform offering low-code Policy, Billing, Claims, Rating, and Distribution management with rapid product launches. | $2.6B Valuation (Acquired by Vista Equity Partners) | Enterprise SaaS custom quote based on GWP, lines of business & modules (typically $250K+/yr) | No public free trial; guided demo & PoC via sales |
| **[nCino](https://ncino.com)** | Cloud banking platform built for commercial, retail, and mortgage loan origination, treasury management onboarding, and automated credit underwriting workflows. | ~$1.8B–$1.9B Market Cap (~$634M–$641M TTM Revenue) | Starts around $175/mo for basic modules; full enterprise contracts custom-quoted by assets & modules | No public free trial; customized demo & consultation via sales |
| **[SAP Fioneer](https://sapfioneer.com)** | Cloud-native financial services software spun out of SAP delivering core banking, insurance policy/claims management, lending, and regulatory finance solutions on SAP BTP. | ~$250M–$500M Est. Annual Revenue (Private JV) | Enterprise custom quote based on modules, AUM/transactions & SAP BTP deployment (typically $100K+/yr) | No public free trial; guided PoC & scoping call via sales |
| **[Blend](https://blend.com)** | Cloud digital banking and consumer lending origination platform streamlining mortgage, home equity, auto loan, and deposit account applications with automated income/asset verification. | ~$150M–$160M Market Cap (~$130M TTM Revenue) | Enterprise custom quote based on loan volume & modules (typically $50K+/yr) | No public free trial; scheduled demo & PoC via sales |



## Open-Source GitHub Projects



- **[Apache Fineract (`apache/fineract`)](https://github.com)**  

  Flagship Apache Foundation open-source Core Banking System written in Java—providing multi-currency savings/deposit accounts, flexible loan origination & amortization schedules, teller management, maker-checker approvals, and double-entry General Ledger accounting.



- **[Mifos X (`openMF/web-app` & `openMF/community-app`)](https://github.com)**  

  Comprehensive open-source digital financial services platform built atop Apache Fineract offering modern web and Android/iOS client apps for banks, credit unions, and microfinance institutions.



- **[TigerBeetle (`tigerbeetle/tigerbeetle`)](https://github.com)**  

  Mission-critical, strictly serializable open-source distributed financial accounting database written in Zig—engineered as a deterministic, high-throughput core ledger for clearing, settlement, and atomic two-phase transfers.



- **[Formance Ledger (`formancehq/ledger` & Formance Stack)](https://github.com)**  

  Modern, programmable open-source double-entry ledger written in Go featuring the Numscript DSL—serving as an open-source Thought Machine / Mambu ledger alternative for wallets, lending, and payment routing.



- **[Blnk (`jerry-enebeli/blnk`)](https://github.com)**  

  Developer-first open-source financial ledger engine written in Go providing double-entry accounting, multi-currency customer balances, overdraft controls, and automated statement reconciliation.



- **[Frappe Lending (`frappe/lending`) & ERPNext (`frappe/erpnext`)](https://github.com)**  

  Full-featured open-source Loan Origination and Loan Management System (nCino/Blend alternative) integrated with ERPNext accounting—covering loan applications, credit underwriting, collateral/security pledges, EMI schedules, and NPA tracking.



- **[OpenCBS (`opencbs` / OpenCBS Cloud Community)](https://github.com)**  

  Open-source core banking and loan management system supporting client onboarding, customizable loan products, repayment schedules, teller operations, and accounting exports.



- **[Mojaloop (`mojaloop/mojaloop`)](https://github.com)**  

  Linux Foundation open-source reference architecture for interoperable real-time instant payment switches connecting banks, mobile money providers, and FinTechs at national scale.



- **[OpenUnderwriter / Open Insurance (`openunderwriter` / `InsurTech` Open Policy Engines)](https://github.com)**  

  Open-source Java/web insurance Policy Administration System (PAS) supporting quote-to-bind workflows, policy endorsements, renewals, billing schedules, and claims lifecycle management (Guidewire/Duck Creek alternative).



- **[lifelib (`lifelib-dev/lifelib`) & `actuarial` Python Ecosystem](https://github.com)**  

  Leading open-source actuarial modeling library in Python (FIS Prophet / Moody's AXIS alternative) implementing life insurance cash-flow projections, IFRS 17 / Solvency II valuation models, and mortality tables.



- **[QuantLib (`lballabio/QuantLib`) & OpenGamma Strata (`OpenGamma/Strata`)](https://github.com)**  

  Industry-standard open-source C++ and Java quantitative finance libraries for fixed-income/loan pricing, yield curves, derivatives valuation, and institutional asset-liability risk.



- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  

  Ultra-fast open-source business rules engine written in Rust empowering banking credit committees and insurance actuaries to author and execute underwriting decision tables, rate tariffs, and eligibility rules in sub-milliseconds.



- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com)**  

  Modular open-source payment orchestration switch written in Rust providing unified multi-processor checkout, smart routing, vaulting, refunds, and dispute management for financial institutions.



- **[Moov ISO 20022 (`moov-io/iso20022`), Moov ACH (`moov-io/ach`) & Moov Watchman (`moov-io/watchman`)](https://github.com)**  

  Industry-standard open-source Go libraries and microservices implementing ISO 20022 (`pain.001` / `pacs.008` / `camt.053`) banking messages, NACHA ACH clearing, and real-time OFAC sanctions screening.



- **[OpenSanctions (`opensanctions/opensanctions`)](https://github.com)**  

  Comprehensive open-source AML/KYC sanctions and Politically Exposed Persons (PEP) intelligence database aggregating global watchlists and corporate registries for customer/policyholder onboarding.



- **[Odoo Community Edition (`odoo/odoo` - Financial Services, CRM & Accounting)](https://github.com)**  

  Modular open-source business suite adaptable for insurance brokerages, wealth advisors, and financial services firms managing client portfolios, policy renewals, commissions, and double-entry accounting.



- **[Formbricks (`formbricks/formbricks`) & Documenso (`documenso/documenso`)](https://github.com)**  

  Open-source conditional intake forms and legally binding e-signature platforms powering Blend-style digital loan applications, insurance First Notice of Loss (FNOL) claims portals, and signed policy agreements.



- **[Temporal (`temporalio/temporal`)](https://github.com)**
