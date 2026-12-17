# 30-day Forward Deployed Engineer roadmap

A 30-day, hands-on journey to becoming a Forward Deployed Engineer (FDE). Over 30 days I build one production-ready AI agent in Python and PostgreSQL, add evals and cost tracking, keep daily notes, and finish with a case study I can defend to an engineer and to a VP.

![30-day FDE roadmap](docs/images/roadmap-overview.png)

## The plan

- [Full study plan (Markdown)](docs/FDE_30Day_Study_Plan.md)
- [Full study plan (PDF)](docs/FDE_30Day_Study_Plan.pdf)

Every day has a goal, resources to read first, a hands-on task and a done check. Plan on 2 to 3 focused hours a day. Days 7, 14, 21 and 30 are checkpoints for catching up.

The plan also covers the LLM concepts to know before Day 1, and a daily testing and documentation track that runs alongside the build.

## The phases

| Phase | Days | Goal | Roadmap |
| --- | --- | --- | --- |
| Week 1 | 1 to 7 | Build an agent that completes one real workflow end to end and exposes every step it takes | [Week 1](docs/images/week-1.png) |
| Week 2 | 8 to 14 | Turn the demo into a system with predictable outputs that resumes after failure | [Week 2](docs/images/week-2.png) |
| Week 3 | 15 to 21 | Make it measurable and economically viable: evals, failure categories and cost per run | [Week 3](docs/images/week-3.png) |
| Final week | 22 to 30 | Defend the system like an FDE: write the case study and rehearse it for an engineer and a VP | [Final week](docs/images/final-week.png) |
| Bonus week | 31 to 37 | Add the skills AI engineer job posts ask for: RAG with pgvector, streaming, observability, security and Docker deployment | [Study plan](docs/FDE_30Day_Study_Plan.md) |

## Stack

- **Agent code:** Python 3.12 with the Anthropic SDK
- **State, audit log and eval results:** PostgreSQL
- **Validation:** Pydantic models for every structured output
- **Review UI (Week 3 onward):** a small React page for runs and audit trails

## Repository layout

```
.
├── docs/                         The study plan and roadmap images
│   ├── FDE_30Day_Study_Plan.md
│   ├── FDE_30Day_Study_Plan.pdf
│   └── images/
├── notes/                        Daily progress log (copy TEMPLATE.md each day)
├── src/                          Agent code, built from Day 1
├── LICENSE
└── README.md
```

## Progress

Daily notes live in [notes/](notes/). Start each day by copying [notes/TEMPLATE.md](notes/TEMPLATE.md) to `notes/day-NN.md`.

## Portfolio outcomes

By Day 30 this repo should back five interview artifacts: the repo tagged v1.0 with README and CI, a 3-minute demo video, a case study document, a 5-slide executive deck, and an evaluation report with a failure taxonomy.

## License

[MIT](LICENSE)
