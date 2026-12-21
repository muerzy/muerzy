<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/muerzy-dark.svg">
  <img src="./assets/muerzy-light.svg" width="100%" alt="Muerzy · 木二">
</picture>
</p>

**AI-Native Full-Stack & Backend Systems Engineer**<br>
[简体中文](./README.zh.md) &nbsp;·&nbsp; [Portfolio](https://project.reifyai.cn/) &nbsp;·&nbsp; [Email](mailto:muerzy@gmail.com)

Muerzy leads full-stack development at **PreAlpha**, building interactive dashboards, on-chain trade indexing services and AI workflows for prediction markets. The backend checks structured model outputs against trade records and routes uncertain cases to human reviewers.

Muerzy is an independent developer specializing in **AI-native systems engineering and architecture**. On past projects for businesses, universities and government agencies, Muerzy worked directly with their teams from design and prototyping through production deployment.

**Curious by nature. A builder at heart.**<br>
Always exploring new technologies, learning across disciplines, and turning ideas into products.

## <img src="./assets/prealpha.png" width="28" height="28" align="absmiddle" alt=""> PreAlpha · [prealpha.trade](https://prealpha.trade/)

PreAlpha received a **Top Genesis Builder Track** grant from Opinion.

PreAlpha brings together trades and prices from **Opinion and Polymarket**. Traders can compare wallets by SmartScore, realized profit and loss, event win rate and maximum drawdown, then track large trades, clusters of new positions and price differences across venues.

When several wallets take positions in the same market, the alert shows which outcome each wallet bought, at what price and for how much. Traders can check the AI brief against those trades and the market’s resolution rules. In Strategy Lab, they can adjust thresholds for trade size, wallet score and win rate to see which signals qualify.

The **React and TypeScript** frontend displays wallet profiles and a live signal feed. The **Rust, Axum and PostgreSQL** backend indexes fills on BNB Chain, links wallet addresses to Opinion accounts and streams signals to the browser over server-sent events.

The **two-stage AI workflow** filters out routine hedging and rebalancing before analyzing unusual trades against the original trade snapshot and resolution rules. The backend rejects explanations that cite wallets absent from the snapshot. Low confidence or ambiguous rules trigger human review.

## Independent work

As an independent developer, Muerzy has delivered several business systems, from product design and architecture through full-stack development, deployment and maintenance. Muerzy scopes tasks for coding agents by module, specifies API contracts, edge cases and acceptance criteria, then checks critical business logic through code review and regression tests.

On client projects, Muerzy worked with frontline teams as a **Forward Deployed Engineer (FDE)** to map workflows and test prototypes. Muerzy set **product priorities and technical direction**, balancing business goals, delivery timelines, reliability and maintenance costs.

Muerzy independently built and delivered collaboration and research management systems, data visualization tools and digital twin applications for government agencies, universities and businesses. Products for individuals and developers include AI assistants, productivity tools, software for AI-generated content (AIGC), Web3 applications and games.

## Technology stack

| Area | Technologies and practices |
| --- | --- |
| Languages | TypeScript, Rust, C++, Go, Python, Rattle, Java |
| Agents and inference | LangChain, Deep Agents, Agno, Pi Agent, llama.cpp |
| Backend and data | Bun, Elysia, Node.js, Axum, Tokio, Zod, Serde, SQLx, PostgreSQL, MySQL |
| Frontend | React, Next.js, TanStack Query, Tailwind CSS, Vite, Recharts |
| Web3 | BNB Smart Chain (EVM), Solana, Safe wallets, SIWE, event indexing, transaction tracking |
| Graphics and games | Three.js, WebGL, Unity, Unreal Engine, Godot, Blender, sculta, Bob, 3D modeling, digital twins |
| Systems | Ubuntu, Arch Linux, Omarchy, Docker Compose, systemd, Nginx, Caddy |

Muerzy uses Codex (ChatGPT), Google Antigravity (Gemini), Pi Agent and Claude Code with third-party models.<br>
As of December 2026, personal use, tool development and project delivery account for over **110 billion tokens**.
