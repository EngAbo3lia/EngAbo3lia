<div align="center">

# Ahmed Aboalia

**Founder & Product Engineer @ [Majra.dev](https://majra.dev) · Building ERP, SaaS & AI products for MENA**

[![Website](https://img.shields.io/badge/ahmed.aboalia.com-111827?style=flat-square&logo=googlechrome&logoColor=white)](https://ahmed.aboalia.com/)
[![Majra.dev](https://img.shields.io/badge/majra.dev-0F766E?style=flat-square&logo=googlechrome&logoColor=white)](https://majra.dev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-engabo3lia-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/engabo3lia/)
[![X](https://img.shields.io/badge/X-engAbo3lia-000000?style=flat-square&logo=x&logoColor=white)](https://twitter.com/engAbo3lia)
[![Hashnode](https://img.shields.io/badge/Hashnode-engAbo3lia-2962FF?style=flat-square&logo=hashnode&logoColor=white)](https://hashnode.com/@engAbo3lia)
[![Email](https://img.shields.io/badge/ahmed@aboalia.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:ahmed@aboalia.com)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://www.buymeacoffee.com/engAbo3lia)

</div>

---

I'm a **product engineer and founder** based in Egypt. I design, build and ship full-stack SaaS products end to end — architecture, backend, frontend, DevOps, billing and licensing — for businesses across the Middle East and North Africa.

I'm the founder of **[Majra.dev](https://majra.dev)**, an enterprise software company building a connected ecosystem of **18 products**: from an independent ERP & POS platform and SAP Business One extensions to compliance, manufacturing quality, HR, automotive, licensing, ad intelligence and AI tooling. Most are **bilingual Arabic/English (RTL)**, multi-tenant, Dockerised and shipped with real authentication, billing and licence enforcement.

**Currently:** Founder & Product Engineer at **Majra.dev** · SAP Business One Tech Lead at **BE ONE Solutions** · Open to partnerships & freelance work

## Product ecosystem

### Independent SaaS platforms

| Product | What it does | Built with |
|---|---|---|
| **Tajer Cloud** | Complete multi-tenant, multi-branch ERP & POS platform — an independent alternative to SAP B1 and Odoo. POS terminal + Electron offline client, inventory & warehouses, CRM, finance & accounting, restaurant, hotel, school, currency exchange, HR and analytics. Egypt VAT 14%, multi-currency (EGP/SAR/USD), Stripe + Fawry failover, full Arabic/English RTL. | Next.js 15 · NestJS 10 · PostgreSQL · Prisma · TypeScript · Electron |
| **WinScope** ([sales page](https://mbgtools.com/p/winscope/)) | Windows desktop app + cloud backend for MENA media buyers. Finds winning products and creatives across Meta Ad Library, Facebook reels, TikTok Creative Center and Pinterest; search by word, link or image; winner scoring; connects products to Telegram suppliers; CLIP image search; licence-key activation. | Electron · React · SQLite · Node.js · CLIP embeddings |
| **License Manager** | Licensing platform for software products: generate, manage and validate licence keys through a public API — products, customers, expiry, feature flags and device limits, backed by Supabase PostgreSQL. | React · Express · Supabase · PostgreSQL |
| **Proposal Engine** | Turns one Markdown file into a branded, multi-page PDF proposal. Validation and overlap QA, Arabic/RTL support, Python engine, REST API and web UI — the "idea → proposal → product" pipeline. | Python · FastAPI · React · Vite |
| **Aboalia Studio** | Operating system for a creative studio: clients, projects, brief → workflow stages → tasks → deliverables → invoice, a read-only client progress portal and a SAP B1 master-data mirror. | React · Express · PostgreSQL · MinIO · Redis |

### Enterprise suite for SAP Business One

A connected suite that extends and modernises SAP Business One for mid-market companies:

| Product | What it does | Built with |
|---|---|---|
| **[Implementify](https://implementify.majra.dev)** | SAP B1 implementation lifecycle platform: 29 blueprint sections, AI gap analysis and blueprint generation, bidirectional Service Layer sync, master-data management, data-migration workbench, compliance (SOX/GDPR/GoBD), UAT, cutover and billing. | React · Express 5 · PostgreSQL · MongoDB · MinIO · Socket.IO |
| **[InterCompany](https://intercompany.majra.dev)** | Cross-company document synchronisation across separate SAP B1 databases — POs, sales orders, A/R & A/P invoices and deliveries mapped through a universal cross-reference key, with a WSS connectivity agent for firewalled instances. | Node.js · Express 5 · PostgreSQL · Redis/BullMQ · Clean Architecture |
| **Production Quality & IPC** | Manufacturing QMS: 7-stage gated inspections from weighing to release, checklist engine, auto-validation of pH/density/viscosity/fill-weight results, deviation & CAPA lifecycle, batch release decisions, forward/backward traceability and e-signatures. | React · Express 5 · PostgreSQL · Redis · MinIO |
| **Construction Management** | Construction platform for the Egyptian market: tender → contract → BOQ, budgets, client & subcontractor payment certificates, retention 5%+5%, variation orders, site materials, document control, VAT 14% and ETA e-invoicing — posting to SAP B1. | React · Express 5 · PostgreSQL · Redis · MinIO |
| **Human Resources** | Employee lifecycle and payroll: records, leave with UAE-compliant accrual, attendance & timesheets, payroll runs with journal-voucher generation, WPS bank transfer files, penalties, overtime, incentives and end-of-service gratuity. | React · Express 5 · PostgreSQL · SAP B1 Service Layer |
| **AutoMotive** | Automotive sales & service platform: job orders, repair orders, vehicle inspections, warranty approvals, Customer 360, Vehicle 360, car payments, registered vehicles, targets & territories, stock, reconciliation and a workflow engine. | React · Express · PostgreSQL · SAP B1 Service Layer · PWA |
| **Point of Sale (Majra Retail)** | Retail POS for SAP B1: offline-capable terminals, real-time sync across 25 master-data entities and a hub-and-spoke topology for multi-branch retail — with ZATCA and ETA e-invoicing readiness. | React · Express · PostgreSQL · MongoDB · Redis · MinIO |
| **[POS Lite](https://poslite.majra.dev)** | Standalone offline-first POS: a single container with SQLite, machine-locked licensing and a 30-day trial — also packaged as a desktop app. | React · Express 5 · SQLite · Tauri |
| **Reports & Queries Manager** | Crystal Reports alternative: visual query builder with live OData preview, band-based report designer with charts, scheduled email delivery, report catalogue and PDF/XLSX/DOCX exports. | React · Express 5 · PostgreSQL · MinIO |
| **Creative Suite (Web Client)** | Browser-based SAP B1 client: full menu structure, business partners, sales and purchasing cycles with copy-from/to, dynamic master-data forms and Arabic/English RTL. | Next.js · React · TypeScript · shadcn/ui |
| **Majra Compliance** | E-invoicing and tax compliance for SAP B1: Saudi ZATCA (XML generation, digital signing, real-time API submission, credit notes, foreign currency), Egypt ETA and UAE e-invoicing. | C# · .NET · SAP B1 SDK |

### AI & developer tools

| Product | What it does | Built with |
|---|---|---|
| **SAPBusinessOneUI.Handler** | AI-first SAP B1 form designer — an MCP server for agents plus a visual editor for VS Code and Visual Studio 2022+ that builds `.b1f` forms from reusable components. | TypeScript · MCP · VS Code / VSIX |
| **SAP Harness** | Plain-language assistant for SAP Business One: ask in English, get live answers from your data, and post documents only after you confirm. | Desktop · LLM tooling |

## How I build

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SAP B1](https://img.shields.io/badge/SAP%20Business%20One-0FAAFF?style=flat-square&logo=sap&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

| Layer | Tools I work with |
|---|---|
| **Frontend** | React 18/19 · Next.js 15 · Vite · Redux Toolkit · Tailwind CSS · shadcn/ui · Electron · Tauri · i18next (AR/EN RTL) · WPF · WinForms |
| **Backend** | Node.js · Express 5 · NestJS 10 · ASP.NET Core / .NET · C# · SAP B1 SDK / DI API / UI API / Service Layer · FastAPI · Socket.IO · SSE · BullMQ · Hangfire |
| **Data** | PostgreSQL 15 · SQL Server · SAP HANA · SQLite · MongoDB · Redis · MinIO / S3 · Cloudflare R2 · Supabase · Prisma |
| **AI** | MCP servers · OpenAI API · CLIP embeddings · RAG pipelines · LLM fine-tuning (Qwen + vLLM) · n8n automation · agent harnesses |
| **DevOps** | Docker Compose (5–11 services) · Dokploy · Traefik · GHCR · GitHub Actions CI/CD · Vercel · Prometheus · Grafana · cAdvisor |
| **Engineering** | Clean Architecture · multi-tenant SaaS · offline-first sync · bilingual AR/EN RTL · spec-driven development · built-in licensing & billing |

## GitHub activity

![2026](https://img.shields.io/badge/2026-4%2C050%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![2025](https://img.shields.io/badge/2025-1%2C019%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![2024](https://img.shields.io/badge/2024-131%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![2023](https://img.shields.io/badge/2023-526%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![2022](https://img.shields.io/badge/2022-381%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![2021](https://img.shields.io/badge/2021-280%20contributions-2DA44E?style=flat-square&logo=github&logoColor=white)
![Total](https://img.shields.io/badge/Total-6%2C387%20contributions-1F883D?style=flat-square&logo=github&logoColor=white)

![Followers](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FEngAbo3lia&query=%24.followers&label=Followers&style=flat-square&logo=github&logoColor=white&color=2DA44E)
![Public repos](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fusers%2FEngAbo3lia&query=%24.public_repos&label=Public%20repos&style=flat-square&logo=github&logoColor=white&color=2DA44E)

<div align="center">

<img src="https://streak-stats.demolab.com?user=EngAbo3lia&hide_border=true&background=00000000&sideLabels=8B949E&sideNums=8B949E&dates=8B949E&stroke=8B949E&ring=2DA44E&fire=2DA44E&currStreakNum=2DA44E&currStreakLabel=2DA44E" alt="GitHub streak" />

</div>

**By the numbers** — 18 products in the Majra.dev ecosystem · 236 original repositories · 105 written in C# · 32 e-invoicing & compliance projects · 41 developer-tooling projects · 39 AI & automation projects

## Experience

| Role | Company | Period | Highlights |
|---|---|---|---|
| **SAP Business One Tech Lead** | BE ONE Solutions | Jan 2025 – Present | Intercompany integration, e-invoicing and AI-first SAP B1 tooling |
| **Team Lead — SAP B1** | New Smart Vision | Sep 2023 – Dec 2024 | 5 add-ons and 2 web services: POS barcode printing, quotation automation, inventory, LC/LG management |
| **Sr. SAP B1 Technical Consultant** | Retail Pro International | May 2023 – Aug 2023 | Two-way integration between SAP B1 Service Layer and the PRIZM API with Hangfire |
| **Sr. SAP B1 Technical Consultant** | INNOVATECH | Apr 2021 – Sep 2023 | Add-ons and e-invoicing integrations across 10+ client projects, including Dealer Business One (DB-ONE) and Pro-Chem e-invoicing |
| **SAP B1 Technical Consultant** | F1-MEA | Apr 2019 – Apr 2021 | 3 add-ons: SAP Cheque/Tax Register alternative reports, Notes Processing Management, HR & Quality Control |

## Beyond work

- **[chimera-vocal-synth-arabic](https://github.com/EngAbo3lia/chimera-vocal-synth-arabic)** — Arabic vocal synthesizer written in Rust
- **[flow](https://github.com/EngAbo3lia/flow)** — YouTube / YouTube Music client for Android, built with Jetpack Compose
- **[cleanyourtv](https://github.com/EngAbo3lia/cleanyourtv)** — debloat Android / Google TV over Wi-Fi
- **[Zatca.Invoicing.Public](https://github.com/EngAbo3lia/Zatca.Invoicing.Public)** — public SAP B1 add-on for Saudi ZATCA e-invoicing compliance

**Languages:** Arabic (native) · English (advanced)

---

<div align="center">

💬 **Open to partnerships and freelance work** — [ahmed@aboalia.com](mailto:ahmed@aboalia.com) · [ahmed.aboalia.com](https://ahmed.aboalia.com/) · [majra.dev](https://majra.dev)

</div>
