# Spotless

## Intro
Hi! My name is Laurentiu and I have started this project in order to enrich my skillset in the fast-developing world of AI. In order to do this, I wanted to attempt solving the issue of generic data cleaning. 

## Rationale

I would like to become an AI Software Engineer and in order to do this, I have decided that I must show proficiency in the following
skills I have gathered from various job descriptions.

The following is a (hopefully living) system design document I have put together to track my design decisions and progress over time

## Problem, goals and non-goals

### Problem 
 Teams handle datasets with varied forms and domain-specific issues (e.g. currency for finance datasets, spelling for retail, measurement units for healthcare). At the moment, cleaning such varying forms depends on context so the techniques end up being bespoke every time. This ends up consuming a lot of developer time and effort.

### Goals
- Recover (cell matches ground truth) at least 95% of injected errors without destroying valid rows.
- Never write output without passing human inspection first.
- It can handle a dataset it has not seen before by generating a cleaning technique for it.
- Produces a report describing what techniques were carried out in order to clean the dataset.
- A messy dataset of 10,000 rows presenting multiple issues is delivered to the client within an hour of request (excluding human technique approval)

### Non-Goals
- Multi-tenancy
- Complex UI
- Alerting

## Scenarios

- User uploads a 2000 row dataset with 5% of the rows containing a null value.
- User uploads a dataset with duplicate rows and inconsistent brand names ("Nike", nike)
- User uploads a dataset where some price numbers have not been correctly converted to the appropriate currency (relative to the country the item was purchased in). In addition, the dataset contains blank cells, misspelled country names, capitalisation issues and incorrect timestamps due to localisation.

3. Requirements

Write down: functional requirements, plus non-functional targets with numbers: cost per run, latency per stage, accuracy thresholds, maximum data loss, reliability.
Think about: this section is where you show you understand "managing hallucination risk, latency, reliability and variable model costs". Pick targets you can actually measure, even if they're rough.

4. Architecture

Write down: a context diagram (system, user, LLM provider, GitHub, storage), a component diagram, a data flow, and a sequence diagram of the happy path and one failure path.
Think about: define clear module boundaries and interfaces, especially the data engine interface (so Polars or Spark are swappable) and the agent-to-tool interfaces. Ask of every component: what does it own, what does it depend on, and what breaks if it fails?

5. Data model and the technique contract

Write down: schemas for the technique (name, description, parameters, applicable column types, layer, version, tests), the dataset profile summary, a run record, and the registry's storage.
Think about: this is the heart of the system, so spend the most time here. The contract has to serve three consumers at once: agents choosing techniques, the builder agent producing new ones, and your tests verifying them. Decide how techniques are versioned, how they're retrieved (embedding of the description plus metadata filters), and what "valid" means.

6. Agent design

Write down: for each agent, its role, inputs and outputs as typed schemas, the tools it can call, its termination conditions, maximum iterations and the state it carries. Then the decision-boundary table (model, code, human).
Think about:

Which steps are deterministic workflow and which genuinely need an agent? Default to workflow and justify each use of agency.
Define the single-agent baseline first, then describe what the multi-agent variant changes and what you hypothesise it improves.
What happens on disagreement, on a loop that doesn't converge, or on a builder that keeps failing its tests?
Where does memory live, and what exactly is remembered (technique outcomes, dataset context)?
7. LLM engineering concerns

Write down: your approach to context budgeting, structured output and validation, prompt management and versioning, model selection per step, caching and retries, and data privacy.
Think about: what the model should see (profiles and samples, never whole datasets) and how you'll detect and handle a malformed or invented answer. Treat every model output as untrusted input.

8. Safety and trust

Write down: sandboxing for generated code, validation gates before data is written, data-loss thresholds, dry runs, rollback or idempotence, and the human approval step.
Think about: the threat model is mostly accidents, not attackers. What is the worst realistic thing a confident-but-wrong agent could do to a dataset, and what stops it?

9. Evaluation plan

Write down: the corruptor design, the datasets, metrics, baselines, thresholds, and how evals run in CI.
Think about:

Metrics could include precision and recall of fixes, fraction of valid data preserved, builder success rate on first pass, cost and latency per run.
Keep a held-out set you don't tune against.
LLM-as-judge is useful for things like text quality, but note its biases and validate it against a few hand-labelled cases.
Models are non-deterministic, so decide how many runs per case and how you handle variance.
10. Observability and operations

Write down: what you trace (every model call, tool call, token count, cost), what you log and alert on, the known failure modes with mitigations (timeouts, rate limits, malformed output), and a short runbook.
Think about: could you diagnose a bad run from the trace alone? If not, add what's missing.

11. Testing strategy

Write down: unit tests for techniques, contract tests for interfaces, integration tests with the model mocked or replayed from recordings, and the evals as the top layer.
Think about: how to keep most of the test suite deterministic and free, so only the evals spend money.

12. Technology decisions as ADRs

Write down: one short record per decision: context, options, the choice, trade-offs, and what would make you revisit it. Start with maybe five: engine, vector store, agent framework strategy, tracing tool, and the model-versus-code boundary.
Think about: the "options considered" part is what interviewers want to hear about. Record the alternatives you rejected honestly.

13. Delivery plan

Write down: milestones with exit criteria, a work breakdown into board-sized items (a day or less each), a risk register and open questions.
Think about: each milestone should end in something runnable and demonstrable. Put your riskiest assumptions in the earliest milestone so you learn about them early.

## Milestones
These are the following milestones I aim to achieve throughout this project and how I will be measuring success at a high-level:

- M0, foundations: design doc, repo, CI, ADRs, a definition of done.
- M1, walking skeleton: CSV in, profile, deterministic technique library, cleaned output plus report. No LLM yet.
- M2, single agent: research/context agent plus a planner that picks techniques from the registry, with the eval harness.
- M3, multi-agent: critic or debate against the baseline, and the issue → PR → tests builder loop.
- M4, trust: approval gate, memory, tracing, cost tracking.
- M5, platform (stretch): Kafka ingestion, Airflow, Iceberg and compaction, Terraform.
- M6, polish: README, architecture diagram, demo video, blog post.