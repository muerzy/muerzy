<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/muerzy-dark.svg">
  <img src="./assets/muerzy-light.svg" width="100%" alt="Muerzy · 木二">
</picture>
</p>

**AI-Native Full-Stack & Backend Systems Engineer**<br>
[简体中文](./README.zh.md) &nbsp;·&nbsp; [Portfolio](https://project.reifyai.cn/) &nbsp;·&nbsp; [Email](mailto:muerzy@gmail.com)

Muerzy leads full-stack development at **PreAlpha**, building interactive dashboards, on-chain trade indexing services and AI workflows for prediction markets. The backend checks structured model outputs against trade records and routes uncertain cases to human reviewers.

Muerzy specializes in **AI-native systems engineering and architecture** for enterprises, universities and government agencies, working directly with business teams from solution design and prototyping through production deployment.

## <img src="./assets/prealpha.png" width="28" height="28" align="absmiddle" alt=""> PreAlpha

PreAlpha received a **Top Genesis Builder Track** grant from Opinion.

PreAlpha brings together trades and prices from **Opinion and Polymarket**. Traders can compare wallets by SmartScore, realized profit and loss, event win rate and maximum drawdown, then track large trades, clusters of new positions and price differences across venues.

When several wallets take positions in the same market, the alert shows which outcome each wallet bought, at what price and for how much. Traders can check the AI brief against those trades and the market’s resolution rules. In Strategy Lab, they can adjust thresholds for trade size, wallet score and win rate to see which signals qualify.

The **React and TypeScript** frontend displays wallet profiles and a live signal feed. The **Rust, Axum and PostgreSQL** backend indexes fills on BNB Chain, links wallet addresses to Opinion accounts and streams signals to the browser over server-sent events.

The **two-stage AI workflow** filters out routine hedging and rebalancing before analyzing unusual trades against the original trade snapshot and resolution rules. The backend rejects explanations that cite wallets absent from the snapshot. Low confidence or ambiguous rules trigger human review.

[Website](https://prealpha.trade/) &nbsp;·&nbsp; [Live signals](https://prealpha.trade/signals) &nbsp;·&nbsp; [Strategy Lab](https://prealpha.trade/lab)

## Independent work

As an independent developer, Muerzy has delivered several business systems, from product design and architecture through full-stack development, deployment and maintenance. Muerzy defines module boundaries, interface contracts and acceptance criteria to guide AI agents during implementation, then verifies critical business logic through code review and regression testing.

On client projects, Muerzy works with frontline teams as a **Forward Deployed Engineer (FDE)** to map workflows and test prototypes. Muerzy sets **product priorities and technical direction**, balancing business goals, delivery timelines, reliability and maintenance costs.

Systems for government agencies, universities and businesses support collaboration, research administration, data visualization and digital twins. Products for individuals and developers include AI assistants, productivity tools, software for AI-generated content (AIGC), Web3 applications and games.

## Technology stack

| Area | Technologies and practices |
| --- | --- |
| Languages | TypeScript, Rust, C++, Go, Python, Rattle, Java |
| AI and agents | LangChain, Deep Agents, Agno, Pi Agent, llama.cpp |
| Backend and data | Bun, Elysia, Node.js, Axum, Tokio, Zod, Serde, SQLx, PostgreSQL, MySQL |
| Frontend | React, Next.js, TanStack Query, Tailwind CSS, Vite, Recharts |
| Web3 | BNB Smart Chain (EVM), Solana, Safe wallets, SIWE, event indexing, transaction tracking |
| Graphics and games | Three.js, WebGL, Unity, Unreal Engine, 3D modeling, digital twins |
| Systems | Ubuntu, Arch Linux, Omarchy, Docker Compose, systemd, Nginx, Caddy |
