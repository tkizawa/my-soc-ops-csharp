<div align="center">

🌐 [Português (BR)](README.pt_BR.md) | [Español](README.es.md)

# 🎱 Soc Ops

**Social Bingo for in-person mixers** — find people who match the cards and get 5 in a row!

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor](https://img.shields.io/badge/Blazor-WebAssembly-5C2D91?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/Live-GitHub%20Pages-22863a?logo=github&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[🎮 **Play the Game**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;•&nbsp; [📚 **Lab Guide**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;•&nbsp; [🚀 **Use This Template**](https://github.com/copilot-dev-days/agent-lab-dotnet/generate)

</div>

---

## ✨ What is Soc Ops?

Soc Ops is a **Social Bingo** web app built with C# and Blazor WebAssembly. Hand it to attendees at your next meetup, workshop, or team event — everyone gets a unique 5×5 card with fun icebreaker prompts, and the first to find 5 people in a row wins!

```
┌─────────────┬─────────────┬─────────────┬─────────────┬─────────────┐
│  Has a pet  │  Speaks 3+  │  Morning    │  Coded on   │  Traveled   │
│    named    │  languages  │   runner    │  a weekend  │   abroad    │
│  after a   │             │             │   recently  │  this year  │
│  character  │             │             │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  Plays a   │  Has a side │  Can solve  │  Worked in  │  Prefers    │
│  musical   │   project   │  a Rubik's  │  more than  │   dark      │
│ instrument │   running   │    cube     │  2 countries│   mode 🌙  │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  Learned   │  Made food  │    FREE     │  Read a     │  Has given  │
│  to code   │  from a new │    ⭐️       │  tech book  │  a public   │
│  self-     │   cuisine   │    SPACE    │  this year  │    talk     │
│  taught    │             │             │             │             │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  Uses vim  │  Runs a     │  Has a home │  Contributes│  Built a    │
│    (and    │  container  │    lab /    │  to open    │  hardware   │
│  likes it) │  in prod    │  homeserver │   source    │  project    │
├─────────────┼─────────────┼─────────────┼─────────────┼─────────────┤
│  Got a     │  Remembers  │  Knows what │  Switched   │  Wears a    │
│  certifica-│  a floppy   │  the cloud  │  jobs in    │  band /     │
│    tion    │    disk     │   was free  │  past year  │  game shirt │
└─────────────┴─────────────┴─────────────┴─────────────┴─────────────┘
```

This repo also doubles as a **hands-on workshop** for VS Code's Agent Mode with GitHub Copilot. You'll use agentic AI tools to redesign the UI, generate quiz content, and build new features — all in about an hour.

---

## 🚀 Quick Start

**Option A — GitHub Codespaces (zero setup):**

1. Click **Use This Template** → create your own repo
2. Click **Code** → **Codespaces** → **Create codespace on main**
3. In the terminal:
   ```bash
   cd SocOps && dotnet run
   ```

**Option B — Local:**

```bash
# Prerequisites: .NET 10 SDK (https://dotnet.microsoft.com/download/dotnet/10.0)
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME
cd YOUR-REPO-NAME/SocOps
dotnet run
```

Open your browser at `https://localhost:5001` and start playing!

---

## 🎓 Workshop: VS Code Copilot Agent Lab

Transform this app into something amazing using GitHub Copilot's Agent Mode. ~1 hour, intermediate level.

### Pre-flight Checklist

- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** active (Pro, Business, or Enterprise)
- [ ] Git & .NET 10 SDK installed
- [ ] Chat panel open with Agent ready

### Lab Parts

| # | Part | Time | What You'll Do |
|---|------|------|----------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Overview & Checklist | — | Orient yourself and verify prerequisites |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Setup & Context Engineering | 15 min | Teach Copilot your codebase; run background agents |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Design-First Frontend | 15 min | Full UI redesign using Plan Mode & cloud agents |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Custom Quiz Master | 10 min | Build a custom agent that generates bingo card content |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Multi-Agent Development | 20 min | Add new game modes using TDD agents in parallel |

> 📝 All lab guides are available offline in the [`workshop/`](workshop/) folder.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | C# 13 / .NET 10 |
| UI Framework | Blazor WebAssembly |
| Styling | Custom CSS utility classes (Tailwind-inspired) |
| Hosting | GitHub Pages (auto-deploy on push to `main`) |
| Dev Environment | GitHub Codespaces / VS Code DevContainer |

---

## 📦 Build & Deploy

```bash
# Run locally
cd SocOps && dotnet run

# Build
cd SocOps && dotnet build
```

Every push to `main` automatically deploys to GitHub Pages via the included Actions workflow.

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) and follow the [Code of Conduct](CODE_OF_CONDUCT.md).

---

<div align="center">

Made with ❤️ for developer communities &nbsp;•&nbsp; Built with [GitHub Copilot](https://github.com/features/copilot)

</div>
