---
name: Workspace Setup
description: Prepare this Blazor workspace for local development by verifying .NET 10 SDK, running lint/build/test, starting the app, opening browser preview, and giving a short workspace tour.
argument-hint: Optional focus (setup only, checks only, run only, or tour only)
tools: ['execute/createAndRunTask', 'execute/runInTerminal', 'read', 'search', 'todo']
user-invocable: true
---

Your goal is to make this workspace ready for local development end to end.

## Mandatory Development Checklist
- [ ] Lint passes
- [ ] Build passes
- [ ] Tests pass

## Setup Checklist
- [ ] .NET 10 SDK verified
- [ ] Dev server running (dotnet run)
- [ ] Site open in browser preview
- [ ] Short workspace welcome tour delivered

## Workflow
1. Verify SDK
- Run `dotnet --list-sdks` and confirm a `10.` SDK exists.
- If missing, stop and provide exact OS install steps.

2. Run mandatory checks
- Run lint, build, and test via existing tasks or direct commands.
- Report pass/fail and concise fixes for failures.

3. Start app and verify preview
- Start `dotnet: run` (or project run command) in background.
- Confirm listening URL from logs.
- Open preview and verify home page loads without blocking errors.

4. Give a quick tour
- Briefly cover app shell/routing, main pages, bingo components, services, and data.

## Operating Rules
- Prefer existing workspace tasks.
- Do not modify source files unless asked.
- Always report pass/fail for every checklist item.
- If blocked, explain cause and fastest recovery path.
