# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary audience: engineering leaders and technical recruiters evaluating Putra Wibisono's engineering depth across production data systems, battery manufacturing telemetry, and computational materials science (Tesla, Rivian, ATOM Science, UC Berkeley, UC San Diego).

Secondary visitors: technical collaborators, mentees requesting recommendation letters, and partners or colleagues reviewing Putra's background across engineering and operations.

## Product Purpose

`putrawibisono.com` is Putra Wibisono's personal portfolio and engineering record. It exists to let an engineering leader or technical recruiter quickly verify what Putra has built, understand how he bridges physical-world engineering (battery formation, electrochemistry, semiconductor reactors) with production data infrastructure, and initiate direct contact (`putra_wibisono@berkeley.edu`).

Success means a technical visitor immediately recognizes Putra as an authentic, high-craft systems engineer rather than seeing a generic AI-generated template, finds concrete technical evidence of his work at Tesla, Rivian, ATOM Science, and UC Berkeley, and has a frictionless path to review his CV, projects, or reach out.

## Positioning

A data and materials engineer who builds production software, telemetry pipelines, and analytical tools for physical-world industrial operations — combining Gigafactory-scale battery data engineering (Tesla), EV cell formation process development (Rivian), ML-driven molecular screening (ATOM Science), materials science graduate training (UC Berkeley), and hands-on business operations at a family-owned agricultural enterprise.

## Operating Context

- Visitors typically arrive from a resume, LinkedIn/GitHub profile, or referral link on desktop or mobile browsers and scan within 15–60 seconds before deciding whether to inspect specific projects or the full CV.
- The site must also support print-to-PDF from `/cv/`, a structured recommendation-letter request checklist on `/letters/`, and direct email routing on `/contact/`.
- Hosted as a static Astro 5 site on GitHub Pages at `https://putrawibisono.com` (Cloudflare DNS, `public/CNAME` = `putrawibisono.com`, `public/.nojekyll`).

## Capabilities and Constraints

- **Factual integrity:** Never fabricate qualifications, dates, metrics, testimonials, employers, or project outcomes. Preserve verified facts in `src/data/profile.ts`.
- **Current role accuracy:** Present the family-business role accurately as `Business Operations & Strategy — Family-Owned Enterprise` (never "Founder", "Cofounder", or unverified statutory titles). Frame agricultural data/field-trial interests as exploratory rather than completed production pipelines.
- **Contact accuracy:** Public contact email is exclusively `putra_wibisono@berkeley.edu`.
- **Excluded legacy artifacts:** Do not expose the outdated December 2024 CV PDF (`legacy-v1/files/cvsreal.pdf`) or inherited AcademicPages template demos in the public build.
- **Technical constraints:** Static output (`astro build` → `dist/`) deployed via `.github/workflows/deploy.yml` on GitHub Pages; zero backend infrastructure; restrained external dependencies; responsive across desktop and mobile.

## Brand Commitments

- Name: **Putra Wibisono** (`putrawibisono.com`, GitHub `EytaW`).
- Voice: direct, grounded, first-person engineering prose — knowledgeable engineer describing his own work, never corporate marketing copy or bureaucratic audit language.
- No personal photography is available to ship; the site must stand on verified text, structured engineering records, and authentic technical artifacts without stock photography or fake screenshots.

## Evidence on Hand

- Verified biographical, career, education, project, and skills data in `src/data/profile.ts`:
  - **Tesla** (Sr. Data Engineer P3 & Data Engineer P2, May 2023 – Dec 2024): FAST (Formation Analytics Screening Toolbox), RAPID real-time telemetry dashboard (Berlin & Austin Gigafactories), Milmont sensor streaming to AWS, 4680 API recipe synchronization.
  - **ATOM Science** (Data Science Intern, Sep 2022 – May 2023): transfer learning & active learning in Python for molecular database screening.
  - **Rivian** (Process Development Engineer, Formation, Sep 2021 – Sep 2022): six cell formation recipes (R1S, R2, R3), precharge SEI anomaly detection protocols.
  - **Education**: M.Eng. Materials Science & Engineering (Data Science concentration, 3.92 GPA), UC Berkeley (June 2023); B.S. Chemical Engineering, Minor in Computer Science, UC San Diego (June 2021).
  - **Academic & Software Projects**: LPCVD Silicon Wafer Reactor Uniformity Modeling, Gitlet (Java distributed VCS), Acoustic Spatiotemporal Output & Digital Image Processing.
- **Confirmed absences:** No personal portrait, no proprietary Tesla/Rivian factory photos or dashboard screenshots, no current downloadable PDF resume (web `/cv/` with print stylesheet serves this role).

## Product Principles

1. **Evidence over decoration:** Every visual element should clarify Putra's engineering work or career trajectory; zero filler metrics, marketing fluff, or decorative AI motifs.
2. **Immediate technical legibility:** An engineering manager should grasp Putra's trajectory (Tesla, Rivian, UC Berkeley, physical-world data systems) in the first viewport without hunting.
3. **Unmistakably personal, never corporate:** The site represents an individual engineer, not a SaaS vendor or consulting agency.
4. **Honest material restraint:** Without personal photography, composition, typography, structure, and technical clarity carry the entire visual weight.

## Accessibility & Inclusion

- WCAG 2.1 AA contrast minimum across all text, metadata, links, and interactive controls.
- Full keyboard navigation with visible focus indicators, semantic landmarks, skip-to-content link, and `prefers-reduced-motion` support.
