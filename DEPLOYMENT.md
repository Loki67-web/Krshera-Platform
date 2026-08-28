# KRSHERA Beginner Deployment Guide

This guide assumes you are using Windows 10/11 and are new to Git/GitHub.

## Step 0 — Understand the 5 Git words

- **Repository (repo):** the GitHub project space.
- **Clone:** download a repo to your computer.
- **Commit:** save a snapshot of your changes.
- **Push:** upload your commits to GitHub.
- **Pull request (PR):** ask to merge a branch into another branch.

## Step 1 — Put the project in a normal folder

Extract the prepared KRSHERA project into a folder such as:

```text
C:\Projects\krshera-platform
```

Do not upload the original ZIP as the application. GitHub should contain the project files and folders.

## Step 2 — Install Node.js

Install Node.js LTS. Then open PowerShell:

```powershell
node -v
npm -v
```

## Step 3 — Install dependencies

From the project folder:

```powershell
cd C:\Projects\krshera-platform
npm install
```

This should also create `package-lock.json`. **Commit that generated lockfile** so future installs are reproducible.

## Step 4 — Run quality checks

```powershell
npm run typecheck
npm run lint
npm run build
```

If all three pass, run:

```powershell
npm run dev
```

Open:

```text
http://localhost:3000
```

Also test:

```text
http://localhost:3000/api/health
```

## Step 5 — Create the GitHub repository

On GitHub, create a new empty repository named something like:

```text
krshera-platform
```

Do **not** add another README, `.gitignore`, or license during creation because this prepared project already contains its own files.

## Step 6 — Connect the local project to GitHub

In PowerShell, inside the project folder:

```powershell
git remote -v
git remote add origin https://github.com/YOUR_USERNAME/krshera-platform.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

If you already added a remote and Git says `origin already exists`, use:

```powershell
git remote set-url origin https://github.com/YOUR_USERNAME/krshera-platform.git
git push -u origin main
```

## Step 7 — Check GitHub

Refresh the GitHub repository. You should see:

```text
app/
components/
public/
.github/
PRD.md
DESIGN.md
TECH_STACK.md
README.md
package.json
```

## Step 8 — Deploy to Vercel

1. Open Vercel and sign in with GitHub.
2. Choose **Add New Project**.
3. Import `krshera-platform`.
4. Let Vercel detect Next.js.
5. Keep the root directory as the repository root.
6. Deploy.
7. Copy the generated `https://....vercel.app` URL.

That is the public hosted link you can put on your resume/portfolio.

## Step 9 — Install CodeRabbit

After the GitHub repository exists:

1. Install CodeRabbit for your GitHub account/organization.
2. Give it access to the KRSHERA repository.
3. Keep `.coderabbit.yaml` in the repository root.
4. Open a pull request for future changes.
5. Let CodeRabbit review the PR.
6. Fix important findings before merging.

The prepared configuration enables automatic reviews for non-draft PRs and a high-level summary.

## Step 10 — Your normal development cycle

For every new feature:

```powershell
git checkout -b feature/my-change
# edit code
npm run typecheck
npm run lint
npm run build
git add .
git commit -m "feat: describe my change"
git push -u origin feature/my-change
```

Then open a pull request on GitHub, review CI + CodeRabbit, and merge into `main` only when the checks are good.

## Important beginner rules

1. Never commit `.env.local` or API keys.
2. Never put passwords in README files.
3. Do not directly edit `main` for every feature once you start collaborating.
4. Test locally before pushing.
5. Treat AI-generated code as code that still needs testing.
6. Do not claim the current demo has real AI, IoT, payments, Aadhaar authentication, or production financial services. Those are future integrations in the supplied project documentation.
