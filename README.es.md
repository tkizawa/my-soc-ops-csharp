<!-- l10n-sync: source-file="README.md" -->
<div align="center">

🌐 [English](README.md) | [Português (BR)](README.pt_BR.md)

# 🎱 Soc Ops

**Social Bingo para encuentros presenciales** — ¡encuentra personas que coincidan con las preguntas y consigue 5 en fila!

[![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/download/dotnet/10.0)
[![Blazor](https://img.shields.io/badge/Blazor-WebAssembly-5C2D91?logo=blazor&logoColor=white)](https://dotnet.microsoft.com/apps/aspnet/web-apps/blazor)
[![GitHub Pages](https://img.shields.io/badge/En%20Vivo-GitHub%20Pages-22863a?logo=github&logoColor=white)](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/)
[![License: MIT](https://img.shields.io/badge/Licencia-MIT-blue.svg)](LICENSE)

[🎮 **Jugar**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/) &nbsp;•&nbsp; [📚 **Guía del Lab**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/) &nbsp;•&nbsp; [🚀 **Usar Esta Plantilla**](https://github.com/copilot-dev-days/agent-lab-dotnet/generate)

</div>

---

## ✨ ¿Qué es Soc Ops?

Soc Ops es una aplicación web de **Social Bingo** construida con C# y Blazor WebAssembly. ¡Distribúyela a los asistentes de tu próximo meetup, taller o evento de equipo — cada uno recibe una tarjeta única 5×5 con preguntas divertidas para romper el hielo, y el primero en encontrar 5 personas en fila gana!

Este repositorio también es un **taller práctico** para el Modo Agente de VS Code con GitHub Copilot. Usarás herramientas de IA agéntica para rediseñar la UI, generar contenido de quiz y crear nuevas funciones — todo en aproximadamente una hora.

---

## 🚀 Inicio Rápido

**Opción A — GitHub Codespaces (sin configuración):**

1. Haz clic en **Use This Template** → crea tu propio repositorio
2. Haz clic en **Code** → **Codespaces** → **Create codespace on main**
3. En la terminal:
   ```bash
   cd SocOps && dotnet run
   ```

**Opción B — Local:**

```bash
# Requisito: .NET 10 SDK (https://dotnet.microsoft.com/download/dotnet/10.0)
git clone https://github.com/TU-USUARIO/TU-REPOSITORIO
cd TU-REPOSITORIO/SocOps
dotnet run
```

¡Abre el navegador en `https://localhost:5001` y comienza a jugar!

---

## 🎓 Taller: VS Code Copilot Agent Lab

Transforma esta app en algo increíble usando el Modo Agente de GitHub Copilot. ~1 hora, nivel intermedio.

### Lista de Verificación

- [ ] VS Code **v1.107+**
- [ ] **GitHub Copilot** activo (Pro, Business o Enterprise)
- [ ] Git & .NET 10 SDK instalados
- [ ] Panel de Chat abierto con Agente listo

### Partes del Lab

| # | Parte | Tiempo | Qué harás |
|---|-------|--------|-----------|
| [**00**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=00-overview) | Descripción General & Lista Rápida | — | Orientación y verificación de requisitos previos |
| [**01**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=01-setup) | Configuración & Ingeniería de Contexto | 15 min | Enseña a Copilot tu base de código; ejecuta agentes en segundo plano |
| [**02**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=02-design) | Frontend Design-First | 15 min | Rediseño completo de la UI con Plan Mode y agentes en la nube |
| [**03**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=03-quiz-master) | Quiz Master Personalizado | 10 min | Crea un agente personalizado que genera contenido para las tarjetas de bingo |
| [**04**](https://dotnet-presentations.github.io/vscode-github-copilot-agent-lab/docs/step.html?step=04-multi-agent) | Desarrollo Multi-Agent | 20 min | Agrega nuevos modos de juego con agentes TDD en paralelo |

> 📝 Todas las guías del lab están disponibles sin conexión en la carpeta [`workshop/es/`](workshop/es/).

---

## 🛠️ Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Lenguaje | C# 13 / .NET 10 |
| Framework UI | Blazor WebAssembly |
| Estilos | Clases CSS utilitarias (inspiradas en Tailwind) |
| Alojamiento | GitHub Pages (deploy automático en push a `main`) |
| Entorno Dev | GitHub Codespaces / VS Code DevContainer |

---

## 📦 Build & Deploy

```bash
# Ejecutar localmente
cd SocOps && dotnet run

# Compilar
cd SocOps && dotnet build
```

Cada push a `main` despliega automáticamente en GitHub Pages mediante el flujo de trabajo de Actions incluido.

---

## 🤝 Contribuir

¡Las contribuciones son bienvenidas! Lee el [CONTRIBUTING.md](CONTRIBUTING.md) y sigue el [Código de Conducta](CODE_OF_CONDUCT.md).

---

<div align="center">

Hecho con ❤️ para comunidades de desarrolladores &nbsp;•&nbsp; Creado con [GitHub Copilot](https://github.com/features/copilot)

</div>
