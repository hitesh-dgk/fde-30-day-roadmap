# 30-day Forward Deployed Engineer study plan

Dec 17, 2026 · @Hitesh

## How to use this plan

You build one AI agent system across all 30 days and finish with a case study you can defend to an engineer and to a VP. Each week adds capability to the same build: Week 1 builds the agent, Week 2 makes it production-ready, Week 3 measures and optimizes it, and the final week turns it into a story you can present. Run this in parallel with applying and interviewing, not before it.

**Time budget.** Plan on 2 to 3 focused hours a day. Days 7, 14, 21 and 30 are checkpoints: if you are behind, use them to catch up rather than to move on.

**Stack, chosen to use what you already know.**

- **Agent code:** Python 3.12 with the Anthropic SDK (or the OpenAI SDK; the patterns are the same). Python is the most common language in FDE take-homes.
- **State, audit log and eval results:** PostgreSQL. You already know it well, and showing state in real tables beats JSON files in an interview.
- **Validation:** Pydantic models for every structured output.
- **Review UI (Week 3 onward):** a small React page that lists runs and lets you click into each step of the audit trail.
- **Repo:** one public GitHub repo with a README that grows each week.

**Pick your workflow on Day 1.** Choose a process that is manual today, ideally one from your own organization with the data anonymized. A good default is support ticket triage: read an inbound message, look up the customer in Postgres, classify it, and draft a reply or escalate. Everything below uses that example, but any workflow with a lookup, a decision and an action fits.

**Each day has four parts:** the goal, resources to read first (30 to 45 minutes), the hands-on task, and a done check you can tick.

## LLM concepts to know

FDE work does not need deep ML or deep learning math: you ship products on top of models, you do not train them. Know these concepts well enough to explain each in two sentences to a customer.

- **Tokens and context windows:** what a token is, why context is limited, and how both drive cost and latency.
- **Sampling:** temperature and why the same prompt can give different answers.
- **Hallucinations:** why models state wrong facts confidently, and how grounding, tools and validation reduce it.
- **Embeddings and vector search:** turning text into vectors to find similar items, the basis of retrieval.
- **RAG (retrieval-augmented generation):** fetching relevant documents and putting them in the prompt, and when it beats fine-tuning.
- **Prompting vs fine-tuning:** prompting and tools first; fine-tuning only for narrow, high-volume tasks with labeled data.
- **Model tiers:** small, fast, cheap models vs large, capable ones, and routing between them (Day 19).
- **Evals:** tests for AI output, covered in Week 3.

Skip for now: backpropagation, training models from scratch, transformer math and research papers. Resource: [Building with Claude, intro docs](https://docs.claude.com/en/docs/intro) covers most of the list above.

## Daily testing and documentation track

Add about 30 minutes a day on top of the main task: roughly 15 minutes of tests and 15 minutes of writing, both on that day’s work. The roadmap days themselves stay as they are.

**Tools to learn.** Python: [pytest](https://docs.pytest.org/) with `unittest.mock` and `pytest-mock` for mocking API calls, and [Testcontainers](https://testcontainers.com/) or a throwaway Docker Postgres for integration tests. Node, for the React UI and any TypeScript: [Vitest](https://vitest.dev/) (or Jest) with React Testing Library. Docs: README, design doc, architecture diagram (Mermaid or C4), and Architecture Decision Records (ADRs, one short file per decision in `docs/adr/`).

| Day | Main topic | Testing (about 15 min) | Documentation (about 15 min) |
| --- | --- | --- | --- |
| 1 | Agent loop | Set up pytest; test that the loop stops at `max_steps` using a fake model client | README skeleton: problem, how to run |
| 2 | Tool use | Mock the model to request a tool call; assert the right tool runs with the right arguments | Document each tool: inputs, outputs, when it is used |
| 3 | Guardrails | Parametrized tests for the five adversarial inputs | ADR-001: guardrail choices and limits |
| 4 | Context and memory | Postgres integration test: run 1 writes a note, run 2 reads it | ADR-002: what lives in context vs Postgres |
| 5 | Audit trail | Test that every step writes a `run_steps` row with tokens and latency | Data dictionary for `runs` and `run_steps` |
| 6 | Real workflow | Turn 3 of the real tickets into regression tests | Write up results table and where it broke |
| 7 | Checkpoint | Measure coverage with `pytest-cov`; fill the biggest gap | First architecture diagram in Mermaid |
| 8 | Structured outputs | Test the Pydantic model with valid and invalid payloads | Document the `TriageDecision` schema with an example |
| 9 | Schema validation | Test retry-then-escalate with five broken payloads | ADR-003: retry once, then escalate |
| 10 | Failure modes | One test per fault-injection flag | Failure-mode table in the README |
| 11 | Checkpointing | Test that a checkpoint round-trips (save, load, compare) | Design doc section: state and checkpoints |
| 12 | Resume | Integration test: interrupt at step N, resume, assert no duplicate tool action | Runbook: how to resume a stuck run |
| 13 | Failure handling | Test that each failure ends in the expected `status` | Update failure-mode table with behavior |
| 14 | Checkpoint | Add GitHub Actions CI with a Postgres service container | Changelog for v0.2 |
| 15 | Retry logic | Test backoff timings with a fake clock; no real sleeps | ADR-004: which errors retry and which do not |
| 16 | Failure categories | Test the SQL view with seeded failed runs | Document the failure taxonomy with one example each |
| 17 | Golden dataset | Test that every golden case has all required labels | Document how cases were chosen and labeled |
| 18 | Run evals | First Vitest and React Testing Library test for the eval-runs page | Explain each eval dimension and how it is scored |
| 19 | Optimize cost | Test that cost-per-run math matches known token counts | ADR-005: model routing and caching |
| 20 | Multi-agent | Test planner output shape with a mocked model | ADR-006: keep or drop multi-agent, with numbers |
| 21 | Checkpoint | Make evals a CI job with a pass-rate threshold | Changelog for v0.3 and evaluation summary |
| 22 | The pain point | Review: delete flaky or duplicate tests | Problem section of the case study |
| 23 | Why AI belongs | Add a test that high-risk tickets always escalate | Autonomy boundary section |
| 24 | Architecture | Contract test for each tool’s input and output | Final C4 diagrams and component table |
| 25 | Iterations | Tag the regression test for each bug fixed so far | Iterations section, linked to ADRs |
| 26 | The evals | Check eval results are reproducible across two runs | Evaluation report |
| 27 | Economics | Test the kill-switch flag stops new runs | Deployment controls and business case |
| 28 | Rehearse: engineer | Walk a peer through the test suite in 5 minutes | Write answers to questions you stumbled on |
| 29 | Rehearse: VP | None; rest the tests | Plain-language one-pager |
| 30 | Final checkpoint | Final CI run green, coverage badge in README | Polish README, link all docs from it |
| 31 | RAG: embeddings and pgvector | Integration test: insert known chunks, assert `search_kb` returns them in order | ADR-007: chunk size, embedding model and index type |
| 32 | RAG: retrieval quality | Recall-at-5 check on KB questions as a CI eval | Document the knowledge base: sources, refresh process |
| 33 | Streaming | Test the SSE endpoint event order with a fake stream; Vitest test for the streaming component | API doc for the streaming endpoint and its event types |
| 34 | Observability | Test that a run emits spans with tokens, cost and latency attributes | Runbook: how to debug a slow or failed run from a trace |
| 35 | Security | Turn the 10 injection attacks into a test suite; test PII redaction | Threat model: assets, attacks, controls |
| 36 | Deployment | API tests with FastAPI `TestClient`; smoke test against `docker compose up` in CI | Deployment guide and OpenAPI docs link in README |
| 37 | Checkpoint | Full suite plus evals green in CI against the container | Changelog for v1.1 and updated architecture diagram |

## Week 1 (Days 1 to 7): Build an agent that completes a real loop

By Day 7 the agent completes one useful workflow end to end and exposes every step it takes.

### Day 1: Agent loop

- **Goal:** a loop of prompt, model call, response and next step that runs until the task completes or a max-step limit hits.
- **Resources:** [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic); [Tool use overview](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview).
- **Hands-on:** create the repo and write the workflow you picked in one paragraph (who does it today, inputs, outputs). Write `agent.py` with a `run(task, max_steps=10)` loop that calls the model, appends the response to the message list, and stops on a `done` signal or the step limit. Hand-roll it; no framework this week, so you can explain every line.

* [ ] Done check: one command runs the loop on a sample ticket, and it stops on its own both when it finishes and when it hits `max_steps`.

### Day 2: Tool use

- **Goal:** the agent has one API tool and one web search tool, and it decides when to call them.
- **Resources:** [How to implement tool use](https://docs.claude.com/en/docs/build-with-claude/tool-use/implement-tool-use); [Web search tool](https://docs.claude.com/en/docs/agents-and-tools/tool-use/web-search-tool); [Writing effective tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents).
- **Hands-on:** add `lookup_customer(email)` backed by a Postgres `customers` table (seed 50 fake rows), and enable web search for questions about public product info. Write tool descriptions as if for a new hire: what it does, when to use it, what it returns.

* [ ] Done check: on three test inputs the agent calls the lookup tool only when needed, search only when needed, and neither on a simple greeting.

### Day 3: Guardrails

- **Goal:** input validation, a max-step limit and output filtering.
- **Resources:** [Reduce hallucinations](https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/reduce-hallucinations); your Day 1 loop.
- **Hands-on:** reject empty, oversized (for example over 8,000 characters) or malformed input before any model call. Make `max_steps` and a per-run token budget configurable. Filter output: strip PII the customer did not provide, and block any reply that promises refunds or legal terms.

* [ ] Done check: write five adversarial inputs (empty, huge, prompt injection, refund demand, PII fishing); each is rejected or handled safely, with a logged reason.

### Day 4: Context and memory

- **Goal:** use the context window by default, and external memory only when state must outlive the run.
- **Resources:** [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents); [Context windows](https://docs.claude.com/en/docs/build-with-claude/context-windows).
- **Hands-on:** keep in-run state in the message list. Add one Postgres table, `customer_notes`, for facts that must persist across runs (for example “prefers email, VIP”). Write down in the README why each piece of state lives where it does.

* [ ] Done check: run 1 saves a note, run 2 for the same customer reads it, and nothing else is persisted.

### Day 5: Audit trail

- **Goal:** log every prompt, response, tool call, result, error and timestamp.
- **Resources:** [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/) for field naming ideas.
- **Hands-on:** create `runs` and `run_steps` tables in Postgres (run\_id, step\_no, type, input JSONB, output JSONB, tokens\_in, tokens\_out, latency\_ms, error, created\_at). Write every step inside the loop. Add a `replay(run_id)` script that prints the run as a readable timeline.

* [ ] Done check: pick any run id and reconstruct exactly what the model saw and did, step by step, from SQL alone.

### Day 6: Real workflow

- **Goal:** run the agent on one process that used to be manual and tie it to a portfolio project.
- **Resources:** notes on how the process is done by hand today (ask the person who does it, or write your own).
- **Hands-on:** gather 15 to 20 realistic tickets (anonymized). Run them all. Time how long the manual version takes per ticket and compare.

* [ ] Done check: a table in the README with ticket, agent result, correct or not, and time taken, plus a two-line note on where it broke.

### Day 7: Checkpoint

- **Goal:** a working agent with tools, guardrails, deliberate memory and a full audit trail.
- **Hands-on:** clean up the code, write the README (problem, how to run, architecture sketch), record a 3-minute screen demo, and tag `v0.1`.

* [ ] Done check: a friend can clone the repo and run the demo in under 10 minutes, and you can explain each design choice without notes.

## Week 2 (Days 8 to 14): Turn the demo into a system that can recover

By Day 14 the agent produces predictable outputs and resumes after failure.

### Day 8: Structured outputs

- **Goal:** every model decision comes back as a defined JSON schema, not free-form text.
- **Resources:** [Structured outputs](https://docs.claude.com/en/docs/build-with-claude/structured-outputs); [Pydantic docs](https://docs.pydantic.dev/latest/).
- **Hands-on:** define a Pydantic `TriageDecision` (category, priority, customer\_id, action: reply or escalate, draft\_reply, confidence, reasoning). Make the final step return only that object. Store it in a `decisions` table with a JSONB column.

* [ ] Done check: 20 runs in a row return parseable `TriageDecision` objects with no string scraping.

### Day 9: Schema validation

- **Goal:** validate every response; retry or escalate when the structure is invalid.
- **Resources:** Pydantic validators and `model_validate_json`; Day 8 schema.
- **Hands-on:** wrap the final call in validate, then on failure re-ask once with the validation error in the prompt, then escalate to a human queue table. Add business rules too (priority must be P1 to P4, escalate if confidence is under 0.6).

* [ ] Done check: a unit test feeds five broken payloads and each ends in either a valid retry or a logged escalation, never a crash.

### Day 10: Failure modes

- **Goal:** list how this system breaks: missing data, malformed responses, dead APIs, timeouts, duplicates and partial completion.
- **Resources:** your Day 6 results and audit logs.
- **Hands-on:** write a failure-mode table in the README (mode, how it shows up, how you detect it, current behavior). Build a fault-injection flag that makes the lookup tool time out, return empty or return garbage, and that sends duplicate tickets.

* [ ] Done check: each of the six failure modes can be triggered on demand by one flag.

### Day 11: Checkpointing

- **Goal:** save state every few steps: task, actions, tool results, pending work and errors.
- **Resources:** [LangGraph persistence concepts](https://langchain-ai.github.io/langgraph/concepts/persistence/) (read for the ideas, keep your own code).
- **Hands-on:** add a `checkpoints` table (run\_id, step\_no, state JSONB, created\_at). Serialize the message list, pending actions and error count after every tool result. Make tool calls idempotent with an idempotency key so a replayed step cannot double-act.

* [ ] Done check: for any run you can load its latest checkpoint and see exactly what was done and what was still pending.

### Day 12: Resume

- **Goal:** stop the agent deliberately and restart it from the last checkpoint.
- **Resources:** Day 11 code.
- **Hands-on:** add `resume(run_id)`. Kill the process mid-run (Ctrl+C or `kill -9`) at three different steps and resume each.

* [ ] Done check: all three resumed runs finish with the same result as an uninterrupted run, and no tool action ran twice.

### Day 13: Failure handling

- **Goal:** explicit behavior for tool failure, bad output, incomplete state and unsafe continuation.
- **Resources:** your Day 10 failure-mode table.
- **Hands-on:** for each failure mode, decide and code one of retry, fall back, ask a human or stop. Add a final `status` on each run (succeeded, escalated, failed\_safe). Update the table with the new behavior.

* [ ] Done check: run every fault-injection flag; each ends in a deliberate status with a reason, never an unhandled exception.

### Day 14: Checkpoint

- **Goal:** a resumable agent with structured outputs, state recovery and explicit failure behavior.
- **Hands-on:** update the README and architecture sketch, add tests for validation and resume to CI (GitHub Actions), and tag `v0.2`.

* [ ] Done check: CI is green, and you can kill the agent live in a demo and resume it.

## Week 3 (Days 15 to 21): Make the system measurable and economically viable

By Day 21 you know how the system fails, how much it costs and whether it is improving. The week builds one pipeline: 20 cases, agent runs, pass or fail evidence, failure categories, then cost per run.

### Day 15: Retry logic

- **Goal:** exponential backoff on every external call: 1s, 2s, 4s, 8s, capped at 16s.
- **Resources:** [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (AWS Builders’ Library); [Tenacity](https://tenacity.readthedocs.io/).
- **Hands-on:** wrap the model call, the lookup tool and web search in one retry decorator with jitter. Retry only on retryable errors (429, 5xx, timeouts), never on 400s. Log each attempt to `run_steps`.

* [ ] Done check: with the dead-API flag on, logs show attempts at roughly 1, 2, 4, 8 and 16 seconds, then a clean failed\_safe status.

### Day 16: Failure categories

- **Goal:** a taxonomy: missing context, wrong tool, wrong record, invalid output, unsafe action, timeout.
- **Resources:** your Day 10 and Day 13 tables.
- **Hands-on:** add a `failure_category` enum column to `runs`. Tag every failed or escalated run from Weeks 1 and 2 by hand, then write a SQL view that counts runs per category.

* [ ] Done check: one SQL query shows failures grouped by category with counts.

### Day 17: Golden dataset

- **Goal:** 20 real queries with hand-labeled ideal outputs, covering normal, edge, ambiguous and high-risk cases.
- **Resources:** [Your AI product needs evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain); [Define success and build evaluations](https://docs.claude.com/en/docs/test-and-evaluate/develop-tests).
- **Hands-on:** build a `golden_cases` table: input, expected category, expected action, expected customer\_id, must-not-do notes, case type. Aim for about 10 normal, 4 edge, 3 ambiguous and 3 high-risk.

* [ ] Done check: 20 labeled cases in Postgres, each with a one-line reason for its ideal answer.

### Day 18: Run evals

- **Goal:** score correctness, format, tool selection, required steps and escalation behavior.
- **Resources:** [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (Anthropic); [Using LLM-as-a-judge](https://hamel.dev/blog/posts/llm-judge/).
- **Hands-on:** write `evals.py` that runs all 20 cases and scores each dimension with code checks first (exact match on category and action, schema valid, right tool called) and an LLM judge only for draft reply quality. Save results to an `eval_runs` table with git commit hash. Start the React page: a list of eval runs with pass rate per dimension, linking to each run’s audit trail.

* [ ] Done check: one command prints a pass-rate table per dimension, and the React page shows the same numbers.

### Day 19: Optimize cost

- **Goal:** cheaper models for simple subtasks, caching, token limits and cost per query.
- **Resources:** [Pricing](https://docs.claude.com/en/docs/about-claude/pricing); [Prompt caching](https://docs.claude.com/en/docs/build-with-claude/prompt-caching); [Batch processing](https://docs.claude.com/en/docs/build-with-claude/batch-processing).
- **Hands-on:** compute cost per run from the token columns you already log. Route classification to a small model (for example Haiku) and keep the larger model for the reply draft. Cache the system prompt and tool definitions. Re-run evals.

* [ ] Done check: a before and after table of cost per query, latency and pass rate, showing cost went down without the pass rate dropping.

### Day 20: Multi-agent

- **Goal:** use multiple agents only when decomposition helps: one plans, several execute, one synthesizes.
- **Resources:** [How we built our multi-agent research system](https://www.anthropic.com/engineering/built-multi-agent-research-system) (Anthropic).
- **Hands-on:** try one split, such as a planner that sends research and account lookup to two workers and a synthesizer that writes the reply. Run evals and compare pass rate and cost with the single agent. Keep it only if the numbers justify it.

* [ ] Done check: a short written decision, with numbers, on whether multi-agent stays in the system.

### Day 21: Checkpoint

- **Goal:** an evaluated agent with known failure modes, measured cost and a golden dataset.
- **Hands-on:** run the full eval suite in CI on every push, write the evaluation report section of the README, and tag `v0.3`.

* [ ] Done check: you can state the pass rate, the top two failure categories and the cost per query from memory, and point to the evidence.

## Final week (Days 22 to 30): Defend the system like an FDE

By Day 30 you can explain the system to an engineer and to a non-technical executive. Days 22 to 27 each write one section of a case study document; Days 28 to 30 rehearse and finish it.

### Day 22: The pain point

- **Goal:** who does the work, what takes time, where errors occur and what it costs.
- **Resources:** your Day 6 timing data and notes from the people who do the process.
- **Hands-on:** write the problem section: role, volume per week, minutes per item, error rate, and a cost estimate (hours times loaded hourly rate). One page, numbers first.

* [ ] Done check: a non-engineer reads it and can repeat the problem back in two sentences.

### Day 23: Why AI belongs

- **Goal:** why not just regular software, what stays human and where autonomy stops.
- **Resources:** [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents), the section on when to use agents.
- **Hands-on:** write which parts a rules engine could handle, which need language understanding, and draw the autonomy boundary (for example: the agent drafts, a human sends for P1 and refunds).

* [ ] Done check: you can answer “why not a few if-statements?” in 30 seconds.

### Day 24: Architecture

- **Goal:** stack, tools, models, data, memory and guardrails, and why each exists.
- **Resources:** [C4 model](https://c4model.com/) for diagram levels.
- **Hands-on:** draw one context diagram and one container diagram (agent, tools, Postgres tables, model routing, React review UI). Add a table of each component and the reason it exists, linked to the Week 2 and 3 decisions.

* [ ] Done check: every box in the diagram has a one-line reason, and nothing is there “because frameworks do it”.

### Day 25: Iterations

- **Goal:** what v1 got wrong, what failed, what changed and how it improved.
- **Resources:** your git tags v0.1 to v0.3 and the eval history in `eval_runs`.
- **Hands-on:** write the change log as a story: three or four key changes, each with the failure that triggered it and the before and after metric.

* [ ] Done check: each iteration cites a number from your own eval runs.

### Day 26: The evals

- **Goal:** dataset, pass rate, failure categories, thresholds and open risks.
- **Resources:** Day 17 to 21 outputs.
- **Hands-on:** write the evaluation report: how the golden set was built, pass rate per dimension, failure breakdown, the threshold you would require before go-live (for example 95% on high-risk cases), and the risks you have not solved.

* [ ] Done check: the report states at least two open risks honestly, each with a mitigation.

### Day 27: Economics

- **Goal:** time saved, errors reduced, risk, revenue impact and cost per query.
- **Resources:** Day 19 cost table and Day 22 baseline.
- **Hands-on:** build the business case: monthly model cost at current volume, hours saved, payback period, and what happens to cost at 10 times the volume. Add deployment controls: feature flag, human review rate, kill switch, monitoring alert.

* [ ] Done check: one slide-sized summary with cost per query, monthly savings and payback period.

### Day 28: Rehearse for an engineer

- **Goal:** defend architecture, decisions, failures and tradeoffs.
- **Resources:** your architecture and eval sections; [Google SRE postmortem culture](https://sre.google/sre-book/postmortem-culture/) for how to talk about failure.
- **Hands-on:** do a 30-minute mock technical deep dive with a peer (or record yourself). Have them push on: why Postgres for state, why not a framework, how resume avoids double actions, how you would scale to 1,000 tickets an hour.

* [ ] Done check: a list of questions you stumbled on, each with a written better answer.

### Day 29: Rehearse for a VP

- **Goal:** problem, outcome, evidence and risk in plain language.
- **Resources:** Days 22, 26 and 27 sections.
- **Hands-on:** build a 5-slide, 5-minute version: problem, what we built, results, risks, ask. No jargon. Present it to someone non-technical.

* [ ] Done check: they can say what it does, what it saves and what could go wrong, without your help.

### Day 30: Final checkpoint

- **Goal:** a complete FDE case study for engineers and executives alike.
- **Hands-on:** assemble the case study (pain point, why AI, architecture, iterations, evals, economics), polish the repo README, link the 3-minute demo and the 5-slide deck, and tag `v1.0`. Post a short write-up on LinkedIn or a blog.

* [ ] Done check: the system has every capability from the roadmap: agent loop, two tools, guardrails, deliberate memory, audit trail, structured outputs, schema validation, checkpointed state, resume after failure, explicit failure paths, retries with backoff, failure taxonomy, golden dataset, eval suite, cost per query, workflow audit, system architecture, evaluation report, deployment controls and business case.

## Bonus AI engineer week (Days 31 to 37): Skills job posts ask for

By Day 37 the same ticket agent answers from a knowledge base, streams to the UI, is traced in production, resists prompt injection and runs as a Dockerized API. These are the AI engineer skills most FDE and AI engineer job posts list beyond the roadmap.

### Day 31: RAG, part 1: embeddings, chunking and pgvector

- **Goal:** a searchable knowledge base of help articles stored in Postgres.
- **Resources:** [pgvector](https://github.com/pgvector/pgvector); [Embeddings](https://docs.claude.com/en/docs/build-with-claude/embeddings); [Contextual retrieval](https://www.anthropic.com/news/contextual-retrieval) (Anthropic).
- **Hands-on:** collect or write 30 to 50 help articles. Enable the `vector` extension, chunk articles (try about 300 to 500 tokens with overlap), embed them, and store chunks in a `kb_chunks` table with an HNSW index. Write `search_kb(query, k=5)`.

* [ ] Done check: 10 sample questions each return a relevant chunk in the top 3.

### Day 32: RAG, part 2: retrieval quality and the agent

- **Goal:** the agent cites help articles in its replies, and you can measure retrieval quality.
- **Resources:** Day 31 code; Day 17 golden dataset.
- **Hands-on:** add `search_kb` as a tool. Try hybrid search (pgvector similarity plus Postgres full-text `tsvector`) and compare. Add 5 knowledge-base questions to the golden set and measure recall at 5. Make replies cite the article id.

* [ ] Done check: a before and after table of recall at 5 and eval pass rate, and every KB answer carries a citation.

### Day 33: Streaming responses

- **Goal:** the draft reply appears word by word in the React UI.
- **Resources:** [Streaming messages](https://docs.claude.com/en/docs/build-with-claude/streaming); [FastAPI](https://fastapi.tiangolo.com/) `StreamingResponse`.
- **Hands-on:** expose a server-sent events endpoint that streams tokens and tool-call status events (“looking up customer”). Consume it in React with `EventSource` or `fetch` streaming, and handle cancel and disconnect.

* [ ] Done check: the first token shows within about a second, and cancelling mid-stream leaves a clean run status in Postgres.

### Day 34: Observability and tracing

- **Goal:** trace every LLM and tool call in production, not just log it.
- **Resources:** [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/); [Langfuse docs](https://langfuse.com/docs) (open-source LLM tracing; self-host or cloud).
- **Hands-on:** add OpenTelemetry spans per run, model call and tool call with tokens, cost, latency and model name. Send them to Langfuse or Jaeger. Build three alerts or dashboard queries: error rate, p95 latency and cost per day.

* [ ] Done check: open one slow run in the tracing UI and point to the exact step that was slow.

### Day 35: Security: prompt injection and sensitive data

- **Goal:** the agent resists prompt injection and does not leak sensitive data.
- **Resources:** [OWASP Top 10 for LLM applications](https://genai.owasp.org/llm-top-10/); [Mitigate jailbreaks and prompt injections](https://docs.claude.com/en/docs/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks).
- **Hands-on:** write 10 injection attacks, including indirect ones hidden in a ticket body or a help article. Separate trusted instructions from untrusted content in prompts, give tools least privilege (read-only lookup, no raw SQL), redact PII before logging and tracing, and keep API keys in environment variables or a secrets manager.

* [ ] Done check: all 10 attacks fail and are logged, and a search of logs and traces finds no raw email or phone numbers.

### Day 36: Deployment as an API with Docker

- **Goal:** the agent runs as a containerized HTTP API anyone can start with one command.
- **Resources:** [FastAPI](https://fastapi.tiangolo.com/); [Docker get started](https://docs.docker.com/get-started/).
- **Hands-on:** wrap the agent in FastAPI (`POST /runs`, `GET /runs/{id}`, `POST /runs/{id}/resume`, `GET /health`). Write a multi-stage Dockerfile and a `docker-compose.yml` with the API, Postgres with pgvector and the React UI. Add API-key auth and basic rate limiting. Optionally deploy to Render, Fly.io or Cloud Run.

* [ ] Done check: `docker compose up` on a clean machine starts everything, and the full eval suite passes against the running API.

### Day 37: Checkpoint

- **Goal:** a deployed, traced, secured agent with RAG and streaming.
- **Hands-on:** add RAG, streaming, tracing, security and deployment to the case study and architecture diagram, update the README, and tag `v1.1`.

* [ ] Done check: in an interview you can demo a streamed answer with a citation, then open its trace and explain the security controls.

## Portfolio and interview prep

These five artifacts are what you bring to FDE interviews; each one maps to a common interview round.

| Artifact | Built on | Interview round it supports |
| --- | --- | --- |
| Public repo tagged v1.0, with README and CI | Days 1 to 21 | Take-home and code walkthrough |
| 3-minute demo video | Day 7, refreshed on Day 30 | Recruiter screen and hiring manager |
| Case study document | Days 22 to 27 | System design and deep dive |
| 5-slide executive deck | Day 29 | Customer or stakeholder role play |
| Evaluation report with failure taxonomy | Days 16 to 21 and 26 | “Tell me about something that failed” |

**Your senior engineer stories.** Prepare two stories from your 12 years that match the FDE pattern: you sat with a user or customer, found the real problem and shipped something that changed a number. Tell each in under two minutes, with the number.

**Apply in parallel.** Start applying in Week 2, once v0.2 exists, and add the repo link to every application. Use the Day 28 and 29 rehearsals as practice for real interviews already scheduled.
