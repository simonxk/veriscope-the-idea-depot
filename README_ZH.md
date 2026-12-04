# VeriScope 思想零件仓（100 枚主权级认知原件 · v2.3.0）

> **面向自主 AI Agent 与前沿研究者的循证决策零件库、原典段落溯源底座与对抗性 Pre-Mortem 验真卡体系。**
>
> **[English Overview (README.md)](README.md)** | **[方法论总序：《铸尺篇 v1.0》(METHODOLOGY.md)](METHODOLOGY.md)** | **[MCP 2.0 运行时引擎：simonxk/veriscope-mcp (v2.3.0)](https://github.com/simonxk/veriscope-mcp)**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MCP 2.0 Registry](https://img.shields.io/badge/MCP%202.0-npx%20veriscope--mcp-brightgreen)](https://github.com/simonxk/veriscope-mcp)
[![Epistemic Substrate](https://img.shields.io/badge/Substrate-24%20Disciplines%20%7C%20100k%2B%20Treatises-blue.svg)](https://veriscope.cc)
[![Cognitive Pieces](https://img.shields.io/badge/Pieces-100%20Verified%20Primitives-purple.svg)](https://ideas.veriscope.cc)

---

> **双星互导生态**：
> - **思想原件与规约仓库（本库）**：[`simonxk/veriscope-the-idea-depot`](https://github.com/simonxk/veriscope-the-idea-depot) —— 100 枚独立审计的认知原件 + 《全院宪章 v1.2》 + 《铸尺篇 v1.0》。
> - **可执行 MCP 2.0 引擎**：[`simonxk/veriscope-mcp`](https://github.com/simonxk/veriscope-mcp)（`v2.3.0`，`npx -y veriscope-mcp`）—— 12 大全表面工具（含 `ConceptComparator` 概念保真比对器与人文版 `Audit.lean` 三态 OWRV）、思想句柄编译器、`veriscope://` 资源与 Prompts、免登录学术版 Session Replay、Cognitive SSL v2 Ed25519 封签。

---

## 《全院宪章 v1.2》“四位一体”产品定位

数字翰林院拒绝“AI + 旧壳”（绝不做 AI 维基百科或 AI 电子书库），亦不自炼弱模型，以高纯度物理原典与前沿基础模型双向互磨，铸成四位一体结构：

1. **艺术品级“思想宜家”（`ideas.veriscope.cc` ＆ 本仓库）**：10 大功能板块、100 枚主权级认知标准件。每枚原件均配备一字不差的原著摘录、适用与禁用边界（`When to Use` / `When NOT to Use`）、陈词滥调替换词（`anti_cliches`）与对抗性事前验尸问句。
2. **主权思想子弹库**：扎根 **24 学科（全科 `>= 2,500`） / 101,074 篇权威专论 / 943,097 条双轨书目 / 218,890 部实物原本**（`50,817` 唯一 256-bit SHA-256 散列、`1,728` 善本古籍），宁缺毋滥，绝不伪造占位。
3. **模块化装备车间（`veriscope-mcp` v2.3.0）**：完整兼容 MCP 2.0 协议——提供 12 大全表面正交工具（含 0-Token 概念保真比对器与人文版 `Audit.lean`）、`veriscope://` 资源端点、3 套结构化 Prompt，以及 7 条中观张力轴跨文明辩难调度。
4. **思想句柄编译器（`veriscope_compile_grounded_doc`）**：面向深度写作与逆书编译，一键将草稿编译为带可点击句柄、零幻觉引证与 Ed25519 密码学签章的可信文档。

方法论总纲请阅读 [**《铸尺篇 v1.0》（`METHODOLOGY.md`）**](METHODOLOGY.md)，其中确立了**可验真原典推演与概率废话（Web Slop）之间的“五重划界”**。

---

## 为什么值得 Star 与 Fork 本仓库？

- **零延迟本地 RAG**：将本仓库 Fork 或 Clone 至工作区后，**Cursor、Windsurf、Claude Code、Cline、GitHub Copilot** 可自动将 100 枚第一性原理原件纳入本地上下文。
- **彻底免疫 Web Slop**：撰写战略备忘录、技术 PRD 或架构决策记录（ADR）时，强制绑定真实原典页码与 **256-bit SHA-256（64 位十六进制）** 物理版本散列，告别大模型臆造金句。
- **Madhyamaka Eval v2.3 全量 20 题 + 域外 OOD-3 官方双盲实证（零考题泄露纯净 101K 底座）**：在 101,074 篇全科底座与零考题泄露代码上，同底模（`MiniMax-M3`）+ 异构强裁判（`google/gemini-3.8-flash`）20 题全量盲测（`run_20261204_124526`）纯思想净增 **+11.67 分**（`60.83 -> 72.50`）、总分净增 **+21.50 分**（`65.45 -> 86.95`）、胜负比 **20:0:0**（达标率 `0/20 -> 17/20`、位置一致率 **95.0% (19/20)**、Session Replay **20/20**、`0` VETO、`0` `ATTRIBUTION_SUSPECT`；诚实披露 `E-06` 单题纯思想回撤 `-4.50` 与 `E-02`/`E-12` 未达标）；域外未见 3 题（`OOD-3` · `run_20261204_135541`）纯思想净增 **+10.33 分**、总分 **+25.17 分**、**3:0:0** 全胜（`3/3` 达标、`3/3` 一致、`0` VETO、`0` 归属告警）。
- **开箱即用 Agent 规范**：内置 `.cursorrules`、`CLAUDE.md`、`AGENTS.md` 与 `METHODOLOGY.md`。

---

## 10 大板块 · 100 枚主权认知原件总目

完整目录见 [`README.md#100-cognitive-primitives-across-10-plates`](README.md#100-cognitive-primitives-across-10-plates) 与机器可读总账本 [`pieces/catalog.json`](pieces/catalog.json)。

---

## 接入 MCP 2.0 运行时（`v2.3.0`）

请使用统一发行包名 **`npx -y veriscope-mcp`**（`v2.3.0`，已淘汰历史别名）：

```json
{
  "mcpServers": {
    "veriscope": {
      "command": "npx",
      "args": ["-y", "veriscope-mcp"]
    }
  }
}
```

- **NPX 启动**：`npx -y veriscope-mcp`
- **Python 包**：`pip install veriscope-mcp`（`v2.3.0`）
- **OpenAPI 规范**：`https://veriscope.cc/openapi.json`
- **机器总目录**：`https://ideas.veriscope.cc/pieces/catalog.json`
- **远程 MCP 端点**：`https://veriscope.cc/mcp`

---

## 许可协议

思想原件内容采用 **CC BY 4.0** 协议开放；代码与 JSON Schema 采用 **MIT** 协议。
