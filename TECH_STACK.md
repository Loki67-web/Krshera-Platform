# KRSHERA Technical Stack

## Locked stack for this repository

| Layer | Choice | Purpose |
|---|---|---|
| Framework | Next.js 14 App Router | Full-stack web application |
| Language | TypeScript | Type safety |
| UI | React 19 | Interactive UI |
| Styling | Tailwind CSS 3 | Responsive styling |
| UI primitives | Radix UI / shadcn-style components | Accessible components |
| Icons | Lucide React | Consistent iconography |
| Animation | Framer Motion | UI motion |
| Charts | Recharts | Analytics visualizations |
| Validation | Zod | API input validation |
| Backend | Next.js Route Handlers | Lightweight API layer |
| Deployment | Vercel | Next.js hosting and previews |
| Source control | Git + GitHub | Version control and collaboration |

## Planned production additions
- Database: PostgreSQL.
- ORM: Prisma.
- Authentication: a dedicated provider with secure sessions/OTP; do not implement Aadhaar authentication as a demo shortcut.
- AI: a server-side AI provider integration with secrets stored only in deployment environment variables.
- Storage: object storage for farm/livestock images.
- Observability: structured logs and error monitoring.

## Architecture
The preferred architecture is a **modular Next.js monolith first**, not premature microservices. The source documentation suggests modular development/microservices for scale, but the current MVP is too small to justify the operational cost of multiple services. Split services only when there is a measured need.

```text
Browser
  │
  ├── Next.js App Router pages
  │      ├── UI components
  │      └── client-side interactions
  │
  └── Next.js Route Handlers
          ├── validation (Zod)
          ├── domain services
          └── future database / AI / external APIs

Future: PostgreSQL + Prisma, secure auth, AI provider, weather/IoT services
```

## Environment policy
- `.env.local` is local-only and ignored by Git.
- `.env.example` documents variable names without secrets.
- Never commit API keys, passwords, tokens, private certificates, or user data.

## Quality gates
Before pushing: `npm run typecheck`, `npm run lint`, `npm run build`.
