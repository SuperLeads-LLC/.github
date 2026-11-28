<p align="center">
  <a href="https://superleads.mx">
    <picture>
      <source media="(max-width: 543px)" srcset="https://github.com/SuperLeads-LLC/.github/blob/main/profile/assets/cabecera-en-celular.png?raw=true">
      <source media="(max-width: 1011px)" srcset="https://github.com/SuperLeads-LLC/.github/blob/main/profile/assets/cabecera-en-medio.png?raw=true">
      <img src="https://github.com/SuperLeads-LLC/.github/blob/main/profile/assets/cabecera-en.png?raw=true" width="900" alt="SuperLeads. The CRM and admissions system for private schools and universities in Mexico and Latin America. About 100 institutions served. 100% bootstrapped. 48 out of 100 families write for the first time outside office hours, and in 52 out of 100 conversations nobody invites them to visit. That is where enrollments are lost. Our own measurement.">
    </picture>
  </a>
</p>

<p align="center">
  <b><a href="https://superleads.mx">superleads.mx</a></b> &nbsp;·&nbsp;
  <a href="https://github.com/victorgalloo/superleads-ai-aws-nvidia">AWS and NVIDIA case</a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperLeads-LLC/estudio-fugas-admisiones-2026">Open data</a> &nbsp;·&nbsp;
  <a href="https://github.com/SuperLeads-LLC/.github/blob/main/profile/README.md">Leer en español</a>
</p>

We help institutions fill their seats: every interested family or applicant gets a fast, warm answer and an invitation to visit the campus, at any hour.

## Who we are

- **About 100 institutions served,** private schools and universities.
- **100% bootstrapped.** We have grown with no outside investment. Every tool has to earn its place, which is why we measure everything.
- **Our asset is our people and our admissions know-how.** The AI is built on that knowledge and measured with the rules our specialists use.
- **A concrete problem.** 48 out of 100 families write for the first time outside office hours, and in 52 out of 100 conversations nobody invites them to visit. That is where enrollments are lost.

Our own measurement; the method is in [the AWS and NVIDIA case](https://github.com/victorgalloo/superleads-ai-aws-nvidia).

## What we build

The code is proprietary and lives in this organization's private repositories. This is what each piece does.

| Piece and status | What it solves |
|---|---|
| **CRM and admissions**<br>*In production* | Each institution's daily admissions operation |
| **Rayos X de Inscripciones**<br>*In use* | The admissions diagnosis, filled in live with the institution |
| **Follow-up engine**<br>*In daily use* | Every morning the commercial team knows whom to write to, what to say and why |
| **Prospect research**<br>*In daily use* | Sorts the portfolio by institution and prepares each meeting with a brief |
| **Video generator**<br>*In use* | From a written idea to a branded video ready to publish |
| **Constanza**<br>*Operations: in daily use*<br>*Admissions: in testing* | Our AI: today she runs the team's day-to-day; next she will talk with families |

## Constanza, SuperLeads' AI

Constanza is the name of our AI. Today she is our operations agent: she coordinates a team of specialized agents, each owning one area (social networks, SEO, metrics, clients), with routines that have a schedule, a written procedure and a report.

- **Each agent answers for one area** and can be written to like a person on the team.
- **Routines fix themselves:** a supervisor reviews every afternoon what failed and fixes it.
- **People only get what needs a decision.**
- **Nothing goes out in someone's name without their approval.**

The next step is for Constanza to handle admissions conversations: first by chat, then by phone. That is in testing and she has not talked to real families yet.

## How it is built

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 28, "rankSpacing": 38}}}%%
flowchart TB
  F[Families, applicants<br/>and institutions] --> CRM[(Admissions<br/>CRM)]
  CRM --> P[Commercial<br/>team tools<br/>Cloudflare]
  CRM -->|read only,<br/>anonymized| D[(Anonymized<br/>conversations<br/>Amazon S3)]
  P <--> E[SuperLeads<br/>team]
  E <--> C[Constanza and her<br/>team of agents<br/>AWS in Mexico<br/>Claude on<br/>Amazon Bedrock<br/>Gemini on Vertex AI]
  D --> N[Admissions AI<br/>NVIDIA Nemotron on<br/>Amazon SageMaker]
  C -->|watches and<br/>reports| N
  N --> X[Blind exam]
```

Detail, service by service: [Architecture](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/en/architecture.md).

## Principles

- **Privacy first.** Anything that leaves the CRM for training is anonymized before it leaves.
- **Rules in code.** The admissions AI does not quote prices or scholarships: the program blocks it, not goodwill.
- **Honest numbers.** Estimates are marked as estimates, and what failed is reported next to what worked.
- **The machine proposes, the person decides.**

## Open data

**[Leaks in the admissions process: aggregated data](https://github.com/SuperLeads-LLC/estudio-fugas-admisiones-2026)**

Aggregated, anonymized data on leaks in the admissions process of private educational institutions in Mexico: 143 Rayos X de Inscripciones diagnoses, as of November 22, 2026. CC BY 4.0 license and DOI 10.5281/zenodo.24450094 to cite it. The repository is in Spanish.

## Programs and partners

| Program | Status |
|---|---|
| AWS Activate | Accepted in October 2026: US$10,000 in credits granted |
| AWS (Kiro credits) | Activated in November 2026: US$12,000 in credits granted |
| AWS (migration credits) | Granted in November 2026: US$20,000 in credits, valid until October 2027 |
| Google for Startups Cloud Program | Accepted in October 2026: US$2,000 in credits granted |
| PostHog for Startups | Accepted in November 2026: US$50,000 in credits granted |
| NVIDIA Inception | Members since October 2026 |
| Claude for Startups (Anthropic) | Accepted in October 2026 |
| Anthropic cybersecurity program | Accepted in November 2026 |

<details>
<summary><b>Applications waiting</b></summary>
<br>

| Program | Status |
|---|---|
| Mistral for Startups | Application sent on November 16, 2026; waiting |
| AWS Community Builders | On the waitlist since November 20, 2026 |
| OpenAI OpenWorks Partner | Nomination sent on November 24, 2026; waiting |

</details>

What has been done with what was received and what comes next: [SuperLeads with AWS and NVIDIA](https://github.com/victorgalloo/superleads-ai-aws-nvidia).

## For those evaluating funding, credits or a partnership

- **Achieved.** An agent-run operation on all day in the AWS Mexico region, our own admissions AI trained on anonymized conversations, and a blind exam that compares it against what schools use today.
- **Next.** A pilot with one institution, calls (transcribe, learn and answer by voice), and growing to several times the number of institutions without growing the team in the same proportion.
- **The plan and what is being requested:** [Roadmap and credits ask](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/en/roadmap-and-credits-ask.md).

## Contact

SuperLeads commercial team · [superleads.mx](https://superleads.mx)
