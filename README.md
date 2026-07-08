# SuperPower-2.0

A unified repository combining multiple AI-powered projects and tools.

## Overview

SuperPower-2.0 is a comprehensive collection of AI-driven applications, agents, and workflows powered by Google Gemini and Anthropic Claude. This repository merges six individual projects into a single, organized structure.

## Included Projects

### 🤖 Anthropic-claude-code/
**AI Workflow Pipeline for Code Quality**

An automated CI/CD pipeline using Google Gemini 2.0 Flash for:
- Automated code reviews
- AI-assisted issue implementation
- Test generation
- Documentation auto-generation

📖 [Read more](./Anthropic-claude-code/README.md)

---

### 🏃 full-skilled-agent/
**Comprehensive Skills Inventory**

Detailed catalog of AI agent capabilities:
- Agent coordination
- Code analysis and review
- Development workflows
- Security auditing

📖 [Read more](./full-skilled-agent/README.md)

---

### 📌 Pinterest-Automated/
**AI Studio Web Application**

React + Vite application for automating Pinterest tasks:
- Frontend: React 19, Tailwind CSS
- Backend: Express.js
- AI: Google Gemini API

📖 [Read more](./Pinterest-Automated/README.md)

---

### 📊 MARKET-BRAIN-BY-DEEP-SEEK/
**Market Analytics AI Application**

Market analysis application powered by Google Gemini.

📖 [Read more](./MARKET-BRAIN-BY-DEEP-SEEK/README.md)

---

### ✨ GEMINI/
**Gemini AI Resources**

Google Gemini API resources and integrations.

📖 [Read more](./GEMINI/README.md)

---

### 🎭 Claude/
**Claude AI Resources**

Anthropic Claude AI resources and integrations.

📖 [Read more](./Claude/README.md)

---

## Quick Start

### Anthropic-claude-code
```bash
cd Anthropic-claude-code
# Get free Gemini API key from: https://aistudio.google.com/apikey
# Add it to GitHub repo secrets as GEMINI_API_KEY
cd agents
bun install
export GEMINI_API_KEY="your-key-here"
bun run pipeline
```

### Pinterest-Automated
```bash
cd Pinterest-Automated
npm install
npm run dev
# Set GEMINI_API_KEY in .env.local
```

## Project Structure

```
SuperPower-2.0/
├── Anthropic-claude-code/          # AI workflow pipeline
│   ├── README.md
│   ├── CLAUDE.md
│   ├── .env.intraday.sample
│   └── .gitignore
├── full-skilled-agent/             # Skills inventory
│   ├── README.md
│   └── skills-inventory.csv
├── Pinterest-Automated/            # Web application
│   ├── README.md
│   └── package.json
├── MARKET-BRAIN-BY-DEEP-SEEK/      # Analytics app
│   └── README.md
├── GEMINI/                         # Gemini resources
│   └── README.md
├── Claude/                         # Claude resources
│   └── README.md
└── README.md                       # This file
```

## Technology Stack

| Component | Technology |
|-----------|------------|
| **AI Models** | Google Gemini 2.0 Flash, Anthropic Claude |
| **Backend** | Bun, Node.js, Express |
| **Frontend** | React 19, Vite, TypeScript, Tailwind CSS |
| **CI/CD** | GitHub Actions |
| **Runtime** | Bun, Node.js |

## Features

✅ **Automated Code Review** - AI-powered PR analysis  
✅ **Issue Implementation** - Automatic feature implementation  
✅ **Test Generation** - Auto-generate test suggestions  
✅ **Documentation** - Auto-generate project documentation  
✅ **Skill Inventory** - Comprehensive agent capabilities  
✅ **Web Applications** - React-based AI Studio apps  
✅ **Free AI** - Uses free tier Google Gemini API  

## Getting Started

1. Choose a project from the list above
2. Navigate to the project directory
3. Read the project-specific README.md
4. Install dependencies and follow setup instructions
5. Get API keys (Gemini, Claude, etc.) as needed
6. Run the project locally

## API Keys & Credentials

### Google Gemini (Free)
- Get your free API key: https://aistudio.google.com/apikey
- No credit card required
- Rate limits: 15 requests/minute, 1,500 requests/day

### Anthropic Claude
- Get API access at: https://console.anthropic.com
- For local development with Claude Code

## Contributing

1. Create a feature branch from main
2. Make your changes in the appropriate project directory
3. Test thoroughly
4. Submit a pull request

## License

Each project maintains its own license. Refer to individual projects for details.

## Support

For issues or questions:
1. Check the relevant project's README.md
2. Refer to API documentation for Gemini and Claude

---

**Last Updated**: 2026-07-08  
**Total Projects**: 6  
**Merge Status**: ✅ Complete