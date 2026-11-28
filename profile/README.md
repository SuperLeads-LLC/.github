# SuperLeads

**[Read in English](https://github.com/SuperLeads-LLC/.github/blob/main/profile/README.en.md)**

El sistema de CRM y admisiones para colegios y universidades privadas en México y Latinoamérica.

Ayudamos a las instituciones a llenar sus lugares: que cada familia o aspirante interesado reciba una respuesta rápida y cálida, y una invitación a conocer el plantel, a cualquier hora.

## Quiénes somos

- **Cerca de 100 instituciones atendidas,** entre colegios y universidades privadas.
- **100% con recursos propios.** Hemos crecido sin inversión externa. Cada herramienta tiene que ganarse su lugar, y por eso medimos todo.
- **Nuestro activo es la gente y el oficio de admisiones.** La IA se construye sobre ese conocimiento y se mide con las reglas que usan nuestros especialistas.
- **Un problema concreto.** 48 de cada 100 familias escriben por primera vez fuera de horario, y en 52 de cada 100 conversaciones nadie las invita a la visita. Ahí se pierden las inscripciones. (Medición propia; el método está en [el caso con AWS y NVIDIA](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/README.es.md).)

## Qué construimos

El código es de la casa y vive en repositorios privados de esta organización. Esto es lo que hace cada pieza.

| Pieza | Qué resuelve | Estado |
|---|---|---|
| CRM y admisiones | La operación diaria de admisiones de cada institución | En producción |
| Rayos X de Inscripciones | El diagnóstico de admisiones que se llena en vivo con la institución | En uso |
| Motor de seguimiento | Cada mañana el equipo comercial sabe a quién escribirle, qué decirle y por qué | En uso diario |
| Investigación de prospectos | Ordena la cartera por institución y prepara cada reunión con un brief | En uso diario |
| Generador de video | De una idea escrita a un video de marca listo para publicar | En uso |
| Constanza | Nuestra IA: hoy opera el día a día del equipo; mañana conversará con las familias | Operación: en uso diario. Admisiones: en prueba |

## Constanza, la IA de SuperLeads

Constanza es el nombre de nuestra IA. Hoy es nuestro agente de operaciones: coordina a un equipo de agentes especializados, cada uno con un área (redes, SEO, métricas, clientes), con rutinas que tienen horario, procedimiento escrito y un reporte.

- **Cada agente responde por un área** y se le puede escribir como a una persona del equipo.
- **Las rutinas se corrigen solas:** un supervisor revisa cada tarde lo que falló y lo arregla.
- **A las personas sólo les llega lo que necesita una decisión.**
- **Nada sale a nombre de alguien sin su visto bueno.**

El siguiente paso es que Constanza lleve las conversaciones de admisiones: primero por chat y después por teléfono. Eso está en prueba y todavía no conversa con familias reales.

## Cómo está armado

```mermaid
flowchart TB
  F[Familias y aspirantes] --> CRM[(CRM de admisiones)]
  I[Instituciones] --> CRM
  CRM --> P[Herramientas del equipo comercial<br/>Cloudflare]
  E[Equipo de SuperLeads] --> P
  E <--> C[Constanza y su equipo de agentes<br/>AWS en México · Claude en Amazon Bedrock<br/>y Gemini en Vertex AI]
  CRM -->|sólo lectura, anonimizado| D[(Conversaciones anónimas<br/>Amazon S3)]
  D --> N[IA de admisiones<br/>NVIDIA Nemotron en Amazon SageMaker]
  N --> X[Examen a ciegas]
  C -->|vigila y reporta| N
```

Detalle, servicio por servicio: [Arquitectura](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/es/architecture.md).

## Principios

- **Privacidad primero.** Lo que sale del CRM para entrenar se anonimiza antes de salir.
- **Reglas en código.** La IA de admisiones no da precios ni becas: lo bloquea el programa, no la buena voluntad.
- **Números honestos.** Lo estimado se marca como estimado, y lo que falló se cuenta junto a lo que funcionó.
- **Propone la máquina, decide la persona.**

## Programas y aliados

| Programa | Estado |
|---|---|
| AWS Activate | Aceptados en octubre de 2026: US$10,000 en créditos otorgados |
| AWS (créditos de Kiro) | Activados en noviembre de 2026: US$12,000 en créditos otorgados |
| AWS (créditos de migración) | Otorgados en noviembre de 2026: US$20,000 en créditos, vigentes hasta octubre de 2027 |
| Google for Startups Cloud Program | Aceptados en octubre de 2026: US$2,000 en créditos otorgados |
| PostHog for Startups | Aceptados en noviembre de 2026: US$50,000 en créditos otorgados |
| NVIDIA Inception | Miembros desde octubre de 2026 |
| Claude for Startups (Anthropic) | Aceptados en octubre de 2026 |
| Programa de ciberseguridad de Anthropic | Aceptados en noviembre de 2026 |
| Mistral for Startups | Postulación enviada el 16 de noviembre de 2026; en espera |
| AWS Community Builders | En lista de espera desde el 20 de noviembre de 2026 |
| OpenAI OpenWorks Partner | Nominación enviada el 24 de noviembre de 2026; en espera |

Qué se ha hecho con lo recibido y qué sigue: [SuperLeads con AWS y NVIDIA](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/README.es.md).

## Para quien evalúa fondeo, créditos o una alianza

- **Lo logrado.** Una operación con agentes encendida todo el día en la región de AWS en México, una IA de admisiones propia entrenada con conversaciones anónimas y un examen a ciegas que la compara contra lo que hoy usan las escuelas.
- **Lo que sigue.** Un piloto con una institución, las llamadas (transcribir, aprender y atender por voz) y crecer a varias veces el número de instituciones sin crecer el equipo en la misma proporción.
- **El plan y lo que se solicita:** [Plan y solicitud de créditos](https://github.com/victorgalloo/superleads-ai-aws-nvidia/blob/main/docs/es/roadmap-and-credits-ask.md).

## Contacto

Equipo comercial de SuperLeads · [superleads.mx](https://superleads.mx)
