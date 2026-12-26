# Robert Torres

**Payroll, HR & benefits technology · Financial data and automation**

I help businesses run payroll, HR, benefits and retirement on one platform. Through [Arc Intelligence](https://arcintelligence.net/), my
Salt Lake City consultancy, I partner with PayLogics to move Utah employers onto the isolved People Cloud
HRIS. Before that I spent 15+ years as a wealth advisor at E\*TRADE, Charles Schwab and Merrill Lynch,
working with retirement plans, equity compensation, trust services and the platforms behind them.

The projects here put that domain knowledge into working code: payroll conversions, retirement plan
compliance, reconciliations, data quality and reporting pipelines. Each one runs on synthetic data, has
tests and CI, and explains its method in the README.

[Website](https://arcintelligence.net/) ·
[LinkedIn](https://www.linkedin.com/in/robert-torres-394535381) ·
[Hugging Face](https://huggingface.co/Torres1980) ·
[Kaggle](https://www.kaggle.com/roberttorres1980) ·
[Stack Overflow](https://stackoverflow.com/users/33333871/robert-torres) ·
[Postman](https://www.postman.com/rtorres1980) ·
[Weights & Biases](https://forge.coreweave.com/profile/rtorres1980) ·
[ORCID](https://orcid.org/0009-0003-8528-577X) ·
Salt Lake City, UT

---

## Research

**[The Seventh Business Day: Late Deposits, Missing Bonds and the Small American 401(k)](https://doi.org/10.5281/zenodo.25644405)** (2026), an
independent report on 669,581 small 401(k) plans, from their own Department of Labor filings. Of the plans that
reported late deposits in 2023, 39.9% reported them again in 2024, against 2.6% of the rest. Some of those repeats are
old failures still being corrected.

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25644405.svg)](https://doi.org/10.5281/zenodo.25644405)

## Featured projects

### Payroll, HR & retirement plans
| Project | What it does |
|---|---|
| [**Payroll Conversion Audit**](https://github.com/RTorres1980/payroll-conversion-audit) · [live demo](https://huggingface.co/spaces/Torres1980/payroll-conversion-audit) | Pre-go-live audit for a business switching payroll providers: missing employees, pay rate and status differences, YTD balances that don't tie, Social Security wage-base and Medicare checks, deductions with the wrong tax treatment, invalid routing numbers and missing state tax accounts |
| [**PayFlow Treasury API**](https://github.com/RTorres1980/payflow-treasury-api) · [live demo](https://huggingface.co/spaces/Torres1980/payflow-treasury) · [analysis on Kaggle](https://www.kaggle.com/code/roberttorres1980/how-much-cash-does-a-payroll-company-need) · [Postman workspace](https://www.postman.com/rtorres1980) | Payroll funding API: checks ABA routing numbers, works out ACH send dates around bank holidays, tracks return rates against Nacha thresholds and forecasts cash. OpenAPI spec, Node backend, tests and a Postman collection whose tests recalculate each answer; planned in Jira, with updates posting to Slack |
| [**ACH File Checker**](https://github.com/RTorres1980/ach-file-checker) | Java library and command-line tool that builds payroll ACH files and checks them before they go to the bank: routing numbers, counts, hashes, totals, bank holidays and duplicate payments. Built with Apache Maven and published on GitHub Packages |
| [**401(k) Plan Health Explorer**](https://huggingface.co/spaces/Torres1980/plan-health-explorer) · [report](https://doi.org/10.5281/zenodo.25644405) | Turns the Department of Labor's Form 5500-SF filings into a health score and compliance flags for any small 401(k) plan: late deposits, bonding gaps, high fees. It is the data behind my [published report](https://doi.org/10.5281/zenodo.25644405) |
| [**Late Again**](https://github.com/RTorres1980/late-again) · [model](https://huggingface.co/Torres1980/late-again) · [notebook on Kaggle](https://www.kaggle.com/code/roberttorres1980/which-401-k-plans-will-pay-workers-late) · [report on Weights & Biases](https://forge.coreweave.com/wandb/rtorres1980-arc-intelligence/late-again/reports/Late-Again--VmlldzoxODQ3Nzk5Mw==) | Predicts which small 401(k) plans will report a new late deposit next year. Tested once on 584,775 plans: 44% of its riskiest 1% were newly late, against 30% for the simple rule "late last year, so late again" |
| [**DeferralGuard**](https://github.com/RTorres1980/deferral-guard) | Section 409A compliance screening for nonqualified deferred compensation plans: election timing, specified-employee delays and distribution checks, on Oracle Autonomous Database, APEX and OCI Generative AI |
| [**Workday Financials Data Conversion**](https://github.com/RTorres1980/workday-financials-data-conversion-lead-demo) | Mock conversion from NetSuite and Concur to Workday: mappings, load files, validation, reconciliation and project documents |

### Private markets & equity compensation
| Project | What it does |
|---|---|
| [**capstack**](https://github.com/RTorres1980/capstack) | Auditable private-capital operations: 409A valuations (OPM backsolve, DLOM), QSBS Section 1202 screening, pro-rata capital calls and portfolio KPI validation, with a tamper-evident ledger that replays any result |
| [**Alternatives Data Integrity**](https://huggingface.co/spaces/Torres1980/alts-data-integrity) | Reconciles alternative-investment and insurance activity between iCapital and Addepar, auto-fixing only reversible, rule-based breaks |
| [**Alternatives Transaction Classifier**](https://huggingface.co/Torres1980/alts-transaction-classifier) | Text classifier that maps GP, administrator and carrier statement lines to 18 transaction types, with a confidence threshold that routes uncertain items to a person |

### Trading & capital markets operations
| Project | What it does |
|---|---|
| [**secid-recon**](https://github.com/RTorres1980/secid-recon) | Validates and converts CUSIP, ISIN and SEDOL identifiers, maps them to FIGIs through OpenFIGI, and reconciles positions across custodian and administrator files, deployed as a hardened API on Kubernetes |
| [**Trading Operations Suite**](https://github.com/RTorres1980/m1-trading-ops-suite) | Reconciles trades against broker confirmations, classifies every break, runs post-trade compliance checks, and produces an Excel report and a Streamlit dashboard |
| [**Trading Ops Reconciliation Suite**](https://github.com/RTorres1980/trading-ops-reconciliation-suite) | Position and cash reconciliation against the custodian with suggested causes, plus best-execution analytics |
| [**Securitized Products Analytics**](https://github.com/RTorres1980/SecuritizedProductsAnalytics) | Monthly cash-flow model for ABS, MBS and CMBS tranches with prepayment, default and spread stress tests |
| [**Private Placement Screener**](https://github.com/RTorres1980/Private-Placement-Screener) | Screens private placement notes on NAIC designation, leverage, coverage and covenants, then ranks them on relative value |
| [**Investor Services Toolkit**](https://github.com/RTorres1980/Capital-Markets) | Investor-level cash-flow reporting, data exception checks and a dashboard |

### Data engineering & analytics
| Project | What it does |
|---|---|
| [**Validata**](https://github.com/RTorres1980/Validata) | Streaming ETL (Kafka → Postgres) with record-level validation and table-level data quality checks that gate each run |
| [**Wealth ETL Project**](https://github.com/RTorres1980/wealth-etl-project) | Combines client, account, holding and transaction data, ties holdings to custodian balances, and flags data issues |
| [**Financial Markets ETL**](https://github.com/RTorres1980/Financial-Market-ETL) | Config-driven market data pipeline to CSV and SQLite, with Docker and scheduled GitHub Actions runs |
| [**Retail & Manufacturing Financial Intelligence**](https://github.com/RTorres1980/Local-Corporate) | P&L by location, subledger-to-GL reconciliation, inventory turnover and GMROI, and a revenue forecast |

### Insurance & sales strategy
| Project | What it does |
|---|---|
| [**Insurance Pricing Algorithm**](https://github.com/RTorres1980/insurance-pricing-algorithm) | Term life rating engine: mortality-based net premiums, risk-class factors, underwriting limits and modal premiums |
| [**Life & Annuity Account Strategy**](https://github.com/RTorres1980/life-annuity-account-strategy) | Strategic account planning for carriers, IMOs and BGAs: account health scoring, a weighted forecast and account plans |
| [**Partner Outreach Agent**](https://huggingface.co/spaces/Torres1980/partner-outreach-agent) | Salesforce Agentforce agent design for advisor referral partner outreach, with a compliance pre-check on every draft |

Also: [Crypto Intelligence Analysis](https://github.com/RTorres1980/Crypto_Intelligence_Analysis) ·
[Friends, Foes & Office Productivity](https://github.com/RTorres1980/workplace-productivity-analysis), a lighthearted lesson in why correlation isn't causation

---

## Open-source contributions

| Project | Contribution |
|---|---|
| [FINOS FDC3](https://github.com/finos/FDC3) (Linux Foundation) | [#2368](https://github.com/finos/FDC3/pull/2368): Getting Started section for the documentation ([#1395](https://github.com/finos/FDC3/issues/1395)) |
| [Addepar/RedFlag](https://github.com/Addepar/RedFlag) | [#19](https://github.com/Addepar/RedFlag/pull/19): fixed HTML comment stripping that was silently disabled, so PR template comments no longer reach the model, and a recursive `message` setter |
| [Addepar/ember-table](https://github.com/Addepar/ember-table) | [#1263](https://github.com/Addepar/ember-table/pull/1263): fixed a crash when the loading indicator is torn down mid-update, with a regression test |
| [Addepar/ember-table](https://github.com/Addepar/ember-table) | [#1264](https://github.com/Addepar/ember-table/pull/1264): fixed newly added columns rendering hidden under slack width constraints, with a regression test |

---

## Skills

**Payroll, HR & benefits technology:** isolved People Cloud (administration, payroll, benefits, onboarding) · Workday · payroll conversions and YTD balancing · compensation and pay structures · benefit plan implementation · total rewards

**Retirement plans & compliance:** 401(k) and defined benefit plans · nonqualified deferred compensation (409A) · ERISA, IRS and DOL compliance · equity compensation and stock plan services · trust services

**Data & analytics:** Python · Excel · Power BI · Tableau · Streamlit · ETL and streaming pipelines (Kafka, PostgreSQL, SQLite) · data quality and validation · data conversion and migration · reconciliation and exception reporting

**Cloud, AI & DevOps:** Oracle Cloud Infrastructure, Autonomous Database and APEX · Microsoft Azure · generative AI and machine learning · Docker · Kubernetes · GitHub Actions

**Delivery & collaboration:** Jira (planning, commits linked to tasks) · Slack (repo updates) · GitHub · Postman (API design, mock servers, automated tests)

**CRM & revenue operations:** Salesforce (administration, sales operations) · HubSpot (reporting, data integrations, Service Hub) · Pipedrive · Mailchimp

**Tax & accounting:** individual and business tax preparation (IRS VITA) · equity compensation and cryptocurrency tax · bookkeeping · QuickBooks

---

## Certifications

64 certifications, kept in sync with my [LinkedIn profile](https://www.linkedin.com/in/robert-torres-394535381/details/certifications/). Expand a category for issuers, dates and verification links.

<details>
<summary><b>AI & cloud</b> (9)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| Oracle Autonomous Database Cloud Certified Professional | Oracle | Oct 2025 | [Verify](https://catalog-education.oracle.com/pls/certview/sharebadge?id=CD87E135A77FACB59453D827EC82B80822562484F4843142EC9899CE3A87E394) |
| Oracle Cloud Infrastructure Certified Generative AI Professional | Oracle | Sep 2025 | [Verify](https://catalog-education.oracle.com/pls/certview/sharebadge?id=C3A6A05D11D446A656DF63FD78A62AE4AB07526E5D755781B9DDA68FA4D30D20) |
| Oracle Cloud Infrastructure Certified AI Foundations Associate | Oracle | Sep 2025 | [Verify](https://www.credly.com/users/robert-torres.6f40af95) |
| Oracle APEX: Foundations | Oracle | Aug 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/TNQS8HR7VNOH) |
| Oracle Cloud and AI | Oracle | — | [Verify](https://www.coursera.org/account/accomplishments/specialization/certificate/QNUUC7ZYZ03G) |
| IBM Generative AI Engineering | IBM | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/XXGMPGVF1ZAV) |
| Artificial Intelligence Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/857a6d2c-d002-4175-b8bc-7eda448515cf) |
| Cloud Computing Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/045a6eb5-7e19-455c-9bf1-28056b78f524) |
| Microsoft Certified: Azure Fundamentals | Microsoft | Mar 2025 | [Verify](https://learn.microsoft.com/api/credentials/share/en-us/RobertTorres-7257/57DF5FC938651D6C) |

</details>

<details>
<summary><b>Data analytics & BI</b> (10)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| Google Advanced Data Analytics | Google | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/H97SAWO0S7J8) |
| Google Data Analytics | Google | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/3KCL43W4H596) |
| IBM Data Analyst Professional | IBM | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/98IZVLO0FBK3) |
| IBM Data Science Professional | IBM | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/YFKU34FF3E7B) |
| IBM Data Engineering Professional | IBM | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/9TA9WCGLKU29) |
| IBM Business Intelligence (BI) Analyst Professional | IBM | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/B2TF9RFQT1LR) |
| Tableau Business Intelligence Analyst | Tableau | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/Y1EIDBBECRQI) |
| Data Analysis and Visualization with Power BI | Microsoft | Sep 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/R6YL4DXMQV4P) |
| Data Modeling in Power BI | Microsoft | Sep 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/KJD24T09YPH9) |
| Data Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/9e0ccd5a-4f41-409c-8a1c-255c016b28a8) |

</details>

<details>
<summary><b>Technology, security & project management</b> (6)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| IBM SkillsBuild IT Support Technician Certificate | IBM | May 2025 | [Verify](https://www.credly.com/badges/c8fe2539-f14f-4fc7-b217-58016115fede) |
| Information Technology Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/edb1d996-a901-4d9f-bdd3-63dd3aa8a1d3) |
| Cybersecurity Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/0537d888-0c57-489a-8b53-7ccd7255173e) |
| Advanced Network Security | LearnQuest | — | [Verify](https://www.coursera.org/account/accomplishments/specialization/certificate/Y8G97FC6S9S7) |
| User Experience Design Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/fe0794f0-37cb-44bb-b82d-4de61546340d) |
| Project Management Fundamentals | IBM | May 2025 | [Verify](https://www.credly.com/badges/46b57e62-6f5d-42c8-9fd8-0b734f9ff405) |

</details>

<details>
<summary><b>Payroll, HR & benefits</b> (11)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| Benefits: Implementing Plans | isolved | Oct 2026 | — |
| Payroll (Customer) | isolved | Oct 2026 | — |
| Benefits Intro | isolved | Sep 2026 | — |
| Certification Journey: Onboarding | isolved | Sep 2026 | — |
| Daily Administration for the Administrator User (isolved People Cloud) | isolved | Jul 2026 | — |
| Workday Basics Series | Workday | Sep 2025 | [Verify](https://www.coursera.org/account/accomplishments/verify/5FEF6FPEXPVE) |
| Fundamentals of Benefit Strategies | ADP | Sep 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/AF9Q1VMQO84I) |
| Compensation: Job Evaluations & Pay Structures | ADP | Aug 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/GZG3FE1BU8IX) |
| Fundamentals of Compensation Strategies | ADP | Aug 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/RZRI8P280YPJ) |
| Essential Skills for Comp & Benefits Professionals | ADP | Aug 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/XTV77L24UJNB) |
| Total Rewards & the Role of Compensation & Benefits | ADP | Aug 2025 | [Verify](https://www.coursera.org/account/accomplishments/records/CV1Y3ZWD6GPW) |

</details>

<details>
<summary><b>Tax, accounting & finance</b> (11)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| Intuit Academy Tax Preparation Training | Intuit | Nov 2026 | — |
| VITA/TCE Basic Certification | Internal Revenue Service | May 2026 | — |
| Intuit Academy Cryptocurrency Tax Exam | Intuit | May 2026 | [Verify](https://www.credly.com/badges/d6d4bf9e-5441-4b0f-9f08-d1cb497ca96c) |
| Intuit Academy Equity Compensation Tax Exam | Intuit | Mar 2026 | [Verify](https://www.credly.com/badges/095fd911-936f-462b-a127-310c880092d3) |
| Intuit Academy Tax Exam – Level 2 | Intuit | — | — |
| Intuit Academy Business Tax | Intuit | — | — |
| Intuit Academy Tax Planning Strategies | Intuit | — | — |
| Intuit Academy Tax Exam – Level 1 | Intuit | Mar 2026 · expires Mar 2027 | [Verify](https://www.credly.com/badges/f35e4f80-0e10-4a7c-95fb-753db243509f) |
| Intuit Bookkeeping Certification | Intuit | Mar 2026 | [Verify](https://www.credly.com/badges/9fcd091a-4454-46d7-befb-a81cfbac74f7) |
| QuickBooks Solution Selling – Product | Intuit | Mar 2026 | [Verify](https://www.credly.com/badges/03c754d8-b991-4677-8f33-b5de204cfb82) |
| QuickBooks Solution Selling – Sales | Intuit | Mar 2026 | [Verify](https://www.credly.com/badges/6cca8b3f-ec93-4663-bb45-08f22c6f967d) |

</details>

<details>
<summary><b>CRM, sales & marketing</b> (15)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| Salesforce Admin Certification | LearnKartS | — | [Verify](https://www.coursera.org/account/accomplishments/specialization/certificate/7UWPE7YTLDSP) |
| Salesforce Sales Development Representative | Salesforce | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/QDH0C0YLYUDC) |
| Salesforce Sales Operations | Pathstream | Jun 2025 | [Verify](https://www.coursera.org/account/accomplishments/specialization/7EM7WSG8SJY7) |
| HubSpot Reporting Certified | HubSpot Academy | Jul 2026 | [Verify](https://app-na2.hubspot.com/academy/achievements/xcggq3wl/en/1/robert-torres/hubspot-reporting-certified) |
| Email Marketing Certified | HubSpot Academy | — | [Verify](https://app-na2.hubspot.com/academy/achievements/989p8r1n/en/1/robert-torres/email-marketing-certified) |
| Inbound Sales Certified | HubSpot Academy | — | [Verify](https://app-na2.hubspot.com/academy/achievements/r2r4gh0j/en/1/robert-torres/inbound-sales-certified) |
| Service Hub Software Certified | HubSpot Academy | — | [Verify](https://app-na2.hubspot.com/academy/achievements/88xtjw6v/en/1/robert-torres/service-hub-software-certified) |
| HubSpot Data Integrations Certified | HubSpot Academy | — | [Verify](https://app-na2.hubspot.com/academy/achievements/8myjrgq8/en/1/robert-torres/hubspot-data-integrations-certified) |
| HubSpot Inbound Marketing Certification | HubSpot Academy | Jun 2025 · expires Jul 2027 | [Verify](https://app-na2.hubspot.com/academy/achievements/hjxgvpx6/en/1/robert-torres/inbound) |
| HubSpot Revenue Operations | HubSpot Academy | Jun 2025 · *expired Jul 2026* | [Verify](https://app-na2.hubspot.com/academy/achievements/8f505l1j/en/1/robert-torres/revenue-operations) |
| Inbound Marketing Optimization | HubSpot Academy | Jun 2025 · *expired Jul 2026* | [Verify](https://app-na2.hubspot.com/academy/achievements/zffdgtt9/en/1/robert-torres/inbound-marketing-optimization) |
| HubSpot SEO | HubSpot Academy | Jun 2025 · *expired Jul 2026* | [Verify](https://app-na2.hubspot.com/academy/achievements/vg89cln3/en/1/robert-torres/seo) |
| Mailchimp Foundations | Intuit Mailchimp | Aug 2026 | — |
| SMS Marketing | Intuit Mailchimp | Aug 2026 | [Verify](https://www.mailchimpacademy.com/student/award/maUrTWYL5W1aDWCQzyKBQW63) |
| Search Engine Optimization (SEO) | University of California, Davis | — | [Verify](https://www.coursera.org/account/accomplishments/specialization/certificate/194GXY2RR1E9) |

</details>

<details>
<summary><b>Healthcare administration</b> (2)</summary>

| Certification | Issuer | Issued | Verify |
|---|---|---|---|
| AAPC Medical Biller | AAPC | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/B3DGVAIEODOV) |
| Johns Hopkins Medical Office Manager | The Johns Hopkins University | — | [Verify](https://www.coursera.org/account/accomplishments/professional-cert/certificate/UNCGQWPQLYRM) |

</details>
