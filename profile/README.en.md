# SuperLeads

**[Leer en español](https://github.com/SuperLeads-LLC/.github/blob/main/profile/README.md)**

The CRM and admissions system for private schools and universities in Mexico and Latin America.

We help institutions fill their seats: every interested family or applicant gets a fast, warm answer and an invitation to visit the campus, at any hour.

## Who we are

- **About 100 institutions served,** private schools and universities.
- **100% bootstrapped.** We have grown with no outside investment. Every tool has to earn its place, which is why we measure everything.
- **Our asset is our people and our admissions know-how.** The AI is built on that knowledge and measured with the rules our specialists use.
- **A concrete problem.** 48 out of 100 families write for the first time outside office hours, and in 52 out of 100 conversations nobody invites them to visit. That is where enrollments are lost. (Our own measurement; the method is in [the AWS and NVIDIA case](https://github.com/victorgalloo/superleads-ai-aws-nvidia).)

## What we build

The code is proprietary and lives in this organization's private repositories. This is what each piece does.

| Piece | What it solves | Status |
|---|---|---|
| CRM and admissions | Each institution's daily admissions operation | In production |
| Rayos X de Inscripciones | The admissions diagnosis, filled in live with the institution | In use |
| Follow-up engine | Every morning the commercial team knows whom to write to, what to say and why | In daily use |
| Prospect research | Sorts the portfolio by institution and prepares each meeting with a brief | In daily use |
| Video generator | From a written idea to a branded video ready to publish | In use |
| Constanza | Our AI: today she runs the team's day-to-day; next she will talk with families | Operations: in daily use. Admissions: in testing |

## Constanza, SuperLeads' AI

Constanza is the name of our AI. Today she is our operations agent: she coordinates a team of specialized agents, each owning one area (social networks, SEO, metrics, clients), with routines that have a schedule, a written procedure and a report.

- **Each agent answers for one area** and can be written to like a person on the team.
- **Routines fix themselves:** a supervisor reviews every afternoon what failed and fixes it.
- **People only get what needs a decision.**
- **Nothing goes out in someone's name without their approval.**

The next step is for Constanza to handle admissions conversations: first by chat, then by phone. That is in testing and she has not talked to real families yet.

## How it is built

```mermaid
flowchart TB
  F[Families and applicants] --> CRM[(Admissions CRM)]
  I[Institutions] --> CRM
  CRM --> P[Commercial team tools<br/>Cloudflare]
  E[SuperLeads team] --> P
  E <--> C[Constanza and her team of agents<br/>AWS in Mexico · Claude on Amazon Bedrock<br/>and Gemini on Vertex AI]
  CRM -->|read only, anonymized| D[(Anonymized conversations<br/>Amazon S3)]
  D --> N[Admissions AI<br/>NVIDIA Nemotron on Amazon SageMaker]
  N --> X[Blind exam]
  C -->|watches and reports| N
```

Detail, service by service: [Architecture](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/en/architecture.md).

## Principles

- **Privacy first.** Anything that leaves the CRM for training is anonymized before it leaves.
- **Rules in code.** The admissions AI does not quote prices or scholarships: the program blocks it, not goodwill.
- **Honest numbers.** Estimates are marked as estimates, and what failed is reported next to what worked.
- **The machine proposes, the person decides.**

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
| Mistral for Startups | Application sent on November 16, 2026; waiting |
| AWS Community Builders | On the waitlist since November 20, 2026 |
| OpenAI OpenWorks Partner | Nomination sent on November 24, 2026; waiting |

What has been done with what was received and what comes next: [SuperLeads with AWS and NVIDIA](https://github.com/victorgalloo/superleads-ai-aws-nvidia).

## For those evaluating funding, credits or a partnership

- **Achieved.** An agent-run operation on all day in the AWS Mexico region, our own admissions AI trained on anonymized conversations, and a blind exam that compares it against what schools use today.
- **Next.** A pilot with one institution, calls (transcribe, learn and answer by voice), and growing to several times the number of institutions without growing the team in the same proportion.
- **The plan and what is being requested:** [Roadmap and credits ask](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/en/roadmap-and-credits-ask.md).

## Contact

SuperLeads commercial team · [superleads.mx](https://superleads.mx)
