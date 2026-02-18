# Product Requirements Document (PRD)

## ResumeAI — ATS Resume Checker, Builder & Template Platform

| Field            | Value                        |
| ---------------- | ---------------------------- |
| **Document Version** | 1.0                      |
| **Date**             | 2026-02-18               |
| **Status**           | Draft                    |
| **Product Name**     | ResumeAI                 |

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement](#2-problem-statement)
3. [Goals & Success Metrics](#3-goals--success-metrics)
4. [Target Users](#4-target-users)
5. [User Stories & Personas](#5-user-stories--personas)
6. [Feature Requirements](#6-feature-requirements)
7. [Information Architecture](#7-information-architecture)
8. [Technical Architecture](#8-technical-architecture)
9. [ATS Compatibility Engine](#9-ats-compatibility-engine)
10. [Pricing & Monetization](#10-pricing--monetization)
11. [Competitive Landscape](#11-competitive-landscape)
12. [Non-Functional Requirements](#12-non-functional-requirements)
13. [Security & Privacy](#13-security--privacy)
14. [Analytics & Tracking](#14-analytics--tracking)
15. [Milestones & Roadmap](#15-milestones--roadmap)
16. [Risks & Mitigations](#16-risks--mitigations)
17. [Open Questions](#17-open-questions)
18. [Appendix](#18-appendix)

---

## 1. Executive Summary

**ResumeAI** is a web platform that helps job seekers create, optimize, and export ATS-friendly resumes. It combines three core capabilities:

1. **ATS Checker** — Scores a resume against a specific job description, identifies missing keywords, flags formatting issues, and provides actionable improvement suggestions.
2. **Resume Builder** — A guided, drag-and-drop editor that produces clean, ATS-parseable resumes with AI-assisted content generation.
3. **Template Library** — A curated set of professionally designed, ATS-tested resume templates organized by industry, role level, and style.

The product targets a $2.65 billion ATS market (projected $3.78B by 2031, 7.36% CAGR) where 77% of job seekers experience "ATS anxiety" and 75% of resumes are filtered out before reaching a human reviewer. Existing tools suffer from hidden pricing, generic AI content, and poor ATS transparency. ResumeAI differentiates through transparent pricing, multi-ATS validation, and high-quality AI that produces genuinely personalized content.

---

## 2. Problem Statement

### For Job Seekers

- **75% of resumes** are automatically filtered out by ATS software before a human ever sees them.
- **77% of job seekers** worry their resume is being rejected by machines, not people.
- Existing tools produce **generic, cookie-cutter AI content** that fails to capture a candidate's unique value.
- Many platforms use **hidden fees, dark patterns**, and forced card entry to extract payment.
- **53.87% of users** cite data privacy as their top concern when using resume tools.
- Multi-column layouts are **91% more likely to fail** Workday's parser than single-column designs, yet many builders still offer them as "premium" templates.

### For the Market

- No single platform excels at all three pillars (checking, building, templates) with transparent pricing and genuine multi-ATS validation.
- Current ATS checkers are keyword-matching tools dressed as compatibility engines — they don't actually test against real ATS parsers.
- The gap between "beautiful" resume templates and "ATS-compatible" templates is poorly communicated to users.

---

## 3. Goals & Success Metrics

### Product Goals

| Goal | Description |
| ---- | ----------- |
| **G1** | Become the most trusted ATS-optimization platform by providing transparent, multi-ATS validation |
| **G2** | Deliver a resume builder that produces genuinely personalized, non-generic content |
| **G3** | Offer the best free tier in market to drive adoption, with a clear and honest upgrade path |
| **G4** | Achieve industry-leading user satisfaction (NPS > 50) through transparent pricing and no dark patterns |

### Key Performance Indicators (KPIs)

| KPI | Target (Year 1) | Target (Year 2) |
| --- | ---------------- | ---------------- |
| Monthly Active Users (MAU) | 100,000 | 500,000 |
| Free-to-Paid Conversion Rate | 5% | 8% |
| Monthly Recurring Revenue (MRR) | $150,000 | $750,000 |
| ATS Scans per Month | 500,000 | 3,000,000 |
| User NPS Score | > 40 | > 55 |
| Average ATS Score Improvement | +25 points per user | +30 points per user |
| Churn Rate (monthly) | < 8% | < 5% |
| Resume Downloads per User | 3/month | 5/month |

---

## 4. Target Users

### Primary Segments

| Segment | Description | Size Estimate |
| ------- | ----------- | ------------- |
| **Active Job Seekers** | Currently applying to jobs, need to tailor resumes per application | ~30M in US at any time |
| **Career Changers** | Transitioning industries, need to reframe experience for new roles | ~6M annually in US |
| **New Graduates** | First-time resume creators with limited experience | ~4M annually in US |
| **Passive Job Seekers** | Keeping resumes updated, occasionally exploring opportunities | ~70M in US |

### Secondary Segments

| Segment | Description |
| ------- | ----------- |
| **Career Coaches & Counselors** | Use tools to help clients; need team/multi-resume features |
| **University Career Centers** | Institutional licenses for student populations |
| **Recruiters & Staffing Agencies** | Optimize candidate resumes before submission to clients |

---

## 5. User Stories & Personas

### Persona 1: Sarah — Active Job Seeker

> **Age:** 28 | **Role:** Marketing Coordinator | **Goal:** Land a Marketing Manager position

| Story ID | User Story | Priority |
| -------- | ---------- | -------- |
| US-01 | As Sarah, I want to paste a job description and upload my resume so I can see my ATS match score instantly. | P0 |
| US-02 | As Sarah, I want to see exactly which keywords I'm missing so I can add them naturally to my resume. | P0 |
| US-03 | As Sarah, I want AI to suggest how to rewrite my bullet points to include missing keywords without sounding forced. | P0 |
| US-04 | As Sarah, I want to tailor my resume for each job application and save each version. | P1 |
| US-05 | As Sarah, I want to export my resume as PDF and DOCX so I can submit in the required format. | P0 |

### Persona 2: James — New Graduate

> **Age:** 22 | **Role:** CS Student | **Goal:** Get his first software engineering job

| Story ID | User Story | Priority |
| -------- | ---------- | -------- |
| US-06 | As James, I want to choose from templates designed for entry-level candidates so I don't look inexperienced. | P0 |
| US-07 | As James, I want AI to help me translate academic projects and internships into professional bullet points. | P1 |
| US-08 | As James, I want to understand what ATS is and why it matters through in-app education. | P1 |
| US-09 | As James, I want to use the core features for free since I'm a student with no income. | P0 |

### Persona 3: Maria — Career Changer

> **Age:** 35 | **Role:** Teacher transitioning to UX Design | **Goal:** Reframe her experience for a new industry

| Story ID | User Story | Priority |
| -------- | ---------- | -------- |
| US-10 | As Maria, I want AI to identify transferable skills from my teaching career that map to UX design requirements. | P1 |
| US-11 | As Maria, I want to see which of my existing skills already match the target role. | P0 |
| US-12 | As Maria, I want industry-specific templates that highlight skills over chronological work history. | P1 |

### Persona 4: David — Career Coach

> **Age:** 45 | **Role:** Independent Career Coach | **Goal:** Serve 50+ clients efficiently

| Story ID | User Story | Priority |
| -------- | ---------- | -------- |
| US-13 | As David, I want a dashboard to manage multiple client resumes in one place. | P2 |
| US-14 | As David, I want to share ATS reports with clients via a link. | P2 |
| US-15 | As David, I want team billing so I don't manage individual client subscriptions. | P2 |

---

## 6. Feature Requirements

### 6.1 ATS Checker (Core)

#### P0 — Must Have (MVP)

| Feature | Description |
| ------- | ----------- |
| **Resume Upload** | Accept PDF, DOCX, and TXT uploads (max 5MB). Parse text content reliably from each format. |
| **Job Description Input** | Free-text paste of full job description or URL to job posting (auto-extract job description from URL). |
| **ATS Match Score** | Generate an overall ATS compatibility score (0-100) based on keyword match, formatting, and structure analysis. |
| **Keyword Analysis** | Identify matched keywords, missing keywords, and keyword density. Categorize into Hard Skills, Soft Skills, Job Titles, Certifications, and Tools/Technologies. |
| **Formatting Audit** | Flag ATS-breaking issues: tables, columns, headers/footers, images, graphics, text boxes, non-standard fonts, skill bars/charts. |
| **Section Detection** | Verify presence and correct labeling of standard sections: Contact Info, Summary/Objective, Work Experience, Education, Skills. |
| **Actionable Suggestions** | Provide prioritized, specific improvement recommendations (e.g., "Add 'Google Analytics' to your Skills section — it appears 3 times in the job description"). |
| **Score Breakdown** | Show sub-scores: Keyword Match (40%), Formatting (25%), Section Structure (20%), Readability (15%). |

#### P1 — Should Have

| Feature | Description |
| ------- | ----------- |
| **Multi-ATS Simulation** | Test resume parsing against the top 5 ATS engines (iCIMS, Workday, Greenhouse, Taleo, Lever) and show per-system results. |
| **Side-by-Side View** | Display resume and job description side-by-side with keyword highlights color-coded for matches and gaps. |
| **AI Rewrite Suggestions** | For each bullet point, offer an AI-rewritten alternative that naturally incorporates missing keywords. |
| **Scan History** | Save and compare past scans to track improvement over time. |
| **Bulk Keyword Import** | Import keywords from multiple job descriptions to build a "target keyword profile" for a role. |

#### P2 — Nice to Have

| Feature | Description |
| ------- | ----------- |
| **Industry Benchmarking** | Compare ATS score against average scores of successful applicants in the same role/industry. |
| **Recruiter Simulation** | Simulate the 6-second recruiter scan — show a heatmap of what a recruiter would see first. |
| **Browser Extension** | Chrome/Firefox extension that auto-analyzes job postings on LinkedIn, Indeed, Glassdoor. |

---

### 6.2 Resume Builder (Core)

#### P0 — Must Have (MVP)

| Feature | Description |
| ------- | ----------- |
| **Template Selection** | Choose from 15+ ATS-tested templates. Every template must pass ATS formatting validation. |
| **Section Editor** | Add, remove, reorder standard sections: Contact, Summary, Experience, Education, Skills, Certifications, Projects, Volunteer Work, Languages. |
| **Rich Text Editing** | Bold, italic, bullet points, links. No unsupported formatting (tables, columns, text boxes are blocked with explanation). |
| **AI Content Assistant** | Generate bullet points from minimal input (job title + company + 2-3 words about what you did). Produce quantified, action-verb-led achievements. |
| **Real-Time ATS Validation** | As the user builds, show a live ATS score that updates with each change. Flag issues inline (e.g., red underline on a non-standard section heading). |
| **Multi-Format Export** | Export to PDF (ATS-optimized), DOCX, and TXT. All exports must preserve ATS compatibility. |
| **Auto-Save** | Save progress automatically every 10 seconds. Version history for last 30 days. |
| **Contact Information** | Structured fields for name, email, phone, location (city/state), LinkedIn URL, portfolio URL. |

#### P1 — Should Have

| Feature | Description |
| ------- | ----------- |
| **AI Tone & Style Control** | Select content tone: Professional, Confident, Creative, Technical. Adjust formality level. |
| **LinkedIn Import** | Import career history from LinkedIn profile to pre-populate the builder. |
| **Resume Variants** | Create multiple tailored versions from a single "master" resume. Show diff between variants. |
| **Collaboration** | Share a resume draft via link. Reviewers can leave inline comments. |
| **Spell & Grammar Check** | Built-in proofreading with context-aware suggestions. |
| **Content Library** | Browse 10,000+ pre-written bullet points filterable by industry, role, and skill for inspiration. |

#### P2 — Nice to Have

| Feature | Description |
| ------- | ----------- |
| **Voice-to-Text Input** | Dictate work experience and the AI structures it into bullet points. |
| **Cover Letter Generator** | Generate a tailored cover letter from the resume + job description. |
| **Portfolio Website** | Convert resume into a simple hosted portfolio page (subdomain). |

---

### 6.3 Template Library (Core)

#### P0 — Must Have (MVP)

| Feature | Description |
| ------- | ----------- |
| **Template Gallery** | Browse all templates with live preview. Filter by: Industry, Experience Level (Entry/Mid/Senior/Executive), Style (Modern/Classic/Minimal/Creative). |
| **ATS Certification Badge** | Every template shows a verified "ATS-Tested" badge with the list of ATS systems it was validated against. |
| **Preview with Content** | Preview templates with sample content relevant to the selected industry/role. |
| **One-Click Apply** | Apply any template to an existing resume without losing content. |
| **Responsive Preview** | Preview how the resume renders on screen and in print. |

#### P1 — Should Have

| Feature | Description |
| ------- | ----------- |
| **Template Customization** | Customize colors (from ATS-safe palette), font pairing, spacing, and margins within each template. |
| **Community Ratings** | User ratings and reviews per template. "Most Popular" and "Highest Rated" sorting. |
| **Industry Packs** | Curated template + content bundles for specific industries (Tech, Finance, Healthcare, Marketing, etc.). |

#### P2 — Nice to Have

| Feature | Description |
| ------- | ----------- |
| **Template Recommendations** | AI recommends the best template based on the user's career level, industry, and content length. |
| **Custom Template Upload** | Upload a personal template; system audits it for ATS compatibility and suggests fixes. |

---

### 6.4 User Account & Dashboard

#### P0 — Must Have (MVP)

| Feature | Description |
| ------- | ----------- |
| **Authentication** | Email/password signup, Google OAuth, LinkedIn OAuth. |
| **Dashboard** | Central hub showing: all resumes, recent ATS scans, quick actions (new resume, new scan). |
| **Resume Management** | Create, duplicate, rename, archive, delete resumes. Organize with folders or tags. |
| **Account Settings** | Profile info, subscription management, notification preferences, data export, account deletion. |

#### P1 — Should Have

| Feature | Description |
| ------- | ----------- |
| **Job Tracker** | Track applications: Company, Role, Date Applied, Status (Applied/Interview/Offer/Rejected), linked resume version. |
| **Progress Insights** | Charts showing: ATS score trends over time, number of applications, keyword improvement areas. |

---

## 7. Information Architecture

```
ResumeAI
├── Landing Page
│   ├── Hero (value prop + CTA)
│   ├── Feature highlights (Checker / Builder / Templates)
│   ├── Social proof (testimonials, stats)
│   ├── Pricing
│   └── Footer
│
├── ATS Checker (/checker)
│   ├── Upload Resume
│   ├── Paste Job Description
│   ├── Results Dashboard
│   │   ├── Overall Score
│   │   ├── Keyword Analysis
│   │   ├── Formatting Audit
│   │   ├── Section Analysis
│   │   └── Improvement Suggestions
│   └── Scan History
│
├── Resume Builder (/builder)
│   ├── Template Selector
│   ├── Editor
│   │   ├── Section panels (left)
│   │   ├── Live preview (right)
│   │   ├── AI Assistant (floating panel)
│   │   └── ATS Score (top bar)
│   └── Export
│
├── Template Library (/templates)
│   ├── Gallery Grid
│   ├── Filter Sidebar
│   ├── Template Detail / Preview
│   └── Apply to Resume flow
│
├── Dashboard (/dashboard)
│   ├── My Resumes
│   ├── Recent Scans
│   ├── Job Tracker (P1)
│   └── Insights (P1)
│
├── Account (/account)
│   ├── Profile
│   ├── Subscription & Billing
│   ├── Settings
│   └── Data & Privacy
│
├── Blog (/blog)
│   └── SEO content: resume tips, ATS guides, industry advice
│
└── Support
    ├── Help Center / FAQ
    └── Contact
```

---

## 8. Technical Architecture

### 8.1 High-Level System Design

```
┌─────────────────────────────────────────────────────────┐
│                     CLIENT LAYER                         │
│                                                         │
│   Next.js App (SSR + SPA)                              │
│   ├── Landing / Marketing Pages (SSG)                   │
│   ├── ATS Checker SPA                                   │
│   ├── Resume Builder (Canvas / React-PDF)               │
│   └── Template Gallery                                  │
└─────────────┬───────────────────────────────────────────┘
              │ HTTPS / WebSocket
┌─────────────▼───────────────────────────────────────────┐
│                     API GATEWAY                          │
│                                                         │
│   Rate Limiting · Auth (JWT) · Request Validation       │
│   API Versioning (/api/v1/*)                            │
└─────────────┬───────────────────────────────────────────┘
              │
┌─────────────▼───────────────────────────────────────────┐
│                   BACKEND SERVICES                       │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ Auth Service  │  │Resume Service│  │ ATS Engine   │  │
│  │              │  │              │  │              │  │
│  │ - Signup     │  │ - CRUD       │  │ - Parser     │  │
│  │ - Login      │  │ - Versioning │  │ - Scorer     │  │
│  │ - OAuth      │  │ - Export     │  │ - Keyword    │  │
│  │ - Sessions   │  │ - Templates  │  │ - Formatter  │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │ AI Service   │  │Payment Svc   │  │Notification  │  │
│  │              │  │              │  │  Service     │  │
│  │ - Content Gen│  │ - Stripe     │  │ - Email      │  │
│  │ - Rewrite    │  │ - Plans      │  │ - In-App     │  │
│  │ - Keywords   │  │ - Invoices   │  │              │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────┬───────────────────────────────────────────┘
              │
┌─────────────▼───────────────────────────────────────────┐
│                     DATA LAYER                           │
│                                                         │
│  PostgreSQL        Redis           S3-Compatible        │
│  (Users, Resumes,  (Sessions,      (Resume files,       │
│   Scans, Jobs)     Rate limits,    Exports, Templates)  │
│                    Cache)                                │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Tech Stack (Recommended)

| Layer | Technology | Rationale |
| ----- | ---------- | --------- |
| **Frontend** | Next.js 15 (App Router) + TypeScript | SSR for SEO, app router for dynamic pages, React ecosystem |
| **Styling** | Tailwind CSS + shadcn/ui | Rapid development, consistent design system |
| **Resume Editor** | React-PDF + custom canvas renderer | Pixel-perfect preview, real-time rendering |
| **State Management** | Zustand or Jotai | Lightweight, minimal boilerplate |
| **Backend** | Node.js (Express or Fastify) or Next.js API Routes | Unified JS stack, fast iteration |
| **Database** | PostgreSQL (via Prisma ORM) | Relational data, strong typing with Prisma |
| **Cache** | Redis | Session management, rate limiting, scan result caching |
| **File Storage** | AWS S3 / Cloudflare R2 | Resume uploads, exported files, template assets |
| **AI/LLM** | Claude API (Anthropic) | Content generation, keyword analysis, rewrite suggestions |
| **Document Parsing** | pdf-parse, mammoth.js (DOCX) | Extract text from uploaded resumes |
| **PDF Generation** | Puppeteer or React-PDF | Server-side PDF generation from templates |
| **Auth** | NextAuth.js / Auth.js | Google & LinkedIn OAuth, email/password, JWT sessions |
| **Payments** | Stripe | Subscriptions, metered billing, invoicing |
| **Hosting** | Vercel (Frontend) + AWS/Railway (Backend) | Edge deployment, auto-scaling |
| **CI/CD** | GitHub Actions | Automated testing, deployment |
| **Monitoring** | Sentry (errors) + PostHog (analytics) | Error tracking, product analytics |

### 8.3 Key API Endpoints

```
POST   /api/v1/auth/signup
POST   /api/v1/auth/login
POST   /api/v1/auth/oauth/{provider}
DELETE /api/v1/auth/session

GET    /api/v1/resumes
POST   /api/v1/resumes
GET    /api/v1/resumes/:id
PUT    /api/v1/resumes/:id
DELETE /api/v1/resumes/:id
POST   /api/v1/resumes/:id/duplicate
POST   /api/v1/resumes/:id/export     (query: format=pdf|docx|txt)

POST   /api/v1/ats/scan               (body: resume file + job description)
GET    /api/v1/ats/scans               (user scan history)
GET    /api/v1/ats/scans/:id           (scan result detail)
POST   /api/v1/ats/scan/:id/rescan     (re-scan after edits)

GET    /api/v1/templates
GET    /api/v1/templates/:id
GET    /api/v1/templates/:id/preview

POST   /api/v1/ai/generate-bullets     (body: context about role)
POST   /api/v1/ai/rewrite              (body: original text + target keywords)
POST   /api/v1/ai/suggest-keywords     (body: job description)
POST   /api/v1/ai/generate-summary     (body: career details)

GET    /api/v1/subscription
POST   /api/v1/subscription/checkout
POST   /api/v1/subscription/portal     (Stripe customer portal)
POST   /api/v1/webhooks/stripe
```

---

## 9. ATS Compatibility Engine

### 9.1 Scoring Model

The ATS score (0-100) is a weighted composite:

| Component | Weight | What It Measures |
| --------- | ------ | ---------------- |
| **Keyword Match** | 40% | Percentage of job description keywords found in resume, weighted by frequency and importance (job title keywords > nice-to-have skills). |
| **Formatting Compliance** | 25% | Absence of ATS-breaking elements (tables, columns, images, headers/footers, text boxes, non-standard fonts, skill bars). |
| **Section Structure** | 20% | Presence and correct labeling of standard sections (Contact, Experience, Education, Skills). Use of standard headings vs. creative alternatives. |
| **Readability & Quality** | 15% | Quantified achievements, action verbs, appropriate length, no spelling/grammar errors, consistent date formatting. |

### 9.2 Keyword Matching Algorithm

```
1. Extract keywords from job description
   ├── NLP-based entity recognition (skills, tools, certifications)
   ├── TF-IDF weighting (frequent terms = more important)
   ├── Categorize: Hard Skills, Soft Skills, Job Titles, Tools, Certifications
   └── Normalize: synonyms, acronyms (e.g., "JS" = "JavaScript")

2. Extract keywords from resume
   └── Same pipeline as above

3. Compare
   ├── Exact matches
   ├── Semantic matches (via embeddings similarity > 0.85 threshold)
   ├── Partial matches (acronym to full form)
   └── Missing keywords (in JD but not in resume)

4. Score
   ├── Match rate = matched / total JD keywords
   ├── Weight by keyword importance (TF-IDF score)
   └── Penalize keyword stuffing (>3x density = penalty)
```

### 9.3 Formatting Validation Rules

| Rule | Severity | Description |
| ---- | -------- | ----------- |
| No tables | Critical | Tables break parsing in Workday, Taleo |
| No multi-column layouts | Critical | 91% higher failure rate in Workday |
| No images/graphics | Critical | ATS cannot read image content |
| No headers/footers | High | Contact info in headers often lost |
| No text boxes | High | Content may be skipped entirely |
| Standard fonts only | Medium | Garamond, Calibri, Arial, Helvetica, Georgia, Times New Roman |
| Standard bullet characters | Medium | Avoid symbols, use standard bullets |
| No skill bars/charts | Medium | ATS cannot interpret visual skill levels |
| File size < 5MB | Low | Some ATS reject large files |
| Standard section headings | Medium | "Work Experience" not "My Journey" |

---

## 10. Pricing & Monetization

### 10.1 Pricing Philosophy

- **Transparent**: All prices visible without signup. No hidden fees. No dark patterns.
- **Generous Free Tier**: Free users should get genuine value, not a crippled experience.
- **Fair**: Price based on value delivered, not extraction. Cancel anytime in 2 clicks.

### 10.2 Pricing Tiers

| | **Free** | **Pro** | **Premium** | **Teams** |
|---|---|---|---|---|
| **Price** | $0 | $12/month | $24/month | $19/user/month |
| **Annual Price** | $0 | $8/month (billed $96/yr) | $16/month (billed $192/yr) | $15/user/month |
| | | | | |
| **ATS Scans** | 5/month | 50/month | Unlimited | Unlimited |
| **Resume Versions** | 1 | 5 | Unlimited | Unlimited |
| **Templates** | 5 basic | All templates | All templates | All templates + custom |
| **Export Formats** | PDF only | PDF + DOCX + TXT | PDF + DOCX + TXT | PDF + DOCX + TXT |
| **AI Content Generation** | 10 suggestions/month | 100 suggestions/month | Unlimited | Unlimited |
| **AI Rewrite** | Not included | Included | Included | Included |
| **Multi-ATS Simulation** | Not included | Top 3 ATS | All 5+ ATS | All 5+ ATS |
| **Scan History** | Last 3 scans | 6 months | Unlimited | Unlimited |
| **Cover Letter Generator** | Not included | Not included | Included | Included |
| **Job Tracker** | Not included | Basic (20 jobs) | Unlimited | Unlimited |
| **Team Dashboard** | Not included | Not included | Not included | Included |
| **Priority Support** | Community | Email (48h) | Email (24h) + Chat | Dedicated CSM |

### 10.3 Revenue Projections (Year 1)

| Metric | Conservative | Moderate | Optimistic |
| ------ | ------------ | -------- | ---------- |
| MAU (Month 12) | 50,000 | 100,000 | 200,000 |
| Conversion Rate | 3% | 5% | 7% |
| Avg Revenue Per Paid User | $14/mo | $16/mo | $18/mo |
| MRR (Month 12) | $21,000 | $80,000 | $252,000 |
| ARR (Month 12) | $252,000 | $960,000 | $3,024,000 |

---

## 11. Competitive Landscape

### 11.1 Direct Competitors

| Competitor | Strength | Weakness | Our Differentiation |
| ---------- | -------- | -------- | ------------------- |
| **Jobscan** ($49.95/mo) | Market leader in ATS scanning, strong brand | Expensive, limited builder, no real ATS simulation | Multi-ATS validation at 1/4 the price, integrated builder |
| **Teal** ($9-13/week) | Good job tracking, affordable weekly pricing | Weekly billing adds up, limited template selection | Better templates, transparent monthly pricing, stronger AI |
| **Resume.io** ($29.95/mo) | Clean builder UX, good templates | Weak ATS checker, limited free tier (TXT only) | Full ATS engine, generous free PDF exports |
| **Zety** ($25.90/mo) | Strong AI suggestions, polished UI | Dark patterns (create free, pay to download), bad reputation | Transparent pricing, download in free tier |
| **Kickresume** ($24/mo) | Good free tier (4 templates), portfolio feature | AI content is generic, basic ATS checking | Superior AI quality, deep ATS analysis |
| **Rezi** ($149 lifetime) | Strict ATS compliance, one-time payment | Rigid formatting, limited templates | More flexible while still ATS-safe, better UX |

### 11.2 Competitive Positioning

```
                    High ATS Depth
                         │
                         │
            ResumeAI ◆   │   ◆ Jobscan
                         │
                         │
   Affordable ───────────┼──────────── Expensive
                         │
                         │
         Kickresume ◆    │    ◆ Zety
                         │
                    Low ATS Depth
```

**Our Position**: High ATS depth + Affordable pricing + Integrated builder + Transparent practices.

---

## 12. Non-Functional Requirements

### 12.1 Performance

| Metric | Target |
| ------ | ------ |
| Page Load (LCP) | < 2.5 seconds |
| ATS Scan Processing | < 10 seconds |
| AI Content Generation | < 5 seconds per suggestion |
| PDF Export | < 8 seconds |
| Editor Keystroke Latency | < 100ms |
| API Response (95th percentile) | < 500ms |
| Uptime | 99.9% |

### 12.2 Scalability

- Handle 10,000 concurrent users at launch, scaling to 100,000.
- Queue-based architecture for ATS scans and AI generation to handle burst traffic.
- CDN for static assets and template previews.
- Database read replicas for query-heavy operations (template browsing, scan history).

### 12.3 Accessibility

- WCAG 2.1 AA compliance.
- Keyboard navigable resume builder.
- Screen reader compatible.
- High-contrast mode.
- Support for minimum 16px base font size.

### 12.4 Internationalization (Future)

- English-first launch.
- Architecture supports i18n from day one (externalized strings).
- Phase 2: Spanish, French, German, Portuguese.
- Resume content generation in target language.

### 12.5 Browser Support

| Browser | Version |
| ------- | ------- |
| Chrome | Last 2 major versions |
| Firefox | Last 2 major versions |
| Safari | Last 2 major versions |
| Edge | Last 2 major versions |
| Mobile Safari (iOS) | iOS 15+ |
| Chrome (Android) | Android 10+ |

---

## 13. Security & Privacy

### 13.1 Data Protection

| Requirement | Implementation |
| ----------- | -------------- |
| **Encryption at rest** | AES-256 for all stored resumes and personal data |
| **Encryption in transit** | TLS 1.3 for all connections |
| **Data residency** | US and EU hosting options (user selectable) |
| **Data retention** | Active accounts: data retained while account active. Deleted accounts: all data purged within 30 days. |
| **Right to deletion** | One-click account + data deletion from settings. Immediate soft-delete, hard-delete within 30 days. |
| **Data export** | Users can export all their data (resumes, scans, account info) in a portable format (JSON + files). |

### 13.2 Privacy Principles

- **No data selling**: User resumes and personal data are never sold to third parties.
- **Minimal AI training**: User content is NOT used to train AI models unless explicitly opted in.
- **Transparent data use**: Clear privacy policy explaining exactly what data is collected and why.
- **No spam**: Users will never receive unsolicited calls or emails beyond transactional notifications.
- **Cookie consent**: GDPR-compliant cookie banner with granular opt-in/opt-out.

### 13.3 Authentication Security

- Password hashing: bcrypt with salt rounds >= 12.
- Rate limiting on auth endpoints: 5 attempts per minute per IP.
- Optional two-factor authentication (TOTP).
- OAuth tokens stored server-side, never exposed to client.
- Session expiry: 7 days idle, 30 days absolute.

### 13.4 Compliance

| Regulation | Status |
| ---------- | ------ |
| GDPR | Required at launch |
| CCPA | Required at launch |
| SOC 2 Type II | Target by Month 18 |

---

## 14. Analytics & Tracking

### 14.1 Product Analytics Events

| Event | Purpose |
| ----- | ------- |
| `scan_started` | Track ATS scan volume, conversion funnel |
| `scan_completed` | Measure scan success rate, average scores |
| `resume_created` | Track builder adoption |
| `resume_exported` | Measure export volume by format |
| `template_selected` | Identify popular templates |
| `ai_suggestion_accepted` | Measure AI usefulness |
| `ai_suggestion_rejected` | Identify AI improvement areas |
| `upgrade_clicked` | Conversion funnel tracking |
| `subscription_started` | Revenue tracking |
| `subscription_cancelled` | Churn analysis |
| `keyword_added_from_suggestion` | Measure checker-to-builder flow |

### 14.2 Key Dashboards

- **Growth**: DAU/MAU, signups, activation (first scan or first resume), retention curves.
- **Revenue**: MRR, conversion by tier, churn rate, LTV, upgrade/downgrade flows.
- **Product**: Feature adoption, ATS scan volume, AI usage, template popularity.
- **Quality**: Average ATS score improvement, export success rate, error rates.

---

## 15. Milestones & Roadmap

### Phase 1: MVP (Months 1-3)

**Goal**: Launch core ATS checker + basic resume builder with templates.

| Milestone | Deliverables | Target |
| --------- | ------------ | ------ |
| M1.1 | Project setup, design system, auth system | Week 4 |
| M1.2 | ATS checker: upload, parse, score, keyword analysis | Week 6 |
| M1.3 | Resume builder: editor, 15 templates, PDF export | Week 9 |
| M1.4 | Template gallery with filters and preview | Week 10 |
| M1.5 | Stripe integration, free + Pro tiers | Week 11 |
| M1.6 | QA, performance optimization, launch prep | Week 12 |
| **Launch** | **Public beta** | **Month 3** |

### Phase 2: Growth (Months 4-6)

| Milestone | Deliverables |
| --------- | ------------ |
| M2.1 | AI content generation (bullet points, summaries, rewrites) |
| M2.2 | Multi-ATS simulation engine |
| M2.3 | DOCX + TXT export, LinkedIn import |
| M2.4 | Scan history, resume versioning, side-by-side view |
| M2.5 | Premium tier launch, annual billing |
| M2.6 | Blog + SEO content program launch |

### Phase 3: Expansion (Months 7-12)

| Milestone | Deliverables |
| --------- | ------------ |
| M3.1 | Job tracker, application management |
| M3.2 | Cover letter generator |
| M3.3 | Browser extension (Chrome) |
| M3.4 | Teams plan + coach/agency dashboard |
| M3.5 | Industry benchmark data |
| M3.6 | Mobile-optimized experience |

### Phase 4: Scale (Year 2)

| Milestone | Deliverables |
| --------- | ------------ |
| M4.1 | Internationalization (5 languages) |
| M4.2 | Portfolio website generator |
| M4.3 | University/institutional licensing |
| M4.4 | API for third-party integrations |
| M4.5 | SOC 2 certification |

---

## 16. Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
| ---- | ---------- | ------ | ---------- |
| **ATS parsers change without notice** | High | High | Monitor ATS changelog feeds, maintain parser test suites, run weekly automated validation against live ATS systems. |
| **AI generates inaccurate or hallucinated content** | Medium | High | Human-in-the-loop: AI suggests, user approves. Prompt engineering guardrails. Clearly label all AI-generated content. |
| **Low free-to-paid conversion** | Medium | High | Optimize free tier to deliver value while creating clear upgrade moments. A/B test pricing and feature gates. |
| **Privacy breach / data leak** | Low | Critical | Encryption at rest/transit, penetration testing, minimal data collection, SOC 2 compliance roadmap. |
| **Competitor copies features quickly** | High | Medium | Focus on quality of ATS engine (hard to replicate), build community and brand trust. |
| **LLM API costs exceed budget** | Medium | Medium | Cache common AI requests, implement token budgets per tier, use smaller models for simpler tasks. |
| **SEO competition from established players** | High | Medium | Long-tail content strategy, focus on programmatic SEO (resume templates by role/industry pages). |

---

## 17. Open Questions

| # | Question | Decision Owner | Status |
| - | -------- | -------------- | ------ |
| 1 | Should we offer a lifetime deal at launch to boost early revenue? | Product + Finance | Open |
| 2 | Which LLM provider gives the best resume content quality vs. cost? | Engineering | Open |
| 3 | Do we need real ATS API integrations or is simulation-based testing sufficient for MVP? | Engineering + Product | Open |
| 4 | Should free tier include watermark or branding on exports? | Product | Open |
| 5 | What is the minimum template count needed for a competitive launch? | Design + Product | Open |
| 6 | Do we partner with job boards (LinkedIn, Indeed) or build independently first? | Business Dev | Open |
| 7 | Should we launch with a weekly pricing option for active job seekers? | Product + Finance | Open |
| 8 | Mobile app vs. mobile-responsive web — which comes first? | Product + Engineering | Open |

---

## 18. Appendix

### A. ATS Systems Market Share Reference

| ATS System | Market Share | Notes |
| ---------- | ------------ | ----- |
| iCIMS | 10.7% | Market leader, enterprise-focused |
| Workday Recruiting | Growing | Overtaking Taleo in Fortune 500, strictest parsing |
| Greenhouse | ~7.8% | Strong growth, mid-market + enterprise |
| Oracle/Taleo | Declining | Legacy system, still widely used |
| Lever | ~2.9% | CRM-focused approach |
| SAP SuccessFactors | Major | Integrated with SAP ecosystem |
| SmartRecruiters | Top 10 | Cloud-native platform |
| ADP Recruiting | Significant | Payroll-integrated |

*Top 10 vendors hold 51.1% of total market. Remaining 48.9% is highly fragmented.*

### B. Resume Best Practices (Embedded in Product)

- **File Format**: DOCX preferred, PDF acceptable.
- **Layout**: Single column, top-to-bottom flow. No sidebars.
- **Fonts**: Calibri, Arial, Garamond, Helvetica, Georgia, Times New Roman (10-12pt).
- **Headings**: Work Experience, Education, Skills, Certifications (standard labels).
- **Bullets**: Action verb + quantified result. ("Increased organic traffic by 47% in 6 months through SEO strategy overhaul.")
- **Length**: 1 page (0-5 yrs), 1-2 pages (5-15 yrs), 2 pages max (senior/executive).
- **Keywords**: Include both acronyms and full forms. Match job description terminology exactly.

### C. Glossary

| Term | Definition |
| ---- | ---------- |
| **ATS** | Applicant Tracking System — software used by employers to collect, sort, scan, and rank job applications. |
| **ATS Score** | A compatibility rating (0-100) indicating how well a resume matches a job description and ATS formatting requirements. |
| **Keyword Density** | The frequency of a specific keyword relative to the total word count of the resume. |
| **TF-IDF** | Term Frequency-Inverse Document Frequency — a statistical measure of how important a word is within a document relative to a corpus. |
| **NLP** | Natural Language Processing — AI techniques for understanding and generating human language. |
| **SSR** | Server-Side Rendering — rendering web pages on the server for faster load times and better SEO. |
| **SSG** | Static Site Generation — pre-building web pages at build time for maximum performance. |

---

*End of Document*
