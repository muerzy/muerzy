<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/muerzy-dark.svg">
  <img src="./assets/muerzy-light.svg" width="100%" alt="木二 · Muerzy">
</picture>
</p>

**木二 · AI-Native 全栈与后端系统工程师**<br>
独立产品开发者 &nbsp;·&nbsp; [English](./README.md) &nbsp;·&nbsp; [作品集](https://project.reifyai.cn/) &nbsp;·&nbsp; [邮箱](mailto:muerzy@gmail.com)

主导预测市场分析平台 **PreAlpha** 的全栈研发，负责链上成交索引、实时数据可视化与 AI 异动分析。将大模型的结构化输出接入信号处理流程，由后端核对交易证据，判断哪些分析需要人工复核。

专注于 **AI 原生系统研发与架构设计**。曾与企业、高校和政府部门合作，独立负责从技术方案制定、原型验证到生产系统交付的全过程。

对新兴技术保持敏锐的洞察力与强烈的探索欲，善于快速掌握新技术，跨领域整合知识与经验，并将其转化为实际产品。

## <img src="./assets/prealpha.png" width="28" height="28" align="absmiddle" alt=""> PreAlpha · [prealpha.trade](https://prealpha.trade/)

PreAlpha 获得了 Opinion **Top Genesis Builder Track** 奖项资助。

PreAlpha 整合 **Opinion 和 Polymarket** 的交易数据与市场报价。交易者可以结合 SmartScore、已实现盈亏、事件胜率和最大回撤筛选钱包，追踪大额交易、多钱包集中建仓和跨平台价差。

当多个钱包在同一市场集中建仓时，信号详情会列出各钱包的买入方向、成交价格和金额，方便交易者对照成交记录与结算规则核查 AI 简报。在策略沙盒中，交易者可以调整资金规模、钱包评分和胜率门槛，实时查看符合条件的信号。

前端使用 **React 和 TypeScript** 构建钱包分析界面与实时信号流。后端基于 **Rust、Axum 和 PostgreSQL**，索引 BNB Chain 上的成交事件，将钱包地址与 Opinion 账户关联，再通过 SSE 推送新信号。

**两阶段 AI 工作流**先过滤常规对冲和调仓，再结合交易快照与结算条款分析异动原因。如果模型引用的钱包地址不在快照中，后端会拒绝这份分析。置信度偏低或条款有歧义时，系统会转交人工复核。

## 独立开发

作为独立开发者，已交付多套业务系统，负责产品设计、系统架构、全栈开发与上线运维。按模块拆解需求，为编程智能体明确接口契约、边界条件与验收标准，再通过代码审查和回归测试验证关键业务逻辑。

在已交付的客户项目中，承担 **FDE（Forward Deployed Engineer）** 职责，与一线团队梳理业务流程、验证原型。负责**产品规划与技术决策**，根据业务目标确定优先级，兼顾交付周期、可靠性与维护成本。

曾以独立开发者身份，为政府部门、高校和企业研发并交付业务协作系统、科研管理系统，以及数据可视化和数字孪生应用。面向个人用户和开发者的产品涵盖智能助手、效率工具、AIGC 内容创作、Web3 应用与游戏。

## 技术栈

| 方向 | 技术与实践 |
| --- | --- |
| 开发语言 | TypeScript、Rust、C++、Go、Python、Rattle、Java |
| 智能体与推理 | LangChain、Deep Agents、Agno、Pi Agent、llama.cpp |
| 后端与数据 | Bun、Elysia、Node.js、Axum、Tokio、Zod、Serde、SQLx、PostgreSQL、MySQL |
| 前端开发 | React、Next.js、TanStack Query、Tailwind CSS、Vite、Recharts |
| Web3 开发 | BNB Smart Chain（EVM）、Solana、Safe 钱包、SIWE 签名登录、链上事件索引与交易追踪 |
| 图形与游戏 | Three.js、WebGL、Unity、Unreal Engine、Godot、Blender、sculta、Bob、3D 建模与数字孪生 |
| 系统与部署 | Ubuntu、Arch Linux、Omarchy、Docker Compose、systemd、Nginx、Caddy |

常用 Codex（ChatGPT）、Google Antigravity（Gemini）、Pi Agent 和 Claude Code（接入第三方模型）。<br>
截至 2026 年 12 月，个人使用、工具开发和项目交付的模型用量合计超过 **1,100 亿 Token**。
