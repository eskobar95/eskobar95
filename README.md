<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:1f6feb&height=120&section=header&text=Nicklas%20Eskou&fontSize=44&fontColor=ffffff&desc=Loops%2C%20hooks%20and%20review%20gates%20for%20coding%20agents&descSize=16&descAlignY=75&fontAlignY=38" alt="Nicklas Eskou: loops, hooks and review gates for coding agents" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nicklaseskou/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://eskobar.dev"><img src="https://img.shields.io/badge/eskobar.dev-222222?style=flat-square&logo=googlechrome&logoColor=white" alt="Website: eskobar.dev" /></a>
  <img src="https://img.shields.io/badge/Lisbon-555555?style=flat-square&logo=googlemaps&logoColor=white" alt="Based in Lisbon" />
</p>

I build the loops around coding agents: the hooks, skills, checks and review steps that decide when agent work is allowed to move on. Most of it runs on my own projects, from a Linux VPS, with Claude Code, Codex and T3 Code doing the building.

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-111111?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/T3_Code-111111?style=flat-square" alt="T3 Code" />
  <img src="https://img.shields.io/badge/Cursor-111111?style=flat-square" alt="Cursor" />
  <br />
  <img src="https://skillicons.dev/icons?i=ts,py,postgres,redis,docker,linux,nextjs,githubactions&perline=8" alt="TypeScript, Python, PostgreSQL, Redis, Docker, Linux, Next.js, GitHub Actions" />
</p>

## How my agent loop works

- Claude builds, a second model (Grok) reviews against written criteria, and tests have to pass before a task moves to the next stage.
- Anything touching database changes, payments or legal text stops and waits for me. Everything else runs unattended.
- When something slips through, I read the logs and fix the skill or hook that let it through, so the same miss can't happen twice.

## Three things that went wrong, and what I changed

**Two agents, one ticket ID.** Two agents running in parallel created the same ticket ID. A required check caught it, the dependent PR was stopped before it reached main, and a third agent renumbered the ticket. The check stays in place for every run.

**A guard that failed open.** My hook for destructive git commands started as a blocklist. A blocklist only stops the commands you thought of, so I rewrote it as an allowlist that fails closed: if a command isn't on the list, it doesn't run.

**An agent merging as me.** A cloud agent merged a PR using my own admin login. I gave the agents their own identities instead (one GitHub App that builds, a separate one that approves), banned my login from agent use and removed the admin bypass on branch protection.

## Repos worth a look

- [football-shirt-collector](https://github.com/eskobar95/football-shirt-collector): the app my agent loop builds. Photo upload, vision that sorts a pile of shirts, and a collection others can bid on. Screenshots only; the code is private.
- [agent-guardrails](https://github.com/eskobar95/agent-guardrails): the code behind the cases above. A fail-closed git hook for Claude Code, a CI check for duplicate ticket IDs, and notes on the bot identity setup. 38 tests.
- [factory](https://github.com/eskobar95/factory): my kit of commands, skills, rules and hooks. Planning track, then a harness track where subagents run sprints in parallel and a PR has to be green before a task counts as done.
- [Optio-New](https://github.com/eskobar95/Optio-New): a self-hosted coding-agent pipeline. BullMQ stages (plan, implement, review, merge), a decision layer that drives the stage gates, and a sidecar that routes and gates tool calls.

<details>
  <summary>GitHub stats</summary>
  <br />
  <img src="https://github-readme-stats.vercel.app/api?username=eskobar95&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats for eskobar95" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=eskobar95&layout=compact&hide_border=true&theme=transparent" alt="Most used languages for eskobar95" />
</details>
