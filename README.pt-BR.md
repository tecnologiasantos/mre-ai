<p align="center">
  <img src="assets/logo.png" alt="MRE·AI — Motor de Avaliação de Currículos" width="560">
</p>

<p align="center">
  <b>Uma descrição de vaga + até 50 currículos → um ranking explicado, pronto para a entrevista.</b><br>
  O motor de avaliação de currículos da <a href="https://tecnologiasantos.com">Tecnologia Santos</a>.
</p>

<p align="center">
  <a href="https://tecnologiasantos.com/mre-ai/"><img alt="Teste grátis" src="https://img.shields.io/badge/teste%20gr%C3%A1tis-3%20compara%C3%A7%C3%B5es%20%C2%B7%2014%20dias%20%C2%B7%20sem%20cart%C3%A3o-5B3FE3"></a>
  <img alt="Idiomas" src="https://img.shields.io/badge/app-PT%20%C2%B7%20EN%20%C2%B7%20ES-111111">
  <img alt="Feito com" src="https://img.shields.io/badge/feito%20com-Cloudflare%20Workers%20%2B%20Claude-F38020">
  <img alt="Privacidade" src="https://img.shields.io/badge/privacidade-LGPD%20desde%20o%20projeto-2E7D32">
</p>

<p align="center">
  🇺🇸 <a href="README.md">Read in English</a> ·
  <a href="https://tecnologiasantos.com/mre-ai/">Teste grátis</a> ·
  <a href="docs/architecture.md">Arquitetura</a> ·
  <a href="docs/security-privacy.md">Segurança e privacidade</a> ·
  <a href="CHANGELOG.md">Novidades</a> ·
  <a href="https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg">YouTube</a>
</p>

---

<p align="center">
  <img src="assets/mre-ai-demo.gif" alt="MRE·AI em 30 segundos: critérios, ranking com evidências, privacidade" width="800">
</p>

## Assista à visão geral

<p align="center">
  <a href="https://youtu.be/qvaR6Y36c1g"><img src="assets/video-overview-pt-br.png" alt="Vídeo de visão geral do MRE·AI no YouTube" width="640"></a><br>
  <sub>▶️ <a href="https://youtu.be/qvaR6Y36c1g">MRE·AI: recrutamento completo com IA | Visão geral</a> (2:41) · <a href="https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg?sub_confirmation=1">Inscreva-se no canal</a></sub>
</p>

## Por que o MRE·AI

A triagem é onde o recrutador perde a maior parte da semana. O MRE·AI lê cada currículo pelos **seus** critérios, sempre do mesmo jeito, e mostra **por que** cada candidato recebeu a nota — com trechos do próprio currículo como evidência. A decisão continua sendo das pessoas.

- **Consistente** — todos os currículos avaliados pelos mesmos critérios e pesos; quem não tem um requisito obrigatório é sinalizado, não escondido.
- **Explicável** — pontos fortes, lacunas e as palavras exatas do currículo por trás de cada nota.
- **Privado desde o projeto** — os dados pessoais são retirados **no navegador**, antes de o currículo chegar à IA; idade, gênero, nacionalidade e foto nunca entram na nota. O texto do currículo não fica guardado depois da comparação.
- **Protegido contra manipulação** — uma camada extra de segurança detecta texto oculto e instruções escondidas para a IA dentro dos currículos.
- **Feito para equipes** — papéis, registro de auditoria, um link único para a banca e fichas de entrevista.

## O que ele faz

| | |
|---|---|
| <img src="assets/criteria.png" alt="Critérios e pesos"> **Seus critérios, seus pesos**<br>Sugeridos a partir da vaga, editáveis, com critérios eliminatórios. | <img src="assets/ranking.png" alt="Ranking com evidências"> **Ranking com evidências**<br>Nota, aderência, pontos fortes, lacunas e trechos do currículo. |
| <img src="assets/privacy.png" alt="Privacidade em primeiro lugar"> **Privacidade em primeiro lugar**<br>Dados pessoais retirados no seu navegador; nunca entram na nota. | <img src="assets/interview-questions.png" alt="Perguntas de entrevista"> **Perguntas de entrevista por candidato**<br>Confirmar o que o currículo diz, investigar lacunas, incluir as da sua empresa. |
| <img src="assets/panel-link.png" alt="Um link para a banca"> **Um link para a banca inteira**<br>Cada avaliador responde por si; você vê o consenso. | <img src="assets/scorecards-stages.png" alt="Fichas e etapas"> **Fichas de entrevista e etapas**<br>Da triagem à entrevista, proposta e contratação. |
| <img src="assets/teams-audit.png" alt="Equipes e auditoria"> **Feito para equipes de recrutamento**<br>Titular, administradores e recrutadores, com auditoria e exportação em CSV/PDF. | **E mais**<br>• Raio-X da vaga (clareza, termos excludentes)<br>• Vagas com endereço próprio para receber currículos por e-mail<br>• "Meu dia": o que precisa de atenção hoje<br>• Chat de ajuda com agentes de IA e chamados<br>• Bônus por indicação de outras empresas |

## Como funciona

```mermaid
flowchart LR
    A["📄 Descrição da vaga<br/>+ até 50 currículos<br/>(PDF · DOCX · TXT)"] --> B["🔒 Navegador<br/>anonimiza os currículos<br/>verifica texto oculto"]
    B --> C["🛡️ Camada de segurança<br/>remove caracteres invisíveis<br/>e instruções escondidas"]
    C --> D["🤖 Motor de avaliação<br/>nota 0–4 por critério<br/>com evidência do currículo"]
    D --> E["📊 Ranking<br/>nota · aderência · lacunas<br/>perguntas de entrevista"]
    E --> F["👥 Banca<br/>link compartilhado · fichas<br/>etapas"]
```

A nota é transparente: **Σ(peso × nota) ÷ Σ(peso × 4) × 100**. Um 0 ou 1 em critério obrigatório limita a nota a 49 — o candidato continua visível no ranking, sinalizado.

Mais detalhes em [docs/architecture.md](docs/architecture.md).

## Planos

| | |
|---|---|
| **Teste grátis** | 3 comparações (até 5 currículos cada) · 14 dias · sem cartão |
| **Essencial · Profissional · Equipe** | Mensal, trimestral ou anual · em reais no Brasil, em dólar no exterior |
| **Agência** | Para consultorias de RH que fazem triagem para vários clientes |

Preços atualizados: **[tecnologiasantos.com/mre-ai](https://tecnologiasantos.com/mre-ai/)**.

## Por dentro

- **Serverless na Cloudflare** — Workers, D1 (SQLite) e KV; nenhum servidor para manter.
- **Claude, da Anthropic**, como modelo de avaliação, com teto de custo diário aplicado pelo próprio motor.
- **Stripe** para cartão, boleto e Pix; **Resend** para os e-mails enviados e recebidos.
- **Testes automáticos** em cada pull request, com banco em memória e serviços externos simulados.
- **Chaves de recurso** para liberar novidades primeiro aos clientes do piloto.

## Sobre este repositório

Esta é a **vitrine pública** do MRE·AI: documentação, telas, arquitetura e novidades. O código-fonte do produto é privado.

- 🐞 Encontrou uma falha de segurança? Veja [SECURITY.md](SECURITY.md).
- 💬 Dúvidas, demonstrações ou parcerias: **support@tecnologiasantos.com** · [LinkedIn](https://www.linkedin.com/in/tecnologiasantos) · [YouTube](https://www.youtube.com/channel/UCcWshNepHTIfWxXY-3ZU8Eg)

<sub>© 2026 Tecnologia Santos. Todos os direitos reservados. MRE·AI é um produto da Tecnologia Santos.</sub>
