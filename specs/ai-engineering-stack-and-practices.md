# AI engineering stack, practices, and applied learning track

## Purpose

This is the first technical learning and implementation guide for Aeonancefi. It selects practical technologies and engineering practices that appear in current AI Engineer, Agentic AI Engineer, Forward Deployed Engineer (FDE), and inference-engineering roles, then maps them onto real project work.

The goal is not to turn a household finance tracker into a framework showcase. The goal is to ship a reliable product while deliberately gaining demonstrable experience with production Python, LLM integration, agent orchestration, evaluation, observability, APIs, data pipelines, deployment, and selected C++ inference/performance work.

Vacancy research is a snapshot, not a universal hiring standard. Job descriptions change; verify the live posting before making career decisions.

## 1. What current roles actually ask for

The reviewed vacancies show four related but distinct profiles.

### AI / LLM application engineer

Typical work:
- Build production Python services around hosted or open-weight models.
- Integrate model APIs, structured outputs, tool/function calling, and asynchronous workflows.
- Build RAG/semantic retrieval where the use case needs external knowledge.
- Design agent workflows, state, retries, fallbacks, and human approval.
- Evaluate output quality and regressions; trace prompts, model calls, tool use, latency, and cost.
- Deploy and operate services using Docker, cloud platforms, CI/CD, databases, and monitoring.

Examples:
- [EPAM — Senior AI Engineer (LLM/RAG/LangChain/LangGraph), Ukraine remote](https://careers.epam.com/ua/vacancy/senior-ai-engineer-llm-rag-langchain-langgraph-bltmmlp6ycnpcc2ozg7_en)
- [EPAM — Senior Python Developer (AI, Agentic Platforms), Ukraine remote](https://careers.epam.com/en/vacancy/blt151d322f3e375c37?country=Ukraine)
- [EPAM — Senior AI Engineer, Conversational AI & Semantic Search](https://careers.epam.com/en/vacancy/senior-ai-engineer-conversational-ai-semantic-search-databricks-langchain-bltr6iyr2prlni74pzq_en)
- [EPAM — Lead AI Software Engineer (Python)](https://careers.epam.com/en/vacancy/lead-ai-software-engineer-python-bltojpp6wxu2oiaph2m_en)

### Agentic AI engineer

The emphasis is on agents that operate reliably, not just a prompt that calls a model:
- Stateful multi-step workflows and tool calling.
- Structured input/output and explicit state transitions.
- Human-in-the-loop approval and resumability.
- Evaluation datasets, regression tests, trace inspection, and production metrics.
- Failure handling: timeouts, retries, fallbacks, idempotency, and safe stopping.
- RAG fundamentals: chunking, hybrid retrieval, reranking, and deciding whether retrieval is even needed.

A useful local example is [DataRoot Labs — AI Agentic Engineer](https://datarootlabs.com/careers/agent-systems-engineer). It explicitly accepts LangGraph, OpenAI Agents SDK, Pydantic AI, or a custom solution, and asks for evaluation, observability, API work, and production hardening.

### Forward Deployed Engineer (FDE) / AI solutions engineer

An FDE is not simply an AI developer with customer calls. The role combines software delivery and problem discovery:
- Understand a real operational workflow, data, constraints, and success criteria.
- Turn ambiguity into a scoped solution, integration plan, and measurable pilot.
- Work across APIs, webhooks, authentication, legacy systems, databases, and cloud environments.
- Build a working prototype, deploy it into the actual environment, support it, and feed reusable patterns back into engineering.
- Communicate trade-offs and risks to both technical and non-technical stakeholders.

Examples:
- [Accenture — Forward Deployed Engineer](https://www.accenture.com/us-en/careers/jobdetails?id=R00339500_en)
- [Taskade — AI Forward Deployed Engineer](https://www.taskade.com/jobs/ai-forward-deployed-engineer)
- [Tavily — Forward Deployed Engineer, Enterprise](https://job-boards.greenhouse.io/tavily/jobs/4976971101)
- [Sigma Software — Forward Deployed Engineer (Data & AI)](https://jobs.smartrecruiters.com/sigmasoftware2/744000167234529)

### C++ / inference and AI systems engineer

This is a more specialized path:
- Understand model inference, quantization, tensor layouts, memory, CPU/GPU execution, and profiling.
- Work with C++ runtimes such as llama.cpp or ONNX Runtime.
- Improve latency, throughput, memory use, and runtime correctness.
- Integrate model runtimes into applications and debug across language/runtime boundaries.

Examples:
- [LM Studio — Inference Runtime Software Engineer](https://lmstudio.ai/careers/inference-engine-software-engineer)
- [LENZO — AI Runtime Engineer](https://jobs.lenzo.com/positions/ai-runtime-engineer)

The project should primarily build AI application/FDE skills. C++ inference work is a deliberate optional track, not a reason to move the whole application to C++.

## 2. Recommended stack for this project

### Core application engineering

| Area | Recommended choice | Why / when |
|---|---|---|
| Main implementation language | Python | Best fit for APIs, integrations, OCR/LLM ecosystem, orchestration, and current AI application roles |
| API service | FastAPI | Typed request/response APIs, async support, OpenAPI, dependency injection; use for focused integration/worker APIs |
| Validation and contracts | Pydantic 2 | Strict boundary schemas, settings, structured model output validation |
| Database access | SQLAlchemy 2.x | Framework-independent persistence for finance-core |
| Migrations | Alembic | Versioned database schema changes |
| HTTP client | httpx | Async and sync external API calls with explicit timeouts |
| Async execution | asyncio | Concurrent I/O without introducing a task framework prematurely |
| Tests | pytest | Unit, integration, contract, and regression suites |
| Lint/format | Ruff | Fast consistent Python linting and formatting |
| Type checking | mypy or Pyright | Select one and enforce it in CI |
| Packaging | uv + pyproject.toml | Reproducible environments, dependency groups, lockfiles |
| Containers | Docker / Compose | Reproducible local integration and deployment environments |
| API contract | OpenAPI generated from FastAPI/Pydantic | Inspectable, testable client boundary |

Do not add FastAPI to every component automatically. Use Django for the management website, and FastAPI for small standalone APIs/webhooks when it offers a real deployment or integration advantage. Avoid two web frameworks in one service without a clear boundary.

### LLM application and agent stack

| Area | Recommended choice | Project use |
|---|---|---|
| Model-independent agent interface | Pydantic AI or a small internal adapter | Typed model calls, structured results, provider substitution |
| Stateful workflow orchestration | LangGraph | Later receipt/transaction workflows with pauses, retries, and human answers |
| Model/API integrations | Direct provider SDK initially; LangChain integrations selectively | Avoid pulling a large abstraction layer into simple classification |
| Local inference | llama.cpp via local server or Python bindings | Quantized CPU inference on the constrained PC |
| Optional inference alternative | Ollama for simple local model lifecycle | Convenience where its resource behavior is acceptable |
| Prompt/version and trace platform | Langfuse | Prompt versions, traces, datasets, experiments, latency and token/cost inspection |
| General telemetry | OpenTelemetry | Correlate HTTP, worker, integration, and LLM traces |
| Evaluation | pytest golden datasets first; promptfoo or custom evaluators as needed | Regression tests for categorization and extraction |
| RAG evaluation | Ragas only if a real RAG pipeline is introduced | Retrieval/context/answer quality evaluation |
| Retrieval framework | None initially; LlamaIndex or LangChain retrievers only when needed | Do not add RAG or vector storage to a fixed category lookup problem |

**Framework choice:** learn LangGraph because it appears repeatedly in relevant vacancies and its durable, stateful workflow model fits some future Aeonancefi processes. Do not make the first categorizer an agent. A deterministic pipeline plus one validated model call is the correct initial design.

Pydantic AI is a lighter alternative for typed agent/model interactions. Learn its concepts and compare it with LangGraph on one small workflow; do not maintain two production orchestration stacks.

Official references:
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview) — low-level stateful orchestration, durable execution, streaming, persistence, and human-in-the-loop.
- [LangGraph persistence](https://docs.langchain.com/oss/python/langgraph/persistence) — checkpointed thread state and application stores.
- [LangGraph interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts) — pause/resume workflows for external input.
- [Pydantic AI](https://ai.pydantic.dev/) — typed Python agent framework.
- [Langfuse documentation](https://langfuse.com/docs) — tracing, prompt management, and evaluation.
- [OpenTelemetry Python](https://opentelemetry.io/docs/languages/python/) — standard traces, metrics, and logs.

### OCR, documents, and local processing

| Area | Candidate | Guidance |
|---|---|---|
| Image preprocessing | OpenCV | Deskew, crop, denoise, threshold, rotate, resize |
| OCR baseline | Tesseract | Lightweight baseline; test Ukrainian and mixed-language receipts |
| OCR alternative | PaddleOCR | Evaluate accuracy and actual RAM/CPU cost on receipt photos |
| PDF/image handling | pypdf and Pillow | Use only for relevant document/image formats |
| Receipt parsing | Python rules + Decimal | Parse totals, taxes, discounts, quantities, and line items deterministically |
| QR/barcode | zxing-cpp or provider-specific decoder | Decode only documented receipt formats; validate returned URLs/content |

Keep OCR output as an extraction candidate with field-level confidence and source evidence. Do not allow OCR to directly post financial transactions.

### Data and workflow infrastructure

- SQLite remains the first local financial database.
- PostgreSQL becomes relevant when concurrent writers, remote access, availability, or measured contention justify migration.
- Redis is optional for caching or ephemeral coordination, not a replacement for durable event/command storage.
- Celery, Dramatiq, or RQ are possible background-job tools if a real queue requirement appears. Do not add one before a simple durable job table/worker is insufficient.
- Temporal is worth evaluating for complex long-running business workflows that need durable retries, timers, and recovery across services. It is not a substitute for LangGraph: Temporal orchestrates application workflows; LangGraph orchestrates stateful model/agent steps.
- Kafka is not justified for the initial household workload. Learn event-driven design and message semantics without deploying a streaming platform prematurely.
- Use transactional inbox/outbox patterns, idempotency keys, bounded retries, dead-letter handling, and explicit event versions from the beginning.

## 3. Where LangGraph belongs in Aeonancefi

LangGraph should be introduced when there is a real multi-step workflow with durable state and human interaction. The strongest candidate is receipt-to-transaction resolution.

Possible graph:

1. Receive a transaction and associated evidence references.
2. Load permitted transaction context and existing receipt candidates.
3. Run deterministic merchant/date/amount matching.
4. Run OCR or digital receipt decoding if required.
5. Validate totals and item arithmetic.
6. Ask a model to propose item/merchant/category interpretations where deterministic parsing is insufficient.
7. Validate every proposed field against schemas and domain constraints.
8. If ambiguous, pause and ask the user through Telegram.
9. Resume after the answer, revalidate the referenced operation version, and prepare a proposed update.
10. Call finance-core through a narrow approved command only after validation/approval.
11. Record outcome, evidence links, and trace metadata.

The graph must not own the ledger. It proposes and coordinates; finance-core validates and commits. A user answer is untrusted input and must be checked against the pending request, actor permissions, and current operation version.

Do not use a graph for:
- Sending one Monobank notification.
- Parsing a fixed webhook payload.
- Applying a deterministic merchant alias.
- A simple one-shot category suggestion.
- SQL CRUD or balance calculations.

These are ordinary application code.

## 4. RAG, embeddings, and MCP: use only where justified

### RAG and vector search

RAG is useful when a system must retrieve relevant information from a changing or large unstructured knowledge base. It is not automatically useful for every LLM feature.

Possible future Aeonancefi use cases:
- Search historical receipt descriptions or product names when exact text matching fails.
- Resolve fuzzy aliases across merchant/product catalogs too large for simple normalized matching.
- Search documentation or integration knowledge for an assistant that helps maintain the system.

Do not use a vector database for the initial category list. Categories are small structured records and should be queried through SQL. Merchant aliases should start with normalization, exact/fuzzy matching, and explicit user-approved rules. Only add embeddings after a benchmark proves that conventional matching is insufficient.

If RAG is introduced, learn:
- Document ingestion, normalization, chunking, metadata, and source lineage.
- Embedding model selection and vector distance metrics.
- Hybrid lexical + vector retrieval.
- Reranking and top-k selection.
- Retrieval precision/recall and grounded-answer evaluation.
- Access filtering and deletion/update propagation.

Potential tools: PostgreSQL + pgvector, Qdrant, FAISS, or Chroma. Start with pgvector if PostgreSQL is already justified; use a separate vector database only when scale or deployment requirements justify it.

### Model Context Protocol (MCP)

MCP is a useful interoperability protocol for exposing tools/resources to compatible AI clients. It is not the internal API standard for every service.

A future MCP server could expose read-only household finance tools to an authorized assistant, such as:
- Search transactions within a date range.
- Read category definitions.
- Summarize monthly spending.
- Inspect an explicitly selected receipt.

Financial mutation tools must be narrowly scoped, permission-checked, audited, and require confirmation. Never expose unrestricted SQL, arbitrary shell commands, raw account credentials, or a generic "execute anything" tool.

Learn MCP after ordinary REST APIs, authentication, authorization, and tool schemas are solid.

### Optional low-power/mobile worker experiment

A spare Android phone may be evaluated as an always-on host for deterministic transaction processing and occasional small local-model inference. This is an experiment, not an architectural dependency. Measure sustained background execution under Android power management, restart recovery, thermal throttling, memory pressure, storage, network reconnect behavior, and safe continuous charging. Do not assume a model can remain resident or a worker can run continuously just because a short foreground test succeeds.

Budget arithmetic and known-category matching require no LLM. Keep deterministic rules available independently; invoke a model only for ambiguous receipt/transaction interpretation. If the phone cannot reliably run a supervised worker, use the PC or a small dedicated always-on host instead.

## 5. C++ and systems engineering track

Python remains the application and orchestration language. Use C++ only where it provides a measurable systems-level benefit or a deliberate learning objective.

Recommended C++ opportunities:
- Build a small benchmark harness around llama.cpp inference: model load time, prompt evaluation, tokens/sec, peak RSS, CPU usage, and quantization comparison.
- Compare llama.cpp server mode with direct C/C++ API use.
- Integrate a small C++ image-processing or document-decoding component only if profiling identifies a Python bottleneck.
- Build a pybind11 extension only when a stable, performance-critical native function needs to be called from Python.
- Explore ONNX Runtime C++ API for CPU inference only after comparing model compatibility and performance with llama.cpp.

Relevant references:
- [llama.cpp](https://github.com/ggml-org/llama.cpp) — C/C++ inference runtime with quantization and multiple backends.
- [ONNX Runtime](https://onnxruntime.ai/docs/) — cross-platform model inference runtime with C/C++ APIs.
- [pybind11](https://pybind11.readthedocs.io/) — Python/C++ bindings.

A credible C++ portfolio artifact is a reproducible benchmark with methodology, hardware/software details, correctness checks, and measured results. Do not rewrite the bot, Django application, or finance domain in C++.

## 6. Production AI engineering practices

### Data and boundaries

- Keep source payload, normalized event, model suggestion, user decision, and committed ledger mutation as distinct records/states.
- Validate all external inputs at the boundary; use typed contracts and explicit schema versions.
- Keep money as Decimal or integer minor units with currency; never use binary float for ledger amounts.
- Preserve provenance: source event, receipt evidence, OCR/parser version, model/prompt version, user correction, and final actor.
- Treat receipts, message text, OCR text, retrieved documents, and model output as untrusted.
- Apply least privilege to tools and integration credentials.

### Agent and tool safety

- Give each agent only the tools required for its current task.
- Prefer read-only tools; separate proposal from mutation.
- Validate tool arguments and model outputs with Pydantic and domain-level rules.
- Require explicit user approval for irreversible or financially consequential actions.
- Enforce timeouts, bounded retries, rate limits, cancellation, and maximum graph steps.
- Protect against prompt injection in receipts, merchant text, and retrieved content; data must never redefine system instructions or tool permissions.
- Never let an LLM generate or execute arbitrary SQL, Python, shell commands, or filesystem paths.
- Record tool calls and approvals in an audit trail without logging secrets or unnecessary financial content.

### Reliability and distributed workflows

- Use stable IDs and idempotency keys at every external boundary.
- Persist inbound webhook/message events before acknowledging them.
- Use an outbox for outbound Telegram notifications and retry safely.
- Distinguish retryable errors, permanent validation failures, and conflicts.
- Use exponential backoff with jitter and retry budgets; avoid retry storms.
- Make every long-running operation resumable and observable.
- Use optimistic version checks for user corrections; do not silently overwrite newer state.
- Keep cloud transport state separate from the authoritative local ledger.

### Evaluation and testing

Create a versioned, de-identified evaluation dataset for:
- Monobank transaction descriptions and merchant normalization.
- Ukrainian and mixed-language receipts.
- OCR extraction of merchant, date, total, taxes, discounts, and line items.
- Category selection and ambiguity.
- Refund/transfer/duplicate edge cases.
- Prompt injection and malformed model output.

Track:
- Exact category accuracy and per-category precision/recall.
- Merchant match precision/recall.
- Receipt field exact-match accuracy and numeric arithmetic validity.
- Human correction rate and clarification rate.
- False automatic-commit rate (target: zero for unapproved model suggestions).
- Latency, peak RAM, token usage, and cost per processed item.

Run regression tests whenever prompts, models, OCR versions, parsing rules, or graph structure changes. Use deterministic fixtures for correctness and a separately labeled model-based judge only as supplemental evidence. Do not treat an LLM judge as ground truth.

### Observability

Use structured logs and correlation IDs across provider event → cloud inbox → Telegram message → local worker → OCR/model run → finance-core command.

Use OpenTelemetry for service-level traces and metrics. Add Langfuse when LLM prompts, generations, evaluation datasets, and traces need a dedicated review UI. Do not send private receipt images, full transaction descriptions, account identifiers, or credentials to a hosted observability service by default; redact or self-host as appropriate.

Measure queue age, webhook acceptance/rejection, duplicate events, notification delivery, retries, OCR latency, model latency, human correction rate, and local worker freshness.

### Delivery and operations

- Package services with Docker where it simplifies reproducible setup.
- Keep CI checks for lint, types, unit/integration tests, schema/contract compatibility, and build.
- Use configuration through environment variables or protected settings; never commit secrets.
- Add health/readiness endpoints and graceful shutdown.
- Test backup/restore, migrations, queue replay, and provider outage recovery.
- Document runbooks and failure modes, not just setup instructions.
- Keep dependencies pinned/locked and update them deliberately.

## 7. Applied learning plan mapped to implementation iterations

This is a parallel skill-building track. It must not delay the product's first useful result.

| Project iteration | Real implementation | Engineering skills demonstrated |
|---|---|---|
| 0–1: Monobank → Telegram | Webhook/API integration, durable inbox/outbox, bot delivery, retries, idempotency, Docker, CI | Python backend, REST/webhooks, external integration, event-driven design, production reliability |
| 2: Text replies | Typed inbound updates, auth/authorization, reply correlation, state transitions | API contracts, security, async processing, data modeling |
| 3: Photos/OCR | Evidence pipeline, OpenCV preprocessing, OCR benchmark, parser, confidence and validation | Document AI, unstructured data, data quality, reproducible evaluation |
| 4: Local database | SQLAlchemy, Alembic, SQLite, service layer, local Django UI | Backend architecture, persistence, migrations, domain modeling, tests |
| 5: Categories/LLM | Deterministic rules, Pydantic model output, local inference, golden dataset, Langfuse traces | LLM integration, structured outputs, evaluation, observability, model benchmarking |
| 6: Workflow orchestration | LangGraph receipt matching/clarification graph with checkpointing and human resume | Stateful agents, durable execution, human-in-the-loop, tool design |
| 7: Full management | Django admin/API, reports, authenticated synchronization | End-to-end product delivery, API boundaries, stale projection and consistency |
| 8: Advanced integrations | Silpo adapter, refund/transfer reconciliation, optional MCP read-only server | Integration architecture, interoperability, secure tools, financial workflows |
| 9: Hardening and C++ track | Recovery tests, metrics, deployment, llama.cpp benchmark or native extension if justified | Production operations, FDE delivery, systems performance, C++/Python integration |

### Required portfolio artifacts

Keep these artifacts in the repository or linked technical notes:
1. Architecture decision records explaining why a framework or service was selected.
2. OpenAPI/contract examples and integration test fixtures.
3. A working end-to-end demo for each major iteration.
4. A failure-mode and recovery test report.
5. OCR and LLM evaluation datasets/results with sensitive data removed.
6. LangGraph workflow diagram, trace examples, and human-approval path.
7. Observability dashboard or reproducible local trace review.
8. A benchmark report for local model inference, including memory and latency.
9. A deployment/runbook and a short user-facing demonstration.

These are stronger evidence than a list of libraries in a CV: they show the problem, design trade-offs, implementation, evaluation, and production behavior.

## 8. FDE-style delivery discipline

For every substantial feature, write a one-page implementation brief before coding:

- User/problem and current workflow.
- Desired outcome and measurable success criteria.
- Data sources, ownership, permissions, and quality.
- Constraints: connectivity, RAM, hosting, privacy, latency, cost.
- Proposed smallest viable solution and alternatives rejected.
- API/event contracts and failure/recovery behavior.
- Security and human-approval requirements.
- Acceptance tests, rollout plan, and rollback path.

After implementation, record actual results against the success criteria, unexpected operational issues, and reusable improvements. This practices the discovery-to-production ownership expected from FDE roles.

## 9. Explicit non-goals and adoption gates

Do not add a technology merely because it appears in vacancies.

- No multi-agent architecture until one agent/workflow demonstrably needs delegation.
- No RAG/vector database until retrieval from a meaningful unstructured corpus is required and evaluated.
- No Kafka for the household event volume.
- No Kubernetes before there is a deployment/scale requirement.
- No Celery/Temporal before simple durable jobs become insufficient; compare Temporal when workflows span long waits, retries, and multiple services.
- No C++ rewrite of application logic. Native code requires a measured bottleneck or explicit inference-engineering exercise.
- No cloud LLM processing of private financial evidence by default.
- No model-controlled financial writes.
- No framework-specific types in the canonical finance domain.

The preferred sequence is: build robust ordinary software, add one typed model call, instrument and evaluate it, then introduce LangGraph for the first genuinely stateful human-in-the-loop workflow.

## 10. Research references

### Job descriptions reviewed

- [EPAM — Senior AI Engineer (LLM/RAG/LangChain/LangGraph)](https://careers.epam.com/ua/vacancy/senior-ai-engineer-llm-rag-langchain-langgraph-bltmmlp6ycnpcc2ozg7_en)
- [EPAM — Senior Python Developer (AI, Agentic Platforms)](https://careers.epam.com/en/vacancy/blt151d322f3e375c37?country=Ukraine)
- [EPAM — Senior AI Engineer, Conversational AI & Semantic Search](https://careers.epam.com/en/vacancy/senior-ai-engineer-conversational-ai-semantic-search-databricks-langchain-bltr6iyr2prlni74pzq_en)
- [DataRoot Labs — AI Agentic Engineer](https://datarootlabs.com/careers/agent-systems-engineer)
- [Accenture — Forward Deployed Engineer](https://www.accenture.com/us-en/careers/jobdetails?id=R00339500_en)
- [Taskade — AI Forward Deployed Engineer](https://www.taskade.com/jobs/ai-forward-deployed-engineer)
- [Tavily — Forward Deployed Engineer, Enterprise](https://job-boards.greenhouse.io/tavily/jobs/4976971101)
- [Sigma Software — Forward Deployed Engineer (Data & AI)](https://jobs.smartrecruiters.com/sigmasoftware2/744000167234529)
- [LM Studio — Inference Runtime Software Engineer](https://lmstudio.ai/careers/inference-engine-software-engineer)
- [LENZO — AI Runtime Engineer](https://jobs.lenzo.com/positions/ai-runtime-engineer)

### Primary technical documentation

- [LangGraph Python documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [Pydantic AI documentation](https://ai.pydantic.dev/)
- [Langfuse documentation](https://langfuse.com/docs)
- [OpenTelemetry Python documentation](https://opentelemetry.io/docs/languages/python/)
- [FastAPI documentation](https://fastapi.tiangolo.com/)
- [llama.cpp repository](https://github.com/ggml-org/llama.cpp)
- [ONNX Runtime documentation](https://onnxruntime.ai/docs/)
- [pybind11 documentation](https://pybind11.readthedocs.io/)

