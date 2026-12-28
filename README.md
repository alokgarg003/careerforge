# CareerForge

### API-Driven Talent Pipeline & Workflow Automation Platform

**Full-Stack SaaS Application · Multi-Source API Ingestion · Weighted Rule Engine · Kanban Orchestration**

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge\&logo=next.js)" alt="Next.js 16" />
&#x20; \<img src="[https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)" alt="TypeScript 5" />
&#x20; \<img src="[https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma&logoColor=white](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge\&logo=prisma\&logoColor=white)" alt="Prisma ORM" />
&#x20; \<img src="[https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge\&logo=sqlite\&logoColor=white)" alt="SQLite" />
&#x20; \<img src="[https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white](https://img.shields.io/badge/Tailwind_CSS-4-38B2AC?style=for-the-badge\&logo=tailwind-css\&logoColor=white)" alt="Tailwind CSS 4" />
&#x20; \<img src="[https://img.shields.io/badge/shadcn%2Fui-Components-000000?style=for-the-badge](https://img.shields.io/badge/shadcn%2Fui-Components-000000?style=for-the-badge)" alt="shadcn/ui" />
&#x20; \<img src="[https://img.shields.io/badge/License-MIT-green?style=for-the-badge](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)" alt="MIT License" />
\</p>

\<p align="center">
&#x20; \<a href="#overview">Overview\</a> •
&#x20; \<a href="#key-capabilities">Key Capabilities\</a> •
&#x20; \<a href="#architecture--data-flow">Architecture\</a> •
&#x20; \<a href="#api-surface--data-model">API & Data Model\</a> •
&#x20; \<a href="#tech-stack">Tech Stack\</a> •
&#x20; \<a href="#getting-started">Getting Started\</a>
\</p>

---

## Overview

**CareerForge** is a full-stack SaaS application built with Next.js and TypeScript. It is designed to automate multi-source data ingestion, normalization, job matching, scoring, and application pipeline tracking through a centralized dashboard.

Originally developed to streamline technical job discovery, CareerForge demonstrates practical **SaaS Implementation and Integration Engineering** concepts, including:

- Integration with multiple external REST APIs.
- Data ingestion, normalization, and deduplication.
- Configurable, weighted rule-based scoring.
- AI-assisted job discovery and enrichment.
- Relational database management using Prisma ORM.
- REST API development and integration.
- Application lifecycle management through Kanban workflows.
- Analytics, reporting, and workflow automation.

The platform exposes 12 REST API endpoints supporting its frontend, data processing, and application management workflows.

---

## Key Capabilities

### 1. Multi-Source Data Ingestion Engine

CareerForge integrates multiple external data sources using five different ingestion strategies.

| Strategy            | Integration Pattern                                        | Processing |
| ------------------- | ---------------------------------------------------------- | ---------- |
| Free Job APIs       | REST API integration with Remotive, Jobicy, and Arbeitnow  | Fast       |
| AI Web Search       | AI-assisted structured discovery using `z-ai-web-dev-sdk`  | Moderate   |
| Career Page Scanner | Targeted scanning of company career pages                  | Batch      |
| Bulk Company Scan   | Multi-company keyword and location-based searches          | Variable   |
| Smart Mode          | Hybrid orchestration combining REST APIs and AI enrichment | Balanced   |

**Core functionality:**

- Fetch job listings from multiple sources.
- Normalize different API response structures.
- Remove duplicate job records.
- Enrich job descriptions with additional information.
- Track scanning progress.
- Store processed records in a centralized database.

### 2. Configurable Rule-Based and AI Scoring Engine

The scoring engine evaluates job descriptions against a configured technical skill profile and generates a weighted match score.

**Scoring dimensions:**

| Dimension                 | Maximum / Adjustment |
| ------------------------- | -------------------: |
| Primary skills            |                  +60 |
| Secondary skills          |                  +15 |
| MFT domain experience     |                  +10 |
| On-call operations        |                   +7 |
| Cloud platforms           |                  +10 |
| ServiceNow / ITIL         |                   +8 |
| CI/CD pipelines           |                   +4 |
| Support operations        |                   +6 |
| Dev-heavy role penalty    |                  -30 |
| Exclusion keyword penalty |                  -30 |

The scoring engine produces a normalized **0–100 match score**.

**Output includes:**

- Overall job match score.
- Matched technical skills.
- Missing skills and experience gaps.
- Positive and negative scoring signals.
- Explanation of scoring decisions.
- Actionable job recommendations.

> The scoring model applies configured weights, bonuses, and penalties before normalizing the final score to the 0–100 range.

### 3. Stateful Application Pipeline Orchestration

CareerForge provides a Kanban-based application management system.

**Application lifecycle:**

`Interested → Applied → Interview → Offer → Rejected`

**Features:**

- Drag-and-drop application stage transitions.
- Persistent application status updates.
- HR and recruiter contact management.
- Follow-up reminders.
- High, Medium, and Low priority classification.
- Application timeline tracking.
- Immutable `ActivityLog` audit trail.

### 4. Company Reference Database and Analytics

The platform includes a pre-seeded reference database containing 100+ target companies.

**Company information includes:**

- Company name and career page URL.
- Industry classification.
- Company tier and priority.
- Search keywords.
- Preferred job locations.
- Configurable scanning parameters.

**Analytics dashboard:**

Interactive visualizations powered by Recharts:

- Jobs grouped by source.
- Match score distribution.
- Application pipeline statistics.
- Skills gap analysis.
- Top target companies.
- Salary distribution and analytics.

### 5. AI-Assisted Resume Builder

The resume workspace helps tailor application documents to individual job opportunities.

**Features:**

- AI-assisted resume tailoring.
- Job-specific cover letter generation.
- Resume text parsing.
- Resume content management.
- Plain-text resume download.

---

## Architecture & Data Flow

### Ingestion and Orchestration Pipeline

The ingestion engine follows a multi-stage processing workflow.

```text
                  USER SEARCH QUERY
                         |
                         v
                 STRATEGY SELECTION
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       REST APIs      AI SEARCH      WEB SCANNER
          |              |              |
          +--------------+--------------+
                         |
                         v
                 RAW JOB RESULTS
                         |
                         v
                  DATA NORMALIZATION
                         |
                         v
                    DEDUPLICATION
                         |
                         v
                  MATCH SCORING ENGINE
                         |
                         v
                  SQLITE DATABASE
                         |
                         v
                  DASHBOARD / UI
                         |
                         v
                 APPLICATION PIPELINE
```

### Weighted Match Scoring Breakdown

```text
JOB DESCRIPTION
      |
      +-- Primary Skills Match          (60 pts max)
      |
      +-- Secondary Skills Match        (15 pts max)
      |
      +-- Bonus Signals
      |     |
      |     +-- MFT Domain              (+10 pts)
      |     +-- On-call Rotation         (+7 pts)
      |     +-- Cloud Platforms          (+10 pts)
      |     +-- ServiceNow / ITIL        (+8 pts)
      |     +-- CI/CD Pipelines          (+4 pts)
      |     +-- Support Operations       (+6 pts)
      |
      +-- Negative Signals
            |
            +-- Dev-heavy Role          (-30 pts)
            +-- Exclusion Keywords      (-30 pts)
                         |
                         v
                  SCORE NORMALIZATION
                         |
                         v
                 FINAL MATCH SCORE
                      0–100
```

---

## API Surface & Data Model

### REST API Endpoints

API routes are implemented under `src/app/api/`.

| Endpoint            | Responsibility                                                  |
| ------------------- | --------------------------------------------------------------- |
| `/api/dashboard`    | Aggregated pipeline metrics and recent activity                 |
| `/api/analytics`    | Source distribution, score histograms, and skills-gap analytics |
| `/api/jobs`         | Multi-strategy ingestion, filtering, deduplication, and scoring |
| `/api/applications` | Application stages, priorities, and follow-up management        |
| `/api/companies`    | Company reference database and scanning configuration           |
| `/api/profile`      | User profile, skill weights, and exclusion rules                |
| `/api/resume`       | Resume parsing and AI-assisted tailoring                        |
| `/api/activities`   | Activity log and audit trail                                    |

**Note:** The project currently documents 12 REST API endpoints across these API route groups.

### Relational Database Schema

Database schema is maintained in:

`prisma/schema.prisma`

The application uses seven primary relational models.

| Model         | Responsibility                                                         |
| ------------- | ---------------------------------------------------------------------- |
| `Profile`     | User skill profiles, scoring preferences, and compensation filters     |
| `Company`     | Target companies, career URLs, and scanning configuration              |
| `Job`         | Normalized job records from external APIs and scanners                 |
| `JobMatch`    | Match scores, matched skills, missing skills, and scoring explanations |
| `Application` | Application stages, recruiter contacts, priorities, and reminders      |
| `SavedSearch` | Reusable, parameterized job search configurations                      |
| `ActivityLog` | Timestamped user and system activity records                           |

---

## Tech Stack

| Layer            | Technology              |
| ---------------- | ----------------------- |
| Framework        | Next.js 16 (App Router) |
| Language         | TypeScript 5            |
| Styling          | Tailwind CSS 4          |
| UI Components    | shadcn/ui               |
| Database         | SQLite                  |
| ORM              | Prisma                  |
| State Management | Zustand                 |
| Server State     | TanStack Query          |
| Charts           | Recharts                |
| Icons            | Lucide React            |
| Animations       | Framer Motion           |
| AI Integration   | `z-ai-web-dev-sdk`      |
| Package Manager  | Bun                     |
| Version Control  | Git and GitHub          |

---

## Getting Started

Follow these steps to set up CareerForge locally.

### Prerequisites

Make sure the following tools are installed:

- [Bun](https://bun.sh/) (recommended) or Node.js 18+.
- Git.
- A code editor such as VS Code.

### 1. Clone the Repository

```bash
git clone https://github.com/alokgarg003/careerforge.git

cd careerforge
```

### 2. Install Dependencies

```bash
bun install
```

### 3. Configure Environment Variables

Create a local environment file:

```bash
cp .env.example .env
```

Configure the database connection:

```env
DATABASE_URL="file:./db/custom.db"
```

### 4. Initialize the Database

Create the database directory:

```bash
mkdir -p db
```

Push the Prisma schema to SQLite:

```bash
bun run db:push
```

### 5. Seed the Database

Populate the database with initial reference data.

```bash
bunx prisma db seed
```

The seed script initializes the application with 100+ target companies and the configured user profile.

### 6. Start the Development Server

```bash
bun run dev
```

Open the application:

[**http://localhost:3000**](http://localhost:3000)

---

## Environment Variables

| Variable       | Description                     | Example               |
| -------------- | ------------------------------- | --------------------- |
| `DATABASE_URL` | SQLite database connection path | `file:./db/custom.db` |

Additional environment variables may be required depending on the external AI and integration services configured in the project.

---

## Useful Development Commands

### Application Commands

```bash
# Start development server
bun run dev

# Run lint checks
bun run lint

# Build production application
bun run build

# Start production server
bun run start
```

### Database Commands

```bash
# Push Prisma schema changes to database
bun run db:push

# Generate Prisma Client
bun run db:generate

# Run database migrations
bun run db:migrate

# Reset database
bun run db:reset

# Seed initial data
bunx prisma db seed
```

---

## Project Structure

```text
careerforge/
│
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
│
├── src/
│   │
│   ├── app/
│   │   ├── api/
│   │   │   ├── dashboard/
│   │   │   ├── analytics/
│   │   │   ├── jobs/
│   │   │   ├── applications/
│   │   │   ├── companies/
│   │   │   ├── profile/
│   │   │   ├── resume/
│   │   │   └── activities/
│   │   │
│   │   ├── globals.css
│   │   ├── layout.tsx
│   │   └── page.tsx
│   │
│   ├── components/
│   │   ├── analytics/
│   │   ├── applications/
│   │   ├── companies/
│   │   ├── dashboard/
│   │   ├── jobs/
│   │   ├── resume/
│   │   ├── settings/
│   │   └── ui/
│   │
│   ├── hooks/
│   │
│   └── lib/
│       ├── db.ts
│       ├── match-engine.ts
│       ├── types.ts
│       └── utils.ts
│
├── .env.example
├── package.json
├── bun.lock
├── README.md
└── LICENSE
```

### Important Directories

| Directory         | Purpose                                        |
| ----------------- | ---------------------------------------------- |
| `src/app/`        | Application pages and layouts                  |
| `src/app/api/`    | Backend REST API route handlers                |
| `src/components/` | Reusable frontend components                   |
| `src/hooks/`      | Custom React hooks                             |
| `src/lib/`        | Database clients, scoring logic, and utilities |
| `prisma/`         | Database schema and seed configuration         |

---

## Contributing

Contributions, improvements, and bug reports are welcome.

Follow the standard GitHub contribution workflow.

### 1. Fork the Repository

Create your own fork of the repository.

### 2. Create a Feature Branch

```bash
git checkout -b feature/amazing-feature
```

### 3. Make Your Changes

Implement the feature or fix and test your changes locally.

### 4. Commit Your Changes

```bash
git add .

git commit -m "Add amazing feature"
```

### 5. Push Your Branch

```bash
git push origin feature/amazing-feature
```

### 6. Open a Pull Request

Create a Pull Request against the main repository and provide a clear description of your changes.

See `CONTRIBUTING.md` for additional contribution guidelines.

---

## License

This project is licensed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## Acknowledgments

CareerForge uses the following technologies and services:

- [Next.js](https://nextjs.org/) — Full-stack application framework.
- [TypeScript](https://www.typescriptlang.org/) — Static type checking.
- [shadcn/ui](https://ui.shadcn.com/) — UI component library.
- [Prisma](https://www.prisma.io/) — Database ORM.
- [Bun](https://bun.sh/) — JavaScript runtime and package manager.
- [z-ai-web-dev-sdk](https://www.npmjs.com/package/z-ai-web-dev-sdk) — AI-assisted web discovery.
- [Remotive](https://remotive.com/) — Remote job listings.
- [Jobicy](https://jobicy.com/) — Job listing data.
- [Arbeitnow](https://arbeitnow.com/) — Job listing data.

---

\<p align="center">   \*\*Built by [Alok Garg]\([https://github.com/alokgarg003)\*\*](https://github.com/alokgarg003\)**) \</p>

\<p align="center">   API Integrations · SaaS Automation · Technical Solutions Engineering \</p>
