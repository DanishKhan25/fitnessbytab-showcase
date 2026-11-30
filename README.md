<div align="center">

# FitnessByTab — Online Coaching Platform & Lead CRM

**Science-informed, personalized 1-on-1 fitness coaching platform with a 6-step client intake funnel, automated lead scoring, tokenized assessments, and a zero-trust Coach CRM.**

[![Live Demo](https://img.shields.io/badge/Live%20Site-join.fitnessbytab.com-BEFA8F?style=for-the-badge&logo=cloudflarepages&logoColor=101310)](https://join.fitnessbytab.com)
[![Next.js](https://img.shields.io/badge/Next.js-14%20App%20Router-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages%20%26%20D1-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)](https://pages.cloudflare.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-3.4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Repository](https://img.shields.io/badge/Source%20Code-Private%20Client%20Repo-181C18?style=for-the-badge&logo=github&logoColor=white)](#about-this-repository)

</div>

---

## Live Walkthrough

<div align="center">
  <img src="./assets/walkthrough.gif" alt="FitnessByTab Live Walkthrough" width="100%" />
</div>

> Also available as a downloadable video in [`assets/walkthrough.mp4`](./assets/walkthrough.mp4).  
> **Live Production URL:** [https://join.fitnessbytab.com](https://join.fitnessbytab.com)

---

## About This Repository

This is a **public portfolio & architecture showcase** for **FitnessByTab**—a full-stack production web application and custom CRM built for an online fitness coaching business.

> [!NOTE]
> The production source code is hosted in a **private client repository**. This showcase contains only the project overview, architecture highlights, and visual walkthroughs of public-facing flows.

---

## Key Features & Engineering Highlights

### 1. Conversion-Engineered Coaching Platform
- **Dynamic Program & Roster Controls:** Real-time pricing currency toggle (INR / USD), capped monthly roster spot indicators, and a dismissible announcement banner managed from the coach portal.
- **Transformation Proof & Social Hub:** Interactive client transformation gallery, curated Google Reviews carousel, and Instagram Reels showcase.
- **Public Flows:** Landing page (`/`), Programs & Pricing (`/programs`), Coaching Philosophy (`/about`), 6-Step Application Funnel (`/apply`), Consultation Booking (`/book-consultation`), and Contact (`/contact`).

### 2. 6-Step Client Application Funnel & Validation
- Progressive multi-step intake flow built with **React Hook Form** and per-step **Zod** validation schemas, consolidated server-side on submission.
- Generates unique application reference IDs and includes built-in duplicate-submission protection.

### 3. Commercial-Readiness Lead Scoring Engine
- Server-side deterministic scoring across multiple dimensions—including **goal clarity**, **challenge depth**, **start timeline**, **commitment level**, and **program fit**.
- Automatically categorizes leads into prioritized review tiers for coach follow-up—with zero automated rejections.

### 4. Zero-Trust Coach CRM & Assessment Pipeline
- **Stateless Edge Authentication:** Uses Web Crypto **HMAC-SHA256** signed `HttpOnly` session cookies validated at the edge middleware and enforced with defense-in-depth route guards.
- **1-Click Tokenized Assessments:** Generates cryptographic one-time assessment invite links dispatched via **Resend** transactional emails.
- **Operational Controls:** Lead dossier inspector, status lifecycle management, private coach notes, consultation slot availability management, media/testimonial CRUD, and RFC 4180 CSV export.

### 5. Edge Architecture & Dual-Mode Persistence
- Hosted on **Cloudflare Pages** with **Cloudflare D1** (edge SQLite) for low-latency global reads and zero cold pauses.
- Runtime-aware database abstraction binds to D1 in production at the edge while falling back to Node's built-in SQLite locally for offline development and automated tests.

---

## System Architecture

```mermaid
flowchart TB
    User["Client / Visitor Browser"] --> CF["Cloudflare Pages (Next.js 14 App Router)"]
    Admin["Coach Browser (Protected Portal)"] --> MW["Edge Middleware (HMAC-SHA256 Session Auth)"]
    MW --> CF

    CF --> Public["Public Pages & 6-Step Funnel"]
    CF --> API["Serverless Edge API Routes"]

    API --> Scoring["Lead Scoring & Prioritization Engine"]
    API --> D1["Cloudflare D1 (Edge SQLite)"]
    API --> Resend["Resend Transactional Email API"]
```

---

## Screenshots

| Home Hero & Value Proposition | Programs & Transparent Pricing |
| :---: | :---: |
| ![Home Hero](./assets/home-hero.png) | ![Programs & Pricing](./assets/programs.png) |

| 6-Step Application Funnel | Consultation Slot Booking |
| :---: | :---: |
| ![Apply Funnel](./assets/apply-funnel.png) | ![Consultation Booking](./assets/consultation.png) |

---

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Framework** | Next.js 14 (App Router), React 18, JavaScript (ES6+) |
| **Styling & UI** | Tailwind CSS, `lucide-react`, custom dark athletic design tokens |
| **Forms & Validation** | React Hook Form, `@hookform/resolvers`, Zod |
| **Database** | Cloudflare D1 (Edge SQLite) + local `node:sqlite` parity |
| **Auth & Security** | Web Crypto API (HMAC-SHA256 signed `HttpOnly` cookies), Edge Middleware |
| **Email** | Resend API (with local development mock logger fallback) |
| **Deployment** | Cloudflare Pages (`@cloudflare/next-on-pages`, Wrangler) |

---

## Contact

Built by **Danish Khan** — [GitHub](https://github.com/DanishKhan25) · [LinkedIn](https://www.linkedin.com/in/danish-khan-25-nov/) · [danishkhan25nov@gmail.com](mailto:danishkhan25nov@gmail.com)
