<div align="center">

<a href="https://github.com/liwenjie200543">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:6e40c9,50:0a66c2,100:00c4ff&height=210&section=header&text=Wenjie&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=AI%20Application%20%2F%20Agent%20Developer%20%C2%B7%20Agents%20%C2%B7%20MCP%20%C2%B7%20RAG&descAlignY=62&descSize=18&animation=fadeIn" alt="Wenjie — AI Application / Agent Developer" />
</a>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=22&pause=1300&color=22D3EE&center=true&vCenter=true&width=640&lines=I+build+AI+Agents+%F0%9F%A4%96;Agent+Runtimes+%26+Harnesses+%E2%9A%99%EF%B8%8F;AI-powered+applications+%E2%9C%A8;Context+%C2%B7+Tools+%C2%B7+Eval+%F0%9F%A7%AA)](https://git.io/typing-svg)

<a href="mailto:liwenjie043@gmail.com"><img src="https://img.shields.io/badge/Email-liwenjie043%40gmail.com-22D3EE?style=flat-square" alt="Email"/></a>

</div>

---

### 👋 About Me

Hi, I'm **Wenjie**, an AI application and agent developer. I build **AI Agents, Agent Runtimes and AI-powered applications** — and I care about the whole loop that makes an agent actually work in production: a solid runtime &amp; harness, well-engineered context, reliable tool calling, and the observability &amp; evals to prove it.

- 🔭 I'm currently building agent runtimes and AI-powered applications
- 🌱 Active contributor to **OpenHands**, **Apache Magpie** (Incubating), **Apache Airflow** and 10+ open-source AI projects — **64 PRs, 39 merged** and counting
- 💬 Ask me about **agents, tool calling &amp; MCP, context engineering, RAG, Text-to-SQL**
- 📫 How to reach me: [liwenjie043@gmail.com](mailto:liwenjie043@gmail.com)

---

### 🤖 What I'm Working On

| | Area | What it covers |
| --- | --- | --- |
| ⚙️ | **Agent Runtime / Harness Engineering** | The agent loop: planning, execution, sandboxing, approval gates, retries |
| 🧠 | **Context Engineering** | Context assembly &amp; compression, memory, prompt/state management |
| 🔧 | **Tool Calling &amp; MCP** | Tool design &amp; integration, MCP servers, function-calling reliability |
| 📊 | **Agent Observability &amp; Evaluation** | Tracing, eval harnesses, regression testing for agent behavior |
| 🔍 | **RAG / Text-to-SQL** | Retrieval pipelines and natural-language access to data |
| 🚀 | **AI Applications** | Shipping full-stack, LLM-powered products end to end |

---

### 🚀 Open Source

**64 PRs across the AI agent ecosystem** — framework, runtime security, tool calling, memory, and application layers:

| Project | What it is | My contribution |
| --- | --- | --- |
| 🐦 [**Apache Magpie**](https://github.com/apache/magpie) *(Incubating)* | AI assistant framework that helps open-source maintainers triage issues, mentor contributors and draft docs | Contributor — **21 PRs, 19 merged** ([#1390](https://github.com/apache/magpie/pull/1390), [#1446](https://github.com/apache/magpie/pull/1446), [#1673](https://github.com/apache/magpie/pull/1673) among them): make the setup pre-flight read each agent harness's own plugin listing instead of probing all of them (29 files, +~700 lines, two upstream conflict resolutions, 12/12 CI green before merge); trim the issue/PR-triage skill families; harden stats against untrusted timestamps; add Maven artifact verification to release checks |
| 🧠 [**Agno**](https://github.com/agno-agi/agno) | Full-stack framework for building multi-modal agents | [#10600](https://github.com/agno-agi/agno/pull/10600) — reject forged tool continuations and enforce the approval gate on `/continue`, with regression tests |
| 🌐 [**browser-use**](https://github.com/browser-use/browser-use) | Lets AI agents drive web browsers | [#5919](https://github.com/browser-use/browser-use/pull/5919) — support JSON Schema type arrays (e.g. `["string", "null"]`) in tool schema conversion |
| 💬 [**LibreChat**](https://github.com/LibreChat-AI/LibreChat) | Open-source AI chat app with multi-provider support | [#16409](https://github.com/LibreChat-AI/LibreChat/pull/16409) — generate titles for Open Responses API conversations (shared-service refactor + 12 tests) |
| 💾 [**mem0**](https://github.com/mem0ai/mem0) | Memory layer for AI agents and apps | [#7419](https://github.com/mem0ai/mem0/pull/7419) — LLM provider `base_url` docs master list · [#7431](https://github.com/mem0ai/mem0/pull/7431) — AWS Bedrock Converse response parsing fix |
| 🚁 [**Apache Airflow**](https://github.com/apache/airflow) | Workflow orchestration platform | [#75029](https://github.com/apache/airflow/pull/75029) — fix log-event key collisions (`target`/`msg`) in the task-log supervisor that could escape the loop and leave tasks orphaned · reviewer-**approved**; review-fix (parametrized regression test) pushed and **CI fully green** (95 checks, 0 failures), awaiting merge |
| 🙌 [**OpenHands**](https://github.com/OpenHands/OpenHands) | AI-driven development platform: Canvas UI, Docker runtime and agent-server backend | [#19275](https://github.com/OpenHands/OpenHands/pull/19275) — make the Docker entrypoint exit non-zero when the agent-server stops answering, so a restart policy can actually recover the stack (status-preserving `EXIT` trap + `/dev/tcp` liveness probe, 6 new regression tests) **merged** · [#19277](https://github.com/OpenHands/OpenHands/pull/19277) — `Ctrl/Cmd+Shift+S` toggle for the conversation sidebar (11 tests, before/after screenshots) — in review |

<details>
<summary>📈 More contributions</summary>

| Project | Contribution |
| --- | --- |
| [vllm](https://github.com/vllm-project/vllm) | [#58816](https://github.com/vllm-project/vllm/pull/58816) — fix the Anthropic messages test for Anthropic SDK 1.x |
| [QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) | [#12697](https://github.com/QwenLM/qwen-code/pull/12697) **merged** — reject http archive URLs with an actionable error · [#12613](https://github.com/QwenLM/qwen-code/pull/12613) **merged** — remove dead `REPLACE` mergeStrategy declarations |
| [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | **7 merged PRs** — document runtime environment variables ([#5774](https://github.com/bytedance/deer-flow/pull/5774)), config-guard tests and fixes ([#6026](https://github.com/bytedance/deer-flow/pull/6026), [#6080](https://github.com/bytedance/deer-flow/pull/6080)), voice-input and thread-history fixes ([#6432](https://github.com/bytedance/deer-flow/pull/6432), [#6128](https://github.com/bytedance/deer-flow/pull/6128), [#5977](https://github.com/bytedance/deer-flow/pull/5977)), agent fixes ([#5990](https://github.com/bytedance/deer-flow/pull/5990)) |
| [TencentCloud/Octop](https://github.com/TencentCloud/Octop) | [#1049](https://github.com/TencentCloud/Octop/pull/1049) — document backup / mobile / browser-idle env overrides |
| [assistant-ui](https://github.com/assistant-ui/assistant-ui) | [#7983](https://github.com/assistant-ui/assistant-ui/pull/7983) **merged** — clarify client refs during SSR in store docs |
| [laya](https://github.com/NandhaKishorM/laya) | 4 merged PRs ([#325](https://github.com/NandhaKishorM/laya/pull/325), [#313](https://github.com/NandhaKishorM/laya/pull/313), [#247](https://github.com/NandhaKishorM/laya/pull/247), [#665](https://github.com/NandhaKishorM/laya/pull/665)) — AGENTS.md contribution rules, benchmark-table accuracy, docker child-command execution |

</details>

---

### 📌 Featured Projects

| Project | Description |
| --- | --- |
| 🤖 **[KuseCode](https://github.com/liwenjie200543/KuseCode)** | Minimal coding-agent harness in under 3,000 lines of TypeScript on the Pi agent SDK — a terminal coding agent that reads code, edits code, and enforces its own limits; logs as the single source of truth, Vitest-tested, CI-green |

---

### 🛠️ Toolbox

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Model_Context_Protocol-22D3EE?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-Retrieval_Augmented-818CF8?style=flat-square)
![Text to SQL](https://img.shields.io/badge/Text--to--SQL-NL2SQL-34D399?style=flat-square)
![LLM](https://img.shields.io/badge/LLM-OpenAI_%7C_Anthropic_%7C_DeepSeek-FF6F00?style=flat-square)

---

<div align="center">

<!-- stats: github-readme-stats.vercel.app 公共实例曾不可用，故改用 streak-stats（若日后想换回可还原）
<a href="https://github.com/liwenjie200543">
  <img height="140" src="https://github-readme-stats.vercel.app/api?username=liwenjie200543&show_icons=true&hide_border=true&theme=tokyonight" alt="Wenjie's GitHub stats" />
</a>
<a href="https://github.com/liwenjie200543">
  <img height="140" src="https://github-readme-stats.vercel.app/api/top-langs/?username=liwenjie200543&layout=compact&hide_border=true&theme=tokyonight" alt="Top languages" />
</a>
-->

<img width="480" src="https://streak-stats.demolab.com?user=liwenjie200543&hide_border=true&theme=tokyonight" alt="Wenjie's GitHub streak stats" />

<sub><i>⭐ From [Wenjie](https://github.com/liwenjie200543) — building agents, one tool call at a time.</i></sub>

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:6e40c9,50:0a66c2,100:00c4ff&height=120&section=footer" alt="footer" />
