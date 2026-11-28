<a id="top"></a>

<p align="center">
  <img src="./assets/hero-3d.svg" width="100%" alt="Jayanth Reddy Konda — 3D Isometric Systems Banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=2600&pause=900&color=38BDF8¢er=true&vCenter=true&multiline=false&width=760&height=34&lines=Peeling+back+abstractions+to+understand+how+systems+actually+work.;Building+async+backends%2C+real-time+pipelines+%26+RAG+intelligence+engines.;Deterministic+engineering+first.+LLMs+only+where+reasoning+wins." alt="Terminal Typing Subtitle" />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/jayanthreddykonda" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-0B1120?style=for-the-badge&logo=linkedin&logoColor=38BDF8" alt="LinkedIn" /></a>
  <a href="mailto:kondajayanthreddy@gmail.com"><img src="https://img.shields.io/badge/Email-0B1120?style=for-the-badge&logo=gmail&logoColor=38BDF8" alt="Email" /></a>
  <a href="https://github.com/JayanthReddyKonda?tab=repositories"><img src="https://img.shields.io/badge/Repositories-0B1120?style=for-the-badge&logo=github&logoColor=38BDF8" alt="Repositories" /></a>
  <img src="https://komarev.com/ghpvc/?username=JayanthReddyKonda&style=for-the-badge&label=PROFILE%20VIEWS&color=0284C7&labelColor=0B1120" alt="Profile Views" />
</p>

<p align="center">
  <a href="#spec"><code>01 // Spec</code></a> ·
  <a href="#systems"><code>02 // Systems</code></a> ·
  <a href="#skyline"><code>03 // 3D Skyline</code></a> ·
  <a href="#telemetry"><code>04 // Telemetry</code></a> ·
  <a href="#arsenal"><code>05 // Stack</code></a>
</p>

---

<a id="spec"></a>
### `01 // ENGINEERING SPEC`

<pre>
$ cat ~/jayanth.spec

IDENTITY      :: Jayanth Reddy Konda  |  Hyderabad, IN
FOCUS         :: Distributed Backends · Applied AI Systems · Real-Time Streaming
MINDSET       :: Never stop at the abstraction layer — inspect concurrency,
                 latency budgets, memory flow, and failure modes first.
COMMUNITY     :: Technical Volunteer @ Krithomedh AI/ML Club (AI Week '26 · 500+ builders)
PROBLEM_SOLVE :: 300+ algorithmic problems across Codeforces & LeetCode
</pre>

<details>
<summary><b>⚡ Click to open: Current Deep-Dive Tinkering Lab</b></summary>
<br/>

- **Hybrid Retrieval & Agentic Latency:** Cutting token waste and round-trip latency with deterministic pre-filtering (`spaCy` / semantic caching) before invoking LLMs.
- **High-Concurrency Async Python:** Profiling FastAPI event loops, WebSocket fan-out patterns, and Redis-backed backpressure under burst loads.
- **Containerized Multi-Service Topology:** Designing clean Docker Compose stacks with isolated queues, vector stores (`Qdrant`), and structured observability.

</details>

---

<a id="systems"></a>
### `02 // INTERACTIVE ARCHITECTURE BLUEPRINTS`

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>⚡ Real-Time Market Intelligence</h4>
      <sub><code>FastAPI</code> · <code>WebSockets</code> · <code>PostgreSQL</code> · <code>spaCy</code></sub>
      <br/><br/>
      Streaming anomaly detection across 50+ NSE/BSE tickers using 60s rolling Z-scores and a two-stage deterministic + LLM event pipeline.
      <br/><br/>
      <b>1,000</b> concurrent sockets · <b><200ms</b> latency
    </td>
    <td width="33%" valign="top">
      <h4>🧠 Corporate Credit Intelligence</h4>
      <sub><code>FastAPI</code> · <code>Qdrant</code> · <code>LangChain</code> · <code>Docker</code></sub>
      <br/><br/>
      5-service containerized underwriting engine combining financial PDF parsing, GST-bank mismatch checks, semantic RAG, and CAM generation.
      <br/><br/>
      <b>5-service</b> Docker stack · <b>20+</b> risk signals
    </td>
    <td width="33%" valign="top">
      <h4>🩺 Patient Recovery Telemetry</h4>
      <sub><code>FastAPI</code> · <code>Redis</code> · <code>Socket.IO</code> · <code>React</code></sub>
      <br/><br/>
      Async clinical monitoring platform with Redis caching, rate limiting, live doctor messaging, and automated LLM symptom-triage SOS alerts.
      <br/><br/>
      <b>-40%</b> latency · <b>500+</b> async webhooks
    </td>
  </tr>
</table>

<details>
<summary><b>🔍 Expand Blueprint 01 — Real-Time Financial Market Intelligence Pipeline</b></summary>
<pre>
[NSE/BSE Live Feeds] ──▶ [Rolling Z-Score Engine (60s window)] ──▶ [Async FastAPI Microservices]
                                                                          │
[News & Filings] ──▶ [spaCy Entity Filter] ──▶ [Deterministic Search] ──▶ [LLM Event Synthesizer]
                                                                          │
                                                                          ▼
                                                  [REST + WebSocket Fan-Out (1,000 conns | <200ms)]
</pre>
<p>→ <a href="https://github.com/JayanthReddyKonda"><b>View Repository on GitHub</b></a></p>
</details>

<details>
<summary><b>🔍 Expand Blueprint 02 — AI Corporate Credit Underwriting Stack</b></summary>
<pre>
[Financial PDFs] ──▶ [pdfplumber Parser] ──▶ [GST vs Bank Anomaly Detector] ──▶ [Scoring Engine]
                                                                                       │
[Web Intel (Tavily)] ──▶ [Qdrant Vector Store] ──▶ [LangChain LCEL + Gemini 2.0 Flash] ┘
                                                                                       │
                                                                                       ▼
                                                          [Explainable Lend/Reject + CAM Report]
</pre>
<p>→ <a href="https://github.com/JayanthReddyKonda"><b>View Repository on GitHub</b></a></p>
</details>

<details>
<summary><b>🔍 Expand Blueprint 03 — Patient Recovery & SOS Escalation Engine</b></summary>
<pre>
[Patient Logs (1,000+)] ──▶ [FastAPI + JWT + SQLAlchemy] ◀──▶ [Redis Cache & Rate Limiter (-40% latency)]
                                      │
                   ┌──────────────────┴──────────────────┐
                   ▼                                     ▼
        [Socket.IO Clinician Feed]          [LLM Clinical Trend Parser]
                                                         │
                                                         ▼
                                         [Auto SOS via SMTP + WhatsApp API]
</pre>
<p>→ <a href="https://github.com/JayanthReddyKonda"><b>View Repository on GitHub</b></a></p>
</details>

---

<a id="skyline"></a>
### `03 // 3D ISOMETRIC CONTRIBUTION SKYLINE`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/3d/profile-night-view.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/3d/profile-green-animate.svg" />
    <img width="100%" alt="3D Isometric Contribution Skyline" src="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/3d/profile-night-view.svg" />
  </picture>
</p>

---

<a id="telemetry"></a>
### `04 // LIVE TELEMETRY & ANIMATED CONTRIBUTION SNAKE`

<p align="center">
  <img src="https://www.gitskins.com/api/section/stats?username=JayanthReddyKonda&theme=github-dark&mode=dark" alt="GitHub Stats" width="49%" />
  <img src="https://streak-stats.demolab.com/?user=JayanthReddyKonda&theme=github-dark-blue&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&cache_seconds=86400" alt="GitHub Streak" width="49%" />
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=JayanthReddyKonda&bg_color=0d1117&color=94a3b8&line=38bdf8&point=f0f6fc&area=true&area_color=0284c7&hide_border=true" width="99%" alt="Activity Wave Graph" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/github-snake.svg" />
    <img width="100%" alt="Animated Contribution Snake" src="https://raw.githubusercontent.com/JayanthReddyKonda/JayanthReddyKonda/output/github-snake-dark.svg" />
  </picture>
</p>

---

<a id="arsenal"></a>
### `05 // CORE STACK`

<table>
  <tr>
    <td width="22%"><b>Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=py,cpp,java,js&theme=dark" alt="Python, C++, Java, JavaScript" />
      <br/>
      <img src="https://img.shields.io/badge/SQL-0B1120?style=flat-square&logo=postgresql&logoColor=38BDF8" alt="SQL" />
    </td>
  </tr>
  <tr>
    <td><b>Backend & Realtime</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=fastapi,express,react&theme=dark" alt="FastAPI, Express, React" />
      <br/>
      <img src="https://img.shields.io/badge/WebSockets-0B1120?style=flat-square&logoColor=38BDF8" alt="WebSockets" />
      <img src="https://img.shields.io/badge/Socket.IO-0B1120?style=flat-square&logo=socketdotio&logoColor=38BDF8" alt="Socket.IO" />
      <img src="https://img.shields.io/badge/Microservices-0B1120?style=flat-square&logoColor=38BDF8" alt="Microservices" />
      <img src="https://img.shields.io/badge/REST%20%2F%20JWT-0B1120?style=flat-square&logo=jsonwebtokens&logoColor=38BDF8" alt="REST and JWT" />
    </td>
  </tr>
  <tr>
    <td><b>AI, ML & Data</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,redis,mongodb,mysql,tensorflow,sklearn&theme=dark" alt="PostgreSQL, Redis, MongoDB, MySQL, TensorFlow, Scikit-Learn" />
      <br/>
      <img src="https://img.shields.io/badge/LangChain-0B1120?style=flat-square&logo=langchain&logoColor=38BDF8" alt="LangChain" />
      <img src="https://img.shields.io/badge/Qdrant-0B1120?style=flat-square&logoColor=38BDF8" alt="Qdrant" />
      <img src="https://img.shields.io/badge/spaCy-0B1120?style=flat-square&logo=spacy&logoColor=38BDF8" alt="spaCy" />
      <img src="https://img.shields.io/badge/Gemini%20%2F%20OpenAI%20SDK-0B1120?style=flat-square&logo=openai&logoColor=38BDF8" alt="Gemini and OpenAI SDK" />
    </td>
  </tr>
  <tr>
    <td><b>Infra & Tooling</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=docker,linux,git,githubactions,postman,vscode&theme=dark" alt="Docker, Linux, Git, GitHub Actions, Postman, VS Code" />
      <br/>
      <img src="https://img.shields.io/badge/n8n-0B1120?style=flat-square&logo=n8n&logoColor=38BDF8" alt="n8n" />
    </td>
  </tr>
</table>

<p align="center">
  <br/>
  <a href="#top"><code>▲ BACK TO TOP</code></a>
</p>
