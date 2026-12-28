# CareerForge

> A job-search workspace for finding relevant roles, understanding fit, and managing applications.

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)
![License](https://img.shields.io/badge/License-MIT-2E7D32)

CareerForge is a full-stack web application for technical job discovery and application tracking. It combines multi-source search, configurable skill-based scoring, company research, application workflows, analytics, and resume tools in one workspace.

The match score is a configurable heuristic to help prioritize review. It is not a hiring decision or a guarantee that a role is suitable. Check the original job posting for current details.

## Contents

- [What it does](#what-it-does)
- [Search and data flow](#search-and-data-flow)
- [API routes](#api-routes)
- [Data model](#data-model)
- [Technology](#technology)
- [Getting started](#getting-started)
- [Useful commands](#useful-commands)
- [Project structure](#project-structure)
- [Contributing](#contributing)
- [License](#license)

## What it does

### Multi-source job discovery

The search workflow supports five strategies:

| Strategy | Purpose |
| --- | --- |
| Free job APIs | Query the Remotive, Jobicy, and Arbeitnow APIs |
| AI web search | Discover listings through the configured web-search integration |
| Career-page search | Read a selected company's career page and look for roles |
| Company bulk search | Search several selected companies using configured skills and keywords |
| Smart search | Try free job APIs, then use AI web search to expand the results |

Results are mapped into the app's job structure, deduplicated, and saved to the local database for review.

### Configurable job scoring

The scoring engine compares job text with a profile's primary skills, secondary skills, and exclusion signals. It can also apply domain and work-pattern bonuses or penalties, including signals for managed file transfer, on-call work, cloud platforms, IT service management, and support work.

Scores are clamped to a 0-100 range and include matching skills, missing skills, and reasons behind positive or negative signals. Treat the score as a prioritization aid and review the original description yourself.

### Application workflow

Track opportunities through a Kanban-style pipeline:

    Interested -> Applied -> Interview -> Offer -> Rejected

The application workspace supports stage changes, priorities, recruiter or HR contacts, follow-up reminders, and activity history.

### Company research and analytics

CareerForge keeps company reference information such as career-page URLs, industry, locations, search keywords, and scan settings. Its dashboard and analytics views summarize job sources, score distribution, application progress, skill gaps, target companies, and salary data where available.

### Resume workspace

The resume area supports parsing resume text, tailoring content for a selected role, and preparing job-specific resume or cover-letter material. Review generated content before using it.

## Search and data flow

    Search request
        |
        v
    Select a search strategy
        |
        +--> Job APIs
        +--> AI web search
        +--> Company career pages
        +--> Bulk company search
        |
        v
    Normalize and deduplicate results
        |
        v
    Apply profile-based scoring
        |
        v
    Save records in SQLite
        |
        +--> Review jobs and analytics
        +--> Track applications
        +--> Work with resume content

Some discovery strategies depend on upstream APIs or the configured AI integration. Availability and source data can change.

## API routes

The repository currently contains 14 route-handler files under src/app/api. They are grouped by resource:

| Area | Routes |
| --- | --- |
| Dashboard and analytics | /api/dashboard, /api/analytics |
| Jobs | /api/jobs, /api/jobs/[id], /api/jobs/search, /api/jobs/[id]/match |
| Applications | /api/applications, /api/applications/[id] |
| Companies | /api/companies, /api/companies/[id] |
| Profile | /api/profile |
| Resume | /api/resume/parse, /api/resume/tailor |
| Activity | /api/activities |

See the corresponding files in src/app/api for supported methods and request fields.

## Data model

The Prisma schema defines these primary models:

| Model | Purpose |
| --- | --- |
| Profile | Skills, preferences, and job-search settings |
| Company | Company reference details and scan configuration |
| Job | Normalized job records |
| JobMatch | Scores, matching skills, gaps, and explanations |
| Application | Application stage, priority, and follow-up information |
| SavedSearch | Reusable search settings |
| ActivityLog | Application and system activity records |

Schema: prisma/schema.prisma  
Seed data: prisma/seed.ts

## Technology

| Layer | Technology |
| --- | --- |
| Web framework | Next.js 16 App Router |
| Language and UI runtime | TypeScript 5, React 19 |
| Styling and components | Tailwind CSS 4, Radix UI primitives |
| Database and ORM | SQLite, Prisma 6 |
| Client state | Zustand |
| Server state | TanStack Query |
| Charts | Recharts |
| Motion and icons | Framer Motion, Lucide React |
| AI integration | z-ai-web-dev-sdk |
| Package manager | Bun |

## Getting started

### Requirements

- Git
- Bun

### 1. Clone the repository

    git clone https://github.com/alokgarg003/careerforge.git
    cd careerforge

### 2. Install dependencies

    bun install

### 3. Configure the local database

Copy .env.example to .env and make sure the local db directory exists.

PowerShell:

    Copy-Item .env.example .env
    New-Item -ItemType Directory -Force db

macOS or Linux:

    cp .env.example .env
    mkdir -p db

The example configuration uses SQLite:

    DATABASE_URL="file:./db/custom.db"

Keep local credentials and personal data out of commits.

### 4. Generate the Prisma client and prepare the database

    bun run db:generate
    bun run db:push
    bunx prisma db seed

### 5. Start the development server

    bun run dev

Open http://localhost:3000.

## Useful commands

| Command | Purpose |
| --- | --- |
| bun run dev | Start the development server |
| bun run lint | Run ESLint |
| bun run build | Build the application |
| bun run start | Start the built application |
| bun run db:generate | Generate Prisma Client |
| bun run db:push | Apply the current Prisma schema to the local database |
| bun run db:migrate | Create and apply a development migration |
| bunx prisma db seed | Load the configured seed data |
| bun run db:reset | Reset the local database; this removes its existing data |

There is no test script currently defined in package.json.

## Project structure

    careerforge/
    ├── prisma/
    │   ├── schema.prisma
    │   └── seed.ts
    ├── public/
    ├── src/
    │   ├── app/
    │   │   ├── api/
    │   │   ├── globals.css
    │   │   ├── layout.tsx
    │   │   └── page.tsx
    │   ├── components/
    │   │   ├── analytics/
    │   │   ├── applications/
    │   │   ├── companies/
    │   │   ├── dashboard/
    │   │   ├── jobs/
    │   │   ├── resume/
    │   │   ├── settings/
    │   │   └── ui/
    │   ├── hooks/
    │   └── lib/
    ├── .env.example
    ├── package.json
    ├── bun.lock
    └── LICENSE

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for development and contribution guidance. For a change, describe what it does, include relevant verification, and open a pull request against main.

## License

CareerForge is licensed under the MIT License. See [LICENSE](LICENSE).
