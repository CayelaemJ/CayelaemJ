<div align="center">

<img src="./assets/omnimaster-data-universe.svg" width="100%" alt="The OmniMaster: Cayelaem Jantjies building a bridge from source data through trusted systems to human impact." />

<a href="https://omnimaster-portfolio.onrender.com"><img src="https://img.shields.io/badge/ENTER_THE_LIVE_PORTFOLIO-182F3D?style=for-the-badge&logo=render&logoColor=F7CF80" alt="Enter the live OmniMaster portfolio" /></a>
<a href="https://www.linkedin.com/in/cayelaem-jantjies-000b45144/"><img src="https://img.shields.io/badge/CONNECT_ON_LINKEDIN-182F3D?style=for-the-badge&logo=linkedin&logoColor=83E1D0" alt="Connect on LinkedIn" /></a>
<a href="mailto:cay.jantjies1703@gmail.com"><img src="https://img.shields.io/badge/LET'S_BUILD-182F3D?style=for-the-badge&logo=gmail&logoColor=F7CF80" alt="Contact Cayelaem" /></a>

### DATA & PLATFORM ENGINEERING  ·  FULL-STACK SYSTEMS  ·  ANALYTICS  ·  APPLIED AI

**Johannesburg, South Africa** · 3+ years building across banking, FMCG, media, manufacturing, agriculture and social impact

[THE WORK](#the-work) · [THE TECHNOLOGY ATLAS](#the-technology-atlas) · [THE 3D GARDEN](#the-3d-garden) · [THE STORY](#the-story) · [THE DEEP DIVE](#the-deep-dive)

</div>

---

## I build the whole chain

I don't stop at the chart. I trace the source, engineer the pipeline, model the meaning, build the product, and make the result usable.

<div align="center">

| **270M+** | **40%** | **Up to 70%** | **4 markets** |
|:--:|:--:|:--:|:--:|
| survey records processed | reported dashboard speed-up | less manual reporting effort | banking analytics delivered |

</div>

<sub>Historical project outcomes, not live system metrics. Every number is tied to documented work; client-owned source and sensitive data stay private.</sub>

<p align="center">
  <img src="./assets/system-map.svg" width="96%" alt="My engineering loop: source data flows through trusted transformation into applications, dashboards and AI, with security and operations around every layer." />
</p>

---

## Engineering update · 16 December 2026

- **Reliable data ingestion:** implemented guarded initial MySQL baseline onboarding, explicit authorisation, per-feed checkpoints, empty-source confirmation and retry recovery. Added regression contracts and bounded connection diagnostics; live baseline and CDC acceptance remain separate gates.
- **Cloud and platform engineering:** hardened Railway HTTPS reverse-proxy origin validation, private Redis startup boundaries and migration verification. Extended deployment work to Azure Container Apps and rehearsed a local Docker/Caddy deployment; full Azure feature parity remains under validation.
- **Cross-product DevSecOps:** added independent CircleCI security scanning and guarded OWASP ZAP staging checks across HR and financial prototypes, with pre-merge scanning and pinned Trivy tooling.
- **Financial application security:** implemented rate limits for bank imports and reconciliation writes, strict browser-origin validation, fail-closed credential verification and calendar-date validation.
- **Architecture and governance:** documented HR and financial system architecture, and developed consent-scoped learner information sharing and AI provider resilience in the education prototype.

<sub>Implementation evidence: [data ingestion](https://github.com/CayelaemJ/NewChanges/commit/477d6a2ccf37415c9d2d5a76cbff756d2dfe39c9), [HR security](https://github.com/CayelaemJ/HR-Software/commit/b09ebb7eb2989c8e96055484094d752ab6d79826), [financial security](https://github.com/CayelaemJ/Accounting-Audit-And-Analytics-Software/commit/02e287a557a60f8223d95365ea345721ff95bf12). Implementation is not a claim of production certification.</sub>

---

## Engineering update · 30 November–5 December 2026

- **Data integration at scale:** engineered separate managed SQL/API, direct change-data and file-based intake contracts. A synthetic streaming rehearsal processed five million records in 1,000-row pages across 200 slices, with bounded checkpoints and resume/failure checks.
- **Enterprise BI and data quality:** consolidated workspace, semantic reporting, permission, validation and publication changes; disposable PostgreSQL and browser acceptance rehearsals demonstrated rejection of invalid data without losing the prior dashboard version.
- **Release engineering:** recorded 148 passing focused Node/browser and Vitest checks in a consolidated integration rehearsal, and moved verification toward a self-hosted GitHub Actions runner.
- **Security and reliability:** engineered distributed Redis attempt budgets, verified-TLS connectivity, bounded health probes, consistent SMTP transport and MFA-protected administration. Dedicated Redis and SMTP suites recorded 16 and 21 passing checks respectively.
- **Education product engineering:** implemented school-authored written exams, educator-controlled grade publication and scoped web, Android, iOS and Windows workflows. Applied and replayed 28 reviewed database migrations; 470 Node tests, six GitHub workflows and three CircleCI checks passed. Android recorded 56 tests on each of two API levels, iOS 23 simulator tests and Windows 95 core tests. A 1,000-question synthetic retrieval benchmark achieved 100% Recall@5 and valid citation spans with zero wrong-country results.
- **AI engineering and CI reliability:** integrated incremental repository indexing, governed local AI-assisted diagnostics and disposable database/object-store fixtures; 100 tests and eight readiness gates passed.

<sub>Measurements are from synthetic fixtures and focused engineering verification, not customer throughput, production service-level claims or a claim of completed institutional rollout. The work is included regardless of its release branch; live activation requires its own acceptance checks.</sub>

---

## The work

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ THE FIXER · NewChanges</h3>
      <p><strong>Make operational data move at the speed of the work.</strong></p>
      <p>A data integration and analytics platform spanning SQL/API sources, validation, reporting views, dashboards and security controls. I'm building toward CDC-driven updates so users don't have to ask an admin to refresh a dashboard.</p>
      <p><strong>Current proof:</strong> source-contract work, replay-safe CDC experiments and disposable MySQL integration checks. Live AWS replication and production CDC are still distinct release gates.</p>
      <a href="https://github.com/CayelaemJ/NewChanges"><img src="https://img.shields.io/badge/OPEN_THE_FIXER-18323A?style=flat-square&logo=github&logoColor=83E1D0" alt="Explore NewChanges" /></a>
      &nbsp;<a href="docs/OMNIMASTER_MISSION_DOSSIERS.md#mission-01--the-fixer-integration-platform">Architecture & decisions →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 CABO LEARNING HUB</h3>
      <p><strong>Turn learner data into timely support.</strong></p>
      <p>An independent, pro-bono product prototype exploring learner journeys, educator tools, interventions, longitudinal data and carefully bounded AI support.</p>
      <p><strong>Design rule:</strong> AI can assist with learning; educators retain review and decision ownership. I have developed a modular Express/PostgreSQL platform with React/PWA, native Android (Kotlin), iOS (Swift) and Windows (WinUI 3) clients, alongside institution operations, RAG, safety and evidence boundaries. Source is on main, but this remains independent pro-bono product development, not a government-accredited national deployment or signed app-store release. <a href="https://github.com/CayelaemJ/Training-and-Development-Hub/blob/main/docs/ARCHITECTURE.md">Read the full architecture.</a></p>
      <a href="https://github.com/CayelaemJ/Training-and-Development-Hub"><img src="https://img.shields.io/badge/EXPLORE_THE_LEARNING_HUB-18323A?style=flat-square&logo=github&logoColor=F7CF80" alt="Explore the Learning Hub" /></a>
      &nbsp;<a href="docs/OMNIMASTER_MISSION_DOSSIERS.md#mission-02--cabo-learning-hub">Education, data & AI →</a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏭 MANUFACTURING · AUSTRALIA</h3>
      <p><strong>Get the grain right before the chart.</strong></p>
      <p>Remote engineering delivery across production, stock, scheduling, dispatch and logistics reporting. Work included SQL Server, Fabric, Power BI, DAX and automation, with hands-on investigation of join duplication, changing schemas and operational data quality.</p>
      <p><strong>Reported scope:</strong> eight states, 35 DAX measures and 11 model relationships.</p>
      <a href="docs/CLIENT_CASE_STUDIES.md"><img src="https://img.shields.io/badge/READ_THE_CASE_STUDY-18323A?style=flat-square&logo=readthedocs&logoColor=83E1D0" alt="Read the manufacturing case study" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>📊 ENTERPRISE ANALYTICS</h3>
      <p><strong>Make complex business data decision-ready.</strong></p>
      <p>Consulting and delivery across banking, capital markets, FMCG and broadcasting: semantic models, market-aware access, reporting automation, customer experience and commercial analytics.</p>
      <p><strong>Examples:</strong> FNB, JSE, Diageo, AB InBev, MultiChoice and VKB. Client-owned code and data are not represented as public work.</p>
      <a href="docs/CLIENT_CASE_STUDIES.md"><img src="https://img.shields.io/badge/SEE_THE_EVIDENCE-18323A?style=flat-square&logo=readthedocs&logoColor=F7CF80" alt="See analytics case studies" /></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧭 HUMAN CAPITAL · HR-Software</h3>
      <p>Recruitment and employee workflows with evidence provenance, permission boundaries and human-reviewed AI drafting. Public prototype uses synthetic data; it is not approved for real applicant records.</p>
      <a href="https://github.com/CayelaemJ/HR-Software">Explore the HR prototype →</a>
    </td>
    <td width="50%" valign="top">
      <h3>🪙 FINANCIAL INTELLIGENCE</h3>
      <p>Accounting and audit workflows with deterministic double-entry logic, immutable journals and reviewer gates. Gated staging—not certified production accounting software.</p>
      <a href="https://github.com/CayelaemJ/Accounting-Audit-And-Analytics-Software">Explore the finance prototype →</a>
    </td>
  </tr>
</table>

<details>
  <summary><strong>More worlds: artist systems, social impact, predictive analytics and product experiments</strong></summary>

  <br />

  | Build | What it explores | Evidence boundary |
  |:--|:--|:--|
  | [CABO Artist Hub](https://github.com/CayelaemJ/Artist-Management-Hub) | Artist discovery, booking workflows, management dashboards and AI-assisted advice. | Public prototype; fictional records; no live social integration. |
  | [CABO Solutions](https://github.com/CayelaemJ/CABOSOLUTIONS) | React/Three.js site with a Node API and enquiry workflow. | Public product repository. |
  | Jozi My Jozi | Social-outcome capture with Power Apps, SharePoint and Power BI. | Historic volunteer work; sensitive records remain private. |
  | Predictive modelling | Customer churn, forecasting, statistics and exploratory ML. | Independent projects and learning history. |
  | [EFS React Migration](https://github.com/CayelaemJ/EFS-React-Migration) | Frontend migration, UI parity and legacy/current separation. | Supporting repository, not a finished standalone product. |

  CABO work is independent and pro bono: I build prototypes to learn, demonstrate ideas and present to prospective clients.

</details>

---

## The technology atlas

The complete stack across professional delivery, public GitHub repositories, independent prototypes and training. **Zoho is included too.** These tools do not all represent the same level of depth or the same release stage: project cards and case studies explain the context; “workstream” and “exploration” labels stay explicit.

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,typescript,react,nodejs,postgres,mysql,aws,docker,git,github&perline=10" alt="Python, TypeScript, React, Node.js, PostgreSQL, MySQL, AWS, Docker, Git and GitHub" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/POWER_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=182F3D" alt="Power BI" />
  <img src="https://img.shields.io/badge/MICROSOFT_FABRIC-625EEB?style=for-the-badge&logo=microsoft&logoColor=white" alt="Microsoft Fabric" />
  <img src="https://img.shields.io/badge/ZOHO-EXPERIENCE-DA3B01?style=for-the-badge&logo=zoho&logoColor=white" alt="Zoho experience" />
  <img src="https://img.shields.io/badge/APPLIED_AI-F7CF80?style=for-the-badge&logo=openai&logoColor=182F3D" alt="Applied AI" />
</p>

<table>
  <tr><td><strong>DATA ENGINEERING &amp; BI</strong></td><td>SQL · T-SQL · SQL Server · SSIS · SQL Server Agent · Power BI · DAX · Power Query M · Microsoft Fabric · Azure Synapse · Azure Data Factory · Databricks · PySpark · MDX · MS Access SQL · ETL/ELT · dimensional modelling · data contracts · dataflows · semantic models · row-level security · CDC experiments · Excel · VBA</td></tr>
  <tr><td><strong>LANGUAGES &amp; ANALYTICS</strong></td><td>TypeScript · JavaScript · Python · pandas · scikit-learn · R · RStudio · C# / .NET 8 · Kotlin · Jetpack Compose · Swift / iOS workstream</td></tr>
  <tr><td><strong>WEB, MOBILE &amp; UI</strong></td><td>React · React Native · Expo · Next.js · Vite · Node.js · Fastify · Express · Django · REST APIs · HTML · CSS · Three.js · Tailwind CSS · Material UI · Radix UI · Recharts · Framer Motion · React Hook Form · TanStack Query · Lucide</td></tr>
  <tr><td><strong>DATABASES &amp; DATA ACCESS</strong></td><td>PostgreSQL · MySQL · SQLite · PGlite · Prisma · Drizzle ORM · Zod · AWS SDK for JavaScript · SQL Server / NAV staging · read-only source intake</td></tr>
  <tr><td><strong>CLOUD &amp; DELIVERY</strong></td><td>AWS · Amazon RDS · S3-compatible storage · AWS Lambda workstream · Cloudflare Workers · Cloudflare Pages · Cloudflare R2 · Render · Railway · Neon · Aiven · Google Cloud Storage / Auth · Upstash Blob · Docker · Docker Compose · Git · GitHub · GitHub Actions · CircleCI</td></tr>
  <tr><td><strong>AUTOMATION &amp; BUSINESS PLATFORMS</strong></td><td><strong>Zoho</strong> · Power Automate · Power Apps · SharePoint · Azure Logic Apps · Jira · ConnX · Dynamics GP · SAP · SMTP · Nodemailer · Pino logging</td></tr>
  <tr><td><strong>AI &amp; INTELLIGENCE</strong></td><td>Groq · OpenAI APIs · Hugging Face · Ollama · ONNX Runtime · retrieval-augmented generation (RAG) · retrieval evaluation · document-grounded AI · AI-assisted assessment · model guardrails · scikit-learn</td></tr>
  <tr><td><strong>TESTING, SECURITY &amp; IDENTITY</strong></td><td>Playwright · Vitest · integration and regression testing · Docker-based local CI · TOTP / MFA · WebAuthn · OpenID Connect · Semgrep · Trivy · Gitleaks · Snyk · OWASP-aligned review · health checks</td></tr>
</table>

<sub>Inventory combines repository dependencies, project evidence and tools I’ve used. “Learning,” “workstream,” prototype and production are different statuses; the labels above preserve those boundaries. Zoho is included from my own experience, without guessing a specific Zoho product.</sub>
---

## The 3D garden

I made the contribution graph a little less flat. The profile artwork is generated in this repository and refreshes automatically.

<p align="center">
  <img src="./profile-3d-contrib/profile-south-season-animate.svg" width="100%" alt="Animated 3D contribution garden rendered for the Southern Hemisphere." />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./output/github-snake.svg" />
    <img src="./output/github-snake.svg" width="96%" alt="Animated snake following my contribution calendar." />
  </picture>
</p>

<details>
  <summary>Switch to the isometric contribution city</summary>
  <p align="center"><img src="./profile-3d-contrib/profile-gitblock.svg" width="96%" alt="An isometric 3D city built from my contribution history." /></p>
</details>

<p align="center">
  <a href="https://github.com/CayelaemJ"><img height="165" src="https://github-readme-stats.vercel.app/api?username=CayelaemJ&show_icons=true&hide_border=true&bg_color=0D1B20&title_color=F7CF80&icon_color=83E1D0&text_color=EAF7F5&rank_icon=github" alt="Public GitHub activity statistics" /></a>
  <a href="https://github.com/CayelaemJ?tab=repositories"><img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=CayelaemJ&layout=compact&hide_border=true&bg_color=0D1B20&title_color=F7CF80&text_color=EAF7F5&langs_count=8" alt="Languages in public repositories" /></a>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=CayelaemJ&bg_color=0D1B20&color=EAF7F5&line=83E1D0&point=F7CF80&area=true&hide_border=true" width="98%" alt="GitHub contribution activity graph" />
</p>

<sub>Stats cards show public GitHub activity and repository metadata. Hosted widgets may occasionally be rate-limited.</sub>

---

## How I think

<div align="center">

| **01 · GRAIN BEFORE GRAPHS** | **02 · FRESHNESS IS A CONTRACT** | **03 · TESTS ARE EVIDENCE** |
|:--|:--|:--|
| Prove the key, history and join grain before trusting a KPI. | A successful refresh is not the same as change data capture. | A green suite proves its tested paths—not production readiness. |

</div>

<p align="center"><img src="./assets/power-matrix.svg" width="94%" alt="My capability matrix across data engineering, BI, software, AI and delivery." /></p>

---

## The story

<table>
  <tr><td><strong>2023</strong></td><td>BCom, Statistics and Data Science · University of Pretoria</td><td>Quantitative foundations</td></tr>
  <tr><td><strong>2024</strong></td><td>Enterprise BI and consulting</td><td>Banking, capital markets, FMCG and media</td></tr>
  <tr><td><strong>2025</strong></td><td>Analytics at scale and cross-industry delivery</td><td>Source modelling, performance and automation</td></tr>
  <tr><td><strong>2026</strong></td><td>Remote manufacturing engineering and full-stack product work</td><td>Applications, security, applied AI, cloud and CI/CD</td></tr>
</table>

I’m growing toward solution architecture and technology leadership. My strongest fit is work where **data, software and business decisions meet**—with enough ownership to follow a problem from source to release.

---

## The deep dive

Want the full technical autobiography? Pick a door:

| **THE OMNIMASTER LIBRARY** | **ENGINEERING PRACTICE** | **LEARNING & PLAY** |
|:--|:--|:--|
| [Handbook: my story and ten chapters](docs/OMNIMASTER_HANDBOOK.md)<br>[Mission dossiers](docs/OMNIMASTER_MISSION_DOSSIERS.md)<br>[Client case studies](docs/CLIENT_CASE_STUDIES.md)<br>[Project atlas](docs/PROJECT_PORTFOLIO.md) | [Field guide: architectures and incidents](docs/OMNIMASTER_FIELD_GUIDE.md)<br>[System design](docs/OMNIMASTER_SYSTEM_DESIGN.md)<br>[Engineering journal](docs/ENGINEERING_FIELD_NOTES.md)<br>[Reproduce the labs](projects/README.md) | [Academy](docs/OMNIMASTER_ACADEMY.md)<br>[Build with me](docs/OMNIMASTER_BUILD_WITH_ME.md)<br>[Human interface & UI/UX](docs/OMNIMASTER_HUMAN_INTERFACE.md)<br>[Reliability guide](docs/OMNIMASTER_RELIABILITY_FIELD_GUIDE.md)<br>[Arcade](docs/OMNIMASTER_ARCADE.md) |

**[Explore the live OmniMaster portfolio →](https://omnimaster-portfolio.onrender.com)**  
Interactive project stories, a guided recruiter tour, engineering challenges and a technical arcade. GitHub displays the evidence; the portfolio is where you can play with it.

---

<div align="center">

## ONE MIND. EVERY LAYER.

**[PORTFOLIO](https://omnimaster-portfolio.onrender.com)** · **[LINKEDIN](https://www.linkedin.com/in/cayelaem-jantjies-000b45144/)** · **[EMAIL](mailto:cay.jantjies1703@gmail.com)** · **[ALL REPOSITORIES](https://github.com/CayelaemJ?tab=repositories)**

<sub>Historical results are attributed to their engagements. Prototypes, pilots, simulations and future capabilities are labelled as such.</sub>

</div>
