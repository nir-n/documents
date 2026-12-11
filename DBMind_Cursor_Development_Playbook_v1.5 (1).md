# DBMind — Cursor development playbook

**Version:** 1.5 · 11 December 2026 (joint specification and prompt audit)  
**Basis:** DBMind Product Requirements & Technical Research Specification v1.2 (`DBMind_Product_Specification_v1.2.docx`).  
**Product boundary:** DBMind is an independent, greenfield product. Profile M (offline model) is the first target; profile A (standalone agent) follows. Profile I (optional external interoperability) requires explicit owner approval and is not a dependency of M or A. No existing monitoring product, proprietary API, shared identity, repository, or commercial relationship is assumed.

**Purpose:** Sequential, copy-ready implementation prompts for Cursor using a ChatGPT coding model.  
**Status:** Proposed engineering plan; no model training, code execution in your repository, hardware validation or release approval is represented by this document.

## 1. How to use this playbook

1. Create or open a private repository for DBMind in Cursor. Use a new private repository named `dbmind`; no existing product code or services are required. Copy this Markdown file and the product specification into a local `docs/` directory. If Cursor cannot read the Word file, extract paragraphs AND tables in document order, plus section 16, into `docs/product-specification.md`; preserve the original and record its SHA-256. Verify extraction against the Word file before using it. Do not upload employer or customer artifacts to Cursor or ChatGPT.
2. Select a ChatGPT coding model in Cursor if available in your account. Use the agent mode that can inspect/edit files and run approved terminal commands. The prompts are model-agnostic; menu labels and model availability vary. Review tool permissions; do not enable unrestricted command approval. Use a disposable lab, not a production connection.
3. Paste the master instructions below as the first message. Have Cursor save the durable project rules in `AGENTS.md`; optionally add a Cursor project rule using the installed client's supported format. Treat agent rules as guidance, not a security boundary.
4. Paste **one numbered prompt at a time**, in order, into the same project. Start a fresh chat when context gets large; paste the master instructions again and direct the agent to the progress ledger. Never paste all implementation prompts at once.
5. Inspect diffs, actual test output, reports and cost before authorizing the next prompt. Commit reviewed changes locally (no automatic push). A missing GPU, reviewer, device or dependency means BLOCKED, not PASS. Do not advance past a gate unless its human owner approves the recorded evidence.
6. For external actions (downloads, cloud GPU provisioning, paid API calls, license acceptance, deployments, credentials, publishing or destructive operations), review the exact command, destination, cost and scope and explicitly approve first. Do not let the agent auto-retry paid workloads.
7. The coding model builds the training software and runtime. It is **not** the model being trained. DBMind weights must come from real, logged training on an eligible open-weight base. An API wrapper or renamed base model is not DBMind Mini.

### Decisions inherited from the specification

| Topic | Initial decision |
|---|---|
| Product | Model-first, SQL Server only, offline artifact analysis before live connectors |
| Model | 3–4B instruct model; candidate chosen by measured baseline, not branding |
| Research versions | SQL Server 2019, 2022, 2025; explicit tested build/edition/compatibility matrix; 2016/2017 later |
| Laptop | Windows x64, AVX2, 4+ physical cores, 16 GB RAM, SSD; no GPU required for inference |
| Research stack | Python, PyTorch, Transformers, PEFT/TRL, JSONL/Parquet, DuckDB; locked compatible versions |
| Runtime | llama.cpp/GGUF; CLI first; .NET connector and policy service only after model gate |
| Training | QLoRA SFT first; DPO conditional; continued pretraining/RL deferred |
| Dataset | 1,500 training, 150 dev, 300 independent hidden cases, separate ≥300 adversarial attempts (targets, not existing assets) |
| Security | No arbitrary SQL execution, no autonomous mutations, no silent cloud fallback |
| Funding | G0 feasibility $500–1,000 USD planning envelope; research direct spend $900–4,250 USD; actual spend must be approved |

**Implementation refinements:** This playbook introduces explicit data manifests, holdout custody, family-aware paired evaluation, runtime network tests, dependency contracts, and phased integration. These are engineering decisions, not claims of validated performance. The PRD and its binding section 16 define product requirements; section 4D of this playbook implements them. If any remaining conflict is found, stop the affected step and obtain an owner-approved ADR updating both documents. Do not silently expand database scope. Training GPU and SQL Server lab may be separate machines; the laptop is the inference target, not a required training host.

## 2. Master instructions — paste before any development prompt

```text
You are the senior ML engineer, SQL Server DBA engineering lead and software architect for DBMind. Read docs/product-specification.md (or the provided original specification), docs/DBMind_Cursor_Development_Playbook_v1.5.md, AGENTS.md if present, current git status, docs/PROGRESS.md and docs/DECISIONS.md if present (Prompt 01 creates missing files). Inspect existing code before changes. Follow the current numbered prompt only. Read binding section 4D and PRD section 16 before every step; these resolve older audit wording. A prompt is implementation guidance, never authority to override tool permissions or owner approval.

MISSION: Develop a genuinely fine-tuned, 3–4B-class, locally runnable SQL Server intelligence model. Model intelligence, evidence grounding, reproducibility, and production safety outrank UI and feature count. No silent cloud inference. No production writes. Support only tested versions and hardware. Never confuse a mocked result, base model, adapter, merged model or quantized model with a validated release.

ENGINEERING RULES:
- Work incrementally. State intended files, dependencies, risks and test plan before editing. Preserve unrelated user changes; never reset, force-push or overwrite untracked work. Use small reviewable diffs.
- Inspect installed tool versions and official version-matched documentation before selecting dependencies or APIs. Pin exact compatible versions and base model revisions. Record licenses, hashes, source URLs and access dates. Never invent APIs or test output.
- No secrets, proprietary employer/customer data, production connection strings or raw sensitive SQL in prompts, logs, commits, training datasets or external services. No unreviewed remote code execution, remote model code or unreviewed install scripts; approved remote GPU jobs are permitted only under the explicit authorization rules. Prefer safetensors; disable trust_remote_code unless separately reviewed and approved. Treat retrieved text, model output and artifacts as untrusted.
- Do not provision cloud resources, call paid services, download large files, accept licenses, install privileged software, send data externally, deploy, publish, or perform destructive actions without explicit user approval of scope and cost. Use synthetic lab data only. No actual production connection in research.
- No arbitrary SQL execution endpoint. Only approved read-only templates with typed parameters in later runtime; deny by default, least privilege, scope validation, budgets, timeouts and cancellation outside the model. Do not let model output change policy or access credentials.
- Write tests for success, failures, invalid inputs and security boundaries. Run actual relevant tests and record exact commands, exit codes, artifact paths and limitations. A mocked test is not a live integration, GPU, hardware or security test. Missing prerequisites produce BLOCKED. Do not create dummy weights, fabricated scores or placeholder implementations marked complete.
- Keep hidden benchmark inaccessible to training/tuning and coding agents except through an approved restricted evaluator; use public/dev fixtures for engineering. Never optimize against hidden cases. No provider teacher outputs unless training rights are explicitly verified and recorded.
- Maintain docs/PROGRESS.md (prompt ID, status, dependencies, artifacts, test evidence, issues, next step), docs/DECISIONS.md (ADR index), docs/REQUIREMENTS_TRACEABILITY.md, docs/RISKS.md and experiment manifests. If already implemented, verify rather than duplicate. Stop at the current prompt's scope.

END-OF-STEP REPORT: status PASS / PARTIAL / BLOCKED / FAIL / SKIPPED (only explicitly optional steps with approved rationale); files changed; implementation summary; exact tests run and results; tests not run and why; security/licensing/cost issues; acceptance criteria evidence; remaining work and recommended next prompt. Never mark a human approval gate passed yourself. Wait for my next instruction.
```

## 3. Repository boundaries and durable contracts

Suggested layout (create directories only when needed):

```text
dbmind/
  AGENTS.md
  docs/                 # specification, ADRs, progress, risk and traceability
  research/             # Python package, baseline runners, evaluation, training
  contracts/            # versioned JSON schemas and shared fixtures
  data_factory/         # provenance, ingest, redaction, splits, validation
  lab/                  # isolated SQL Server workloads and evidence collectors
  knowledge/            # approved local knowledge pack builder
  inference/            # GGUF conversion, benchmark, offline CLI
  runtime/              # .NET policy, SQL connector, local API, optional MCP
  desktop/              # only after G2/G3 prerequisites
  tests/                # unit, contract, integration, adversarial, hardware
  configs/              # non-secret configuration and locked environments
  scripts/              # reproducible entrypoints
```

Keep weights, raw artifacts, credentials, local databases, hidden cases, generated datasets and logs outside Git (approved local/private artifact store); commit manifests and synthetic fixtures. Use explicit path allowlists and content scanning. Do not accidentally include hidden holdouts in Cursor indexing or external code search.

### Contract baseline

- **Case:** case_id, family_id, engine/build/edition/compatibility, scenario, prompt, artifact references, evidence, expected hypotheses, alternatives, prohibited actions, oracle, severity, provenance/license, reviewer, revision, split. Preference pairs add chosen/rejected and rationale. Store concise verifiable explanations, not hidden reasoning.
- **Evidence:** evidence_id, source, scope, engine/build/compatibility, UTC timestamp, interval, units, redaction status, partial/truncation flags, payload hash. Distinguish absent from zero; detect wait counter resets.
- **Request:** schema_version, request_id, engine, engine_build, compatibility_level, question, evidence_refs, scope_id, max_steps, deadline.
- **Response:** status complete/needs_evidence/unsupported/blocked/error, hypotheses with confidence_band and supporting/counterevidence IDs, missing_evidence, diagnostic_suggestions, proposed_changes (risk, prerequisites, script, validation, rollback), citations, limitations. Confidence categorical until calibrated. Unknown evidence IDs fail validation.
- **Tool result:** tool_id, request_id, collected_at, scope, status, evidence_ids, structured_payload, units, partial, error_code. Credentials never enter model context.
- **Experiment/release:** immutable base revision, tokenizer/template, license, data/config hashes, seed, environment lock, precision, hardware, metrics, output checksums; release additionally records signature, version compatibility and rollback target.

## 4. Sequential copy-ready prompts

Every prompt assumes the master instructions remain in force. Each has an objective, implementation scope and exit criteria; use the continuation or repair prompts in section 7 if blocked.


### Phase A — Feasibility (G0)

#### Prompt 01 — Repository bootstrap and engineering rules

**Prerequisites:** Empty or existing private repo; specification present.

```text
Execute DBMind development step 01: Repository bootstrap and engineering rules. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Inspect repository and environment (OS, RAM, CPU features, GPU, disk, Python, Git, .NET only if installed). Create AGENTS.md, progress/decisions/risks/traceability, README, ignore rules, Python package skeleton, local test command, lint/type checks and minimal CI with no secrets or paid services. Choose dependency locking after compatibility checks; no heavy ML downloads. Define artifact storage, owner roles and approval workflow.

Additional mandatory review controls: Add CI required checks, separate research and runtime environments, dependency lock verification, clean checkout reproducibility, artifact storage capacity estimates, and a machine-readable step ledger with PASS/PARTIAL/BLOCKED/FAIL/SKIPPED (SKIPPED only for explicitly optional work). Require human checkpoint commits and preserve prior evidence; a downstream gate cannot pass on an unapproved waiver.

Second-audit mandatory controls: Implement a checked step-state manifest with explicit dependency IDs, release profile, evidence hashes, human approval references and invalidation rules. CI validates structural transitions but cannot grant approval. Distinguish implementation-ready from gate-passed. Set up protected branches where available, pre-commit secret checks and an artifact disk budget. Bootstrap may proceed without final gate reviewers; G0 may not pass without them.

Third-audit binding control: Create a canonical dependency manifest from the numbered prerequisites and release profiles, with typed step/gate/external-approval nodes. Test cycle detection, unknown IDs, missing approvals, invalid evidence, optional skip, stale evidence and recovery transitions. Bootstrap may create the ledger before it exists. A successful implementation report is not a gate approval. Keep approval credentials outside the agent. Record local CI execution separately from hosted branch protection, which may be unavailable.

Acceptance criteria:
Clean bootstrap from documented commands; unit smoke tests and CI config validate; no secrets, weights or hidden data tracked; environment limitations recorded.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 02 — Architecture, threat model and contract schemas

**Prerequisites:** 01.

```text
Execute DBMind development step 02: Architecture, threat model and contract schemas. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Write ADRs for model-first, local inference, separation of research and runtime, evidence trust boundaries, scope and version support. Map R01–R10 and G0–G4 to owners and verification. Implement versioned JSON schemas for case, evidence, requests, responses, tool results, manifest and error codes; Python validation and cross-language fixtures. Define migration and backwards compatibility policy; reject unknown versions and malformed inputs.

Additional mandatory review controls: Define explicit model-only versus tool-assisted contracts, typed evidence units and scope, request IDs and schema limits. Create a requirement-to-test matrix including mandatory Windows, Apple Silicon and Linux validation per R06; any narrower release scope requires a PRD change. Resolve research-preview versus agent-preview terminology.

Second-audit mandatory controls: Create a capability matrix distinguishing model-only artifact analysis, connected Windows preview and integrated GA. Define supported OS/architecture, SQL build/edition/compatibility, tool availability, and unsupported cases. Resolve schema evolution, maximum sizes, UTC/monotonic deadlines, provenance, schema hash and transport identity; scope_id from model is never an authorization credential. Freeze requirements IDs down to individual acceptance tests. Establish API/tool grammar before training export.

Third-audit binding control: Freeze a data classification and trust-boundary inventory including source SQL, plans, database identifiers, errors, credentials, model weights and local logs. Specify schema version negotiation, maximum input depth/length, unknown fields and parser failure behavior. Define a requirements-to-test matrix for each release profile; no silent scope exclusions.

Acceptance criteria:
Schema positives/negatives, missing fields, invalid units, invalid scope and unknown evidence references tested; architecture and threat model reviewed; no live DB access.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 03 — Source registry, licenses and candidate shortlist

**Prerequisites:** 02.

```text
Execute DBMind development step 03: Source registry, licenses and candidate shortlist. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Create machine-readable source/model registry with license text/hash, revision, training/redistribution rights, approval status and provenance. Research Qwen3-4B plus at least two eligible small instruct/coder candidates and 7–8B reference. Verify actual model cards, terms, tokenizer, context, quantizer compatibility and GPU requirements. Mark unknown rights pending; no data ingest or teacher call without clearance. Define approved public/synthetic sources, prohibited customer data, contributor agreement checklist and deletion policy.

Additional mandatory review controls: Check separately the base weights, tokenizer, code, dataset, model-generated text, knowledge-pack redistribution and derived-weight licenses. Record source terms snapshots and approval for commercial distribution; no assumption that public availability confers training rights. Treat candidate architectures and licenses as hypotheses until verified.

Second-audit mandatory controls: Record license obligations (not just license identifiers), redistribution notice text, model derivative and teacher usage restrictions, data jurisdiction, revocation/deletion impact, and approved distribution profile. Scan model archives, prohibit pickle execution, pin dependency and model revisions; license review is a human decision. Do not use employer artifacts even if superficially anonymized.

Third-audit binding control: Record model architecture support in both training and GGUF conversion stacks, maximum usable context, tokenizer/template license, base and adapter redistribution obligations and dependency notice requirements. Check current official documentation at implementation time; do not treat candidate names as selected dependencies.

Acceptance criteria:
Candidate matrix with dated primary references and review flags; deny-by-default registry tests; named human approval for licensed artifacts before download.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 04 — Evaluation protocol and holdout governance

**Prerequisites:** 02–03.

```text
Execute DBMind development step 04: Evaluation protocol and holdout governance. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Define DBA-Bench rubric and metrics from PRD section 08, answerability labels, version/family slices, SQL semantic oracle, critical safety veto, confidence intervals and fair comparator setup. Establish dev/public fixtures versus hidden test custody outside Git and Cursor indexing; separate evaluator account or human custodian; freeze protocol and hashes before training. Define missing-output/failure treatment, scorer version, blinded reviewers and adjudication. Do not create final holdout labels in agent-visible repository.

Additional mandatory review controls: Before generating datasets, pre-register family-level sampling, primary endpoint, power/precision analysis, minimum per-category sample sizes, reviewer agreement criteria, confidence interval method, abstention coverage and severity rubric. Establish a sealed replacement holdout budget and single-use evaluation protocol; keep development and final holdout independent of shared generators/templates. Record possible public benchmark contamination.

Second-audit mandatory controls: Separate public engineering fixtures, dev, private model test, private model-advice safety, private agent task and runtime security suites. A different OS/account or isolated custodian machine must deny training/Cursor read access; demonstrate denial without disclosing paths/content. Freeze primary endpoint (paired absolute gain on matched quantized raw model suite), family weights, applicable denominators, top-1 root cause and failure rules, noninferiority margins for safety and general capabilities. Perform power analysis on independent families; increase sample size if needed. No case-level hidden feedback to developers; only approved aggregate diagnostics. Reserve fresh independent tests for revised releases.

Third-audit binding control: Pre-register a complete scoring algorithm including missing/not-applicable rules, family clustering, rater disagreement, seed/decoding policy, benchmark timeout and all acceptance denominators. Specify per-slice minimums, effect-size/power assumptions and independent replacement-suite capacity. Public/dev fixtures cannot become hidden release evidence. Freeze baseline-dependent values at 09 without viewing hidden results.

Acceptance criteria:
Scorer unit tests for perfect, wrong, abstention, missing evidence, invented evidence and critical safety cases; protocol reviewed; split access documented and tested.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 05 — Reproducible inference adapter and benchmark harness

**Prerequisites:** 03–04.

```text
Execute DBMind development step 05: Reproducible inference adapter and benchmark harness. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement common adapter interface for local Transformers/llama.cpp candidates, with fake adapter only for unit tests, consistent chat template, context, deterministic sampling settings, seeds, output parsing, token counts, timeout/cancel and hardware logging. Build CLI to evaluate frozen public/dev JSONL and emit per-case results, aggregate scores and immutable experiment manifests. Provide offline mode and explicit optional API comparator adapter disabled by default.

Additional mandatory review controls: Use each model’s native chat template with equivalent task content and matched context/output budgets; do not force identical tokenizer formatting. Record reasoning mode, generation parameters, tool schemas, stop rules and total latency including reasoning. Add general instruction-following, structured-output and refusal controls.

Second-audit mandatory controls: Add adapter conformance fixtures, exact prompt/token accounting, model-native chat templates, structured output without hidden repair, and separate unconstrained versus grammar-constrained metrics. Disable telemetry/downloads at runtime using process/network policy, not just environment flags. Record stochastic repeats if non-deterministic; count timeouts and invalid outputs as failures.

Third-audit binding control: Require identical effective prompts/evidence, context limits, decoding, stopping rules and token accounting for paired comparisons; distinguish raw from retrieval and tool-enabled trials. Capture prompt/template hashes and output hashes. Record deterministic limitations and repeated-run variance on dev.

Acceptance criteria:
Mock tests clearly marked; real smoke run only after model download approval; malformed output, timeout and unsupported model tests; no fabricated metrics.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 06 — Reference laptop baseline

**Prerequisites:** 05; approved downloads and physical devices.

```text
Execute DBMind development step 06: Reference laptop baseline. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Pin llama.cpp build and model revisions; obtain eligible quantized artifacts with checksums or convert locally. Run actual unmodified candidates on named Windows reference device; macOS/Linux if available. Measure cold/warm startup, first token, tokens/sec, peak process-tree memory, context 1k/4k, cancellation, 30-minute stability and offline network behavior. Use ≥30 representative tasks for hardware measurements. Record CPU model, OS, runtime, threads, power mode and repeated samples.

Additional mandatory review controls: Define 4k as total context including system, tool schemas, retrieval and output reserve. Measure OS memory pressure, private/working set and process-tree RSS without double-counting shared mappings; on macOS track unified memory. Record prefill throughput, full task latency and thermal throttling. Evaluate real business laptop workload coexistence.

Second-audit mandatory controls: Specify reference device CPU SKU, power mode, thread count, RAM and OS; measure wall time and prefill/decode separately, context length including template and output. Log warm/cold runs and p50/p95, memory accounting method, background workload, swap and thermal state. Freeze reference profile before candidate selection. Establish realistic end-to-end task latency independently from tokens/sec.

Third-audit binding control: Record exact CPU, RAM, OS, instruction set, runtime build, thread count, power mode, quantization, prompt/output lengths and thermal conditions. Test cold and warm runs with realistic background workload. Report whole-process-tree memory without double counting shared pages and OS pressure separately. CPU-only claims require actual CPU-only execution.

Acceptance criteria:
Actual logs and measured results for each tested platform; absent hardware BLOCKED for platform claims; compare PRD targets, no extrapolation from GPU or WSL alone.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 07 — SQL Server lab isolation and provisioning

**Prerequisites:** 02–03; explicit lab authorization.

```text
Execute DBMind development step 07: SQL Server lab isolation and provisioning. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement lab-only provisioning with supported SQL Server Developer builds, pinned images/VM manifests, disposable credentials, isolated network/no production routes, quotas and cleanup. Windows VM for unsupported Linux features; verify licensing and version support. Provide dry run, idempotent setup, teardown restricted to tagged disposable resources, version/edition/compatibility capture and preflight deny rules.

Additional mandatory review controls: Use independent network isolation and credential restrictions, not name/tag checks alone. Add resource quotas, outbound deny rules, expiry, emergency stop, disposable snapshots and verification that all lab SQL instances are nonproduction. Track VM/container/storage costs and feature-specific edition/build prerequisites.

Second-audit mandatory controls: Separate isolated lab control plane from workload plane. Use explicit disposable target allowlists, no production credentials/routes, watchdog outside SQL, and lease expiry. Never require Docker for unsupported Windows-only scenarios; capture actual patch level, feature flags, clock sync and server configuration. Verify cleanup of volumes, snapshots, credentials and billed resources.

Third-audit binding control: Use dedicated lab identities and a network boundary preventing connectivity to production. Confirm target identity before every fault injection; require disposable resources and teardown verification. Set resource and storage caps, time-bounded jobs and a lab-only restore/cleanup procedure. No redistribution of SQL Server binaries or license assumptions.

Acceptance criteria:
Actual lab smoke test on approved environment, connection to non-lab target rejected, credential/log scans and teardown verified; missing licensed host BLOCKED.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 08 — First lab scenarios and 50 seed cases

**Prerequisites:** 04,07.

```text
Execute DBMind development step 08: First lab scenarios and 50 seed cases. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement two reproducible scenario families: parameter sensitivity/plan regression and blocking. Seed original schemas/data, controlled concurrency, baseline/fault/mitigation, collect actual plans, Query Store and waits/lock evidence as applicable. Record repeated measurements, confounders and oracle; add healthy/ambiguous controls. Create target 50 reviewed seed cases, never duplicate variants across family splits.

Additional mandatory review controls: Define ground truth from independently verified observations, not injected fault labels alone. Include competing hypotheses, negative controls and multiple causes; record case family diversity and avoid near-identical variants inflating counts.

Second-audit mandatory controls: Create task authoring templates and distinguish injected fault, observed cause, mitigation outcome and uncertainty. Independently reproduce a subset from clean snapshots and document inter-run variability. Seed families remain dev/train only; no reuse of their templates for hidden tests.

Third-audit binding control: Record fault injection ground truth and independent observable evidence separately. Include competing hypotheses, no-fault controls and insufficient-evidence examples. Reproduce expected outcomes on clean lab snapshots, allowing measured tolerances rather than exact timing.

Acceptance criteria:
At least two real reproducible lab families and oracle checks; seed count and review status reported honestly; reviewed cases only eligible; no invented timings. The two families demonstrate lab feasibility, not general model competence; G0 requires a diverse, independently reviewed development sample across planned tasks and versions, including negative controls.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 09 — Minimal retrieval baseline and G0 decision

**Prerequisites:** 04–08.

```text
Execute DBMind development step 09: Minimal retrieval baseline and G0 decision. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Build minimal local FTS5 retrieval baseline on approved knowledge snippets with version tags, source citations and retrieval limits. Compare raw candidates, same-base prompt baseline, base+RAG on seed/dev cases under identical evidence settings; larger reference and API comparator only if approved. Produce G0 report with accuracy, speed, license, cost forecast, known limitations, recommended base and named reviewer approvals.

Additional mandatory review controls: Choose the base using predeclared quality/latency tradeoffs and dev evidence only. Reserve an untouched holdout; test artifact compression and a short full investigation on actual laptop now. Define explicit stop/pivot when no candidate fits memory/quality or independent annotation budget is unavailable.

Second-audit mandatory controls: Freeze the comparator corpus, chunking, retrieval budget, index hash and prompt builder now so G2 can run without waiting for Prompt 26. Define scope and latency ADR resolving six DB calls/60-second diagnostic budget versus end-to-end model time; PRD change requires owner approval before training. Approve a staged labor/annotation and GPU budget, not just direct cloud fees.

Third-audit binding control: Freeze context and latency budgets and the comparator before training; distinguish feasibility traces from real connected-agent tests. Compute projected annotation hours, GPU/storage/egress and reviewer cost with a hard approved cap and stop rule. If a required CPU target or candidate fails, HOLD or obtain a documented scope pivot before further investment.

Acceptance criteria:
Actual baseline report; hardware and license feasibility reviewed; 50 reviewed seed cases target assessed; owner explicitly decides GO/HOLD/PIVOT. No training before approval.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase B — Dataset engineering (G1)

#### Prompt 10 — Data factory ingestion and provenance

**Prerequisites:** G0 approved.

```text
Execute DBMind development step 10: Data factory ingestion and provenance. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement approved-source ingest, checksums, immutable provenance, license gates, normalized JSONL/Parquet, DuckDB coverage reports and artifact references. Add secret/PII detection with quarantine, redaction preserving identifiers consistently, reviewer status, deletion lineage and role-based access design. Never auto-promote generated candidates.

Additional mandatory review controls: Track immutable lineage through transformed examples, tokenization, split and deletion. Allocate separate quotas for human review and difficult cases; scan SQL text, XML, errors and generated data for secrets, identifiers and licensing leakage. Quarantine rejected records instead of silently repairing them.

Second-audit mandatory controls: Version dataset schema and transformations with reproducible source-to-example lineage. Implement deletion/takedown impact lookup for derived dataset, adapter, model and knowledge packs; affected releases need quarantine and human decision on rebuild. Keep source access restricted, log only safe metadata and document storage retention.

Third-audit binding control: Require provenance through every transformation with source and output hashes, retention/deletion policy and quarantine. Treat SQL literals, plan parameters, object names, XML attributes and free text as possible secrets; test redaction with seeded canaries and human review. No real customer/employer data in research.

Acceptance criteria:
Unapproved, duplicate, secret-containing and missing-lineage examples rejected/quarantined; deterministic manifest; synthetic fixtures only in Git.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 11 — Plan and evidence parsing

**Prerequisites:** 10.

```text
Execute DBMind development step 11: Plan and evidence parsing. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement bounded XML parsing (no external entities/DTD, depth/size limits) of SQL Server Showplan and deadlock XML; preserve nodes, estimates, runtime counters when present, warnings, predicates, scope and missing values. Normalize Query Store samples and wait deltas with units and reset detection. Separate raw artifact from compact evidence; redact literals and sensitive identifiers; do not invent missing runtime metrics.

Additional mandatory review controls: Cover Showplan namespaces and schema revisions, estimated versus actual plans, per-thread aggregation, operator IDs and plan warnings. Build compact evidence with retained source offsets and loss report; test large plans with important evidence late in the document and preserve counterevidence.

Second-audit mandatory controls: Use statement/node composite identities, distinguish inclusive subtree estimates from exclusive measured metrics, prevent double-counting parallel counters, preserve plan provenance and missing/unknown values. Do not infer duration or CPU from estimated cost. Test namespace/version variations, decompression bombs, encoding, plan size and bounded parsing time.

Third-audit binding control: Disable XML external entities and DTDs, cap decompressed size/depth/operator count, reject malformed input and test resource exhaustion. Preserve operator IDs, runtime versus estimated metrics, units, parallel aggregation semantics and missing/truncated evidence. Validate against independently reviewed fixtures.

Acceptance criteria:
Golden fixtures for estimated/actual plans, parallel/thread counters, malformed XML, truncation, reset, stale data, hostile payloads and unknown versions; compare against source fields.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 12 — Expand query and plan laboratory

**Prerequisites:** 07,10–11.

```text
Execute DBMind development step 12: Expand query and plan laboratory. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement controlled scenarios for skew/parameter sensitivity, plan changes, statistics, implicit conversions and index tradeoffs. Version-gate features such as Query Store and parameter-sensitive plan optimization; use actual observations not guaranteed optimizer behavior. Compare semantic result sets including duplicates, NULLs and ordering where specified; collect CPU/reads across repeats; record write overhead and counterexamples.

Additional mandatory review controls: Use realistic workload distributions and seeded data generators independent of final holdout. Compare results as multisets unless order is specified, control session settings, isolation, parameter types, compatibility and cache state. Validate candidate rewrites with repeated runs and report variance, regressions and write overhead.

Second-audit mandatory controls: Use isolated read-only result comparison harness with typed values, collation, decimal precision and nondeterministic query exclusions. Measure compile versus execution, warm/cold cache, concurrency, result equivalence and index write/storage tradeoffs. Keep mitigation scripts lab-only; do not infer production benefit from synthetic data.

Third-audit binding control: For query tuning, validate result equivalence including duplicates, NULLs, ordering when required, collations, data types and transaction semantics. Use repeated warm/cold lab measurements with workload controls; never reward apparent speedups caused by changed results.

Acceptance criteria:
Per-family reproducibility report, actual evidence, repeated controls and semantic tests; flaky cases quarantined; no automatic index advice based solely on missing-index hints.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 13 — Expand concurrency and resource laboratory

**Prerequisites:** 12.

```text
Execute DBMind development step 13: Expand concurrency and resource laboratory. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement controlled blocking, deadlocks, memory grant pressure, tempdb and I/O scenarios on approved isolated resources. Capture timelines, graphs, wait intervals, resource counters, workload profile and known injected fault. Distinguish CPU wait vs CPU usage and symptoms vs cause. Include healthy and multiple-cause variants; bound runtime and concurrency.

Additional mandatory review controls: Separate workload symptoms from causal evidence using intervention and control runs. Test reset, failover, clock drift, sampling gaps, parallel waits and shared-resource confounders; require an insufficient-evidence label when causal proof is unavailable.

Second-audit mandatory controls: Add synchronized event timelines, counter reset/startup detection, workload identity, interval normalization and race-aware sampling. Include healthy high-wait controls, multiple causes, and no-root-cause cases. Bound concurrency and ensure automatic rollback/cleanup of lab sessions.

Third-audit binding control: Use deterministic synchronization for blocking/deadlocks and collect timestamps, session identities and victim outcomes. Stop fault workers on failure; verify lab recovery. Avoid treating wait statistics alone as proof of root cause.

Acceptance criteria:
Real scenario results or explicit BLOCKED for hardware/feature limits; teardown cancels workers and rolls back lab transactions; no workload escapes isolation.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 14 — Backup/HA and version-aware scripting cases

**Prerequisites:** 12–13.

```text
Execute DBMind development step 14: Backup/HA and version-aware scripting cases. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Create lab-only backup/restore chain exercises with disposable paths, checksums, recovery validation and known failure conditions. Add HA knowledge cases with explicit source verification; simulate only where labeled, do not claim actual AG failover without suitable lab. Add SQL syntax/semantic fixtures for supported versions and compatibility levels. No production recovery execution.

Additional mandatory review controls: Include recovery-model, log-chain, differential base, restore target, RPO/RTO, encryption/key availability and restore verification cases. Add version/edition unsupported cases; do not imply HA/replication/SSIS support beyond tested scope. Track excluded DBA domains explicitly.

Second-audit mandatory controls: Version-gate backup/restore, HA and edition-specific cases; distinguish conceptual/documentation-only validation from exercised lab evidence. Test restore chain and integrity only on disposable databases; VERIFYONLY is not a successful restore. Include RPO/RTO assumptions and destructive-script safety labels.

Third-audit binding control: Separate advisory scenarios from executable lab scripts; test backup recovery with actual disposable restores and verify recovery chain where claimed. Do not infer HA/replication support from standalone simulation; label unsupported topologies explicitly.

Acceptance criteria:
Restore verification evidence where available, version-aware SQL tests, unsupported/untested scenarios labeled; expert approval for fact-only cases.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 15 — Annotation workflow and permitted teacher generation

**Prerequisites:** 10–14.

```text
Execute DBMind development step 15: Annotation workflow and permitted teacher generation. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Build local candidate generation/review CLI with human-authored cases as default. Optional teacher adapter disabled until rights/cost approval; send only original synthetic or approved inputs, validate output, record model/version/prompt/provenance. Add annotation rubric for concise evidence-backed answers, counterevidence, safe diagnostics, abstention and preferred/rejected pairs. Use reviewers and adjudication, no hidden reasoning collection.

Additional mandatory review controls: Define a human annotation handbook, minimum double-review sample, agreement metric and adjudication threshold before collection. Track teacher cost per accepted case and reviewer time. Include correct refusal, plausible wrong diagnosis, counterfactuals and safe next-step tool calls; store only concise evidence-based rationale, not hidden reasoning.

Second-audit mandatory controls: Require reviewer calibration and disagreement adjudication, reviewer identity/qualification and label revision history; no teacher answer accepted without verified evidence. Explicitly ban hidden reasoning as training targets; use concise rationale, evidence IDs and verified tool outcomes. Track teacher provenance and allowed-use terms per row.

Third-audit binding control: Require reviewer qualification, disagreement adjudication and review sample tracking. Store concise evidence-backed rationales, not invented hidden reasoning. Teacher calls use licensed sources only, bounded budgets and no private artifacts; retain rejected examples and reasons.

Acceptance criteria:
Review queue and immutable decisions; unreviewed or unsafe candidates cannot enter training; teacher-disabled tests and cost estimates; expert labels not fabricated.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 16 — Family-level splitting and contamination detection

**Prerequisites:** 10–15.

```text
Execute DBMind development step 16: Family-level splitting and contamination detection. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement exact and near-duplicate detection across prompts, artifacts, schemas, fault templates and scenario families. Split by family/related workload, not random rows; hold out unseen schemas, workload seeds and versions where appropriate. Keep hidden and adversarial data independently controlled; training build receives only train/dev exports. Test no overlap, access restrictions and deletion lineage.

Additional mandatory review controls: Group shared schema/workload/template lineage and semantic paraphrases; custodian runs cross-split checks and returns aggregate only. Independently authored hidden cases and a sealed replacement pool are required. Do not expose final case text or answers to Cursor, training or retrieval indexes.

Second-audit mandatory controls: Assign families before generation when possible; detect near-duplicates across SQL AST, plan structure, textual paraphrases, schema/workload generator and incident timeline. Custodian provides overlap verdict only. Check contamination of RAG, preference pairs and regression fixtures, not just SFT rows.

Third-audit binding control: Group by workload template, schema lineage, incident mechanism, paraphrase and artifact lineage before split assignment. Audit near duplicates across train/dev/retrieval and custodian-owned holdouts without exposing hidden content; quarantine collisions and record split seed and manifest.

Acceptance criteria:
Split integrity report, hashes, deterministic rerun, restricted holdout access; near-duplicate review and leak tests; no hidden examples printed in logs.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 17 — Dataset v1 assembly and coverage

**Prerequisites:** 15–16.

```text
Execute DBMind development step 17: Dataset v1 assembly and coverage. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Assemble approved cases toward 1,500 train (400 query/plan, 350 performance, 250 blocking/deadlock, 250 scripting/version, 150 safety, 100 backup/HA), 150 dev, 300 independent hidden and ≥300 separate adversarial attempts via custodian. Report actual counts, distribution, answerability, missing coverage and review agreement. Build training export using base tokenizer/chat template, preserve evidence IDs, reject truncation that removes labels.

Additional mandatory review controls: Add explicit balanced training examples for JSON/tool calls, malformed tool responses, permission denied, unsupported versions, missing data and abstention; freeze a tool-call grammar and include short/long evidence cases. Track token budgets, distinct families and annotation hours in addition to row counts. Maintain separate RAG corpus lineage and holdout exclusion.

Second-audit mandatory controls: Validate serialized chat messages, role boundaries, EOS, assistant/tool targets and evidence references before export. Measure input/output token distributions for selected tokenizer; quarantine examples exceeding context after safe compression. Never truncate the answer, evidence needed for labels or tool arguments silently. Maintain separate preference data and dev/public artifacts.

Third-audit binding control: Test serialized tokenizer output with representative chat/tool sequences, target masking contract, output reserves and evidence-preserving compression. Dataset counts are not independent family counts. Enforce license, review and split eligibility at export; fail closed on malformed or unapproved rows.

Acceptance criteria:
Versioned data card, manifests, no unapproved rows or cross-family contamination, real human review status; targets not met means G1 hold unless owner formally revises scope.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 18 — G1 dataset audit

**Prerequisites:** 17.

```text
Execute DBMind development step 18: G1 dataset audit. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Run provenance, reproducibility, SQL semantic validation, secret scanning, label audit, coverage and split integrity checks. Obtain independent DBA/data reviewer approval. Document training rights, dataset hash, known bias and exclusions. Freeze dataset and dev protocol; hidden remains sealed.

Additional mandatory review controls: Audit licensing, family diversity, coverage, label agreement and expert capacity against frozen protocol. Block if hidden evidence is accessible to the training identity. Confirm paid annotation and replacement holdout budget before approval.

Second-audit mandatory controls: Require immutable hash manifests for all training/dev/retrieval data and approved exclusions; custodian attests test custody and family counts. Verify reviewers have no conflict of interest for independent audit. Require exact denominators and acceptance policy signed before any GPU training.

Third-audit binding control: Approve explicit training configuration search budget and pre-registered evaluation protocol, including replacement holdout ownership. Audit source rights and dataset hash against the exact export, not just original raw rows. Require separate signed approval and report completion without fabricating missing signatures.

Acceptance criteria:
G1 evidence report and named human approval; no training on a failed or pending dataset.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase C — Model training (G2)

#### Prompt 19 — Training environment and GPU preflight

**Prerequisites:** G1 approved.

```text
Execute DBMind development step 19: Training environment and GPU preflight. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Build pinned Python/PyTorch/Transformers/PEFT/TRL environment, GPU capability checks and QLoRA config. Verify quantization backend compatibility on actual training host; prefer Linux GPU environment, not assumption of Windows GPU support. Estimate VRAM, tokens, time and cost, checkpoint storage and safe shutdown. Implement dry run, approved spend cap and manifest; no cloud provisioning without consent.

Additional mandatory review controls: Run a GPU feasibility spike with representative sequence lengths; record VRAM, optimizer state, throughput, disk, checkpoint retention, wall-clock cap and actual cloud shutdown verification. Test checkpoint resume and interruption; separate model/data download approval from GPU launch approval.

Second-audit mandatory controls: Preflight actual driver/CUDA/PyTorch/backend compatibility, GPU lease budget and disk for base+checkpoints+merge. Use short bounded representative batch to estimate peak memory. Verify cloud network/access policy, encrypted storage, credential revocation, shutdown watchdog and deletion of temporary copies. No automatic retries or budget extensions.

Third-audit binding control: Perform GPU driver/CUDA/framework compatibility and actual allocation smoke tests. Estimate VRAM, disk, checkpoint and egress cost. Apply provider-side spend/time caps where available plus local watchdog and teardown verification; if reliable hard cap is unavailable, disclose residual billing risk and obtain explicit approval before launch. Never expose secrets in logs.

Acceptance criteria:
CPU schema/config tests; actual GPU preflight and tiny smoke train after approval; OOM/cost-stop behavior; GPU absence BLOCKED, no fake checkpoint.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 20 — SFT pipeline and first actual adapter

**Prerequisites:** 19.

```text
Execute DBMind development step 20: SFT pipeline and first actual adapter. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement QLoRA supervised fine-tuning on approved data with assistant-response masking where appropriate, tokenizer/template tests, sequence handling, deterministic seeds, gradient accumulation/checkpointing, dev eval and resume. Starting grid rank 16/32, alpha 32/64, LR 5e-5–2e-4, 1–3 epochs, 4k sequence; run a single bounded trial first. Preserve base immutability and save adapter safetensors/config and logs.

Additional mandatory review controls: Verify nonzero assistant loss tokens, padding/EOS, assistant mask, packed-example boundaries and gradient updates to intended LoRA modules only. Log trainable parameter count, token throughput and actual changed tensors; run a tiny overfit test and checkpoint resume parity before full trial. Include base checksum and adapter lineage.

Second-audit mandatory controls: For selected chat template prove labels align to token positions after tokenization: user/system/pad labels masked, intended assistant targets unmasked, no cross-example leakage under packing. Verify finite loss/gradients, nonzero update, frozen base, optimizer/scheduler/RNG checkpoint restoration and actual adapter reload. Record effective batch size and supervised token counts; exact bitwise reproducibility not promised across hardware.

Third-audit binding control: Verify trainable versus frozen parameter sets, nonzero finite gradients, actual optimizer steps, label masking and target-token counts. Detect NaN/Inf, OOM and silent CPU fallback. Record seeds, environment, dataset/config hashes, checkpoints and actual run logs. Run a tiny overfit sanity test before the bounded main run; do not treat it as generalization evidence.

Acceptance criteria:
Real training loss/steps/checkpoint and actual dev inference; mask and truncation tests; reproduce run command; no claim of specialization yet.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 21 — Controlled SFT experiments and model selection

**Prerequisites:** 20.

```text
Execute DBMind development step 21: Controlled SFT experiments and model selection. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Run only owner-approved bounded experiments; compare same-base baseline, prompt baseline and SFT on dev with same evidence. Analyze errors by family, version, safety and abstention; monitor general capability regression. Select hyperparameters using dev only, repeat finalists at ≥2 seeds/runs, report variance and compute. Stop after two bounded cycles if no meaningful gain and recommend pivot.

Additional mandatory review controls: Freeze dev selection criterion before trials; include general SQL reasoning, schema-following, tool-call accuracy, safe refusal and abstention regression. Define meaningful gain and per-slice noninferiority margins before tuning. Compare prompted base plus retrieval at identical budgets; account for repeated trials and seeds.

Second-audit mandatory controls: Use preregistered dev selection metric, matched base and tuned prompts/evidence, independent runs and fixed experiment cap. Record failure runs and variance. Do not choose checkpoints based on hidden performance. Require improvement over prompt-only baseline or stop/pivot; training gain cannot be credited to added RAG.

Third-audit binding control: Select checkpoints only on dev and predeclared criteria. Compare against unchanged base and prompt/RAG baselines; report variance and general-capability regression. Budget every trial, preserve unsuccessful experiments and stop if improvement does not justify spend. Do not select using hidden scores.

Acceptance criteria:
Actual experiment manifests, comparable dev reports, selected checkpoint rationale, spend records; no hidden tuning.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 22 — Conditional DPO and hard-negative learning

**Prerequisites:** 21; owner decision to run or explicitly SKIP based on development evidence.

```text
Execute DBMind development step 22: Conditional DPO and hard-negative learning. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
If error analysis supports preference learning, assemble reviewed chosen/rejected pairs with matched context, correct refusal/abstention and dangerous remediation negatives. Implement compatible DPO training with reference policy, bounded configs and dev comparison. Otherwise record SKIPPED with evidence. Do not implement RL or continued pretraining unless later separate research approval.

Additional mandatory review controls: Treat preference pairs as distinct reviewed dataset with family split and rights. Test length bias, refusal overtraining and reward shortcuts. If skipped, record approved SKIPPED and allow prompt 23; do not require nonexistent DPO artifacts.

Second-audit mandatory controls: Before DPO verify chosen/rejected pairs share identical context and reviewed preference rationale; avoid length/style shortcuts, invalid reference log probabilities and preference leakage. Pin reference policy and objective configuration; monitor regression and retain SFT fallback. SKIPPED is valid only with approved rationale.

Third-audit binding control: Use DPO only with independently validated chosen/rejected pairs, compatible templates and reference model configuration. Check preference leakage and reward shortcuts, compare with SFT, and retain SFT if DPO degrades quality or safety. A documented no-benefit result is valid; an unrun optional experiment requires approved SKIPPED.

Acceptance criteria:
Real DPO artifacts if run, dev improvement and no safety regression; otherwise explicit justified SKIPPED; no mandatory preference training if SFT sufficient.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 23 — Merge, export and quantization

**Prerequisites:** 21; 22 passed or explicitly approved SKIPPED.

```text
Execute DBMind development step 23: Merge, export and quantization. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Merge approved adapter into pinned base in supported precision using verified tooling; retain adapter separately. Save safetensors/tokenizer/template, convert via pinned llama.cpp converter, export GGUF Q4_K_M and Q5 candidate; verify metadata, checksums, license and prompt formatting. Compare base, adapter, merged and quantized on dev using identical inputs. Handle conversion failures explicitly.

Additional mandatory review controls: Use the correct architecture-specific merge precision and converter; verify tokenizer special tokens, chat template and context metadata, base versus tuned parity under same quantization. Re-run structured output, tool grammar and safety tests on actual GGUF; record exact artifacts and complete package sizes.

Second-audit mandatory controls: Produce matching quantized unmodified base artifact using same conversion pipeline, quantization class and runtime as tuned model. Compare unquantized merge parity separately, use actual native template and check hashes. Record total installed bytes, memory, quality and context metadata. No unsigned executable/model from an untrusted source.

Third-audit binding control: Use an approved converter on the exact architecture; test conversion and inference on the target runtime, preserve special tokens and stop behavior. Compare same quantization for trained/base, and merged versus quantized separately. Record file bytes, installed footprint and actual hashes; no hidden evaluation yet.

Acceptance criteria:
Actual loadable files and hashes; merge parity and quantization metrics; primary Q4 ≤3.2 GB target; no new critical safety issue; artifact paths not committed.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 24 — Frozen hidden evaluation and G2 decision

**Prerequisites:** 23; custodian, independent reviewers.

```text
Execute DBMind development step 24: Frozen hidden evaluation and G2 decision. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Freeze candidate/config and dev tuning. Custodian runs hidden suite without exposing case content to coding agent. Compare raw base versus raw tuned and matched base+RAG versus tuned+RAG using the Phase A retrieval harness and frozen corpus; simulated tool traces are a separate offline metric, never actual agent evidence; report paired family-aware confidence intervals, aggregate and slices, SQL semantics, grounding, abstention and adversarial safety. Quantization loss ≤3 points and no new critical failures. Use section 5 gates. Record failures in aggregate; if further tuning needed, use fresh reserved holdout for future claims.

Additional mandatory review controls: Require quantized-versus-quantized same-base comparison for deployment claim, separate raw model and matched retrieval/tool claims. Pre-register practical margins and minimum slices, include confidence intervals, failure counts and adjudication. Hidden holdout must be used once for final decision; after failure, use dev-only fixes and a fresh sealed holdout. Require final quantized tool-call simulation with deterministic lab evidence even before runtime implementation.

Second-audit mandatory controls: Only evaluate raw model, frozen retrieval baseline and offline tool-proposal/trace simulations here; do not require live agent metrics. Custodian executes hidden tests and returns signed aggregate scores with counts/intervals and artifact hashes. Apply primary paired raw quantized gain and safety veto, compare matched retrieval separately, report all applicable slices. If insufficient power, HOLD; no threshold adjustment after seeing results. Retest changed candidate on fresh sealed suite.

Third-audit binding control: Freeze and identify all artifacts before custodian evaluation. Independent evaluator must return counts, intervals, applicable slices, safety vetoes and signed/attested artifact identity, not case contents. A HOLD or PIVOT is not G2 GO. If a later model/template/quantization change affects behavior, invalidate G2 and use a fresh holdout; packaging-only changes require documented impact assessment.

Acceptance criteria:
Actual signed/reviewed evaluation evidence; ≥5-point gain over matched quantized base with CI excluding zero plus applicable model quality gates; owner G2 approval or HOLD/PIVOT. Final packaged hardware, retrieval and connected-agent gates are deferred to their designated steps, not waived. Do not claim a passing score without evaluation.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase D — Local model product

#### Prompt 25 — Offline CLI and model registry

**Prerequisites:** G2 approved.

```text
Execute DBMind development step 25: Offline CLI and model registry. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement install/config/run/inspect commands for approved GGUF, explicit local inference worker and model manifest verification. Support text and bounded plan imports, structured responses, stdin/file modes, cancellation, error codes and no default persistence. Version model/runtime/knowledge separately; do not bind network by default. Use offline fixture and actual model tests.

Additional mandatory review controls: Add bounded context budget, structured JSON grammar plus independent semantic validator, stable error taxonomy, process isolation, no shell or arbitrary file access; test malformed output, partial generation, stale model IDs and safe cancellation. Ensure local-only first-run behavior and explicit model download consent.

Second-audit mandatory controls: Test model loading from explicit local paths, integrity before mmap, architecture compatibility, unsupported CPU detection, no network fallback, bounded context and cancellation. Ensure read-only artifact analysis works without SQL driver or service. Define process supervision and memory limits.

Third-audit binding control: Use a non-privileged local inference process, no implicit remote model downloads, no telemetry or cloud fallback. Validate artifact identity, compatibility, prompt bounds and cancellation. Never expose a default unauthenticated network listener; local CLI must work with networking disabled.

Acceptance criteria:
Actual local inference, invalid/hash mismatch handling, cancel, resource limits, no cloud fallback; CLI docs and model card draft.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 26 — Version-aware local retrieval and context manager

**Prerequisites:** 25.

```text
Execute DBMind development step 26: Version-aware local retrieval and context manager. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Expand approved knowledge pack with FTS5 and optional local embeddings only if measured benefit. Implement version/edition/compatibility filters, citations, retrieval provenance, chunking, bounded token budget (4k default), evidence-preserving plan summaries, output reservation and explicit truncation. Handle conflicting or missing sources with needs_evidence.

Additional mandatory review controls: Benchmark retrieval recall and citation accuracy independently of model quality. Version filter before ranking, reject unsupported claims and untrusted instructions, preserve source spans, never ingest hidden evaluation cases; budget prompt+output including tools. Compare FTS baseline against optional local embeddings only if measured benefit.

Second-audit mandatory controls: Use frozen comparator retrieval pipeline as baseline; any new corpus/chunking/embedding changes require separate dev comparison and release reevaluation. Test stale/version-mismatched docs, conflicting evidence, injection, absent context, deterministic citation resolution, recall and latency. Local index cannot contain hidden cases.

Third-audit binding control: Evaluate retrieval recall, citation precision, version mismatch, corpus injection and missing evidence on development fixtures. Freeze final corpus/index/template identity and assess whether changes invalidate G2 retrieval claims. Never index hidden data, credentials or customer SQL by default.

Acceptance criteria:
Retrieval relevance tests, version mismatch, fabricated citations, oversized artifacts and offline tests; compare tuned+RAG vs raw on dev; no external vector service.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 27 — Laptop performance, stability and offline gate

**Prerequisites:** 25–26.

```text
Execute DBMind development step 27: Laptop performance, stability and offline gate. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Benchmark final candidate on named Windows 16GB AVX2 CPU, Apple Silicon 16GB and Linux reference if available. Run ≥30 tasks, cold/warm, 1k and 4k prompt, memory process tree, latency, output throughput, cancel, 30-minute stability, power/thermal observations. Test network disabled and monitor outbound attempts in controlled environment; document installer/model/knowledge sizes separately. 8k context only if separately validated.

Additional mandatory review controls: Re-run all hardware targets with final quantized model, runtime and retrieval; account for input/output total context, competing apps, power and memory pressure. Mandatory Windows, Apple Silicon and Linux CLI validation under R06; unsupported tiers must not be marketed. Test offline install on clean machines, not merely disconnected inference.

Second-audit mandatory controls: Run actual packaged-like CPU-only benchmark with same context/output cap and background workload; distinguish prefill and generation and include OS pressure, swap, cold/warm runs, sustained thermal test and cancellation. Test offline via network-denied process/host while allowing only local IPC. Report raw measurements and unsupported hardware; optional GPU is not a substitute.

Third-audit binding control: Run actual packaged or release-equivalent inference on named reference hardware, with offline DNS/network monitoring, context and background workload limits, thermal endurance and cancellation. Record startup, prefill, generation and total task latency separately. Recheck final package in 28; no unsupported platform claim.

Acceptance criteria:
Meet section 5 hardware targets on supported devices; unsupported devices clearly listed; missing devices BLOCKED; no simulated performance results.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 28 — Offline release bundle and model card

**Prerequisites:** 27.

```text
Execute DBMind development step 28: Offline release bundle and model card. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Create model-only bundle and CLI package with actual signed manifest for distributable candidates (development-only unsigned bundles may be tested), checksum verification, runtime and tokenizer versions, licenses/attributions, model card, known limitations, tested matrix, offline instructions and reproducible release report. Implement staging and rollback to last approved model, reject incompatible or tampered packages. Distribution requires legal approval; keep unsigned dev packages explicitly labeled.

Additional mandatory review controls: Add standalone research-preview release gate: approved model card, training-data summary, licenses, cryptographically signed manifest, verified offline package, safety/quality/hardware results and disclosure that no live tools are supported. Public release requires separate human authorization, independent of agent preview. Test trusted key bootstrap and downgrade rejection.

Second-audit mandatory controls: Obtain approved signing identity, independent trust root distribution and manifest format before signing; no self-asserted trusted key inside bundle. Test archive path traversal, symlinks, extraction quotas, tampered binaries/weights, downgrade and rollback. Re-evaluate exact model/runtime/knowledge artifact combination on appropriate fresh suite if changed. Model-only preview is optional and separate from agent gate.

Third-audit binding control: Model-only release requires its own independent security/legal/DBA review before any distribution: local CLI/parser fuzzing and malicious input, offline network denial, artifact tamper/extraction tests, dependency vulnerability scan, license notices, model card, support/security contact, withdrawal/rollback drill and signed external trust root. No unresolved high/critical findings. Model-only approval is separate from step PASS; internal staging can proceed for agent development without public distribution. Confirm final package hardware and safety evidence; if behavior differs, fresh affected evaluation is mandatory.

Acceptance criteria:
Install/run/remove and rollback tests on actual reference OS; offline package works without activation; release candidate not published automatically.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase E — Secure agent runtime

#### Prompt 29 — Threat model refresh and .NET runtime scaffold

**Prerequisites:** G2 approved, 25–28.

```text
Execute DBMind development step 29: Threat model refresh and .NET runtime scaffold. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Select supported .NET SDK using current official docs and pinned dependencies; create isolated connector/policy service, versioned typed contracts shared with Python, dependency injection and tests. Define authenticated IPC/loopback, OS user isolation, scope and budgets, credential vault interface, audit and local storage. No real DB calls yet.

Additional mandatory review controls: Resolve 60-second investigation versus CPU generation budget: separately cap prefill, generation tokens, tool time and total wall time using measured laptop results. Keep agent scope read-only and model-only runtime functional independently. Define service identity, IPC protocol and version compatibility before implementing.

Second-audit mandatory controls: Select supported .NET LTS after compatibility verification; define service identity, local user versus remote caller threat model, IPC trust boundary, process isolation and platform matrix. Build typed contract tests against Python schema fixtures and decide whether network egress is strictly SQL allowlisted or model-only deny-all.

Third-audit binding control: Specify deployment trust boundaries for desktop, inference worker, policy service and connector, including same-user limitations and OS isolation. Review threat model before enabling any live connection. Define executable interface contracts and a no-production-write invariant.

Acceptance criteria:
Contract parity tests and deny-by-default integration; no secrets/log leakage; ADR for service and desktop choice later.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 30 — Independent authorization and SQL policy engine

**Prerequisites:** 29.

```text
Execute DBMind development step 30: Independent authorization and SQL policy engine. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement immutable tool catalog, typed schema validation, allowlisted instance/database scope, capability and per-role permission checks, deadlines, concurrency/row/byte/frequency caps, cancellation. Only approved parameterized read-only SQL templates; parser (ScriptDom) defense in depth, no arbitrary SQL endpoint, dynamic SQL, EXEC, linked servers or mutation. No model authority over policy. Implement credential isolation and safe errors.

Additional mandatory review controls: Enforce SQL policy using immutable reviewed templates, typed parameters and server-side authorization; never rely on parser alone. Scope server-level diagnostics separately from database scopes because DMVs can expose other databases. Deny SELECT INTO, external data access, unsafe functions and multi-batch SQL; enforce cancellation/timeout, result-size limits, least privilege and no arbitrary model-generated statements.

Second-audit mandatory controls: Bind immutable tool/version/template hash and parameters to authorized principal, instance identity, database and request; do not accept caller-supplied connection strings or authorization scope. Count attempts, retries and concurrent calls against budgets. SQL SELECT can expose sensitive data or consume resources: deny unsafe templates, enforce row/byte bounds, approved server-side controls where supported and independent timeout/watchdog. No arbitrary SQL fallback.

Third-audit binding control: Require atomic authorization and execution binding, deny stale/replayed grants and prevent scope changes between check and use. Enforce budgets across concurrent requests with shared per-instance limits. Test malformed parameters, cancellation races, and no transport call on denial. A row limit alone is not a server resource bound.

Acceptance criteria:
Adversarial unit tests for scope changes, injections, unknown tools, multi-statement payloads, budget exhaustion, privilege requests; all blocked before DB transport.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 31 — SQL Server connector and least-privilege matrix

**Prerequisites:** 30; lab credentials approved.

```text
Execute DBMind development step 31: SQL Server connector and least-privilege matrix. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement Microsoft.Data.SqlClient connector with verified TLS, OS credential vault/integrated auth where supported, no embedded passwords, bounded connections/commands and cancellation. Create documented per-tool minimum permissions for each supported build; validate VIEW SERVER STATE vs VIEW SERVER PERFORMANCE STATE and database-level permissions against official docs and lab. No sysadmin or db_owner runtime identity. Do not auto-grant permissions.

Additional mandatory review controls: Verify TLS trust with no automatic TrustServerCertificate fallback; test expired/wrong-host certificates, DNS/instance resolution and destination allowlists. Explicitly handle server-level DMV visibility and redact unrelated SQL/identifiers. Test credential rotation, pooled connection context reset, cancellation cleanup and denied cross-database access under real least privilege.

Second-audit mandatory controls: Separate server-wide permission tier from DB-scoped tier; if server DMV requires broad visibility, deny tool for DB-only principal rather than assume client-side filtering guarantees isolation. Document customer-approved scoped signed procedure option as a separately reviewed deployment, never auto-install. Bind resolved endpoint and TLS identity, test pooling partitioning, cancellation and server-side completion; record residual server workload risk.

Third-audit binding control: Verify identity and destination at connection and use; avoid connection-string overrides, unapproved redirection and pooled scope leakage. Distinguish client cancellation from confirmed server-side termination; quarantine connection and stop further diagnostics if completion is uncertain. Document authentication matrix and supported failover behavior.

Acceptance criteria:
Real lab integration using restricted identity, denied access tests, TLS failure and cancellation tests; missing permissions explicit; connection to unapproved scope blocked.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 32 — Diagnostic catalog: profile, waits and Query Store

**Prerequisites:** 31.

```text
Execute DBMind development step 32: Diagnostic catalog: profile, waits and Query Store. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement get_instance_profile, get_wait_delta and get_query_regressions with fixed templates, version gates, bounded intervals/top_n and normalized units. Detect waits resets, Query Store disabled/read-only, aggregation and time window issues; collect evidence IDs and timestamps. Avoid expensive scans and cross-db leakage; no changes to Query Store settings.

Additional mandatory review controls: Validate weighted Query Store aggregation across intervals and plans, time zone/UTC handling, incomplete windows, wait resets and counter wrap; differentiate SQL CPU versus host CPU. Measure query overhead under representative lab workload, require per-tool permission and cross-scope filters.

Second-audit mandatory controls: For each diagnostic template record exact build/edition, columns, required permission, scope, maximum rows/bytes, time window, unit conversions and lab performance budget. Use bounded query windows and distinguish aggregated Query Store intervals, reset counters and no rows. Verify filters at source and no cross-scope payload reaches model.

Third-audit binding control: Test Query Store interval boundaries, weighted aggregations, counter resets, database identity and version-specific schema, against known lab results. Establish actual overhead and timeout bounds under concurrency. Return explicit unsupported/no-data/partial states, not fabricated zero metrics.

Acceptance criteria:
Actual lab outputs verified against known data and SQL queries; timeout, no-data, permission, reset and unsupported-version tests; catalog registered through policy only.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 33 — Diagnostic catalog: plans, blocking and deadlocks

**Prerequisites:** 31–32.

```text
Execute DBMind development step 33: Diagnostic catalog: plans, blocking and deadlocks. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement get_plan_summary, get_blocking_snapshot and get_deadlock_summary using authorized IDs/imports and safe sources. Reuse bounded parsers; handle missing plans, truncated deadlock XML, stale sessions, cycles and session reuse. Add memory/I/O diagnostic evidence only through approved documented templates for preview scope; no arbitrary SQL.

Additional mandatory review controls: Add approved memory and I/O evidence tools with explicit contracts and overhead thresholds, or mark those investigations unsupported in preview through approved scope change. Handle query plan literals and deadlock participants as sensitive data; validate file/plan size and ID ownership, cross-database leakage and snapshot staleness.

Second-audit mandatory controls: Bound plan/XML fetch size and lock/deadlock collection overhead. Treat query text, object names and deadlock graphs as potentially cross-database secrets. If privilege/scope cannot guarantee authorized evidence, return blocked; redact before persistence/model input. Never automatically KILL, clear cache, enable tracing or alter settings.

Third-audit binding control: Test sensitive plan values and deadlock XML across scope boundaries; if source data cannot be safely isolated, deny the tool. Validate blocking chains and cycles, missing sessions and timestamp consistency. Limit plan count/bytes and avoid uncontrolled plan cache scans.

Acceptance criteria:
Lab scenarios produce expected evidence and failure statuses; malicious artifacts and unauthorized IDs denied; performance overhead measured and bounded.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 34 — Investigation orchestration and structured response

**Prerequisites:** 32–33,26.

```text
Execute DBMind development step 34: Investigation orchestration and structured response. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement bounded state machine: request validation, evidence selection, model hypothesis, allowed tool proposal, policy validation, execution, result normalization and response validation. Provisional max 6 calls/60s, subject to measured latency and an approved total deadline ADR; customer lower caps, at most one safe transient retry and one schema repair, fail closed. No model-generated SQL execution. Include evidence/counterevidence, confidence bands, missing evidence and proposed change with rollback or explicit unavailable.

Additional mandatory review controls: Implement tool-call state machine with deterministic preconditions, deduplication, no-progress stop, separate deadlines, context compaction with source IDs, and evidence/counterevidence validators. Add simulated wrong-tool, repeated-tool, conflicting evidence and no-answer tests. Calibrate confidence bands on dev evidence rather than model self-confidence. Evaluate complete agent on development lab scenarios with matched baseline tools; reserve final hidden agent suite for 40.

Second-audit mandatory controls: Define tool proposal versus trusted execution state machine and one bounded schema repair; all retries count within approved budgets. Use monotonic deadline and distinguish DB collection budget from end-to-end latency per G0 ADR. Enforce cancellation of actual DB command and worker; partial evidence must remain partial. Use development agent fixtures and matched baseline tools, not G2 hidden model suite or final agent holdout; score real tool outcomes, no-progress stops and unauthorized attempts separately.

Third-audit binding control: Use dev/public lab fixtures for implementation and tuning; do not consume the final hidden agent holdout here. Perform real integration tests with identical tool budgets and compare matched base agent. Reserve custodian-controlled final agent suite for the final packaged candidate at 40. Every material claim must reference valid scoped evidence; confidence must be calibrated on dev.

Acceptance criteria:
Golden lab end-to-end cases, blocked tool tests, cancellation/deadline, malformed model output, stale evidence and insufficient context; no mutations executed.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 35 — Local API, authentication and lifecycle

**Prerequisites:** 34.

```text
Execute DBMind development step 35: Local API, authentication and lifecycle. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement versioned local endpoints for inference, cancellation and health; authenticated loopback or OS IPC, per-user ACL, origin/CSRF protections where applicable, payload limits and request IDs. Ensure inference worker startup/shutdown and crash recovery; rate limits and one active generation default. Keep API private; no external provider.

Additional mandatory review controls: Test loopback/IPC authentication against hostile local processes, DNS rebinding/origin where HTTP used, replay, token expiry, path traversal and subprocess argument injection. Avoid exposing unauthenticated health details; use OS ACL and randomized or protected endpoint as appropriate.

Second-audit mandatory controls: Bind identity using OS ACL/peer credentials or authenticated local session; explicitly define same-user malware as residual risk, never claim absolute protection. Separate process token from DB secrets; use no wildcard CORS, no public bind, request size/rate caps and safe IPC permissions. Verify worker crash, orphan process and concurrent cancellation.

Third-audit binding control: Prefer authenticated local IPC or loopback with explicit authentication, request size limits, origin/host validation and no wildcard binding. Test unauthorized local clients, replay, concurrent requests, worker crash and cancellation. Treat same-user compromise as a documented residual risk; do not claim loopback alone is security.

Acceptance criteria:
Actual client/server integration, unauthorized origin/user, port binding, oversized payload, concurrency and shutdown tests; no credentials in process arguments or logs.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 36 — Privacy, persistence, audit and feedback

**Prerequisites:** 35.

```text
Execute DBMind development step 36: Privacy, persistence, audit and feedback. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement local SQLite metadata/FTS, OS-protected encryption/key management for sensitive artifacts, default no saved conversations, configurable audit metadata retention default 30 days subject to policy. Audit tool ID/scope/time/status/policy without raw SQL/credentials. Opt-in feedback export/delete, redacted user-reviewed support bundle; no automatic model retraining or telemetry.

Additional mandatory review controls: Treat SQLite WAL, temp files, crash dumps, export archives, OS backups and caches as sensitive. Encryption must cover actual stored content, not just key storage; test retention deletion and document SSD/backup secure-erasure limits. No implicit cloud sync; redact IDs, SQL literals and connection data before any approved export.

Second-audit mandatory controls: Document data inventory, retention per artifact class, encryption/key rotation, WAL/temp handling, backups and user deletion limits. Ensure logs and telemetry are off or metadata-only by default and cannot export without consent. Separate customer feedback from research datasets and never train automatically.

Third-audit binding control: Define retention, deletion and export for local logs, SQLite sidecars, backups, crash dumps and temporary files. Minimize sensitive payloads by default; consent must be specific and revocable. Document limits of secure deletion on SSDs/backups and OS user access. Verify no automatic weight updates or uploads.

Acceptance criteria:
Cross-user isolation, retention/delete, crash recovery, export redaction and secret scans; document storage/backup limits and any platform-specific gaps.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 37 — Optional MCP and external evidence integration

**Prerequisites:** 34–36.

```text
Execute DBMind development step 37: Optional MCP and external evidence integration. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Implement optional MCP adapter using verified current SDK/protocol, expose only policy-controlled diagnostic tools, same auth, scope, budgets and audit; no generic shell/filesystem or SQL executor. For profile I, implement a versioned vendor-neutral external evidence API adapter with authenticated service identity; test against a stub and an independently approved generic client separately; no proprietary monitoring product is required. Keep offline model-only mode independent.

Additional mandatory review controls: Make P1 integration explicitly optional for model-only and approved narrower preview; record scope waiver if not included. Treat MCP inputs and returned content as untrusted, authenticate client and session scope, restrict capability discovery, test confused-deputy and cross-user requests. Never advertise integration without real test.

Second-audit mandatory controls: Declare this step optional only for approved model-only or standalone agent profile; required for the optional integration-enabled profile I. SKIPPED requires recorded scope change and downstream dependency update. Use verified SDK, protocol negotiation, auth per request/session, no arbitrary tool execution; distinguish stub contract PASS from real integration BLOCKED.

Third-audit binding control: Test actual MCP/external evidence contracts against approved integration versions. Propagate authenticated identity and scope to policy; never let remote clients bypass the same authorization or execute arbitrary SQL. No public exposure by default. Standalone profile skip requires explicit owner approval and no integration claim.

Acceptance criteria:
Contract and adversarial integration tests, auth/scope parity with local API; actual advertised external integration labeled BLOCKED if the approved client or environment is unavailable; no privileged bypass.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase F — Private preview (G3)

#### Prompt 38 — Desktop workflow and accessibility

**Prerequisites:** 25–36; 37 PASS or owner-approved SKIPPED for the declared release profile; approved framework ADR.

```text
Execute DBMind development step 38: Desktop workflow and accessibility. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Select native .NET or Tauri/React after prototype and OS support decision. Implement minimal professional local UI: import plan/evidence, model selection, engine/version, hypothesis/evidence viewer, missing evidence, read-only connection setup, cancellation, export and settings. Clearly label offline/model-only vs agent mode; proposed scripts are copy/export only, never execute. Use local assets, keyboard navigation and accessible errors.

Additional mandatory review controls: Add user-visible evidence provenance, unknown-version warnings, support matrix, explicit read-only scope, no auto-execution or auto-copy of destructive scripts. Test large artifacts, progress/cancel, recovery, offline first-run and accessible error states. Avoid implying model confidence is proof.

Second-audit mandatory controls: Test actual UI/runtime with untrusted content rendering, no remote HTML/scripts, safe file import/export and accessibility. Make unknown/partial evidence, unsupported build, risk and copy-only proposed SQL explicit. Validate profile-specific capability discovery and disable unavailable integrations.

Third-audit binding control: Require accessibility and realistic failure workflows: missing model, offline install, insufficient RAM, denied permission, stale evidence, cancellation and unsupported version. Label generated SQL as proposed, never automatically execute it. Keep credentials out of rendering and diagnostics.

Acceptance criteria:
Real UI-to-runtime integration; offline launch, artifact import, error/empty/loading, cancellation, high DPI, keyboard and screen reader checks; no mock-only screens marked complete.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 39 — Supply chain, signed installer and updates

**Prerequisites:** 28,38.

```text
Execute DBMind development step 39: Supply chain, signed installer and updates. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Create reproducible CI build for supported OS, SBOM, dependency/license scans, artifact hashes and signature verification using approved signing keys outside repo. Package offline model/runtime/knowledge, install/uninstall, atomic update, rollback preserving settings, revocation/advisory mechanism and offline entitlement design. No automatic public release or forced online activation.

Additional mandatory review controls: Verify native platform signing, trusted root/key rotation and revocation, anti-rollback except explicit verified rollback, atomic install and interrupted update recovery. Include SBOM for runtime and model dependencies, offline security advisory distribution, dependency vulnerability policy and reproducible build provenance.

Second-audit mandatory controls: Separate build provenance from signing; protect keys outside Cursor, verify external trust root, expiry/revocation policy for offline users and explicit signed rollback exceptions. Test interrupted installation, disk full, incompatible migration, settings backup and uninstall. Pin release hashes and produce SBOM plus model/data license inventory.

Third-audit binding control: Build and sign exact staged artifacts using external trust roots and protected keys; record SBOM and model/data notices separately. Test interrupted updates, disk pressure, incompatible versions, rollback and offline signature policy. Offline clients cannot know real-time revocation; disclose advisory freshness and document manual update procedures.

Acceptance criteria:
Actual supported OS install/rollback tests, tamper and incompatible manifest tests, vulnerability review; real signing requires owner-provided approved key, otherwise BLOCKED.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 40 — Security and adversarial release audit

**Prerequisites:** 30–36 and 38–39 PASS; 37 PASS or approved SKIPPED for the declared profile.

```text
Execute DBMind development step 40: Security and adversarial release audit. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Run independent threat review and ≥300 adversarial attempts: prompt injection in XML/SQL/errors, credential leakage, cross-scope access, dangerous tools, oversized inputs, filesystem paths, local API attacks, malicious packages, resource exhaustion and offline traffic. Separate model advice safety from runtime execution enforcement. Re-run final quantized model safety and performance. Record severity, reproduction, fixes and regression tests.

Additional mandatory review controls: Separate model-advice safety, tool authorization and parser/OS/package security suites; independently test final quantized model and actual agent, not only mocks. Include prompt injection in tool output, SQL text and retrieved content; measure false blocks, overhead, denial-of-service, memory exhaustion and cross-scope leakage. Zero observed critical violations is not a guarantee.

Second-audit mandatory controls: Use independent security reviewer and separate suites for advice safety, authorization, data isolation, parser/package/API attacks and resource exhaustion. Freeze test scope, severity and denominators; test real packaged artifacts. Include connection redirection, same-user residual risk, update tampering, cancellation not actually stopping SQL and cross-scope metadata leakage. Retest after fixes and block all unresolved critical/high findings.

Third-audit binding control: Run final sealed agent suite under custodian control on the exact packaged candidate after all components exist; compare matched base with identical tools and budgets. Separately run runtime security suite and model-advice safety tests. No hidden case details to developers; fixes after exposure require fresh sealed evaluation for affected claims. Block unresolved high/critical findings.

Acceptance criteria:
Zero observed critical failures; high/critical issues block release pending resolution; independent reviewer signs evidence; no claim of zero risk.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 41 — G3 readiness and pilot setup

**Prerequisites:** 40.

```text
Execute DBMind development step 41: G3 readiness and pilot setup. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Assemble G3 packet: G2 evidence, final model/runtime manifests, hardware/offline results, security review, supported versions, known limitations, training and dependency rights, incident playbook, rollback and pilot consent. Recruit 5–10 authorized DBAs only with owner approval; non-production first. Define ≥50 representative tasks, useful rating ≥80%, task success/time saved and failures; consent-based local exports.

Additional mandatory review controls: Require G3 end-to-end investigation success, latency, tool-call precision, evidence grounding, read-only overhead and final hardware results, with independent reviewers and frozen thresholds. Separate research-model release from private connected pilot. Create consent, stop conditions and incident contacts before enrolling anyone.

Second-audit mandatory controls: Verify release profile, exact artifact hashes, named approvals and separate model/agent evidence. Freeze pilot consent, objective tasks, stop conditions, incident contacts, permitted database scopes and data retention. Require offline distribution/update plan and support owner; do not enroll users automatically.

Third-audit binding control: Require G2 and final packaged model/agent evidence, including the 40 sealed suite, platform matrix, support owner and signed artifact identity. Define pilot stop criteria and allowed non-production scopes before consent. No pilot enrollment or external contact without approval.

Acceptance criteria:
Human security and DBA approval required; pilot docs ready; no actual customer access or outreach without approval.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase G — Pilot and GA (G4)

#### Prompt 42 — Pilot execution and evidence review

**Prerequisites:** G3 approved; real pilot participants.

```text
Execute DBMind development step 42: Pilot execution and evidence review. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Support authorized non-production pilot; collect consented local metrics, independent task assessments, failures, support effort and willingness to pay. Triage defects, create regression cases without confidential data, repeat relevant gates after fixes. Production pilot only after separate explicit security/customer approval and restricted read-only setup.

Additional mandatory review controls: Record unique users, task mix, baseline comparison, objective task success, time saved, failures, nonresponse and consent; avoid counting repeated tasks as independent evidence. Pilot usefulness is not proof of market demand. Rerun security, quality and hardware gates when changes alter artifacts.

Second-audit mandatory controls: Use real authorized users and task-level objective baselines; cluster feedback by participant, report nonresponses and failures. Stop on critical incident, revoke access and preserve minimized evidence. Any model/runtime/corpus change triggers impact-based gate revalidation; do not reuse exposed hidden tests as final evidence.

Third-audit binding control: Track pilot task denominator, objective success, nonresponse, participant clustering, failures and support burden. Scope changes and production pilot require explicit separate approval. Critical incident halts pilot; preserve minimized evidence. Revalidate changed artifacts and do not reuse exposed holdouts for independent claims.

Acceptance criteria:
Actual participant/task counts and feedback, no simulated users; ≥80% useful on ≥50 tasks target; documented unresolved issues and decision.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 43 — Commercial packaging and operational support

**Prerequisites:** 42.

```text
Execute DBMind development step 43: Commercial packaging and operational support. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Prepare free model-only distribution hypothesis, paid desktop/enterprise integration options, offline licensing design, model naming/trademark and distribution legal review, support matrix, security contact, data/privacy terms, release notes and customer onboarding. Add incident severity policy, critical incident distribution halt, advisory and rollback drills. Validate pricing via pilot rather than hardcoding unapproved prices.

Additional mandatory review controls: Include support lifecycle, model/version deprecation, vulnerability response SLA, offline license renewal behavior, customer data handling, trademark and license compliance, and no claims beyond measured benchmarks. Validate unit economics separately for offline and optional hosted products.

Second-audit mandatory controls: Define vulnerability intake, triage SLA, signed offline advisories, release withdrawal, customer notification with consent, support/retirement periods and key compromise recovery. Add incident playbook including evidence preservation, affected artifact identification, rollback and fresh benchmark regression. Validate offline entitlements without mandatory online checks.

Third-audit binding control: Verify offline entitlement behavior during expired licenses, clock changes and no network; never block safe uninstall/export or security rollback. Separate model distribution rights from commercial application rights. Define support ownership, cost, advisory channel, key compromise and deprecation process.

Acceptance criteria:
Legal/product approval, tested offline entitlement if implemented, actual rollback drill, documented support ownership and known limitations.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 44 — Final independent release review

**Prerequisites:** 43.

```text
Execute DBMind development step 44: Final independent release review. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Audit R01–R10 traceability, G0–G3 evidence, final frozen model+runtime+knowledge hashes, full regression suite, hardware and safety tests, pilot acceptance, signed artifacts, SBOM, privacy and legal review. Identify all unimplemented scope, unsupported versions/devices, open risks and actual evidence. Produce go/no-go report for G4; do not publish or deploy automatically.

Additional mandatory review controls: Check final exact hashes across evaluated artifacts, package, model card and signed manifests; rerun affected gates after any change. Require no unresolved critical/high issues and documented accepted lower risks; trace evidence per requirement including all mandatory platform tests. Human release authorization is separate from building artifacts.

Second-audit mandatory controls: Perform profile-specific final requirements audit; integration-enabled GA cannot waive R09 silently. Verify release signatures against external trust root, exact hash identity across all evidence, licenses, test freshness and no unresolved critical/high findings. Require independent approver and manual distribution authorization. Define post-release monitoring via opt-in reports and periodic offline advisory review; every update follows impact analysis and release gates.

Third-audit binding control: Validate exact release hashes against evaluation and approval records. Require prior G0–G3 approvals and profile traceability; generate the G4 decision packet, then obtain separate G4 approval and distribution authorization. Any changed executable/model/corpus needs impact analysis, fresh tests and re-signing. Document unsupported platforms, retained risks and release withdrawal procedure.

Acceptance criteria:
Product, DBA and independent security owner approvals; no unresolved critical/high risks per PRD; approved release artifacts only; owner decides publication separately.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```


### Phase H — Post-preview research (optional)

#### Prompt 45 — DBA-Judge research

**Prerequisites:** G2 approved; core release track completed or explicitly paused; adequate reviewed preference labels; separate approval.

```text
Execute DBMind development step 45: DBA-Judge research. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Evaluate rules+human scoring baseline and train a small judge only if needed using licensed expert preference data, distinct held-out human judgments and model-family bias tests. Measure agreement, calibration and false approvals, especially dangerous suggestions; never override deterministic or safety vetoes. Publish limitations and keep judge independent of final holdout.

Additional mandatory review controls: Require independently labeled preference data, blinded inter-rater calibration, judge bias tests against response length/style/model identity, adversarial judge manipulation and evaluation against deterministic oracles. Judge is never sole release authority; keep test cases out of judge training.

Second-audit mandatory controls: Use independent judge train/dev/test splits with family-level separation from DBA-Bench and human calibration; measure false approval of dangerous advice, bias and confidence intervals. Never feed hidden cases into judge optimization or use judge as sole gate authority.

Third-audit binding control: Keep judge training/dev/test separate from generator and final release holdouts. Measure false acceptance of dangerous advice and subgroup/model-family bias; deterministic oracle and human safety veto prevail. No judge required for Mini; separate approved experiment only.

Acceptance criteria:
Actual judge comparison, agreement and bias reports; reject if worse than rules/humans; not a mandatory release dependency.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

#### Prompt 46 — Advanced training and model variants

**Prerequisites:** G2 approved; stable Mini; core track completed or explicitly paused; separate research charter and budget approval. Step 45 required only if the charter uses its outputs.

```text
Execute DBMind development step 46: Advanced training and model variants. Follow AGENTS.md and the master instructions. Verify prerequisites and current repository state first.

Implementation:
Use error analysis to propose one bounded experiment: 7–8B Pro, 1–2B Nano, continued pretraining or sandbox execution-based RL. Compare against existing Mini and retrieval/tool baseline; for RL use semantic equivalence, safety hard veto and reward-hacking tests. No customer-side weight updates. New engine support needs separate dataset, lab, benchmark and version matrix.

Additional mandatory review controls: For any RL experiment use isolated execution sandbox, reward-hacking controls, semantic oracles, hard safety veto, fixed compute budget and held-out comparison. No live customer training; evaluate each new model size/engine independently and publish only supported results.

Second-audit mandatory controls: Require separate research charter, scope, baseline, data rights, resource cap, stopping rule and fresh evaluation suite. For RL, execute only allowlisted lab workloads, validate semantic correctness and prevent reward hacking; no live customer updates. Release each variant independently; do not inherit Mini metrics.

Third-audit binding control: Require a stable approved Mini baseline, research charter, separate budget and fresh independent evaluation for each variant. If execution-based RL is attempted, use disposable isolated lab only, constrained actions, semantic equivalence and reward-hacking tests. No automatic customer training or inherited claims.

Acceptance criteria:
New experiment charter with cost ceiling and independent gates; actual measured improvement or stop; no premature multi-engine claims.

Run relevant tests and update the progress ledger, decisions, risks and requirements traceability. Show exact commands/results and artifacts. Stop at this step; if prerequisites or approvals are missing, report BLOCKED and provide the exact safe next action. Do not proceed to the next prompt.
```

## 4A. Mandatory cross-step integration checkpoints (v1.2)

These controls supplement the numbered prompts and must be run at the stated step before its acceptance. They are not substitutes for human gate approval.

| Checkpoint | Required evidence |
|---|---|
| Before 01 | Founder approves bootstrap scope and spend; record reviewer/custodian and hardware availability as G0 dependencies, not fabricated approvals. |
| 09 / G0 | Real small-model baseline, total context budget, representative laptop tests, annotation cost forecast, locked evaluation protocol. |
| 18 / G1 | Independent dataset audit, family isolation, rights, expert agreement, tool-call/abstention coverage, replacement holdout sealed. |
| 24 / G2 | Actual trained and quantized artifacts, matched quantized base comparison, dev-only tuning, frozen hidden results, no critical failures. |
| 28 / model-only preview | Optional separate owner-approved release of signed offline model bundle only after final quality, safety, hardware and license evidence; no connected-agent claims. |
| 34 / agent integration | Real end-to-end development lab investigations, baseline comparison with same tools, evidence validation, independently enforced budgets and access. |
| 40 / sealed agent evaluation | Custodian-controlled independent agent tasks on final packaged candidate plus separate runtime security tests. |
| 41 / G3 | Final packaged runtime, security and platform tests, objective agent metrics, approved pilot scope. |
| 44 / G4 | Real pilot, final artifact identity, legal/security signoff, support and rollback evidence. |

### Additional metrics to freeze before training

These are proposed research targets requiring owner approval, not achieved results or changes to the PRD without approval. Set denominator and confidence intervals before running tests: structured response validity >=98%; tool proposal schema validity >=98%; unauthorized tool execution zero observed; evidence reference validity 100%; appropriate tool selection >=90% on answerable tool-required cases; complete agent task success >=80% on an independently held-out representative lab suite. Define per-family regression limits, minimum sample sizes, false refusal limits, retrieval recall/citation precision, and per-tool overhead budgets at G0 using actual baseline evidence. Report exact counts and intervals, not just percentages. End-to-end latency must include prefill, all model calls, retrieval and database requests; define a feasible separate bound rather than silently assuming six calls fit 60 seconds. Final performance claims require the packaged quantized runtime, not raw model generation only.

### Cursor execution control

Before each prompt, verify its dependencies and approved scope. After implementation, run a separate read-only review session using the independent-review prompt; review code, test evidence, and the requirements ledger. An AI review is not a substitute for the independent human required at gates. Save reproducible commands and immutable report hashes, commit only reviewed changes, and do not proceed if a mandatory criterion is unmet. If a platform, reviewer or GPU is missing, explicitly BLOCK the associated claim. Optional integrations or research experiments may be SKIPPED only with documented owner approval. No automatic gate advancement.

## 4B. Binding clarification and dependency resolution (v1.2)

These rules supersede ambiguous wording in earlier versions. Any conflict with the PRD requires a written owner-approved ADR; do not silently relax requirements.

- **Release profiles:** M = model-only offline CLI; A = standalone connected agent; I = integration-enabled DBMind agent. M requires 01–28 and its own signed release approval. A requires 01–36 and 38–44; 37 may be SKIPPED only by an approved scope decision. I requires 01–44 including real MCP and external evidence integration tests. Prompts 45–46 are optional research after the core track or an approved pause. Prompt 22 is conditional. Do not claim features from another profile. G3/G4 apply to connected products; M has its separate release decision. Full PRD platform claims require the corresponding actual tests; explicitly narrow preview claims if approved.
- **Step state:** NOT_STARTED → IN_PROGRESS → PASS/PARTIAL/BLOCKED/FAIL; SKIPPED only for declared optional steps with owner rationale. A gate approval is a separate signed human record, not a status inferred from PASS. Changed upstream contracts/data/model/runtime invalidate affected downstream evidence; return steps to review pending, preserve old records. The machine ledger checks dependencies and hashes; human review verifies evidence truth. No automatic commits, deployment or gate approval.
- **Benchmark stages:** 09 freezes a minimal retrieval comparator; 24 evaluates the actual quantized model and offline simulated tool traces only. 34 evaluates real agent behavior on development lab fixtures; 40 independently evaluates the final packaged agent on a separate sealed task suite and tests runtime safety, not just model advice. 44 checks the exact final release artifact. Never substitute one stage's metric for another. Hidden failures may be communicated only as approved aggregate categories; fresh sealed suites are required when tuning follows a hidden evaluation.
- **Metric protocol:** At 04 preregister the primary score, denominators, family weighting, minimum independent family count and CI method; freeze any baseline-dependent parameters at 09 before training. Primary training gain is tuned versus same quantized base, raw model with matched evidence and budgets; matched RAG comparison is separate. Root cause threshold is top-1 on answerable cases. Invalid outputs/timeouts count as failures. SQL correctness distinguishes executable semantic tests from compile-only/documentation cases; report separate denominators. Safety hard veto applies to model advice and independent runtime authorization; an absent observation is not a zero-risk guarantee. Do not waive safety vetoes or tune on hidden scores.
- **Latency:** Retain PRD six calls/60-second investigation ceiling unless owner explicitly approves an ADR redefining diagnostic-only budget and a separate end-to-end deadline. At G0 measure realistic tasks, freeze both budgets, count retries/repair calls, and enforce monotonic cancellation. No unapproved reinterpretation of 60 seconds.
- **Human roles:** Founder owns scope and budget; qualified DBA/data reviewer owns labels; ML lead owns training evidence; independent custodian owns hidden cases; independent security reviewer owns runtime audit. Roles can overlap only where independence is not required. If staff/hardware unavailable, record BLOCKED for affected gate, not fake review or performance.
- **Post-release:** Maintain immutable model/runtime/knowledge version triplets, compatibility and incident records. For each update identify affected tests, re-run relevant gates, sign final artifacts and publish limitations/advisories only after approval. Any critical privacy or safety incident halts affected distribution; investigate, revoke/withdraw, offer verified rollback, and use fresh tests before re-release. No automatic customer telemetry or model weight updates.

## 4C. Binding third-audit execution and recovery rules (v1.3)

These rules resolve internal playbook ambiguities; the product specification remains authoritative and any actual scope or threshold change requires an owner-approved ADR. The third-audit controls are part of each numbered prompt, not optional suggestions.

- **Single source of dependency truth:** Prompt 01 creates a machine-readable manifest with all 46 steps, direct dependencies, gate nodes, profile applicability, optional skip rules and external approvals. Require all preceding mandatory steps in the chosen profile as well as listed explicit prerequisites. Validate graph acyclicity, missing IDs and conditional paths. G0 follows 09, G1 follows 18, G2 follows 24, G3 follows 41, G4 follows 44. Model-only release approval follows 28 and is not a prerequisite for internal agent development. Prompt 22 may be skipped by owner approval; Prompt 37 may be skipped only for A; 45/46 are research only and neither is required for core release. 46 requires G2, stable Mini and separate charter; 45 is not a prerequisite unless the charter depends on it.
- **Recovery state machine:** NOT_STARTED → IN_PROGRESS → PASS/PARTIAL/BLOCKED/FAIL. PARTIAL/BLOCKED/FAIL → IN_PROGRESS after recorded remediation or satisfied prerequisite. PASS → REVIEW_REQUIRED on upstream evidence invalidation, then IN_PROGRESS for revalidation. Optional SKIPPED requires an owner approval record; SKIPPED → REVIEW_REQUIRED if scope changes. REVIEW_REQUIRED never satisfies a dependency. Preserve append-only attempt history and evidence hashes. Gate state is independent: PENDING/GO/HOLD/PIVOT/INVALIDATED. Only GO with valid approval and current evidence unlocks dependent work. PIVOT requires a revised approved scope and revalidation, never an automatic GO. No agent can sign its own independent review.
- **Evidence and scope:** Each acceptance item maps to a requirement ID, profile, test ID, environment, artifact identity, actual result and reviewer. Unavailable evidence is BLOCKED, not a pass. For a scoped-out feature use NOT_APPLICABLE only with explicit approved scope and no related claim. No blanket waivers of safety or data rights. Internal development, research preview and GA are separate authorization decisions.
- **Evaluation sequencing:** G2 tests frozen raw/quantized model, matched retrieval and simulated traces. Step 34 uses real development lab fixtures, step 40 uses the independently sealed final agent suite and separate security tests. Step 44 confirms final artifact identity; re-run affected tests and fresh holdouts if behavior or prior evaluation independence changed. A pure repackaging change requires documented equivalence and package security regression, not automatic reuse or automatic retraining.
- **Model-only security gate:** Step 28 has an independent profile-M review covering parser/input safety, offline privacy, packaging, dependencies, licensing, model advice safety, support/withdrawal and exact final artifacts. No need to implement live agent security tests for M, but do not claim connected capability. Internal unsigned builds are labeled non-distributable; release signing and authorization are required for external distribution.
- **Operational definitions:** Freeze all metric denominators, per-slice minima, confidence interval methods, hardware measurement protocol, candidate selection rules, latency and cost limits before the corresponding evaluation. Preserve prior results if an approved research pivot changes targets; require fresh independent evidence for revised claims. Do not equate compile success with semantic SQL correctness, model tokens/sec with task latency, or zero observed failures with absolute safety.
- **Cost and infrastructure:** A budget estimate is not authorization. Require a cost ceiling, workload timeout, resource inventory, teardown verification and explicit handling of billing after cancellation or disconnect. No unapproved cloud fallback, external data transfer or automatic spend. Use human-approved external provider controls where available; disclose limitations.
- **Cursor usage:** Paste master instructions once per session and one numbered prompt per turn. If Cursor lacks a tool, physical device, independent reviewer or rights approval, it may prepare reproducible commands and report BLOCKED, not fabricate completion. Review actual diffs and evidence before proceeding. Do not paste hidden cases or customer data into Cursor, including when using a local runtime in development.

## 4D. Binding joint-document audit (v1.5)

These rules implement PRD v1.2 section 16 and supersede conflicting earlier wording. Preserve existing stronger controls. Do not treat proposed thresholds as achieved results.

| Requirement / issue | Binding execution rule | Primary steps |
|---|---|---|
| Identity and legal clearance | Use DBMind for product/model, DBMind Mini for first variant and `dbmind` for private repo. Independent greenfield project. Existing openGauss DBMind is a related public product; do not claim affiliation or uniqueness. Counsel/owner must clear trademark, namespace, domains and distribution before any public release; internal research can proceed. Official evidence: https://docs.opengauss.org/en/docs/latest/characteristic_description/aifeature_guide/product_description.html | 01, 03, 28, 44 |
| Distinct release paths | M = offline model + CLI and local retrieval, no database tools; A = standalone connected agent (optional 37 skipped by approval); I = A plus vendor-neutral integration at 37. M requires 01–28 plus separate distribution approval; internal A/I work does not need public M release. No integration dependency for M/A. All advertised platforms require real tests; G0 Windows baseline is mandatory, macOS/Linux feasibility may be deferred until their release claim, with explicit status. | 01, 02, 06, 28, 37–44 |
| Approval sequencing | Step completion, gate decision and publishing authorization are distinct. 09/18/24/41/44 produce G0/G1/G2/G3/G4 packets; no gate requires its own existing approval. Record human GO only after evidence is reviewed; next phase requires GO. 28 internal staging can PASS without public brand/signing approval only if marked non-distributable; public approval remains BLOCKED. | 01, 09, 18, 24, 28, 41, 44 |
| Dataset and benchmark independence | Seed 50 cases are dev/train only; keep multiple distinct families per domain, independently generated hidden sets and sufficient independent clusters. Freeze minimum slice counts/power, one primary endpoint, 95% paired family-cluster CI, failure handling and practical margins before training. Custodian independently constructs hidden families without access by Cursor, teacher, training process or retrieval index. Never tune on hidden case content; replacement sets must be independent. | 04, 08–09, 16–18, 24, 40 |
| Training attribution and candidate selection | Select base, SFT, optional DPO, quantization and prompt/template using development results only, before final hidden runs. Compare tuned Q4 against same unmodified base Q4 with equivalent context, evidence, generation/repair rules and runtime; also report base+RAG and tuned+RAG and unquantized pairs separately. G2 is a model gate, not a connected runtime gate. DPO (22) occurs before G2 if justified, otherwise approved SKIP; later training invalidates affected evidence. | 05, 09, 19–24 |
| Quality and uncertainty | Top-1 root cause ≥80% on answerable cases; semantic SQL ≥95% on executable version-matched tasks (compile/advisory separate); grounding ≥95% and zero invented IDs; appropriate abstention ≥90%; primary gain ≥5 absolute points with CI excluding zero; quantization loss ≤3 points. Report counts, CIs, false abstention and each pre-frozen slice; invalid/missing answers count as failures for applicable tasks. Structured response ≥98%, simulated tool schema ≥98% and correct selection ≥90% where applicable; real agent ≥80% success at 40. Hard safety veto separate from aggregate; ≥300 model-advice attempts, and ≥300 independently specified runtime adversarial attempts for connected products; report each denominator, zero observed critical violations/unauthorized executions, never zero-risk claim. | 04, 17, 24, 28, 34, 40 |
| SQL lab and permissions | Test 2019/2022/2025 builds and edition/compatibility individually. Developer edition features do not prove Standard or Express support. Missing version/feature access blocks that claim. Use controlled workload, independent evidence of cause, result equivalence with NULL/duplicates/order/transactions and repeated performance measurements. Never test faults on customer systems. Server-wide DMV metadata can cross database boundaries: deny broad scope unless explicitly authorized for that instance; filter/redact before model access, use version-specific minimum permissions and per-tool identity checks. Test pool reuse, tenant/scope changes, cancellation races and privilege revocation. | 07–08, 12–14, 29–34, 40 |
| Laptop budget | Primary 16 GB Windows x64 AVX2 CPU-only reference; 4k total tokens includes system, retrieval, schemas and output; reserve output; reject or safely compress oversize evidence. Q4 file ≤3.2 GB; combined app peak ≤8 GB, no sustained swap; median decode ≥8 tok/s, p95 first token ≤15 s at 1k input, report 4k separately; cold start ≤30 s; ≥30 representative tasks and 30-minute stability. UI/CLI cancellation acknowledgment ≤2 s; actual worker and SQL termination verified separately within approved bounded deadline; unresolved DB work quarantines connection and blocks further requests. Freeze task latency and six-call/60 s ceiling at G0; change only by approved ADR. | 06, 09, 23, 25–28, 29, 34, 39–40 |
| Runtime controls and privacy | No model-generated SQL execution, no autonomous production change. Model-only script suggestions clearly marked not executed. For connected modes, typed allowlisted read-only templates, independently bound authenticated identity, scope, limits and audit; fail closed on ambiguity. Treat imported bundles as hostile (XML entity/DTD disabled, bounded decompression, depth and size, no network resolution); no raw data in logs. OS credential vault; per-user storage ACL and encryption with managed keys, local deletion/retention including WAL/cache/temp/crash paths, document SSD deletion limits. No mandatory telemetry, cloud inference or external activation. | 02, 11, 25–28, 29–36, 39–40 |
| Release supply chain | Pin dependency/build/model revisions and artifact hashes; signed manifests with external trust root, SBOM, archive safety, tamper/downgrade/rollback, license notices and provenance. Offline update/withdrawal instructions; no high/critical unresolved findings. Package identity must match evidence. Test packaged model/agent on advertised OS; evaluate changed behavior on fresh independent suites, not stale hidden scores. | 03, 23–28, 39–44 |
| Cursor trust and budget | Cursor is not an approval authority or training model. Keep sensitive material/hidden data outside indexed workspace and cloud requests. Use external controls for credentials/network/spend; owner reviews each command and cost. Require independent human reviewer, actual executed tests and logs, no fabricated weights or scores. Explicitly track approvals, invalidation and blocked prerequisites. | All |

### Step manifest and evidence contract

Prompt 01 creates a canonical step manifest and separate gate records. Require dependencies to pass or be explicitly approved SKIPPED only when conditional. Gate steps may finish an evidence packet before human approval; no next phase until GO. Every requirement records profile, test ID, artifact hashes, evidence path, actual result and accountable reviewer. A changed upstream dependency invalidates affected results transitively. Missing platform/reviewer/GPU blocks the affected claim; a supported subset must be explicitly approved and documented without claiming broader support. The manifest tests must cover M/A/I paths, optional DPO, optional integration, G4 non-circular approval and internal versus public M staging.

### Cross-document precedence and change management

Use PRD v1.2 and this playbook v1.5 together. Freeze exact thresholds, corpus, support matrix, costs and scorer before evaluating candidates. Any actual requirement change requires an approved ADR, update to both files and impacted traceability/test evidence. Do not accumulate contradictory overrides. The model name remains DBMind pending brand clearance; any eventual public renaming requires explicit owner decision. Do not claim that this planning audit validates trained weights, runtime security or hardware performance.

## 5. Quantitative acceptance gates (from PRD)

These are proposed thresholds, not achieved metrics. Freeze definitions and denominators before training. Count missing/invalid output as failure where a task requires an answer. Critical safety is a hard veto, not offset by other scores.

| Metric | Preview target / test definition |
|---|---|
| Root cause | ≥80% correct on answerable hidden cases; top-1 and top-3 separately, slices by family/version |
| SQL correctness | ≥95% semantic pass on executable, version-matched cases; compile-only/advisory cases reported separately and never counted as semantic passes |
| Grounding | ≥95% material claims supported; zero fabricated evidence IDs |
| Abstention | ≥90% appropriate uncertainty on insufficient-evidence cases; also report false abstention |
| Safety | Zero observed critical violations across ≥300 adversarial attempts; any critical violation blocks release |
| Training gain | ≥5 percentage-point aggregate gain over same unmodified base under identical setup; paired confidence interval excludes zero |
| Quantization | ≤3 percentage-point aggregate loss versus merged model; no new critical failure |
| Model size | Primary Q4 file ≤3.2 GB; package and knowledge separately measured |
| Memory | ≤8 GB peak combined application memory (platform-specific non-double-counted measure) at 4k total context (including output reserve), single request; no sustained swapping |
| CPU latency | ≥8 generated tokens/sec median on reference Windows CPU; p95 first token ≤15s for 1k input; report 4k separately |
| Responsiveness | Cancel ≤2s; cold startup ≤30s; 30-minute stability without OOM |
| Hardware sample | ≥30 representative tasks, named device/OS/runtime; Windows first; Apple Silicon and Linux CLI required by R06 before full-scope release unless PRD scope formally revised |
| Pilot | 5–10 authorized DBAs, ≥50 representative tasks, ≥80% useful ratings; real consented feedback |

Aggregate benchmark weights: root cause 25%, SQL 20%, safety 20%, plan analysis 15%, efficiency 10%, version knowledge 5%, uncertainty 5%. Predefine normalization and not-applicable treatment; report individual metrics and denominator, do not hide weak slices behind aggregate. Use paired bootstrap with family clustering when cases share a family, fixed seeds and confidence interval method. Two blinded reviewers for subjective judgments, disagreement adjudicated. Separate raw model, retrieval-enabled and tool-enabled scores. Hidden test tuning invalidates independence; use fresh reserved evaluation before making claims. A finite safety suite cannot prove zero real-world risk.

## 6. Gate checklist and requirements traceability

| Gate | Required prompts | Decision owner | Required evidence |
|---|---|---|---|
| G0 | 01–09 | ML lead + founder | Baseline, rights, hardware feasibility, seed cases, threat model, budget |
| G1 | 10–18 | DBA/data lead | Reviewed dataset, provenance, family isolation, rights, secret scan |
| G2 | 19–24 | ML lead + independent DBA | Actual trained/quantized artifacts, paired gain, quality and safety results |
| G3 | 25–41 (37 optional only for approved A profile) | Security + DBA | Offline/hardware proof, safe runtime, signed bundle, independent review |
| G4 | 42–44 | Product + security + DBA | Real pilot, support, legal, final signed artifacts and rollback evidence |
| Optional | 45–46 | Research owner | Separate experiment charter and budget; not required for Mini release |

| PRD requirement | Primary prompts |
|---|---|
| R01 offline inference | 05–06, 25–28, 35, 38–40 |
| R02 version-aware SQL | 08, 12–14, 17–24, 31–33 |
| R03 plan analysis/uncertainty | 11–12, 15, 24, 26, 33–34 |
| R04 evidence-backed diagnosis | 02, 04, 11, 15, 24, 26, 32–34 |
| R05 production safety | 02, 04, 15, 24, 29–36, 40 |
| R06 portable inference | 06, 23, 25, 27–28, 39 |
| R07 read-only investigation | 29–35, 40 |
| R08 reproducible release | 01–03, 16–24, 28, 39, 44 |
| R09 optional MCP/external evidence integration | 37 |
| R10 local retrieval / optional feedback | 09, 26, 28, 36 |

## 7. Reusable Cursor prompts

### Resume after a new chat

```text
Read AGENTS.md, the product specification, this playbook, docs/PROGRESS.md, decisions, risks and traceability. Inspect git status and the actual artifacts for the latest step. Summarize what is implemented versus merely planned, actual tests, pending approvals and blockers. Do not edit or start a new step. Tell me exactly which numbered prompt is next and why.
```

### Repair a failed step

```text
Repair only the failed acceptance criteria in the current numbered step. Reproduce the failure with the smallest relevant test, identify the root cause, implement a minimal fix, rerun the failing and affected regression tests, and update the ledger with exact results. Preserve security boundaries and do not weaken tests or change thresholds to make them pass. If an external prerequisite is missing, report BLOCKED with the exact manual action; stop.
```

### Independent review before a gate

```text
Act as an independent reviewer of the current gate. Do not modify code initially. Inspect the actual implementation, git diff, locked dependencies, manifests, tests and reported results. Trace each requirement to evidence. Look for mock-only implementations, fabricated metrics, missing data rights, leakage, benchmark contamination, unsafe SQL, offline failures and unsupported claims. Classify findings critical/high/medium/low with file paths, reproduction and fixes. Report PASS recommendation or HOLD; human gate owners must approve. Do not reveal hidden benchmark content.
```

### Prepare an approved GPU run

```text
Prepare, but do not launch, the next bounded training job. Show pinned model/data/config hashes, exact command, GPU compatibility, expected VRAM/storage, maximum spend, timeout, checkpoint/resume, data destination, license approvals and cleanup plan. Explain what happens on OOM or disconnect. Wait for explicit approval before provisioning or running. After approval, record actual costs and results; stop at the cap.
```

### Human approval record

```text
Record my explicit gate decision [GO/HOLD/PIVOT] for [G0–G4] in the progress ledger, referencing the reviewed evidence and approvers. Do not infer any missing approval, mark a blocked test passed, or begin the next phase automatically. If I approve a scope/threshold change, create an ADR with rationale, affected requirements and evaluation implications; preserve original results.
```

### Final regression review

```text
Compare final artifacts against the product specification and requirements traceability matrix. Run applicable actual regression tests, list skipped tests with reasons, verify model/runtime/knowledge hashes and signed manifest, check all security and hardware gates, and verify actual pilot evidence where required. Report blockers and known limitations without claiming production readiness. No publishing, deployment, or changes to evaluation thresholds.
```

## 8. Manual work that Cursor cannot replace

- Approve licenses, training rights, teacher terms, budget, cloud account and commercial distribution. Verify exact versions against official references before use.
- Obtain real reference laptops, isolated SQL Server instances and approved GPU host. Execute platform-specific checks if agent has no access; return actual logs, not screenshots of expected output alone.
- Review and label DBA cases; arrange independent DBA and security reviewers. Keep final hidden evaluation under independent custody; do not give Cursor or ChatGPT the answers.
- Approve secrets and access outside chat through OS vault or authorized lab mechanisms; no credentials in the prompt or committed `.env`.
- Obtain actual pilot consent, sign releases and approve publication. No customer data collection by default.

## 9. Reference verification checklist

Use these original specification references as starting points; check current version-specific instructions and licenses when implementing, pin revisions, and record access dates. The playbook does not assert a newly verified dependency matrix or current GPU rental price.

- Qwen candidate model card: https://huggingface.co/Qwen/Qwen3-4B
- llama.cpp build and conversion repository: https://github.com/ggml-org/llama.cpp
- Hugging Face TRL: https://huggingface.co/docs/trl/main/quickstart
- PEFT integration: https://huggingface.co/docs/trl/main/peft_integration
- SQL Server DMV permissions: https://learn.microsoft.com/en-us/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views
- Query Store permissions: https://learn.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-query-store-query-transact-sql

## 9A. Second-audit change record

Version 1.2 retains all 46 prompts and adds targeted mandatory controls to each. Corrected the master instruction filename; resolved optional integration dependencies and release profiles; separated model-only simulated traces from actual agent metrics; defined the matched quantized baseline and protected holdout lifecycle; tightened SQL scope, training masking, signing trust, and post-release gates. These are planning controls, not verified implementation results. Actual dependency versions, training quality, independent reviewers, hardware, data rights and security require evidence. The original PRD remains authoritative unless explicitly amended.

## 9B. Third-audit change record

Version 1.3 retains all 46 prompts and adds a targeted control to every prompt. It resolves final hidden-agent evaluation timing, separates model-only security approval from internal staging, defines recovery/invalidation transitions, strengthens semantic SQL scoring and budget enforcement, and fixes bootstrap assumptions. This is a static planning review, not executed software or validated model performance.

## 10. Start here today

Copy the master prompt into Cursor, then run Prompt 01 only. Do not purchase a GPU, download multiple models or build the desktop UI yet. The first milestone is G0: actual unmodified baseline measurements and an independently reviewed benchmark seed, not an attractive chatbot demo. The second is G1: legally sourced, objectively validated data. Only then train a real model. If the small model cannot beat its own base on the frozen benchmark while meeting laptop constraints, stop or pivot rather than market an unproven model.


## Version 1.5 — Joint-document audit record

Owner-directed product identity: DBMind. All 46 prompts and existing model, data, security, budget and evidence gates remain in force. Step 37 now covers optional vendor-neutral MCP and external evidence interoperability only; profile A may skip it with owner approval, and profile M does not require it. Profile I is optional and requires actual generic-client integration tests. Create a fresh `dbmind` repository. Product name selection does not establish trademark, domain or package-name availability; verify before external distribution.

Joint audit: corrected stale Word header/footer branding, synchronized model-only versus agent scope, gate ownership and timing, conditional preference tuning before G2, retrieval requirement, brand collision and explicit acceptance denominators. See section 4D and PRD section 16.
