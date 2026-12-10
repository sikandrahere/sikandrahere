<div align="center">

<!-- Animated Typing Header -->
<a href="https://github.com/sikandrahere/CKNDR-PORTFOLIO">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=26&duration=3000&pause=1000&color=6366F1&center=true&vCenter=true&width=720&lines=Hi%2C+I'm+Sikandra+Singh+(CKNDR)+%F0%9F%91%8B;Full+Stack+%26+Generative+AI+Engineer;Multi-Agent+LangGraph+%26+Node.js+Architect;Builder+of+Candex+AI+SaaS" alt="Typing SVG" />
</a>

<p align="center">
  <strong>Full Stack &amp; Generative AI Engineer</strong> • Building scalable Node.js / Next.js systems &amp; production multi-agent AI pipelines in <strong>Jaipur, India</strong>.
</p>

<!-- Social & Quick Links -->
<p align="center">
  <a href="https://linkedin.com/in/sikandrahere">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:sikandrahere@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://candex-frontend.vercel.app">
    <img src="https://img.shields.io/badge/Candex_Live_SaaS-06B6D4?style=for-the-badge&logo=rocket&logoColor=white" alt="Candex Live SaaS" />
  </a>
  <a href="https://github.com/sikandrahere/CKNDR-PORTFOLIO">
    <img src="https://img.shields.io/badge/CKNDR_Portfolio-4F46E5?style=for-the-badge&logo=github&logoColor=white" alt="CKNDR Portfolio" />
  </a>
  <img src="https://komarev.com/ghpvc/?username=sikandrahere&label=Profile%20Views&color=6366f1&style=for-the-badge" alt="Profile Views" />
</p>

</div>

---

## About Me

- Full Stack &amp; Generative AI Engineer with **1+ year of production experience** designing scalable backend APIs, modern Next.js / React interfaces, and multi-agent LLM architectures.
- Strong across **Node.js, Express.js, TypeScript, GraphQL, MongoDB, Redis, BullMQ, and LangGraph** — orchestrating **OpenAI, Gemini, and Claude** models with LangSmith observability and prompt optimization.
- Reach me directly at **[sikandrahere@gmail.com](mailto:sikandrahere@gmail.com)**.

---

## Work Experience

### **Gurucool** — *Jaipur, India*
> Promoted from 6-Month SDE Intern to Full-Time Software Development Engineer

- **Software Development Engineer (Full Stack)** &nbsp;|&nbsp; *May 2026 – Present*
  - Own backend architecture, API reliability, and Generative AI pipeline design.
  - Re-architected a global single-instance AI agent into a **per-agent registry** (`LRU cache`, request queues, session locks) with **Redis-backed LangGraph checkpointing** for isolated, concurrent multi-turn chat sessions.
  - Built multi-agent workflows with **LangGraph** and few-shot prompting across **OpenAI, Gemini, and Claude**, paired with **LangSmith** latency profiling and prompt evaluation to reduce hallucinations and inference costs.
  - Implemented a **long-term user memory layer on MongoDB** (rule-based writes + LLM summarization) and automated operational workflows using **n8n** and local **Ollama** models.

- **Software Development Engineer Intern** &nbsp;|&nbsp; *Nov 2025 – May 2026*
  - Engineered modular **Node.js / Express.js RESTful APIs** (controllers, services, middleware) with stateless authentication, rate limiting, and centralized validation &amp; error handling.
  - Optimized MongoDB aggregation pipelines, indexing strategies, and in-process configuration caching — **reducing query latency by 30%**.
  - Built ranking and discovery logic for the main listing page using MongoDB aggregations balancing language relevance and trust signals.

---

## Personal Projects

<table>
  <tr>
    <td width="58%" valign="top">
      <h3>1. Candex — Multi-Tenant AI Job Automation &amp; Resume Studio</h3>
      <p>
        End-to-end multi-user SaaS platform that discovers jobs across pluggable portals, scores JD fit, extracts HR contacts, and generates ATS-tailored resumes with anti-hallucination guardrails.
      </p>
      <ul>
        <li><strong>Job Ingestion Engine:</strong> Shared deduplicated pool (SHA-256 fingerprinting + 45-day TTL) with <strong>9+ pluggable adapters</strong> (Greenhouse, Lever, Ashby, Remotive, Arbeitnow, Adzuna, RSS, Apify, custom HTTP).</li>
        <li><strong>Multi-Provider AI Router:</strong> Routes <code>User BYOK → Gemini → Groq → OpenAI</code> with <strong>AES-256-GCM</strong> encrypted keys, 2-stage deterministic pre-filtering, and anti-hallucination resume validation.</li>
        <li><strong>ATS Resume Studio &amp; Alerts:</strong> BlockNote rich editor, Original vs Tailored diffs, zero-Chrome <strong>PDFKit &amp; DOCX</strong> exports across 3 templates, <strong>Socket.IO</strong> live sync, <strong>Apollo GraphQL</strong> stats, and <strong>Telegram / Brevo</strong> alerts.</li>
      </ul>
      <p>
        <a href="https://candex-frontend.vercel.app">Live App</a> •
        <a href="https://github.com/sikandrahere/candex-backend">Backend Repo</a> •
        <a href="https://github.com/sikandrahere/candex-frontend">Frontend Repo</a>
      </p>
    </td>
    <td width="42%" valign="top">
      <h3>2. Candex Chrome Extension (MV3)</h3>
      <p>
        Browser automation companion built on <strong>Chrome Manifest V3</strong> for 1-click import from LinkedIn, Naukri, Indeed, and Wellfound with candidate form autofill directly from Master Resume JSON.
      </p>
      <hr />
      <h3>3. CKNDR Developer Portfolio</h3>
      <p>
        Interactive personal portfolio built with <strong>Next.js 15, Tailwind CSS, and Framer Motion</strong> featuring neural canvas backdrops, <code>⌘K</code> command palette, interactive terminal simulations, and SEO/OG routes.
      </p>
      <p>
        <a href="https://github.com/sikandrahere/CKNDR-PORTFOLIO">Portfolio Repo</a>
      </p>
    </td>
  </tr>
</table>

---

## Technical Skills

<div align="center">

![Skill Icons](https://skillicons.dev/icons?i=ts,js,nodejs,express,nextjs,react,tailwind,redux,graphql,mongodb,redis,mysql,docker,aws,git,postman&perline=8)

</div>

| Domain | Technologies |
| :--- | :--- |
| **Generative AI &amp; LLMs** | `LangGraph` `LangChain` `AI Agents` `Tool Calling` `LangSmith` `OpenAI API` `Gemini API` `Claude API` `Few-Shot Prompting` `n8n` `Ollama` |
| **Back-End &amp; Queues** | `Node.js` `Express.js` `TypeScript` `JavaScript (ES6+)` `RESTful APIs` `GraphQL (Apollo)` `BullMQ` `Microservices` `Socket.IO` `JWT / OAuth 2.0 / RBAC` `Rate Limiting` |
| **Databases &amp; Storage** | `MongoDB (Aggregation Pipelines, Indexing & TTL)` `Redis` `MySQL` `Cloudinary` `AWS S3` |
| **Front-End** | `Next.js (App Router)` `React.js` `Tailwind CSS` `Mantine UI` `Zustand` `Redux Toolkit` `Framer Motion` |
| **Tools, Testing &amp; Cloud** | `Docker` `AWS (EC2, ECS)` `Git & GitHub` `Postman` `Unit Testing (node:test)` |

---

## Education

- **Bachelor of Technology (B.Tech) in Computer Science &amp; Engineering**  
  *Shri Bhawani Niketan Institute of Technology and Management, Jaipur, Rajasthan* &nbsp;|&nbsp; `Nov 2020 – Jan 2025`

---

## GitHub Activity

<div align="center">
  <img height="168" src="https://github-readme-stats.vercel.app/api?username=sikandrahere&show_icons=true&theme=tokyonight&hide_border=true&bg_color=050816&title_color=6366f1&icon_color=22d3ee&text_color=cbd5e1" alt="Sikandra GitHub Stats" />
  <img height="168" src="https://github-readme-stats.vercel.app/api/top-langs/?username=sikandrahere&layout=compact&theme=tokyonight&hide_border=true&bg_color=050816&title_color=6366f1&text_color=cbd5e1" alt="Top Languages" />
</div>
