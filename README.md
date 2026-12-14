# Lam Minh Tung Quan

**Computer Science undergraduate · Full-stack development · Cloud and AI applications**

I study at **Ho Chi Minh City University of Technology (HCMUT), Vietnam National University Ho Chi Minh City**, with expected graduation in **November 2027**.

I build full-stack applications with **TypeScript, React, Node.js and Python**: responsive interfaces, REST APIs, PostgreSQL workflows, cloud integrations and large language model applications. My project work also includes **Flutter/Dart mobile clients**, architecture research prototypes and **Unity/C# game systems**. I am interested in software engineering internships across full-stack development, backend systems, cloud engineering and AI applications.

[LinkedIn](https://www.linkedin.com/in/qu%C3%A2n-l%C3%A2m-minh-t%C3%B9ng-80b451320/) · [Email](mailto:tungquanforwork0207@gmail.com) · [Portfolio source](https://github.com/Tung-Quan/Tung-Quan.github.io)

## Technologies

| Area | Technologies used in my projects |
| --- | --- |
| Languages | **TypeScript**, JavaScript, **Python**, SQL, Dart, C#, C/C++ |
| Web interfaces | **React**, Vite, React Router, TanStack Query, Tailwind CSS, shadcn/ui |
| Backend and data | **Node.js**, Express, Hono, FastAPI, **PostgreSQL**, REST APIs, Server-Sent Events |
| Mobile | **Flutter**, Dart, Capacitor, Android integration, speech input and text-to-speech |
| AI applications | Ollama/Qwen, retrieval-augmented generation, BM25F, dense retrieval, reciprocal rank fusion, JSON Schema |
| Testing and delivery | Playwright, Vitest, Node.js tests, Git, GitHub Actions, Docker, Linux command line |
| Cloud and other systems | AWS integrations, Amazon SageMaker, Kubernetes workflows, Unity, Streamlit |

## Projects

These entries describe the project purpose, technologies and my contribution scope. Research prototypes and local benchmark conditions are identified where relevant.

### 1. SPM / CodePulse — Learning Platform and Code Assessment

**TypeScript · React · Node.js · PostgreSQL · Ollama/Qwen**

Team platform for students/tutors, programming assignments and evidence-grounded code assessment. My contributions include classroom membership APIs and interfaces, lecturer case-inspection screens, assessment queues, event ordering/deduplication and Ollama integration reliability.

- Reduced 5,000-event recovery time by **61.6%** in five paired local PostgreSQL trials, preserving committed state.
- Exercised PostgreSQL and actual **Qwen3:4B** on four synthetic fixtures across three trials to verify integration and evidence handling.
- Added bounded model context allocation after reproducing GPU startup failures.

[Repository — current staging implementation](https://github.com/SPM-Specialized-Project/SPM-frontend/tree/staging) · [Merged changes and benchmark evidence](https://github.com/SPM-Specialized-Project/SPM-frontend/pull/99) · [Earlier platform repository](https://github.com/Tung-Quan/SOFTWARE-ENGINEER-BTL)

### 2. SPM Mobile — Flutter Client

**Flutter · Dart · REST APIs · Speech input · Text-to-speech**

Mobile client for the shared SPM backend. My work includes mobile interfaces and API integration, configurable server connections, server-scoped sessions, assistant speech input/read-aloud, and fixes to LAB filtering and session-request layouts. The shared server handles grading, PostgreSQL and AI assessment.

[Repository](https://github.com/Tung-Quan/SPM-mobile) · [Speech accessibility contribution](https://github.com/Tung-Quan/SPM-mobile/commit/af114baf71edfbe2d16746170a6a1391594c9ae3)

### 3. SPM End-to-End Testing

**TypeScript · Playwright · GitHub Actions · Linux**

Browser and API tests for SPM. My contributions include application-revision-aware test dispatch, staging fixtures, classroom/workspace permission checks, and reliable waits for editor readiness and save acknowledgements. Full integration suites run through a self-hosted Debian runner; pull requests also have hosted validation.

[Repository](https://github.com/SPM-Specialized-Project/test-E2E) · [Save acknowledgement fix](https://github.com/SPM-Specialized-Project/test-E2E/commit/4e1aa6fe4a55bac891ea5e95756218a2cf504c59)

### 4. Nail Star Addison — Client Website

**TypeScript · React · Node.js/Express · PostgreSQL**

Freelance/part-time client website work covering responsive pages, customer booking links, route generation, requirement changes and client fixes. My contribution covers the website and its integrations with an external booking service. Source code is private.

[Website](https://nailstaraddison.com)

### 5. Internship Application Tracker — AWS First Cloud AI Journey

**Python · FastAPI · PostgreSQL · Amazon SageMaker · Docker**

Team recruitment-platform project developed through the **AWS First Cloud AI Journey program**. My contributions include idempotent application commands, optimistic concurrency, transactional outbox, leased background workers and SageMaker integration.

- In three local trials, **100 repeated submissions** produced one application, one history entry and one parsing job per trial.
- Concurrent-update checks accepted one update and rejected 19 stale versions.

[Repository](https://github.com/Temp-orgo/AWS-Internship) · [Backend contribution](https://github.com/Temp-orgo/AWS-Internship/commit/0f9e7f2aed730153e905df0700fc3401f8957b21) · [SageMaker integration](https://github.com/Temp-orgo/AWS-Internship/commit/ee542b0d3e5c743191a5549fe24f456eee1f28d4)

### 6. Component Model Studio — Requirements to UML

**TypeScript · React · Node.js/Hono · PostgreSQL · Zod · PlantUML**

Team capstone prototype for turning structured requirements into traceable candidate component models. My contributions include the advisory LLM review loop, Quantum handoff, partition acceptability checks, trade-off screens and request/token limits. The workflow preserves source references and reviewer decisions. Later pipeline stages are documented as previews.

[Repository](https://github.com/XuanSang2005/DACN_new) · [Review loop and Quantum integration](https://github.com/XuanSang2005/DACN_new/pull/9)

### 7. Evidence-Grounded Architecture Assistant

**Python · BM25F · ALBERT embeddings · Reciprocal rank fusion · JSON Schema**

Research prototype for candidate architecture views. My work covers retrieval/context assembly, source provenance, schema checks, hybrid retrieval and reproducible benchmarking.

Reusing corpus/index snapshots reduced a **12-input retrieval batch by 25.6%** with actual ALBERT embeddings in three paired warm-corpus trials. Complete outputs remained unchanged. Generated architecture views remain candidates for human review.

[Repository](https://github.com/Achitechture-suggestive-system/mock-s02-7) · [Merged optimization and benchmark evidence](https://github.com/Achitechture-suggestive-system/mock-s02-7/pull/1)

### 8. Quantum Studio — Architecture Trade-off Research

**Python · Streamlit · Constraint programming · Ollama**

Research/demo workbench for comparing component partitions under interaction, data and quality-characteristic constraints. My work includes source provenance, reviewer decisions, revision-impact tracking and trade-off visualization. Small cases use exhaustive enumeration; larger cases use a bounded constraint solver with explicit feasibility/optimality status. Scenario quality estimates are labelled as predictions.

[Repository](https://github.com/Achitechture-suggestive-system/quantumn-sync-char)

### 9. BK-Mekong / MKS Research — Hydrological Information Interface

**TypeScript · React · Vite · Maps · NestJS/PostgreSQL backend · Python research scripts**

Team university research project on salinity intrusion and hydrological information. My documented contributions include map interfaces, district/station visualization, responsive routes and historical forecasting research panels. The repository separates web prototypes, signal-processing research, GIS artifacts and historical backtest results.

[Current repository](https://github.com/Mekong-NCKH/full_web_org) · [Forecast research interface](https://github.com/Mekong-NCKH/full_web_org/commit/ec852b64f846914426c0d075be24bbdbc4360c9e) · [Earlier frontend](https://github.com/Tung-Quan/FE-BKMEKONG)

### 10. Restaurant Operations Dashboard

**TypeScript · React · Vite · TanStack Query · REST APIs · Server-Sent Events**

Restaurant-management interface for orders, kitchen workflow, tables, reservations, billing and inventory. My contributions include role-aware dashboard access, billing/table-payment flows, API integration, real-time updates and guards against duplicate interface actions.

[Repository](https://github.com/Tung-Quan/Intelligent-Restaurant-Management-System) · [Duplicate-action fix](https://github.com/Tung-Quan/Intelligent-Restaurant-Management-System/commit/6038520eda1d4b5ab4c430b63425569914d4982e)

### 11. FairEnrol — Course Registration and Reviewed Exceptions

**TypeScript · React · Express · PostgreSQL · TideCloak/DPoP · Capacitor**

Prototype for course registration, FIFO waiting lists and independently reviewed exceptions. The repository implements transaction and identity checks, separates public/private explanations and includes a Careers workspace. My mobile contributions add Capacitor tooling, Android/iOS workflows, a native Android project and mobile navigation. Demonstration-account setup limitations are documented in the repository.

[Repository](https://github.com/Tung-Quan/RMIT-C2) · [Mobile navigation contribution](https://github.com/Tung-Quan/RMIT-C2/commit/467e4ad3a588f286e9c05a79fd5f093b654c23fa)

### 12. Vortex — Interview Preparation Prototype

**TypeScript · React · Node.js · Monaco Editor · Voice APIs**

Team hackathon project for CV/job-description matching and technical/voice interview practice. My merged contribution updates dashboard and interview-pipeline screens, results/summary views, client API/state handling and CV/interview routes.

[Repository](https://github.com/BTXLotusHack/Vortex) · [My merged contribution](https://github.com/BTXLotusHack/Vortex/pull/1)

### 13. Helmet Hustle: Campus Chaos

**C# · Unity · AI navigation · Multiplayer framework**

Four-person campus heist game project. My assigned contribution area is **AI and systems: guards, patrol network, shop/deposit and characters**. The repository contains the game design, team implementation plan, gameplay source and Windows build workflow.

[Repository](https://github.com/Tung-Quan/game-development)

### 14. Volunteer and Charity Platform

**React · JavaScript · FastAPI · PostgreSQL · Docker · GitHub Actions**

Team university project for campaigns, volunteer applications and attendance workflows. My contribution history includes organizer/event interfaces, frontend routing, UI updates and security/containerization changes. The repository records the deployment configuration and its current paused status.

[Repository](https://github.com/NHKhang102/group-4-synthesis-project-volunteer-platform) · [Frontend contribution](https://github.com/NHKhang102/group-4-synthesis-project-volunteer-platform/pull/19)

### 15. Smart Irrigation — Interface Prototype

**TypeScript · React · Next.js**

Team irrigation project. My merged contribution is the **mock interface** for dashboard, entities, profiles, scheduler, audit and authentication screens.

[Repository](https://github.com/GitGud031005/smart-irrigation) · [My interface contribution](https://github.com/GitGud031005/smart-irrigation/pull/2)

### 16. COBI — Checkout Credit Review and Evidence Research

**Python · FastAPI · React · Research pipelines**

Local prototype combining a synthetic-case credit-review workbench and separate research views. My repository contributions include the workbench, versioned policy/API endpoints, benchmark/evidence interfaces and reproducibility documentation. The workflow retains human review and distinguishes synthetic checkout scenarios from the separate UCI benchmark.

[Repository](https://github.com/Tung-Quan/COBI)

### 17. Personal Portfolio

**HTML · CSS · JavaScript**

Personal portfolio with project case studies covering the AWS internship tracker, HCMUT tutor platform, Nail Star Addison, chat and volunteer-platform work.

[Repository](https://github.com/Tung-Quan/Tung-Quan.github.io)

## Experience

- **PropertyGuru Vietnam — Software Engineer Intern** · June–September 2026: responsive interface components, acceptance checks and end-to-end/visual regression scenarios.
- **AWS First Cloud AI Journey — Program Participant** · 2026: team recruitment-platform development, cloud integrations, Docker, GitHub Actions and Amazon Elastic Kubernetes Service workflows.
- **Nail Star Addison — Freelance/Part-time Software Engineer** · January–August 2026: responsive pages, customer booking links, React route generation and client fixes.

## Engineering approach

I connect interface behavior to API and database contracts, preserve provenance in AI-assisted workflows, and publish reproducible performance evidence with its test conditions. My project notes distinguish implemented behavior, local experiments, mock interfaces and work that still requires review.

## Contact

**Ho Chi Minh City, Vietnam** · [LinkedIn](https://www.linkedin.com/in/qu%C3%A2n-l%C3%A2m-minh-t%C3%B9ng-80b451320/) · [tungquanforwork0207@gmail.com](mailto:tungquanforwork0207@gmail.com)
