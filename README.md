# Horizzon

Building around **[aspaslabs.com](https://aspaslabs.com)**. Tools that feel like part of the system, not another layer of bloat. Powered by Linux (CachyOS), Rust, and too many terminal tabs. Soft spot for liminal aesthetics and old desktop UIs. Builds things for himself first, then shares them.

![Web](https://img.shields.io/badge/-Web-4285F4?style=flat-square&logo=google-chrome&logoColor=white)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Electron](https://img.shields.io/badge/-Electron-47848F?style=flat-square&logo=electron&logoColor=white)
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Bun](https://img.shields.io/badge/-Bun-000000?style=flat-square&logo=bun&logoColor=white)
![Rust](https://img.shields.io/badge/-Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Codex](https://img.shields.io/badge/-Codex-121212?style=flat-square&logo=data:image/svg%2Bxml%3Bbase64,PHN2ZyByb2xlPSJpbWciIHZpZXdCb3g9IjAgMCAyNCAyNCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48dGl0bGU%2BT3BlbkFJPC90aXRsZT48cGF0aCBmaWxsPSJ3aGl0ZSIgZD0iTTIyLjI4MTkgOS44MjExYTUuOTg0NyA1Ljk4NDcgMCAwIDAtLjUxNTctNC45MTA4IDYuMDQ2MiA2LjA0NjIgMCAwIDAtNi41MDk4LTIuOUE2LjA2NTEgNi4wNjUxIDAgMCAwIDQuOTgwNyA0LjE4MThhNS45ODQ3IDUuOTg0NyAwIDAgMC0zLjk5NzcgMi45IDYuMDQ2MiA2LjA0NjIgMCAwIDAgLjc0MjcgNy4wOTY2IDUuOTggNS45OCAwIDAgMCAuNTExIDQuOTEwNyA2LjA1MSA2LjA1MSAwIDAgMCA2LjUxNDYgMi45MDAxQTUuOTg0NyA1Ljk4NDcgMCAwIDAgMTMuMjU5OSAyNGE2LjA1NTcgNi4wNTU3IDAgMCAwIDUuNzcxOC00LjIwNTggNS45ODk0IDUuOTg5NCAwIDAgMCAzLjk5NzctMi45MDAxIDYuMDU1NyA2LjA1NTcgMCAwIDAtLjc0NzUtNy4wNzI5em0tOS4wMjIgMTIuNjA4MWE0LjQ3NTUgNC40NzU1IDAgMCAxLTIuODc2NC0xLjA0MDhsLjE0MTktLjA4MDQgNC43NzgzLTIuNzU4MmEuNzk0OC43OTQ4IDAgMCAwIC4zOTI3LS42ODEzdi02LjczNjlsMi4wMiAxLjE2ODZhLjA3MS4wNzEgMCAwIDEgLjAzOC4wNTJ2NS41ODI2YTQuNTA0IDQuNTA0IDAgMCAxLTQuNDk0NSA0LjQ5NDR6bS05LjY2MDctNC4xMjU0YTQuNDcwOCA0LjQ3MDggMCAwIDEtLjUzNDYtMy4wMTM3bC4xNDIuMDg1MiA0Ljc4MyAyLjc1ODJhLjc3MTIuNzcxMiAwIDAgMCAuNzgwNiAwbDUuODQyOC0zLjM2ODV2Mi4zMzI0YS4wODA0LjA4MDQgMCAwIDEtLjAzMzIuMDYxNUw5Ljc0IDE5Ljk1MDJhNC40OTkyIDQuNDk5MiAwIDAgMS02LjE0MDgtMS42NDY0ek0yLjM0MDggNy44OTU2YTQuNDg1IDQuNDg1IDAgMCAxIDIuMzY1NS0xLjk3MjhWMTEuNmEuNzY2NC43NjY0IDAgMCAwIC4zODc5LjY3NjVsNS44MTQ0IDMuMzU0My0yLjAyMDEgMS4xNjg1YS4wNzU3LjA3NTcgMCAwIDEtLjA3MSAwbC00LjgzMDMtMi43ODY1QTQuNTA0IDQuNTA0IDAgMCAxIDIuMzQwOCA3Ljg3MnptMTYuNTk2MyAzLjg1NThMMTMuMTAzOCA4LjM2NCAxNS4xMTkyIDcuMmEuMDc1Ny4wNzU3IDAgMCAxIC4wNzEgMGw0LjgzMDMgMi43OTEzYTQuNDk0NCA0LjQ5NDQgMCAwIDEtLjY3NjUgOC4xMDQydi01LjY3NzJhLjc5Ljc5IDAgMCAwLS40MDctLjY2N3ptMi4wMTA3LTMuMDIzMWwtLjE0Mi0uMDg1Mi00Ljc3MzUtMi43ODE4YS43NzU5Ljc3NTkgMCAwIDAtLjc4NTQgMEw5LjQwOSA5LjIyOTdWNi44OTc0YS4wNjYyLjA2NjIgMCAwIDEgLjAyODQtLjA2MTVsNC44MzAzLTIuNzg2NmE0LjQ5OTIgNC40OTkyIDAgMCAxIDYuNjgwMiA0LjY2ek04LjMwNjUgMTIuODYzbC0yLjAyLTEuMTYzOGEuMDgwNC4wODA0IDAgMCAxLS4wMzgtLjA1NjdWNi4wNzQyYTQuNDk5MiA0LjQ5OTIgMCAwIDEgNy4zNzU3LTMuNDUzN2wtLjE0Mi4wODA1TDguNzA0IDUuNDU5YS43OTQ4Ljc5NDggMCAwIDAtLjM5MjcuNjgxM3ptMS4wOTc2LTIuMzY1NGwyLjYwMi0xLjQ5OTggMi42MDY5IDEuNDk5OHYyLjk5OTRsLTIuNTk3NCAxLjQ5OTctMi42MDY3LTEuNDk5N1oiLz48L3N2Zz4%3D)
![Cursor](https://img.shields.io/badge/-Cursor-000000?style=flat-square&logo=cursor&logoColor=white)
![Devin](https://img.shields.io/badge/-Devin-000000?style=flat-square&logo=windsurf&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tauri](https://img.shields.io/badge/-Tauri-FFC131?style=flat-square&logo=tauri&logoColor=black)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

## Start Here

- <img src="ace-emoji.png" width="18" align="middle" alt="ace"> **[ace](https://github.com/horizzon3507/ace)** — all-in-one fluxer bot: moderation, info cards and per-server prefix
- <img src="fluboard-favicon.svg" width="18" align="middle" alt="fluboard"> **[fluboard](https://fluboard.site)** — catalog of brazilian fluxer communities and bots
- <img src="fluhook-logo.svg" width="18" align="middle" alt="fluhook"> **[fluhook](https://fluhook.hory.one)** — webhook builder for fluxer: compose, preview and send with native visuals
- <img src="yuzuha-logo.svg" width="18" align="middle" alt="yuzuha"> **[yuzuha](https://github.com/horizzon3507/yuzuha)** — typescript framework for fluxer bots with typed commands

## Current Projects

### Fluxer Ecosystem

- <img src="fluboard-favicon.svg" width="18" align="middle" alt="fluboard"> **[fluboard](https://fluboard.hory.one)** `Web` — Catalog of Brazilian Fluxer communities and bots
- <img src="fluhook-logo.svg" width="18" align="middle" alt="fluhook"> **[fluhook](https://fluhook.hory.one)** `Web` — Webhook builder for Fluxer: compose, preview and send with Fluxer-native visuals
- <img src="ace-emoji.png" width="18" align="middle" alt="ace"> **[ace](https://github.com/horizzon3507/ace)** `Bot` — all-in-one Fluxer bot: moderation, info cards, per-server prefix
- <img src="yuzuha-logo.svg" width="18" align="middle" alt="yuzuha"> **[Yuzuha](https://github.com/horizzon3507/yuzuha)** `TS` — TypeScript framework for Fluxer bots with typed commands and optional scripts
- 🧱 **[Flush](https://github.com/horizzon3507/Flush)** `Rust` — Rust framework for Fluxer bots: Gateway WS + REST + command router, parity with @fluxerjs/core

### Apps & Media

- ✍️ **[abstract](https://github.com/fireflylabss/abstract)** `GUI` — Native Rust + GPUI Markdown notes editor
- 🎵 **[stillmusic](https://github.com/horizzon3507/stillmusic)** `CLI` — Local black-and-white MPV music player
- 🎮 **[fragment](https://github.com/horizzon3507/fragment)** `CLI` — Guess the song from a snippet that keeps growing — local music, terminal game
- ⌨️ **[glyphic](https://glyphic.hory.one)** `Web` — Terminal-style image→ASCII studio: CRT viewport with zoom/pan, color mode, exports to PNG/SVG/TXT/HTML

### Dev & Agent Workflow

- <img src="https://raw.githubusercontent.com/horizzon3507/scaffold/main/assets/logo.svg" width="18" align="middle" alt="scaffold"> **[scaffold](https://github.com/horizzon3507/scaffold)** `CLI` — Spin up new projects from opinionated presets, zero-dep Rust CLI
- 🩺 **[gitpulse](https://github.com/horizzon3507/gitpulse)** `CLI` — Pulse-check every local repo: dirty trees, unpushed commits, stale branches, missing remotes
- 🔗 **[skillsync](https://github.com/horizzon3507/skillsync)** `CLI` — One skill store, symlinked into every agent harness
- 🪄 **[skills](https://github.com/horizzon3507/skills)** `Skills` — Agent skills by Hory: atomic commits, stacked PRs, scoped issues, versioning
- 🔦 **[flashlog](https://github.com/horizzon3507/flashlog)** `CLI` — Highlights errors, secrets, and stack traces in terminal output
- 📊 **[usagenometer](https://github.com/horizzon3507/usagenometer)** `CLI` — AI usage meters in the terminal (`usg`)
- 🪦 **[github-graveyard](https://github.com/horizzon3507/github-graveyard)** `Web` — Finds abandoned open-source projects worth reviving

### Linux / System Utilities

- 🧹 **[tend](https://github.com/horizzon3507/tend)** `CLI` — Tends your machine: scans dead weight, cleans safely, backs up dotfiles
- 🎙️ **[stfu](https://github.com/horizzon3507/stfu)** `CLI` — Kill switch for all microphones: Rust CLI for PipeWire/WirePlumber
- 🔄 **[handoff](https://github.com/horizzon3507/handoff)** `CLI` — Send files between devices over local Wi-Fi
- 🚩 **[nationfetch](https://github.com/horizzon3507/nationfetch)** `CLI` — neofetch-style country info in the terminal: flag art side-by-side with data, in Rust
- 🔑 **[agk-reborn](https://github.com/horizzon3507/agk-reborn)** `CLI` — Multi-account manager for the Antigravity CLI: capture, switch, and monitor Google accounts

### AUR Packages

- 📦 **[synara-aur](https://aur.archlinux.org/packages/synara)** `GUI` — Unofficial AUR package for [Synara](https://trysynara.com) (AppImage)
- 📦 **[fluxter-aur](https://aur.archlinux.org/packages/fluxter)** `CLI` — Unofficial AUR package for [fluxter](https://github.com/AIVirtuoso/fluxter), the TUI Fluxer client
- 📦 **[tardigrade-aur](https://aur.archlinux.org/packages/tardigrade)** `CLI` — Unofficial AUR package for [tardigrade](https://github.com/smoothyy3/tardigrade), the self-healing terminal creature

### Experiments & Personal

- 📝 **[HoryNotes](https://github.com/horizzon3507/HoryNotes)** `GUI` — Floating ✦ quick-note bubble for Linux: local-first, PyQt6
- 🏷️ **[dominômetro](https://dominios.hory.one)** `Web` — Domain price comparator for Brazil — live RDAP/DNS availability, IOF + câmbio baked in
- 🧭 **[exitq](https://github.com/horizzon3507/exitq)** `CLI` — Extract CopyQ backups into ordered files

### Deprecated

<details>
<summary>Superseded & archived (aire, opsh)</summary>

- ✍️ **[aire](https://github.com/fireflylabss/aire)** `Web` — Writing without distractions (deprecated)
- 🧭 **[opsh](https://github.com/fireflylabss/opsh)** `CLI` — Small local-first shell in Rust (archived)

</details>

## Contributed

- <img src="https://raw.githubusercontent.com/Emanuele-web04/synara/main/apps/marketing/public/synara-icon.png" width="18" align="middle" alt="synara"> **[Emanuele-web04/synara](https://github.com/Emanuele-web04/synara)** — Web and Linux fixes across the Synara app; recurring contributor
- 🧠 **[alvinunreal/oh-my-opencode-slim](https://github.com/alvinunreal/oh-my-opencode-slim)** — JSONC configuration support and native Antigravity provider
- <img src="https://raw.githubusercontent.com/globaloficial/global_site/main/assets/global.png" width="18" align="middle" alt="global"> **[globaloficial/global](https://github.com/globaloficial/global)** — Licensing cleanup with PolyForm Noncommercial

## Connect

[![Website](https://img.shields.io/badge/-hory.one-000000?style=flat-square)](https://hory.one)
[![X](https://img.shields.io/badge/-@horizzon3507-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/horizzon3507)
[![GitHub](https://img.shields.io/badge/-Follow-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/horizzon3507)
[![Fluxer](https://img.shields.io/badge/-gabriel%230001-5865F2?style=flat-square&logo=fluxer&logoColor=white)](https://fluxer.app)
[![Discord](https://img.shields.io/badge/-horizzon3507-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.com/users/1011380383801155614)

[![The Stupid Team](https://img.shields.io/badge/-The_Stupid_Team-D9D9D9?style=flat-square&logo=github&logoColor=black)](https://thestupid.team)
[![Aspas Labs](https://img.shields.io/badge/-Aspas_Labs-D32F2F?style=flat-square&logo=github&logoColor=white)](https://github.com/aspas-labs)
[![Firefly Labs](https://img.shields.io/badge/-Firefly_Labs-FF6B00?style=flat-square&logo=github&logoColor=white)](https://github.com/fireflylabss)
[![Leafole Labs](https://img.shields.io/badge/-Leafole_Labs-2E7D32?style=flat-square&logo=github&logoColor=white)](https://github.com/Leafole-Labs)
[![Aency](https://img.shields.io/badge/-Aency-6B4EFF?style=flat-square&logo=github&logoColor=white)](https://github.com/aencyorganization)
[![Basecase Labs](https://img.shields.io/badge/-Basecase_Labs-1565C0?style=flat-square&logo=github&logoColor=white)](https://github.com/Basecase-Labs)
[![Blink Team](https://img.shields.io/badge/-Blink_Team-E91E63?style=flat-square&logo=github&logoColor=white)](https://github.com/BlinkOSTeam)

## What I'm Doing

- **Building local-first software** — Desktops, CLIs, and apps that run on your machine
- **Agent-native workflows** — Figuring out how coding agents fit into real daily work
- **Shipping the antidote to bloat** — Less dashboards, more tools you actually open every day
- **Exploring around [aspaslabs.com](https://aspaslabs.com)** — And whatever else is brewing at Firefly / Leafole

## GitHub Activity

<div align="center">
  <table border="1" width="100%">
    <tr>
      <td align="center">
        <picture>
          <source
            media="(prefers-color-scheme: dark)"
            srcset="https://raw.githubusercontent.com/horizzon3507/horizzon3507/output/github-contribution-grid-snake-dark.svg"
          />
          <source
            media="(prefers-color-scheme: light)"
            srcset="https://raw.githubusercontent.com/horizzon3507/horizzon3507/output/github-contribution-grid-snake.svg"
          />
          <img
            alt="GitHub contribution snake animation"
            src="https://raw.githubusercontent.com/horizzon3507/horizzon3507/output/github-contribution-grid-snake.svg"
          />
        </picture>
      </td>
    </tr>
  </table>
</div>

