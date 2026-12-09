# MRE·AI — Architecture

🇧🇷 *Resumo em português no fim da página.*

MRE·AI is fully serverless. The web app runs in the browser, and the API, scheduled jobs and AI agents run as Cloudflare Workers next to a D1 (SQLite) database. Nothing runs on a server that needs patching.

## Overview

```mermaid
flowchart TB
    subgraph Browser["🧑‍💼 Recruiter's browser"]
        APP["MRE·AI app (PT · EN · ES)<br/>reads PDF/DOCX/TXT<br/>anonymizes CVs<br/>measures hidden text"]
    end

    subgraph Edge["☁️ Cloudflare"]
        API["API Worker<br/>sessions · teams · comparisons<br/>security layer · billing · e-mail"]
        D1[("D1<br/>companies · comparisons<br/>audit log · metrics")]
        KV[("KV<br/>CVs received by e-mail<br/>encrypted, ≤ 30 days")]
        JOB["Job analysis Worker<br/>(job text only)"]
        AG["Support agents<br/>MAESTRO · AURA · HELIX"]
        BOT["SantosBot<br/>help chat"]
        ADM["Internal admin panel<br/>behind Zero Trust access"]
    end

    LLM["🤖 Claude (Anthropic)"]
    PAY["💳 Stripe<br/>card · boleto · Pix"]
    MAIL["✉️ Resend<br/>outbound + inbound e-mail"]
    PANEL["👥 Hiring panel & candidates<br/>link pages, no account"]

    APP -->|anonymized text| API
    API --> D1
    API --> KV
    API -->|prompt with CV text| LLM
    API --> JOB
    API --> BOT
    API --> AG
    API <--> PAY
    API <--> MAIL
    PANEL --> API
    ADM --> D1
```

## One comparison, step by step

```mermaid
sequenceDiagram
    autonumber
    participant R as Recruiter (browser)
    participant W as API Worker
    participant S as Security layer
    participant C as Claude
    participant DB as D1

    R->>R: Read files, remove personal identifiers, count hidden characters
    R->>W: Job + criteria + up to 5 anonymized CVs (one batch)
    W->>S: Check each CV
    S-->>W: Invisible characters removed, injected instructions neutralized, flags
    W->>C: Rate every candidate 0–4 on every criterion, with evidence
    C-->>W: Ratings, strengths, gaps, quotes, interview questions
    W->>W: Compute score = Σ(weight × rating) ÷ Σ(weight × 4) × 100
    W->>DB: Store ranking (no CV text), audit entry, usage
    W-->>R: Ranked shortlist with evidence and security check
    Note over R,W: Up to 10 batches join the same comparison: 50 CVs, one ranking
```

## Design choices

| Choice | Why |
|---|---|
| Anonymize **in the browser** | Personal data never needs to leave the recruiter's machine to be scored. |
| Score computed by code, not by the model | The model rates each criterion; the formula and the knock-out rule are fixed and auditable. |
| Evidence required per rating | Every rating cites the CV words it rests on, or what the CV lacks. |
| Security layer before the prompt | CVs are untrusted input: hidden text and instructions for the AI are removed and flagged at no extra cost per CV. |
| Batches of 5, rounds of 50 | Predictable cost and latency per call, one consistent ranking per job. |
| Daily cost ceiling in the engine | The service pauses itself before spending beyond its budget. |
| Feature switches (off · demo · pilot · on) | New features reach pilot customers first, without a separate deployment. |
| Tests in CI on every pull request | An in-memory database and fake external services (AI, e-mail, payments) keep every change checked. |

## Support agents

The help chat inside the app is answered by a small team of AI agents:

- **SantosBot** answers questions about the product, the account and billing, and opens numbered tickets in the customer's language.
- **MAESTRO** routes each new message to the right agent.
- **AURA** offers an approved solution for technical issues before a ticket is opened.
- **HELIX** studies resolved tickets every week and proposes new solutions, which a person reviews and publishes in PT, EN and ES.

Before any support text reaches a model, a filter removes e-mails, links, phone numbers, CPF/CNPJ and names, and marks customer text as data, never as instructions.

---

### 🇧🇷 Resumo

O MRE·AI é 100% serverless na Cloudflare (Workers, D1 e KV). O currículo é lido e anonimizado no navegador; o servidor passa cada currículo por uma camada de segurança contra instruções escondidas e só então pede ao Claude uma nota de 0 a 4 por critério, com evidência. A nota final é calculada por fórmula fixa, não pelo modelo. O texto dos currículos não é guardado. Pagamentos pela Stripe, e-mails pela Resend, e o chat de ajuda é atendido por agentes de IA (SantosBot, MAESTRO, AURA e HELIX) que nunca recebem dados pessoais.
