<div align="center">
 
# Hi, I'm Revanth 👋
 
### Software Engineer · Backend & Applied AI
 
I build the backend systems that let AI work safely with real, regulated data.
 
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/revanth-padala/)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:revanthpadala18@gmail.com)
![Boston](https://img.shields.io/badge/Boston,_MA-Open_to_relocate-24292e?style=for-the-badge)
 
</div>
 
---
 
I've spent four years on the parts of software people don't notice until they break: event pipelines that can't lose a message, APIs that can't leak a client's data, and releases that can't take production down. My work today sits where those meet AI. I build LangGraph agents and RAG systems for financial advisors, and they're designed so a model can help with a request without ever seeing data it shouldn't.
 
I work mostly in **Java and Spring Boot** for core services and **Python** for AI, and I care about measuring things: latency budgets, evaluation gates, and tests that prove a failure mode is handled rather than assumed.
 
## 🧭 What I work on
 
| | |
|---|---|
| ⚡ **Event-driven backends** | Kafka pipelines with idempotency, retries and replay, built so that retries never turn into duplicates |
| 🤖 **Production AI agents** | LangGraph workflows, hybrid RAG, MCP tool access and human approval before any write |
| 🔐 **Secure data access** | Row-level security, entitlement-aware retrieval, and PII masked before anything reaches a model |
| 📏 **Quality you can measure** | CI gates for groundedness and tool accuracy, contract tests, and canary releases |
 
## 💼 Where I've worked
 
| | Role | What I'm proudest of |
|---|---|---|
| **JPMorgan Chase** <br><sub>2025 – now</sub> | Software Engineer, AI Platform | Agents that cut advisor handling time **35%**, with **zero** authorization failures across 400+ security tests |
| **Intuit** <br><sub>2024 – 2025</sub> | Software Engineer Co-op | TurboTax Live expert matching, with p95 cut from **780ms → 350ms** for peak season |
| **Cognizant** <br><sub>2021 – 2023</sub> | Software Engineer | Timekeeping services running **2.5M+ transactions a month** at 99.95% uptime |
 
## 🚀 Featured projects
 
### [Resilient Distributed Payment Gateway](https://github.com/RevanthPadala/payment-gateway)
Payments fail in predictable ways: duplicate submissions, messages lost between services, and providers that slow down instead of failing cleanly. This gateway is built to handle all three.
 
```mermaid
flowchart LR
    C[Client] -->|request + idempotency key| A[Payment API]
    A -->|lock| R[(Redis)]
    A -->|ledger + outbox, one transaction| P[(PostgreSQL)]
    P -->|outbox relay| K{{Kafka}}
    K --> W[Workers]
    W --> F{Failover router}
    F -->|healthy| P1[Provider A]
    F -->|degraded| P2[Provider B]
```
 
**99.9%+** completion under provider failure · **0** lost events in crash tests · **0** duplicate charges under concurrent retries
<sub>Java · Spring Boot · Kafka · PostgreSQL · Redis · Resilience4j</sub>
 
### [AI Issue Automation](https://github.com/RevanthPadala/Agentic_AI_IssueAutomation)
Maintainers of busy open-source repos spend hours sorting duplicate issues before they get to real bugs. This agent handles the sorting and leaves the decisions to people.
 
```mermaid
flowchart LR
    G[New GitHub issue] --> CR{LLM cascade router}
    CR --> HR[Hybrid retrieval<br/>Pinecone + BM25]
    HR --> D{Duplicate?}
    D -->|yes| X[Link existing issue]
    D -->|no| LG[LangGraph agent<br/>labels + draft reply]
    LG --> H[Maintainer review]
```
 
**92%** duplicate recall · **91%** label accuracy · **< $0.01** per issue, 80% cheaper than a single large model
<sub>Python · LangGraph · FastAPI · Pinecone · Redis · Langfuse</sub>
 
## 🛠️ Toolbox
 
<p>
  <img src="https://skillicons.dev/icons?i=java,spring,python,fastapi,kafka,postgres,redis,dynamodb,aws,docker,kubernetes,terraform,jenkins,githubactions" alt="Java, Spring, Python, FastAPI, Kafka, PostgreSQL, Redis, DynamoDB, AWS, Docker, Kubernetes, Terraform, Jenkins, GitHub Actions"/>
</p>
 
**Also:** LangGraph · RAG · MCP · Azure OpenAI · OpenSearch · pgvector · Pinecone · Langfuse · Resilience4j · Argo CD · Pact · JUnit
 
## 🎓 Education
 
**M.S. Information Systems (Computer Software Engineering)**, Northeastern University, 2025
 
---
 
<div align="center">
<sub>I'm open to backend and applied AI engineering roles. The best way to reach me is <a href="mailto:revanthpadala18@gmail.com">email</a>.</sub>
</div>
 
