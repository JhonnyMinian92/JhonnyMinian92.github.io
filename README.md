<p align="center">
  <img src="assets/me.jpg" alt="Jhonny Miñan" width="128" />
</p>

<h1 align="center">Jhonny Darwin Miñan Girón</h1>

<p align="center">
  <strong>Forward Deployed Engineer · AI Engineer · Senior Full Stack</strong><br/>
  Systems Engineer · Master’s in Artificial Intelligence · Founder of EcuApp
</p>

<p align="center">
  <a href="https://jhonnyminian92.github.io/"><img src="https://img.shields.io/badge/Website-jhonnyminian92.github.io-001749?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://www.linkedin.com/in/jhonnyminian/"><img src="https://img.shields.io/badge/LinkedIn-jhonnyminian-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="assets/cv/Jhonny-Minan-CV-EN.pdf"><img src="https://img.shields.io/badge/CV-English-4D7285?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="CV in English" /></a>
  <a href="assets/cv/Jhonny-Minan-CV-ES.pdf"><img src="https://img.shields.io/badge/CV-Español-4D7285?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="CV en español" /></a>
  <a href="https://ecuapp.github.io/"><img src="https://img.shields.io/badge/Founder-EcuApp-FF8C00?style=flat-square&labelColor=001749" alt="Founder of EcuApp" /></a>
</p>

<p align="center">
  Source of my personal website and professional profile: career, expertise, projects, education,<br/>
  verifiable certificates and downloadable CVs in Spanish and English.
</p>

---

## Profile

I take software, integrations, AI agents and automation into the real operation of clients and companies. My background goes from IT support, networks and servers through systems analysis and entrepreneurship to production software engineering, and today converges on **applied AI**. I understand the whole system —data, services, interface and operation— and take an idea from the problem to a product that runs in production.

<table>
  <tr>
    <td align="center" width="20%"><h3>8+</h3><sub>YEARS DEVELOPING SOFTWARE</sub></td>
    <td align="center" width="20%"><h3>2010</h3><sub>IN TECHNOLOGY SINCE</sub></td>
    <td align="center" width="20%"><h3>MSc</h3><sub>ARTIFICIAL INTELLIGENCE · UNIR</sub></td>
    <td align="center" width="20%"><h3>Eng.</h3><sub>SYSTEMS ENGINEERING · UTMACH</sub></td>
    <td align="center" width="20%"><h3>B2B</h3><sub>INTEGRATIONS IN PRODUCTION</sub></td>
  </tr>
</table>

## Expertise

| Area | Focus | Key technologies |
|---|---|---|
| **Forward Deployed Engineering** | Working alongside the client: discovery, integration design —APIs, SDKs, B2B gateway— and go-live. | Integrations · SDKs · B2B gateway · HMAC |
| **AI Engineering** | Agents, LLM and RAG solutions, automation, NLP, computer vision and machine learning. | AI agents · LLM · RAG · n8n · scikit-learn · XGBoost |
| **Backend & APIs** | Enterprise services, REST APIs and microservices built for stability in production. | Java · Spring Boot · PHP · Laravel · Node.js · Python |
| **Frontend & extensions** | Web interfaces, microfrontends with Module Federation and Chrome extensions. | TypeScript · Angular · React · Nx · Manifest V3 |
| **Data & integration** | Modeling, persistence and reliable communication with external services. | PostgreSQL · MySQL · MongoDB · Redis · Asterisk |
| **DevOps & infrastructure** | Containers, CI/CD pipelines, servers and monitoring. | Docker · Kubernetes · Jenkins · GitHub Actions · GitLab CI/CD · Prometheus · Grafana |

## Highlighted work

| Project | Context | What it is |
|---|---|---|
| **AutoLink** | Security Data · in production | Distributed platform for issuing and renewing electronic signatures: encrypted links, identity and tax-ID validation, orchestrated workflows, Issabel/Asterisk telephony, WhatsApp APIs, a B2B gateway with HMAC and encrypted payloads, Chrome extension and PWA. |
| **SingExtension** | Security Data | TypeScript SDK that lets other companies and institutions embed AutoLink in their own platforms. |
| **Security Extensions** | Security Data | Manifest V3 Chrome extension built on microfrontends (Angular, Nx, Rspack, Module Federation): PDF viewer, digital signatures, encryption, AWS S3, Google Drive and Dropbox. |
| **Mnemosine** | EcuApp · V1 complete | Core engineering platform of EcuApp: project memory, dependency-ordered work routes and AI agents that consume only the context they need. |
| **Multimodal Early Fusion · Green AI** | AI research · [public repo](https://github.com/JhonnyMinian92/multimodal-early-fusion-green-ai) | Early fusion of tabular data and text for multimodal classification, with a focus on model efficiency; the research line of my master’s thesis. |
| **Cúspide · Clinical Admin** | Independent · in production | Education management (classes, payments, enrollments, monthly balance) and clinic scheduling with email and WhatsApp confirmations. |

## EcuApp

[EcuApp](https://ecuapp.github.io/) is the Ecuadorian custom-software startup I founded. It builds its own products and develops software for other organizations with **Mnemosine**, its AI-agent engineering platform that analyzes and previews the database, backend and frontend before development. **Mnemosine** and **Hefesto** (modular ERP for inventory, purchasing and sales) have completed their V1; the rest of the portfolio is in development. The official, up-to-date portfolio —products, versions and status— lives at [ecuapp.github.io](https://ecuapp.github.io/#estado); keep the EcuApp section of this site aligned with it.

## Site sections

`Hero` → `Executive summary` → `Profile` → `Expertise` → `Career` → `EcuApp` → `Projects` → `Education` → `Certificates` → `Contact`

## Repository structure

```text
.
├── index.html · index.js        # Page content and interactions (navigation, CV selector, certificate filters)
├── *.css                        # Layered stylesheets (see cascade below)
├── 404.html · robots.txt · sitemap.xml · site.webmanifest
├── MEMORIA.md                   # Master context for agents and maintainers (no secrets)
├── assets/
│   ├── certificados/            # 58 certificate PDFs shown in the Certificates section
│   ├── cv/                      # Generated CV PDFs (ES / EN)
│   └── projects/                # Project screenshots
└── tools/cv/build.js            # CV generator (content for both languages)
```

## CV

Both PDFs are generated from [`tools/cv/build.js`](tools/cv/build.js), where the Spanish and English content lives:

```bash
cd tools/cv
npm install
npm run build          # set CHROME_PATH if Chrome is not in the default Windows location
npm run build -- es    # rebuild only the Spanish PDF (use "en" for English)
```

Output: `assets/cv/Jhonny-Minan-CV-ES.pdf` and `assets/cv/Jhonny-Minan-CV-EN.pdf`.

## Stylesheets

Cascade order (linked from `index.html`): `properties.css` → `index.css` → `responsive.css` → `premium-effects.css` → `hero-effects.css` → `site-fixes.css` → `executive-refresh.css` → `refine.css`. `refine.css` is the final layer for typography, shared layout fixes, the EcuApp mark and certificate filters.

## Certificates

The PDFs in `assets/certificados/` are listed in the Certificates section, where they can be filtered by provider (**Platzi**, **Udemy**, **Other**) or searched by course and technology. Provider groups are assigned in `index.js`: files identified as Udemy —including `N8N - Udemy.pdf` and `Versionamiento y uso de Git.pdf`— go to Udemy; the UNIR Python course and the soft-skills certificates go to Other; the remaining `diploma-` files are Platzi.

## Maintenance rules

- Keep the website, both CVs, this README and `MEMORIA.md` consistent with each other.
- Use **8+ years** for software development experience; the career in technology starts in 2010.
- Never invent titles, employers, clients, metrics or final states; describe projects by their real stage.
- This repository is public: no passwords, tokens, internal endpoints or private infrastructure details.

## Deployment

Static site published with GitHub Pages through the [`pages.yml`](.github/workflows/pages.yml) workflow, which uploads the repository root as the Pages artifact.

---

<p align="center"><sub>© 2026 Jhonny Miñan · Machala, Ecuador · Software + AI</sub></p>
