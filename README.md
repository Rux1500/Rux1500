# Hi, I'm Artem (Rux)

Junior Python / AI engineer building production AI, automation and real-time systems. Solo across design, backend, frontend and infra. Based in Moscow, working remotely. 3rd-year Engineering Economics student at Plekhanov University, graduating 2027.

- **Currently building** — multi-tenant AI SaaS, RAG / GraphRAG pipelines, embeddable web widgets, Telegram automation bots.
- **Currently learning** — production LLM evals, agent design, distributed systems internals.
- **Reach me** — [art.hatip63@gmail.com](mailto:art.hatip63@gmail.com) · [tg @hatip_a](https://t.me/hatip_a)

---

## Featured projects (all live on a single VPS)

<table>
<tr>
<td width="50%">

### [Lumen Inbox](https://github.com/Rux1500/lumen-inbox)
Multi-tenant AI customer-support SaaS. One `<script>` tag adds a Vite chat widget to any site; conversations escalate to a human operator in a realtime dashboard. **12 deploy stages, 24/24 auth tests green.**

`FastAPI` · `React 18` · `Postgres` · `JWT` · `WebSocket` · `Vite widget`

[Live demo](http://89.167.48.92:8017)

</td>
<td width="50%">

### [GraphRAG Hub](https://github.com/Rux1500/graphrag-hub)
Knowledge-graph + vector hybrid search. Multi-hop question answering with chunk-level provenance, async ingest workers and full GitHub Actions CI. Reindexes a 245k-token corpus for ~$0.000033 per pass.

`FastAPI` · `Gemini` · `NetworkX` · `Postgres` · `Docker`

[Live demo](http://89.167.48.92:8016)

</td>
</tr>
<tr>
<td width="50%">

### [PromptForge](https://github.com/Rux1500/promptforge)
LLM evaluation lab: compare prompts × models × datasets, score quality / latency / cost, detect regressions before they ship. Git-versioned prompt history with eval traces.

`FastAPI` · `Next.js` · `Postgres` · `GitHub Actions`

[Repo](https://github.com/Rux1500/promptforge)

</td>
<td width="50%">

### [Crypto Command Center](https://github.com/Rux1500/crypto-dashboard)
Real-time multi-exchange dashboard: aggregates 6 exchanges (Binance, Bybit, OKX, Bitget, Gate.io, MEXC) for funding-spread arbitrage. Companion Telegram bots send signals 24/7 from systemd.

`Python` · `ccxt` · `FastAPI` · `Next.js` · `WebSockets`

[Repo](https://github.com/Rux1500/crypto-dashboard)

</td>
</tr>
</table>

---

## Stack I use day-to-day

- **Backend** — Python 3.11+, FastAPI, async SQLAlchemy 2.0, Pydantic v2, Alembic, pytest, JWT auth
- **AI / RAG** — Gemini API, OpenAI-compatible clients, vector search, chunking + rerank, LangChain basics
- **Frontend** — React 18, Next.js 15, TypeScript, Tailwind, shadcn/ui, TanStack Query, Vite
- **Infra** — Linux (Ubuntu, WSL2), Docker, systemd, Nginx, UFW, GitHub Actions, Playwright
- **Comms** — Telegram bots (aiogram, grammy, Telethon), WebSocket, Server-Sent Events

---

## GitHub stats

![Rux's GitHub stats](https://github-readme-stats.vercel.app/api?username=Rux1500&show_icons=true&theme=default&hide_border=true&include_all_commits=true)
![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Rux1500&layout=compact&theme=default&hide_border=true&langs_count=8)

---

*All projects are deployed and run unattended on a single Ubuntu VPS — code-on-request via email or in repos linked above.*

*Portfolio: [89.167.48.92:3001](http://89.167.48.92:3001) · Resume: [resume.pdf](http://89.167.48.92:3001/resume.pdf)*
