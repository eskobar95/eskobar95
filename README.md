<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:1f6feb&height=120&section=header&text=Nicklas%20Eskou&fontSize=44&fontColor=ffffff&desc=I%20build%20products%2C%20and%20the%20agent%20setup%20that%20ships%20them&descSize=16&descAlignY=75&fontAlignY=38" alt="Nicklas Eskou: I build products, and the agent setup that ships them" width="100%" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nicklaseskou/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://eskobar.dev"><img src="https://img.shields.io/badge/eskobar.dev-222222?style=flat-square&logo=googlechrome&logoColor=white" alt="Website: eskobar.dev" /></a>
  <img src="https://img.shields.io/badge/Lisbon-555555?style=flat-square&logo=googlemaps&logoColor=white" alt="Based in Lisbon" />
</p>

Hi, I'm Nicklas. I spent about 10 years on the customer side of things: support, sales and operations, plus a few years running my own recruitment agency in Lisbon. I was educated as a web developer, and since 2022 I've been building software again, now with AI doing a lot of the typing.

What I care about is shipping things people actually use, and setting up the process so the quality holds when most of the code is written by agents.

## What I build

- **[A football shirt collector app](https://github.com/eskobar95/football-shirt-collector).** Collectors photograph a pile of shirts, vision sorts them and suggests club, season and player, and the collection becomes something others can browse and bid on. My main project right now.
- **Webshops and web apps.** E-commerce on Medusa, Next.js projects, and Python scrapers that pull in the data they need.
- **The setup behind it all.** A kit of skills, hooks and rules ([factory](https://github.com/eskobar95/factory)) and a self-hosted agent pipeline ([Optio-New](https://github.com/eskobar95/Optio-New)), so I can run several projects as one person.

## How I work

- I write the spec, coding agents build each task, a second model reviews it, and tests have to pass before anything moves on.
- Database changes, payments and anything legal wait for me. The rest runs on its own.
- When something slips through, I fix the step that let it through, so the same mistake doesn't come back.

<details>
  <summary><b>Three things that went wrong, and what I changed</b></summary>
  <br />

**Two agents, one ticket ID.** Two agents running in parallel created the same ticket ID. A required check caught it before it reached main, and the ticket was renumbered.

**A guard that failed open.** My hook for destructive git commands started as a blocklist, which only stops what you thought of. I rewrote it as an allowlist that fails closed: if a command isn't on the list, it doesn't run.

**An agent merging as me.** A cloud agent merged a PR using my own admin login. The agents now have their own GitHub identities, one that builds and one that approves, and nobody can bypass branch protection.

The code for these is in [agent-guardrails](https://github.com/eskobar95/agent-guardrails).
</details>

## Tools I use day to day

<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
  <img src="https://img.shields.io/badge/Codex-111111?style=flat-square" alt="Codex" />
  <img src="https://img.shields.io/badge/T3_Code-111111?style=flat-square" alt="T3 Code" />
  <img src="https://img.shields.io/badge/Cursor-111111?style=flat-square" alt="Cursor" />
  <br />
  <img src="https://skillicons.dev/icons?i=ts,py,postgres,redis,docker,linux,nextjs,githubactions&perline=8" alt="TypeScript, Python, PostgreSQL, Redis, Docker, Linux, Next.js, GitHub Actions" />
</p>

<details>
  <summary>GitHub stats</summary>
  <br />
  <img src="https://github-readme-stats.vercel.app/api?username=eskobar95&show_icons=true&hide_border=true&theme=transparent" alt="GitHub stats for eskobar95" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=eskobar95&layout=compact&hide_border=true&theme=transparent" alt="Most used languages for eskobar95" />
</details>
