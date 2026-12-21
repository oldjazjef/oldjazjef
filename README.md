<div align="center">

<img src="assets/eme-walker.svg" alt="Pixel figure from hello-eme.ch walking" width="120" height="120" />

Software developer in Baden, Switzerland. Currently at [etrex GmbH](https://www.etrex.ch/).

**Creative by nature. I love trying new things and turning ideas into working software, no matter how silly they sound.**

[![Website](https://img.shields.io/badge/hello--eme.ch-000000?style=flat-square&logo=About.me&logoColor=white)](https://hello-eme.ch)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/oldjazjef)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@jazcan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://ch.linkedin.com/in/emanuel-m-109968159)
[![Buy Me A Coffee](https://img.shields.io/badge/Buy%20me%20a%20coffee-ffdd00?style=flat-square&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/hello.eme)

</div>

---

## What I'm building

### [hello-orca](https://github.com/oldjazjef/hello-orca)
*[Website](https://oldjazjef.github.io/hello-orca/) · [Latest release](https://github.com/oldjazjef/hello-orca/releases/latest)*

A self-hosted web app where people and AI agents (Claude Code and Codex) work together in one shared chat on real Git repositories. Mention a team or an agent and it becomes a job; a Coordinator splits bigger tasks into a plan you approve. Agents run in Docker containers on your own machines, their logins never leave the host, and changes arrive as pull requests for you to review. Comes with a web, desktop and Android app.

`TypeScript` `Angular` `NestJS` `PostgreSQL` `Electron` `Flutter` `Docker`

### [Moat](https://github.com/oldjazjef/moat)
*In development*

A tiny PHP gate for the hosting you already have. It keeps API keys out of the browser and forwards only the requests you explicitly allow: exact method and path, fixed HTTPS target, rate limits and size limits, lockable with one command. Config is signed data and secrets are sealed per gate, so even a compromised Moat Cloud can't compromise the gate. Includes a CLI and a desktop app.

`TypeScript` `PHP` `Electron` `Angular` `libsodium` `Nx`

### [hello-eme-play](https://github.com/oldjazjef/hello-eme-play)
*[Play it on hello-eme.ch](https://hello-eme.ch) · [Try the editor and guide](https://oldjazjef.github.io/hello-eme-play/)*

Turns any website into a game, configured by one JSON. The page itself is the playing field: walk over it, punch paragraphs until they break, fight monsters, jump on cards and drive a car. Top-down or side-scroller, levels, waves and bosses, items, triggers, custom sprites and touch controls. Works with plain HTML, any framework and any CMS. A configuration editor (one script, no framework; also a Payload plugin) brings presets, a live preview, a balance check and a guide, and headless bots help balance the game.

```html
<script src="/play.js" data-config="{}" defer></script>
```

`TypeScript` `React` `Payload CMS` `Playwright` `Nx`

### [Claude Arena](https://github.com/oldjazjef/claude-arena)
*[Latest release](https://github.com/oldjazjef/claude-arena/releases/latest)*

A mod for Claude Code: every subagent your session starts drops into an arena pane beside the chat as a pixel-art brawler, and the tools it calls become its moves. Bash throws an energy orb, Edit kicks, Read jabs. Matches run back to back across five stages, a leaderboard keeps score across sessions, and twelve original fighters are drawn entirely in code.

<a href="https://github.com/oldjazjef/claude-arena"><img src="assets/claude-arena.svg" alt="Claude Arena: four pixel-art brawlers fighting in a rainy neon alley" width="100%" /></a>

```
/plugin install subagent-arena --marketplace oldjazjef/claude-arena
```

`TypeScript` `SVG` `Claude Code hooks`

### [lazy-koins](https://github.com/oldjazjef/lazy-koins)
*[Live demo](https://lazy-koins.hello-eme.ch)*

Turns exports from crypto exchanges and wallets into the Swiss tax documents for one year: wealth on 31 December and income, as PDF and Excel. Declarative mappings (or let an AI write them), historical prices, ledger checks and a per-transaction tax breakdown. Web app, or a desktop app where your data never leaves your machine. Hobby project, not tax advice.

`Angular` `NestJS` `SQLite/Prisma` `Electron` `Nx`

### [Mirrorbase](https://github.com/oldjazjef/mirrorbase)

A desktop app that copies a database from a saved source to a saved target. Encrypted connections with the key in the OS keychain, Docker discovery, run logs and a PIN lock. Every database type is a plugin: PostgreSQL and SQLite today.

`Electron` `Angular` `NestJS` `SQLite/Prisma` `Nx`

### [bexio-dotnet](https://github.com/oldjazjef/bexio-dotnet)

A .NET client for the [bexio](https://www.bexio.com) API (2.0 and 3.0): invoices, orders, contacts, projects, time tracking, accounting and files. Personal token or OAuth2, automatic token refresh, multi-account, async, retried rate limits and DI via `AddBexio(...)`.

```
dotnet add package Bexio.DotNet
```

[![NuGet](https://img.shields.io/nuget/v/Bexio.DotNet?style=flat-square&logo=nuget)](https://www.nuget.org/packages/Bexio.DotNet)

### Smaller tools

- [docker-ionic-build-android](https://github.com/oldjazjef/docker-ionic-build-android): build Android APKs with Ionic and Capacitor inside Docker
- [redaxo-addon-env-middleware](https://github.com/oldjazjef/redaxo-addon-env-middleware): [REDAXO](https://redaxo.org/) add-on with environments, env variables for the frontend and API proxying with server-side OAuth, so credentials never reach the browser
- [vscode-json-tools](https://github.com/oldjazjef/vscode-json-tools): VS Code extension to jump to nested JSON paths, browse a JSON outline and find where config keys are used


---

## Stack

<div align="center">

![.NET](https://img.shields.io/badge/.NET-5C2D91?style=flat-square&logo=.net&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-35495e?style=flat-square&logo=vuedotjs&logoColor=4FC08D)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Electron](https://img.shields.io/badge/Electron-191970?style=flat-square&logo=electron&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?style=flat-square&logo=nx&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/Tailwind-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![Postgres](https://img.shields.io/badge/Postgres-316192?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405e?style=flat-square&logo=sqlite&logoColor=white)
![MS SQL Server](https://img.shields.io/badge/MS%20SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-0db7ed?style=flat-square&logo=docker&logoColor=white)
![VS Code](https://img.shields.io/badge/VS%20Code-35b393?style=flat-square&logo=visual-studio-code&logoColor=white)

</div>

---

<div align="center">

I write about this and that on [Medium](https://medium.com/@jazcan).
If something here saved you time, you can [buy me a coffee](https://buymeacoffee.com/hello.eme).

<a href="https://buymeacoffee.com/hello.eme" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="48" /></a>

</div>
