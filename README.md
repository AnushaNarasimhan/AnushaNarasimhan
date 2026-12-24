# Anusha Narasimhan

**Senior Applied AI Engineer** · Chennai, India

I build AI systems that hold up after the demo: retrieval over governed data, bounded tool calls instead of open-ended model access, structured outputs, human-in-the-loop review, and evals that catch regressions before users do.

14 years across Backend Engineering, Data Platforms, DevOps and Test Automation, with recent experience in Applied AI, which is why I settle the data contract, the failure modes and the observability before I touch the prompt.

[LinkedIn](https://www.linkedin.com/in/anusha-narasimhan/) · [anushanarasimhan@yahoo.co.in](mailto:anushanarasimhan@yahoo.co.in) · [Read With Anu](https://www.readwithanu.com/)

---

## Featured

### [personal-library-mcp](https://github.com/AnushaNarasimhan/personal-library-mcp) — ask an AI assistant about your own reading life

A local-first MCP server. Import a Goodreads or StoryGraph export, Kindle clippings, or a folder of Markdown notes into one SQLite file, then query it from any MCP-capable assistant. Nothing leaves your machine except the bounded results the model needs to answer.

The interesting part isn't the question. It's everything built around it:

| Design choice | What it means in practice |
|---|---|
| **Bounded answers** | Results come back capped, so the assistant answers from what it was handed — or says it found nothing — instead of filling the gap with a guess. |
| **Secure by default** | Every write tool starts disabled behind explicit `[scopes]` config, and a written threat model states what the server does *not* defend against. |
| **Tested adversarially** | Integration tests cover prompt injection, scope gating and *no outbound network*. Every tool call lands in a local audit log that records what was asked and how many results came back — not note text. |
| **Evaluated, not vibe-checked** | 36 eval cases against a deterministic fixture library; latest run, **97% tool-selection accuracy and 97% answer correctness**. |
| **CI as a gate** | ruff, mypy, unit and integration suites on Python 3.11 and 3.12, plus `pip-audit` on every push. |

---

## Recent work

**AI transformation, Gen Digital** — Applied AI for non-technical teams

Partner with HR, marketing and customer-experience stakeholders to map existing workflows and decide what is worth building: options analysis, POCs and thin pilots taken through to production — design, AI-assisted full-stack build, deployment, evals, testing and maintenance. Also takes over stakeholder-built prototypes, including vibe-coded ones, and hardens them for production: reducing model cost, adding guardrails and evals, and replacing LLM calls with plain automation where an LLM was never needed.

**Earlier, at Gen Digital / NortonLifeLock / Symantec**

- 100+ TB of GCP batch and streaming pipelines for Norton, Avast, Avira and LifeLock telemetry, feeding analytics for three business units and two partners
- Java/Spring microservices for the Norton eStore, where CI/CD and test automation took release cadence from quarterly to bi-weekly
- A BDD suite plus manual tester-to-SDET training that reached 100% in-sprint automation
- Roughly $10K a year of ELK spend removed through snapshot optimization and obsolete-node cleanup
- Full-stack work on the Norton Management Portal, and on Symantec Workspace Streaming & Virtualization (now end-of-life)

---

## Stack

- **AI** — Vertex AI, RAG, structured outputs, evals and LLM-as-judge, MCP, human-in-the-loop design
- **Data** — BigQuery, Airflow, Kafka, PySpark, SQL, batch and streaming ETL
- **Platform** — GCP, AWS, Python, FastAPI, Node.js, React, Java, Docker, Jenkins, Terraform
- **Quality** — Cucumber/Gherkin BDD, prompt-injection testing, CI/CD quality gates, test-data design

---

## Patents & publication

Inventor on 8 pending U.S. patent applications in AI, cybersecurity and identity protection:

- "Password Protection" — `19/451,270`, filed Jan 2026
- "Identity Protection" — `19/451,258`, filed Jan 2026
- "Systems and Methods for Blocking Multifactor Authentication" — `19/345,479`, filed Sep 2025
- "Systems and Methods for Modifying Video Feeds" — `19/170,620`, filed Apr 2025
- "Systems and Methods for Detecting Artificially Created Videos" — `19/093,325`, filed Mar 2025
- "Systems and Methods for Detecting Malicious Callers" — `19/082,789`, filed Mar 2025
- "Secure Mobile Password Management" — `16/001,486`, filed Jun 2018
- "Systems and Methods for Thwarting a Shoulder-Surfing Attack" — `15/914,309`, filed Mar 2018

*"Three Dimensional Lock for Mobile Security"* — published July 2017 in IP.com's prior art database ([IPCOM/000250451](https://priorart.ip.com/IPCOM/000250451)).

---

## Certifications & education

- **Google Cloud Generative AI Leader** (2026) · **Google Cloud Digital Leader** (2024)
- **M.Tech., Software Systems** (Data Analytics) — BITS Pilani, 2022–2024
- **B.Tech., Information Technology** — Anna University, 2008–2012
- Artificial Intelligence and Deep Learning, IIT Roorkee (2023) · Advanced Cybersecurity Program, Stanford (2022)

---

## Community

- Core committee, Symantec Women's Action Network (2013–2019)
- Technical committee, Grace Hopper Celebration India (2014, 2015)
- Program manager: Symantec Chennai Technical Conference (2015), site anniversary event (2017)
- Co-founder and secretary, Symantec Toastmasters Club (2016)

---

## Beyond the day job

Avid reader and book reviewer. I read an eclectic mix, and all genres except horror and modern poetry are my cup of tea — although I keep making exceptions and reviewing them anyway. If you want to talk about something you're reading (or abandoned) consider this an open invitation. I'd love to hear from a fellow bibliophile.

[readwithanu.com](https://www.readwithanu.com/) · [Goodreads](https://www.goodreads.com/anushanarasimhan)

---

*Happy to talk about applied AI, data platforms and books — and open to Senior/Staff Applied AI roles.*
