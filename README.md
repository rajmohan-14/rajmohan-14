<div align="center">

<img src="assets/banner.svg" alt="Raj Mohan — Backend & AI Engineer. An event travelling through API, Kafka, workers, LLM and alerts." width="100%" />

<a href="https://www.linkedin.com/in/rajmohan14"><img src="https://img.shields.io/badge/LinkedIn-rajmohan14-1f2937?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://rajmohan14.vercel.app"><img src="https://img.shields.io/badge/Portfolio-rajmohan14.vercel.app-1f2937?style=flat-square&logo=vercel&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:rajmohan14k@gmail.com"><img src="https://img.shields.io/badge/Email-rajmohan14k%40gmail.com-1f2937?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

I like building the parts of a backend that do the heavy lifting: event pipelines on Kafka, async APIs in FastAPI and Django, background workers on Celery and Redis, and LLM features grounded in real application data.

- Final-year B.E. in Information Science & Engineering at **SJB Institute of Technology, Bengaluru** (2027)
- **2× state-level hackathon winner** — CodeCarnage 2025 and Axiom 2025
- Contributor to open source: merged fix in [**potpie-ai/potpie**](https://github.com/potpie-ai/potpie/pull/1133)
- Looking for **backend / applied AI internships** from January 2027

---

## Featured projects

### [PulseAI](https://github.com/rajmohan-14/pulseai) — AI-integrated, event-driven backend
`FastAPI` `Apache Kafka` `PostgreSQL` `Redis` `Celery` `FAISS` `Groq (Llama 3)` `Docker` `Prometheus` `Grafana`

- Every user action is published to Kafka and processed by a consumer worker, so the API never blocks on downstream work.
- An LLM classifies each event as critical, warning or info; events are embedded with SentenceTransformers into FAISS and can be queried in plain English through a RAG endpoint.
- JWT access/refresh tokens with role-based access, async SQLAlchemy 2.0 on PostgreSQL, Celery + Redis for emails and an hourly AI digest via Celery Beat.
- Six supporting services run under Docker Compose, with Prometheus metrics and Grafana dashboards.

```mermaid
flowchart LR
    C([Client]) -->|JWT| A[FastAPI]
    A -->|publish| K[(Kafka<br/>user-events)]
    K --> W[Consumer worker]
    W -->|classify severity| L[Groq LLM]
    W -->|embed| F[(FAISS)]
    W --> Q[Celery + Redis<br/>emails · hourly digest]
    A -->|RAG question| F
    A --> P[(PostgreSQL)]
    A -.->|/metrics| M[Prometheus → Grafana]
```

### [Exam Integrity Monitor](https://github.com/rajmohan-14/exam-integrity-monitor) — real-time proctoring
`Django` `Django Channels` `WebSockets` `Daphne` `Celery` `Redis` `ReportLab`

- Streams browser events (tab switches, copy/paste, focus loss) over WebSockets and updates a per-session trust score live.
- Flags a session when the score drops below the examiner's threshold and sends an alert through a Celery task.
- Live examiner dashboard, Student/Examiner roles, webcam snapshots, per-student PDF integrity reports and scheduled auto-submission of expired exams.

### [URL Shortener](https://github.com/rajmohan-14/url-shortener) — small service, real design choices
`FastAPI` `PostgreSQL` `Redis` `SQLAlchemy`

- Snowflake-style ID generator (timestamp, machine and sequence bits) for collision-free short codes.
- Redis read-through cache with a TTL that degrades gracefully to the database if Redis is unavailable.

### [Travel Itinerary Planner](https://github.com/rajmohan-14/Travel-itinerary) — trip planning web app
`Django` `OpenWeatherMap API` `Geoapify API`

- Email OTP login, trip creation and a trip dashboard.
- Pulls live weather, nearby attractions, hotels and travel distance for each destination from external APIs.

---

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=python,fastapi,django,postgres,redis,kafka,docker,githubactions,prometheus,grafana,git&theme=dark" alt="Tech stack icons" />
</p>

| Area | Tools |
| --- | --- |
| **Languages** | Python, SQL, C++, Java, JavaScript, HTML/CSS |
| **Backend** | FastAPI, Django, Django REST Framework, Django Channels, Celery, SQLAlchemy (async), Pydantic, REST APIs, WebSockets, JWT / RBAC |
| **Data & messaging** | PostgreSQL, Redis, Apache Kafka, MySQL, MongoDB, SQLite |
| **AI / LLM** | LLM integration (Groq, Llama 3), RAG, FAISS, SentenceTransformers, semantic search, NumPy, Pandas |
| **DevOps & tooling** | Docker, Docker Compose, GitHub Actions, Prometheus, Grafana, Git, Postman |

---

## GitHub activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=rajmohan-14&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=rajmohan-14&theme=github" height="165" alt="GitHub stats" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=rajmohan-14&theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=rajmohan-14&theme=github" height="165" alt="Top languages by commit" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com?user=rajmohan-14&theme=github-dark-blue&hide_border=true&background=0D1117" />
  <img src="https://streak-stats.demolab.com?user=rajmohan-14&hide_border=true&ring=6366F1&fire=38BDF8&currStreakLabel=6366F1" alt="Contribution streak" />
</picture>

<sub>Language chart is based on commits to my public repositories.</sub>

</div>

---

## Certifications

- **AWS Cloud Technical Essentials** — Amazon Web Services (Coursera), April 2026 · [verify](https://coursera.org/verify/6MRYJECK3Q2Z)

---

<div align="center">
<sub>Open to backend and applied AI internships — the quickest way to reach me is <a href="mailto:rajmohan14k@gmail.com">rajmohan14k@gmail.com</a>.</sub>
</div>
