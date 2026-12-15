<div align="center">

**English** | [한국어](https://github.com/rhupy/rhupy/blob/main/README_ko.md)

# Connecting the Factory Floor Through Software

### MES · Semiconductor Equipment Control · Digital Twin · Enterprise Frameworks

![Experience](https://img.shields.io/badge/Experience-15%2B_years-0A66C2?style=for-the-badge)
![Domain](https://img.shields.io/badge/Domain-Manufacturing_IT-F59E0B?style=for-the-badge)
![Global](https://img.shields.io/badge/Global-Live_in_4_countries-16A34A?style=for-the-badge)

</div>

---

## About

**A full-stack engineer building software for manufacturing since 2011.**

From MES product development to semiconductor equipment control, MES for heavy industry, shipbuilding and apparel, factory digital twins, and a global enterprise framework,
I have designed and built every layer of manufacturing IT, **from the machines on the production line to the dashboards executives read.**

- **An engineer who knows the shop floor.** Having worked on both equipment control and MES, I understand how raw machine data becomes a business metric.
- **MES across industries.** Semiconductors, heavy industry, shipbuilding, apparel: production systems for industries with completely different processes.
- **An architect who takes products from 0 to 1.** Designed a new product's architecture alone and built both front-end and back-end single-handedly through prototype release.
- **Proven in production.** The framework I built runs live at manufacturing sites in four countries.
- **AI-native development.** Applying AX (AI Transformation) in practice, bringing LLMs and agents into both the development process and business systems.

---

## Career

### Cosmo AX: A Business-System Framework with an AI Working Inside It `2026 – Present`
> A **new, independent product designed from scratch** on the experience of building and operating DF. The server was rewritten with no code carried over.<br>
> [Product site](https://cosmoax.pages.dev/) · [How it was built](https://github.com/rhupy/rhupy/blob/main/cosmo-ax.md) · [ActionGate (open source)](https://github.com/Cosmo-Loop/action-gate)

- **The framework owns** users, permissions, menus, languages and audit, and reaches the customer's business database through an adapter, so **adoption needs no database change**
- Requests from screens and from the AI are **judged at the same point for permission and data scope**, and every decision is recorded
- **An AI copilot that works inside the screens**: it opens screens, runs inquiries and prepares changes; a change runs only after a person confirms it
- The layer that decides what the AI may do is **open source as [ActionGate](https://github.com/Cosmo-Loop/action-gate)** (npm 1.0.0, with a bench of 187 adversarial cases)
- Shipped as versioned packages with a project generator; every release is **verified automatically from an empty install through sign-in**
- Status: validated on a system connected to a real manufacturing operation's database; not yet in production at a customer

### DF Framework: Multi-tenant Enterprise Framework `2024 – Present`
> Architecture, front-end, back-end, development process and DevOps: **designed and built end to end by one engineer**

- **Runs the WMS of sites in four countries (Korea, Australia, Czech Republic, China) on a single codebase**
- **Multi-tenant architecture** on a Next.js monorepo: a shared core for every site, with each site's screens fully isolated from the others
- Every business call passes through a **single gateway**, so permissions, auditing, i18n and AI integration are enforced consistently at one point
- Dozens of standard UI components and custom hooks standardize screen development, **letting a small team ship a large number of screens at consistent quality**
- Built-in **logistics and manufacturing features**: high-volume grids, reports, barcode/QR/label printing, mobile screens
- **Built the entire operation myself**: build and deployment pipelines, server setup, development standards and process

### Going Freelance `2023 –`
- Became a freelance developer, bringing years of experience to MES implementation projects at large enterprises

### MetaFactory: Factory Digital Twin Platform `2022`
> [Metanet Global MetaFactory](https://metanetglobal.com/product-platform/metafactory/): an Intelligent MOM platform built on digital twins and AI

- **Joined at the earliest stage** and **designed the entire architecture alone**
- **Built both front-end and back-end single-handedly** through prototype release *(Unity 3D modeling outsourced)*
- Designed the digital twin structure linking equipment and process data to a 3D factory model in real time
- The solution has been **deployed across dozens of production subsidiaries of "S", Korea's largest conglomerate**

### MES for Heavy Industry, Shipbuilding & Apparel `2020 –`
> Returned to MES development, bringing equipment control experience with me

- MES development for Korean **heavy industry, shipbuilding and apparel** manufacturers
- From block- and process-level management of large structures to high-mix, low-volume production: **turning very different production models into systems**
- MES designs that account for equipment integration and shop-floor data collection, informed by hands-on control experience

### Semiconductor Equipment Control `2015 – 2020`
- Control software for semiconductor manufacturing equipment
- Real-time, machine-level control and data acquisition gave me **a view of both the equipment and the systems above it**

### MES Product Solution Development `2011 – 2015`
- Started my career developing an MES (Manufacturing Execution System) product solution
- Built the product's production results, process and quality management features

---

## Tech Stack

**Frontend**<br>
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=flat-square&logo=shadcnui&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=flat-square&logo=reactquery&logoColor=white)
![AG Grid](https://img.shields.io/badge/AG_Grid-002B49?style=flat-square)
![ActiveReports](https://img.shields.io/badge/ActiveReports-1F4E79?style=flat-square)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)

**Backend**<br>
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white)
![Drizzle](https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**.NET & Desktop**<br>
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-0078D6?style=flat-square&logo=windows&logoColor=white)
![WinForms](https://img.shields.io/badge/WinForms-0078D6?style=flat-square&logo=windows&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)

**Database & Cache**<br>
![Oracle](https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Communication**<br>
![REST API](https://img.shields.io/badge/REST_API-009688?style=flat-square&logo=fastapi&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=flat-square&logo=google&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)

**AI**<br>
![Claude](https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=flat-square&logo=ollama&logoColor=white)
![ComfyUI](https://img.shields.io/badge/ComfyUI-172B4D?style=flat-square)

**DevOps & Tools**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![PM2](https://img.shields.io/badge/PM2-2B037A?style=flat-square&logo=pm2&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)

---

## What I'm Working On

- **[Cosmo AX](https://cosmoax.pages.dev/).** Building a business-system framework where human screen operations and AI execution run under the same permission model. The design story is in [How it was built](https://github.com/rhupy/rhupy/blob/main/cosmo-ax.md).
- **[ActionGate](https://github.com/Cosmo-Loop/action-gate).** Maintaining, as open source, the layer inside it that decides what the AI may do.

---

<div align="center">

**Have a manufacturing problem that software could solve? Let's talk.**

</div>
