# Anthropic Claude Code — AI Workflow Pipeline

A **100% free** AI-powered development pipeline that automates code review, issue implementation, testing, and documentation using Google Gemini.

## What This Does

| Workflow | Trigger | Description |
|----------|---------|-------------|
| **AI Code Review** | PR opened | Automatically reviews PRs for quality, security, and performance |
| **AI Issue Implementation** | Issue labeled `ai-implement` | Reads the issue and generates an implementation plan |
| **AI Testing & QA** | PR opened | Generates test suggestions for changed files |
| **AI Documentation** | Push to main | Auto-generates documentation for changed code |

## Setup (Free — No Credit Card)

### Step 1: Get your free Gemini API key

1. Go to **[aistudio.google.com/apikey](https://aistudio.google.com/apikey)**
2. Sign in with your Google account
3. Click **Create API Key**
4. Copy the key

### Step 2: Add it to GitHub

1. Go to your repo → **Settings** → **Secrets and variables** → **Actions**
2. Click **New repository secret**
3. Name: `GEMINI_API_KEY`
4. Paste your key → **Add secret**

### Step 3: Done

Open a PR or label an issue with `ai-implement` — Gemini handles the rest.