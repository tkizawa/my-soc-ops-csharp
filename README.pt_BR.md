<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [English](README.md) | [Español](README.es.md)

# 🎱 Soc Ops

**Social Bingo para encontros presenciais** — encontre pessoas que correspondam às perguntas e consiga 5 em uma fileira!

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor](https://img.shields.io/badge/Blazor-WebAssembly-5C2D91?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/Ao%20Vivo-GitHub%20Pages-22863a?logo=github&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License: MIT](https://img.shields.io/badge/Licença-MIT-blue.svg)](LICENSE)

[🎮 **Jogar**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;•&nbsp; [📚 **Guia do Lab**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;•&nbsp; [🚀 **Usar Este Template**](https://github.com/copilot-dev-days/agent-lab-dotnet/generate)

</div>

---

## ✨ O que é Soc Ops?

Soc Ops é um aplicativo web de **Social Bingo** feito com C# e Blazor WebAssembly. Distribua para os participantes do seu próximo meetup, workshop ou evento de equipe — cada um recebe um cartão 5×5 único com perguntas divertidas para quebrar o gelo, e o primeiro a encontrar 5 pessoas em uma fileira vence!

Este repositório também é um **workshop prático** para o Modo Agente do VS Code com GitHub Copilot. Você usará ferramentas de IA agêntica para redesenhar a UI, gerar conteúdo de quiz e criar novos recursos — em cerca de uma hora.

---

## 🚀 Início Rápido

**Opção A — GitHub Codespaces (sem configuração):**

1. Clique em **Use This Template** → crie seu próprio repositório
2. Clique em **Code** → **Codespaces** → **Create codespace on main**
3. No terminal:
   ```bash
   cd SocOps && dotnet run
   ```

**Opção B — Local:**

```bash
# Pré-requisito: .NET 10 SDK (https://dotnet.microsoft.com/download/dotnet/10.0)
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO
cd SEU-REPOSITORIO/SocOps
dotnet run
```

Abra o navegador em `https://localhost:5001` e comece a jogar!

---

## 🎓 Workshop: VS Code Copilot Agent Lab

Transforme este aplicativo em algo incrível usando o Modo Agente do GitHub Copilot. ~1 hora, nível intermediário.

### Lista de Verificação

- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** ativo (Pro, Business ou Enterprise)
- [ ] Git & .NET 10 SDK instalados
- [ ] Painel de Chat aberto com Agente pronto

### Partes do Lab

| # | Parte | Tempo | O que você vai fazer |
|---|-------|-------|----------------------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Visão Geral & Lista Rápida | — | Orientação e verificação de pré-requisitos |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuração & Engenharia de Contexto | 15 min | Ensine o Copilot sobre sua base de código; execute agentes em segundo plano |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | 15 min | Redesenho completo da UI com Plan Mode e agentes na nuvem |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min | Crie um agente personalizado que gera conteúdo para os cartões de bingo |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desenvolvimento Multi-Agent | 20 min | Adicione novos modos de jogo com agentes TDD em paralelo |

> 📝 Todos os guias do lab estão disponíveis offline na pasta [`workshop/pt_BR/`](workshop/pt_BR/).

---

## 🛠️ Stack Tecnológica

| Camada | Tecnologia |
|--------|-----------|
| Linguagem | C# 13 / .NET 10 |
| Framework UI | Blazor WebAssembly |
| Estilização | Classes CSS utilitárias (inspiradas no Tailwind) |
| Hospedagem | GitHub Pages (deploy automático no push para `main`) |
| Ambiente de Dev | GitHub Codespaces / VS Code DevContainer |

---

## 📦 Build & Deploy

```bash
# Executar localmente
cd SocOps && dotnet run

# Compilar
cd SocOps && dotnet build
```

Cada push para `main` faz deploy automaticamente no GitHub Pages via workflow do Actions incluído.

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Leia o [CONTRIBUTING.md](CONTRIBUTING.md) e siga o [Código de Conduta](CODE_OF_CONDUCT.md).

---

<div align="center">

Feito com ❤️ para comunidades de desenvolvedores &nbsp;•&nbsp; Desenvolvido com [GitHub Copilot](https://github.com/features/copilot)

</div>
