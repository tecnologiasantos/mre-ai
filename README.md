<p align="center">
  <img src="assets/logo.png" alt="MRE·AI — Resume Evaluation Engine" width="560">
</p>

<p align="center">
  <b>One job description + up to 50 CVs → one ranked, explained shortlist.</b><br>
  The resume evaluation engine by <a href="https://tecnologiasantos.com">Tecnologia Santos</a>.
</p>

<p align="center">
  <a href="https://tecnologiasantos.com/mre-ai/"><img alt="Free trial" src="https://img.shields.io/badge/free%20trial-3%20comparisons%20%C2%B7%2014%20days%20%C2%B7%20no%20card-5B3FE3"></a>
  <img alt="Languages" src="https://img.shields.io/badge/app-PT%20%C2%B7%20EN%20%C2%B7%20ES-111111">
  <img alt="Built on" src="https://img.shields.io/badge/built%20on-Cloudflare%20Workers%20%2B%20Claude-F38020">
  <img alt="Privacy" src="https://img.shields.io/badge/privacy-LGPD%20by%20design-2E7D32">
</p>

<p align="center">
  🇧🇷 <a href="README.pt-BR.md">Leia em português</a> ·
  <a href="https://tecnologiasantos.com/mre-ai/">Try it free</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/security-privacy.md">Security &amp; privacy</a> ·
  <a href="CHANGELOG.md">Changelog</a> ·
  <a href="https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg">YouTube</a>
</p>

---

<p align="center">
  <img src="assets/mre-ai-demo.gif" alt="MRE·AI in 30 seconds: criteria, ranking with evidence, privacy" width="800">
</p>

## Watch the overview

<p align="center">
  <a href="https://youtu.be/qvaR6Y36c1g"><img src="assets/video-overview-pt-br.png" alt="MRE·AI overview video on YouTube" width="640"></a><br>
  <sub>▶️ <a href="https://youtu.be/qvaR6Y36c1g">MRE·AI: complete recruiting with AI — overview</a> (2:41, in Portuguese) · <a href="https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg?sub_confirmation=1">Subscribe to the channel</a></sub>
</p>

## Why MRE·AI

Screening is where recruiters lose most of their week. MRE·AI reads every CV against **your** criteria, the same way every time, and shows **why** each candidate got their score — with quotes from the CV as evidence. People stay in charge of every decision.

- **Consistent** — every CV is rated on the same criteria and weights; a missing must-have is flagged, not hidden.
- **Explainable** — strengths, gaps and the exact CV words behind each rating.
- **Private by design** — personal identifiers are removed **in the browser**, before the CV reaches the AI; age, gender, nationality and photo are never part of the score. CV text is not kept after the comparison.
- **Safe against manipulation** — an extra security layer detects hidden text and instructions aimed at the AI inside CVs.
- **Built for teams** — roles, audit log, a shared link for the hiring panel, and interview scorecards.

## What it does

| | |
|---|---|
| <img src="assets/criteria.png" alt="Criteria and weights"> **Your criteria, your weights**<br>Suggested from the job text, editable, with knock-out criteria. | <img src="assets/ranking.png" alt="Ranking with evidence"> **Ranking with evidence**<br>Score, fit, strengths, gaps and CV quotes for each candidate. |
| <img src="assets/privacy.png" alt="Privacy first"> **Privacy first**<br>Personal data removed in your browser; never part of the score. | <img src="assets/interview-questions.png" alt="Interview questions"> **Interview questions per candidate**<br>Verify claims, probe gaps, add your company's own. |
| <img src="assets/panel-link.png" alt="One link for the panel"> **One link for the whole panel**<br>Each reviewer answers on their own; you see the consensus. | <img src="assets/scorecards-stages.png" alt="Scorecards and stages"> **Scorecards and stages**<br>From screening to interview, offer and hired. |
| <img src="assets/teams-audit.png" alt="Teams and audit"> **Built for hiring teams**<br>Account holder, administrators and recruiters, with an audit log and CSV/PDF export. | **And more**<br>• Job description analysis (clarity, excluding wording)<br>• Jobs with their own address to receive CVs by e-mail<br>• "My day": what needs attention today<br>• Help chat with AI support agents and tickets<br>• Referral bonus for companies that invite others |

## How it works

```mermaid
flowchart LR
    A["📄 Job description<br/>+ up to 50 CVs<br/>(PDF · DOCX · TXT)"] --> B["🔒 Browser<br/>anonymizes CVs<br/>checks hidden text"]
    B --> C["🛡️ Security layer<br/>removes invisible<br/>characters & injected<br/>instructions"]
    C --> D["🤖 Evaluation engine<br/>rates each criterion 0–4<br/>with CV evidence"]
    D --> E["📊 Ranked shortlist<br/>score · fit · gaps<br/>interview questions"]
    E --> F["👥 Hiring panel<br/>shared link · scorecards<br/>stages"]
```

The score is transparent: **Σ(weight × rating) ÷ Σ(weight × 4) × 100**. A 0 or 1 on a required criterion caps the score at 49 — the candidate stays visible in the ranking, flagged.

More detail in [docs/architecture.md](docs/architecture.md).

## Plans

| | |
|---|---|
| **Free trial** | 3 comparisons (up to 5 CVs each) · 14 days · no credit card |
| **Essential · Professional · Team** | Monthly, quarterly or yearly · BRL in Brazil, USD elsewhere |
| **Agency** | For HR consultancies that screen for several clients |

Current prices: **[tecnologiasantos.com/mre-ai](https://tecnologiasantos.com/mre-ai/)**.

## Under the hood

- **Serverless on Cloudflare** — Workers, D1 (SQLite) and KV; no servers to patch.
- **Claude by Anthropic** as the evaluation model, with a daily cost ceiling enforced by the engine itself.
- **Stripe** for card, boleto and Pix (Brazil); **Resend** for transactional and inbound e-mail.
- **Automated tests in CI** on every pull request, with an in-memory database and fake external services.
- **Feature switches** to roll out new features to pilot customers first.

## About this repository

This is the **public showcase** of MRE·AI: documentation, screenshots, architecture and release notes. The product's source code is private.

- 🐞 Found a security issue? See [SECURITY.md](SECURITY.md).
- 💬 Questions, demos or partnerships: **support@tecnologiasantos.com** · [LinkedIn](https://www.linkedin.com/in/tecnologiasantos) · [YouTube](https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg)

<sub>© 2026 Tecnologia Santos. All rights reserved. MRE·AI is a product of Tecnologia Santos.</sub>
