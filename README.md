# KRSHERA — AI-Powered Farming Platform 🌱

> Empowering farmers through AI, digital agriculture, marketplace tools, and smarter farm management.

[![CI](https://github.com/your-username/krshera-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/your-username/krshera-platform/actions/workflows/ci.yml)

## About

KRSHERA is a Next.js-based agricultural platform concept for Indian farmers. The supplied project documentation describes a one-stop platform covering crop suggestions, land analysis, equipment marketplace, supply-chain connections, bioenergy, community support, financial tools, AI assistance, and future IoT/livestock capabilities.

**Important:** this repository is an MVP/demo. The original project documentation says the existing version was created with V0 and mock data, with full-stack development and advanced AI/IoT integration planned for future work. Do not present demo recommendations, financial calculations, or simulated marketplace actions as production services.

## ✨ What is included now

- Farmer dashboard with weather/crop/financial overview UI
- AI insights and crop suggestion workflow
- Marketplace UI
- Supply-chain UI
- Bioenergy calculator/workflow
- Financial support calculators
- Community discussions with local client-side demo state
- Multilingual UI foundations
- Browser voice-assistant foundation
- Dark/light theme
- Responsive mobile navigation
- Next.js API health endpoint
- Validated demo crop-recommendation API
- Beginner-friendly documentation and CI setup

## 🧱 Tech stack

- Next.js 14 + App Router
- React 19 + TypeScript
- Tailwind CSS
- Radix UI / shadcn-style components
- Lucide React
- Framer Motion
- Recharts
- Zod
- Next.js Route Handlers
- Vercel for deployment

See [`TECH_STACK.md`](./TECH_STACK.md) for the locked architecture and future production stack.

## 📁 Project structure

```text
krshera-platform/
├── app/                    # Pages, layouts, and API routes
│   ├── api/                # Backend Route Handlers
│   ├── ai-assistant/
│   ├── ai-insights/
│   ├── marketplace/
│   ├── community/
│   └── ...
├── components/             # Reusable UI and feature components
├── hooks/                  # React hooks
├── lib/                    # Shared utilities
├── public/                 # Images and static assets
├── .github/                # CI and GitHub templates
├── PRD.md                  # Product requirements
├── DESIGN.md               # Design system and UX direction
├── TECH_STACK.md           # Locked technical decisions
└── README.md
```

## 🚀 Run locally (Windows beginner guide)

### 1. Install Node.js

Install an LTS version of Node.js, then open **PowerShell** or **Command Prompt** and check:

```bash
node -v
npm -v
```

### 2. Open the project folder

```bash
cd path\to\krshera-platform
```

### 3. Install dependencies

```bash
npm install
```

### 4. Check the code

```bash
npm run typecheck
npm run lint
```

### 5. Start the website

```bash
npm run dev
```

Then open **http://localhost:3000** in your browser.

### 6. Test the backend endpoint

Open **http://localhost:3000/api/health**. You should see a JSON response containing `status: "ok"`.

## 🏗️ Production build

```bash
npm run build
npm start
```

If `npm run build` succeeds, the app is ready to be deployed to a Next.js host.

## 🔐 Environment variables

The current demo does not require external API keys. When real services are added:

1. Copy `.env.example` to `.env.local`.
2. Add secrets only to `.env.local` locally or to the deployment platform.
3. Never commit `.env.local`.

## 🌐 Deploy to Vercel

Recommended deployment for this Next.js project: Vercel. Vercel is built for Next.js and supports Git-connected deployments and preview deployments.

### Beginner method

1. Push this repository to GitHub.
2. Sign in to Vercel.
3. Choose **Add New Project**.
4. Import your GitHub repository.
5. Leave the detected Next.js settings as default.
6. Click **Deploy**.
7. Vercel will give you a public `*.vercel.app` URL.

After that, every push to the connected branch can trigger a new deployment/preview.

## 🐙 Push this project to GitHub

If you already created an empty GitHub repository, run these commands from the project folder:

```bash
git init
git add .
git commit -m "feat: prepare KRSHERA full-stack MVP"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

Replace `YOUR_USERNAME/YOUR_REPOSITORY` with your real GitHub repository.

**Do not run `git add .` if you have placed passwords, API keys, `.env.local`, or private files inside the folder.**

## 🤖 Code review

The repository includes a starter `.coderabbit.yaml`. Install/enable CodeRabbit on the GitHub repository, then use pull requests for changes instead of directly changing production. Review CI and CodeRabbit comments before merging.

## 🧪 Quality checklist

```bash
npm run typecheck
npm run lint
npm run build
```

Then manually test:

- `/`
- `/marketplace`
- `/ai-insights`
- `/crop-suggestion`
- `/financial-support`
- `/bioenergy`
- `/community`
- `/ai-assistant`
- `/login`
- `/signup`
- `/api/health`

## 🗺️ Roadmap

### Phase 1 — MVP cleanup
- [x] Repair broken/truncated community page
- [x] Add missing UI routes
- [x] Add API route foundation
- [x] Add PRD/design/tech-stack documents
- [x] Add CI and contribution templates

### Phase 2 — Real backend
- [ ] PostgreSQL + Prisma
- [ ] Secure authentication
- [ ] Persist farmers, farms, crops, listings, posts, and recommendations
- [ ] Server-side AI integration
- [ ] Weather API integration

### Phase 3 — Agriculture integrations
- [ ] IoT sensor ingestion
- [ ] Smart irrigation controls
- [ ] Satellite/land analysis
- [ ] Livestock image analysis
- [ ] Verified marketplace, logistics, and payments

## 📚 Project documents

- [`PRD.md`](./PRD.md) — what the product should do
- [`DESIGN.md`](./DESIGN.md) — visual/UX direction
- [`TECH_STACK.md`](./TECH_STACK.md) — technology decisions
- [`CONTRIBUTING.md`](./CONTRIBUTING.md) — development workflow
- [`KRSHERA DOCUMENTATION.pdf`](./KRSHERA%20DOCUMENTATION.pdf) — original project documentation (keep a copy locally; add it to GitHub only if you have permission to publish it)

## 👥 Project attribution

The supplied project documentation identifies **T. Sai Venkata Midhilesh** as ideator/developer and **M. Lokesh Reddy** as researcher, and records the project start date as **19/03/2025**. Keep attribution consistent with the source documentation when publishing the project.

## 📄 License

No license was supplied in the source archive. Add a license only after the project owners decide how the code may be reused.
