# LLM Wiki with Cost Router — Architecture Specification

**Target OS:** Ubuntu  
**Primary UX:** Obsidian + local CLI + optional local web UI  
**Primary design goal:** persistent, compounding knowledge base  
**Secondary design goal:** cost-aware model routing without boxing the system into a toy search/summarize workflow

---

## 1. Product goals

### What this is
A local-first research system that:
- ingests raw sources into a curated corpus
- incrementally compiles and maintains a Markdown wiki
- answers questions against the wiki and raw evidence
- files valuable outputs back into the wiki
- runs health/lint passes to improve consistency over time
- uses a **cost-aware model router** to choose the best model/provider path for each task

### What this is not
- not just “RAG over files”
- not just “search + summarize”
- not a one-shot chat over uploaded documents
- not a fine-tuning platform
- not an overengineered agent swarm in v1

### Non-negotiable quality bar
The system must be designed so that later tiers can deliver:
- cross-document synthesis
- contradiction handling
- evolving topic pages
- answer filing and compounding knowledge
- policy-driven use of strong models for hard reasoning

This is the difference between a real knowledge base and a dressed-up document search tool.

---

## 2. Core design principles

### 2.1 Karpathy pattern is the primary guide
The implementation must preserve these ideas from the gist:
- `raw/` is immutable source-of-truth
- `wiki/` is fully LLM-maintained
- a schema/control file governs structure and workflows
- `index.md` is content-oriented navigation
- `log.md` is chronological evolution history
- operations are **ingest**, **query**, and **lint**
- answers and analyses are themselves wiki artifacts, not disposable chat output

### 2.2 Cost-aware, not cheap-at-all-costs
The cost layer must:
- minimize spend
- maximize quality where it matters
- allow user-configurable tradeoffs
- gracefully exploit free tiers, batch, cheaper providers, and manual workflows
- never silently downgrade quality for a critical job without recording it

### 2.3 Incremental compilation
The wiki is a compiled artifact, updated incrementally. New sources should touch only affected notes/pages where possible.

### 2.4 Local-first
- files live on disk
- wiki is Git-versioned
- Obsidian is the front-end browser/editor
- system runs well on Ubuntu
- cloud/API is used selectively

---

## 3. High-level system architecture

```text
[ User ]
   | \
   |  \--> Obsidian (browse/edit/view)
   |
   +--> CLI / local UI
            |
            v
     [ Orchestrator ]
            |
            +--> [ Cost Router / Policy Engine ]
            |           |
            |           +--> OpenAI API
            |           +--> OpenRouter
            |           +--> Gemini API
            |           +--> Manual ChatGPT workflow
            |
            +--> [ Retrieval Layer ]
            |           |
            |           +--> index.md
            |           +--> SQLite FTS
            |           +--> metadata filters
            |           +--> optional embeddings later
            |
            +--> [ Wiki Compiler ]
            |           |
            |           +--> ingest
            |           +--> compile/update
            |           +--> query synthesis
            |           +--> lint/health checks
            |
            +--> [ Local Store ]
                        |
                        +--> raw/
                        +--> wiki/
                        +--> outputs/
                        +--> system/
                        +--> SQLite DB
                        +--> Git repo
```

---

## 4. Ubuntu target stack

### 4.1 Runtime
- Ubuntu 22.04 or 24.04
- Python 3.11+
- Git
- SQLite
- optional Node only if needed for Marp/export tooling

### 4.2 Python stack
Use Python as the main implementation language.

Recommended libraries:
- `typer` for CLI
- `pydantic` for schemas
- `sqlite3` or `sqlmodel` for metadata/control DB
- `jinja2` for prompt/template rendering
- `watchdog` for file change watching
- `httpx` for API calls
- `orjson` for fast serialization
- `markdown-it-py` or lightweight Markdown parsing
- `matplotlib` for chart outputs
- `networkx` optional for link analysis
- `tenacity` for retries
- `tiktoken` or provider-specific token estimators where available

### 4.3 Front-end / workspace
- **Obsidian** as the primary browsing environment
- **Obsidian Web Clipper** for article capture
- optional **Marp** for slide decks
- optional **Dataview** later for rich note tables/views

---

## 5. Repository and directory layout

```text
llm-wiki/
  README.md
  pyproject.toml
  .env.example

  raw/
    articles/
    papers/
    slides/
    specs/
    repos/
    images/
    datasets/
    assets/

  wiki/
    index.md
    log.md

    entities/
    concepts/
    topics/
    sources/
    comparisons/
    timelines/
    analyses/
    outputs/
    inbox/

  outputs/
    answers/
    slides/
    charts/
    reports/

  system/
    AGENTS.md
    policies/
      routing.yaml
      budgets.yaml
      retention.yaml
    prompts/
      ingest/
      compile/
      query/
      lint/
    templates/
      source_note.md.j2
      concept_page.md.j2
      answer_note.md.j2
      slide_deck.md.j2
    state/
      task_queue.json
      locks/
    manifests/
      source_manifest.json
      page_manifest.json
      dependency_graph.json
    cache/
      prompt_cache/
      summaries/
      retrieval/
      cost_estimates/

  db/
    wiki.sqlite

  src/
    llm_wiki/
      cli/
      core/
      ingest/
      compile/
      retrieval/
      router/
      providers/
      lint/
      outputs/
      utils/
      schemas/
      tests/
```

---

## 6. Core file types and contracts

### 6.1 Raw sources
Immutable. LLM must never edit these.

Each ingested source gets:
- stable `source_id`
- copied/raw file if applicable
- normalized Markdown representation where possible
- metadata entry in DB
- checksum / hash
- source manifest record

### 6.2 Wiki pages
Generated and maintained by the system.

Page types:
- source note
- concept page
- entity page
- topic page
- comparison page
- timeline page
- analysis/output page

### 6.3 Schema/control file
`system/AGENTS.md`

This is the discipline layer. It should define:
- directory structure
- page types
- frontmatter schema
- linking conventions
- when to update pages
- when to create new pages
- citation requirements
- lint rules
- answer filing rules

---

## 7. Page format conventions

Every generated wiki page should include YAML frontmatter.

Example:

```yaml
id: concept-chiplet-memory
type: concept
title: Chiplet memory systems
status: active
created_at: 2026-04-05
updated_at: 2026-04-05
sources:
  - src-00012
  - src-00047
  - src-00118
related_pages:
  - "[[coherent-fabrics]]"
  - "[[memory-bandwidth]]"
tags:
  - chiplets
  - memory
  - interconnect
confidence: medium
review_state: llm-generated
```

Body sections:
- summary
- key ideas
- evidence / source basis
- tradeoffs
- contradictions or open questions
- backlinks / related pages
- change notes

This structure is not just cosmetic. It allows:
- cheaper retrieval
- linting
- Dataview support later
- structured quality checks

---

## 8. SQLite schema

Use SQLite as the local control plane.

### 8.1 Tables
- `sources`
- `source_chunks`
- `wiki_pages`
- `page_links`
- `entities`
- `concepts`
- `tasks`
- `task_runs`
- `provider_usage`
- `model_registry`
- `budget_state`
- `cache_entries`
- `manual_review_items`
- `retrieval_events`

### 8.2 Important fields

#### `sources`
- `source_id`
- `path`
- `source_type`
- `title`
- `authors`
- `published_at`
- `checksum`
- `ingest_status`
- `last_compiled_at`

#### `wiki_pages`
- `page_id`
- `page_type`
- `path`
- `title`
- `checksum`
- `source_count`
- `updated_at`
- `quality_score`
- `needs_review`

#### `tasks`
- `task_id`
- `task_type`
- `target_id`
- `priority`
- `urgency`
- `quality_required`
- `budget_class`
- `status`

#### `provider_usage`
- `provider`
- `model`
- `timestamp`
- `prompt_tokens`
- `completion_tokens`
- `estimated_cost_usd`
- `actual_cost_usd`
- `task_type`

#### `budget_state`
- `day`
- `monthly_total_usd`
- `daily_total_usd`
- `provider`
- `free_tier_quota_used`
- `free_tier_quota_remaining`

---

## 9. Retrieval layer

This is not “just RAG,” but it is still critical.

### 9.1 Retrieval order
1. `index.md`
2. page metadata/frontmatter
3. SQLite FTS over wiki pages and source notes
4. link graph traversal
5. optional semantic retrieval later

### 9.2 Retrieval modes
- `simple_lookup`
- `wiki_first`
- `wiki_plus_sources`
- `deep_evidence`
- `exploration`

### 9.3 Retrieval outputs
A retrieval call should return:
- page list
- source note list
- excerpt list
- retrieval rationale
- confidence score
- estimated prompt token cost if sent downstream

---

## 10. Compiler workflows

### 10.1 Ingest
Input: new raw source  
Output:
- normalized source record
- source note in `wiki/sources/`
- index update
- relevant page update tasks
- log entry

#### Steps
1. detect source type
2. normalize text/assets
3. extract basic metadata
4. summarize source
5. create/update source note
6. find impacted concept/topic/entity pages
7. update index and log
8. queue compile tasks

### 10.2 Compile/update
Input: set of sources or impacted pages  
Output:
- updated concept/topic/entity/comparison pages

#### Rules
- update only impacted pages where possible
- preserve stable IDs and links
- prefer additive change logs
- flag contradictions explicitly
- record source coverage

### 10.3 Query
Input: user question  
Output:
- answer artifact in `outputs/answers/`
- optional filed page in `wiki/analyses/`

#### Rules
- read `index.md` first
- retrieve relevant pages
- retrieve raw evidence only if necessary
- synthesize answer with citations/links
- if answer is high-value, file it into wiki and index it

### 10.4 Lint
Input: wiki scope  
Output:
- lint report
- fix suggestions
- optional automatic fixes

Checks:
- stale pages
- orphan pages
- duplicate concepts
- unsupported claims
- terminology drift
- missing backlinks
- broken source references
- gaps that deserve web search

---

## 11. Cost router / policy engine

This is the differentiator.

### 11.1 Goals
- minimize cost without killing quality
- exploit free tiers where appropriate
- exploit manual ChatGPT workflows where appropriate
- use strong models only where they move quality materially
- expose knobs to user
- keep provider-specific logic isolated

### 11.2 Providers to support
Initial abstraction should support:
- OpenAI API
- OpenRouter
- Gemini API
- manual ChatGPT workflow
- local/self-hosted provider later

### 11.3 Task classes
Define every model call as one of:
- `metadata_extract`
- `source_summary`
- `chunk_condense`
- `index_update`
- `page_linking`
- `single_page_update`
- `multi_doc_synthesis`
- `hard_query_answer`
- `lint_pass`
- `artifact_generation`

### 11.4 Quality classes
- `low`
- `medium`
- `high`
- `critical`

### 11.5 Cost classes
- `free_only`
- `cheap_first`
- `balanced`
- `quality_first`

### 11.6 Routing inputs
The router decides based on:
- task class
- quality class
- urgency
- interactive vs batch
- prompt token estimate
- output token estimate
- provider budget state
- free-tier quota state
- prior model performance for this task

### 11.7 Routing outputs
The router returns:
- selected provider
- selected model
- execution mode (`sync` / `batch` / `manual`)
- max tokens
- fallback chain
- warnings
- budget audit record

---

## 12. Cost-aware routing policies

### 12.1 Manual ChatGPT path
The system should support a “manual assist” mode where:
- it prepares a prompt bundle
- writes a Markdown task packet for the user
- user pastes it into ChatGPT manually
- user pastes result back or drops it into an inbox folder
- system validates and files the result

Use manual mode for:
- occasional high-quality source summaries
- one-off concept page generation
- hard synthesis jobs when the user prefers not to spend API money

### 12.2 Free-tier-first mode
When user selects `free_only` or `cheap_first`:
- prefer OpenRouter free models or Gemini free-tier-eligible models for low/medium tasks
- never use paid frontier models unless explicit override
- queue overflow when free quota exhausted
- clearly annotate lower-confidence outputs

### 12.3 Cheap-first mode
- low/medium tasks go to free or cheap models
- strong model only on validation failure or user-marked importance
- background tasks use batch when supported

### 12.4 Balanced mode
- source summaries: cheap model
- single-page updates: medium model
- multi-doc synthesis and hard Q&A: strong model
- lint: batch + cheap/medium model unless high-severity contradictions detected

### 12.5 Quality-first mode
- allow frontier models for synthesis/Q&A
- still use caching and compression
- still batch non-urgent jobs
- never waste frontier calls on trivial metadata extraction

---

## 13. User-adjustable knobs

Expose in `system/policies/routing.yaml` and CLI/UI:
- preferred providers
- banned providers
- free-tier-first toggle
- max daily spend
- max monthly spend
- allowed frontier models
- use manual ChatGPT where possible
- default answer quality (`cheap`, `balanced`, `best`)
- allowed batch delay
- privacy sensitivity level
- max context size per call
- escalation rules

Example:

```yaml
defaults:
  mode: balanced
  daily_budget_usd: 0.75
  monthly_budget_usd: 15.00
  use_manual_chatgpt: true
  allow_frontier_models: true
  allow_batch: true
  privacy_mode: normal

task_policies:
  source_summary:
    mode: cheap_first
    manual_ok: true
    escalate_if_validation_fails: true

  multi_doc_synthesis:
    mode: quality_first
    manual_ok: true
    escalate_if_confidence_below: 0.75

  lint_pass:
    mode: cheap_first
    batch_only: true
```

---

## 14. Validation and escalation

This is how the system avoids collapsing into a toy.

### 14.1 Low-cost model first is allowed only if validated
After a cheap model output, run validation:

Checks:
- schema compliance
- required fields present
- summary length bounds
- citation/source references present
- duplicate page collision check
- confidence estimation

If failed:
- retry cheap model once
- escalate to stronger model if task importance warrants it
- otherwise queue for manual review

### 14.2 Escalation triggers
- contradiction density high
- more than N sources involved
- answer requires comparison across page types
- user marked task as high importance
- cheap model failed validation twice
- retrieval confidence low

This preserves quality while still keeping cost under control.

---

## 15. Caching strategy

### 15.1 Must-cache artifacts
- source summaries
- chunk summaries
- retrieval result sets
- token estimates
- routing decisions
- provider responses where allowed
- page dependency graph

### 15.2 Cache keys
- input checksum
- task class
- model name
- prompt template version
- retrieval context checksum

### 15.3 Reuse policy
Never recompute if:
- source unchanged
- prompt version unchanged
- dependencies unchanged
- quality target not raised

This is one of the biggest cost savers.

---

## 16. Prompt architecture

Prompt templates are stored in versioned files under `system/prompts/`.

Templates:
- `ingest/source_summary.md`
- `compile/concept_update.md`
- `compile/entity_update.md`
- `query/answer_from_wiki.md`
- `lint/consistency_check.md`

Every prompt template must:
- specify output schema
- state wiki/page conventions
- define when to create vs update
- require evidence/citation references
- specify confidence scoring

---

## 17. Manual ChatGPT integration

This is important for the “use ChatGPT manually where possible” requirement.

### 17.1 How it works
System can emit:
- a prompt packet Markdown file
- included source excerpts
- expected output schema
- destination file path

User copies into ChatGPT manually, then pastes result back into:
- `wiki/inbox/manual_results/`
or
- CLI paste mode

Then system:
- validates
- normalizes
- saves
- updates manifests/index/log

### 17.2 Why this matters
It gives users a way to exploit existing ChatGPT subscriptions for occasional higher-quality work without fully automating via API.

---

## 18. Logging and observability

### 18.1 `wiki/log.md`
Append-only chronological record. Every operation appends an entry.

Format:

```md
## [2026-04-05 21:14] ingest | src-00127 | New paper on coherent fabrics
- source note created: [[sources/paper-coherent-fabrics-2026]]
- updated pages:
  - [[concepts/coherent-fabrics]]
  - [[topics/gpu-interconnects]]
- model route: gemini-free
- validation: pass
```

### 18.2 Cost log
Maintain machine-readable logs:
- per request cost
- token counts
- selected route
- fallback used
- savings estimate vs frontier default

### 18.3 Metrics
Expose:
- cost/day
- cost/month
- tasks by model
- validation failures
- cache hit rate
- free-tier usage
- batch savings
- average task latency

---

## 19. Capability ladder

The point is not to build a smaller vision. It is to build narrower implementations while preserving the abstractions needed for later quality.

### Phase 1: file-native wiki compiler
#### Capabilities
- raw/wiki/schema layout
- source ingest
- source note generation
- index/log maintenance
- basic topic/concept updates
- CLI only
- manual ChatGPT support
- simple cheap/strong routing
- SQLite control plane

#### Why it matters
This establishes the real product shape:
- persistent wiki
- schema-governed maintenance
- answers as files
- cost router abstraction
- no dead-end prototypes

### Phase 2: strong retrieval + incremental compiler
#### Capabilities
- SQLite FTS
- dependency graph
- impacted-page detection
- better source chunking
- answer filing
- batch/background tasks
- validation/escalation engine
- free-tier and budget tracking

#### Why it matters
This is where the system becomes efficient and scalable without changing its core.

### Phase 3: high-quality synthesis tier
#### Capabilities
- multi-doc synthesis workflows
- contradiction-aware page updates
- comparison/timeline generation
- stronger answer artifacts
- better lint and gap detection
- optional semantic retrieval
- richer output formats

#### Why it matters
This is the step from “very good KB” to “serious research companion.”

### Phase 4: adaptive intelligence layer
#### Capabilities
- model scorecards by task
- retrieval confidence models
- router learns which providers/models work best
- automatic overflow to free/batch/manual paths
- richer local search tools
- self-hosted/local model option

#### Why it matters
This is where cost/performance becomes genuinely optimized.

---

## 20. How current code stays scalable for upper tiers

### 20.1 Provider abstraction from day one
Even if phase 1 only uses 2–3 routes, every model call goes through:
- `ProviderAdapter`
- `RouterDecision`
- `ExecutionMode`

So later adding OpenRouter, Gemini, batch, local models, or manual mode does not require redesign.

### 20.2 Task abstraction from day one
Every operation becomes a typed task:
- `source_summary`
- `page_update`
- `hard_query_answer`
- `lint_pass`

So later quality-based routing and analytics can plug in cleanly.

### 20.3 Manifests and dependency graph from day one
This enables incremental compile later.
Even if phase 1 uses it lightly, the system stores:
- page → sources
- page → pages
- source → impacted pages

### 20.4 Validation layer from day one
Cheap-first systems rot unless validation exists early.

### 20.5 Outputs as files from day one
Answers, decks, reports all become artifacts. This is essential to compounding behavior.

---

## 21. Recommended initial model policy

Do not hardcode model names into business logic. Use config.

### Suggested default routing philosophy
- `metadata_extract`: free/cheap model
- `source_summary`: free/cheap model, manual ChatGPT allowed
- `single_page_update`: medium/cheap-first with validation
- `multi_doc_synthesis`: strong model or manual ChatGPT
- `hard_query_answer`: strong model
- `lint_pass`: cheap model, batch if supported

---

## 22. CLI surface

Commands:

```text
kb init
kb ingest <path-or-url>
kb compile --source <source_id>
kb compile --page <page_id>
kb ask "<question>"
kb lint [--scope wiki|folder|page]
kb route explain --task source_summary --input path/to/file
kb budget show
kb provider usage
kb manual export --task multi_doc_synthesis --target concept-chiplet-memory
kb manual import path/to/result.md
kb output slides <page_id>
```

---

## 23. Codex implementation guidance

Implement in this order:

### Step 1
- initialize repo
- build folder layout
- build Pydantic schemas
- build SQLite schema
- build CLI skeleton
- build config loading

### Step 2
- implement ingest pipeline
- source normalization
- source note template
- index/log update

### Step 3
- implement provider adapters
- router policy engine
- token/cost estimation hooks
- manual ChatGPT export/import flow

### Step 4
- implement compile/update pipeline
- impacted-page detection
- concept/topic page generation

### Step 5
- implement query pipeline
- retrieval from index + FTS
- answer artifact generation
- answer filing

### Step 6
- implement lint
- validation and escalation
- budget dashboards/logs

---

## 24. Explicit anti-goals for Codex

- do **not** build a generic chatbot UI first
- do **not** start with vector DB or graph DB
- do **not** overbuild agent loops
- do **not** bake provider-specific assumptions into core logic
- do **not** make retrieval the product
- do **not** treat outputs as ephemeral chat responses

---

## 25. Final positioning

The point of this architecture is **not** to stop at a simple system.

It is to build the **real shape** of the final product from day one:
- persistent wiki
- schema-governed maintenance
- compounding outputs
- typed workflows
- cost-aware routing
- incremental compilation
- strong-model escalation where quality matters

That gives you a phase-1 system that is honest and usable, while preserving the path to the higher-quality system you actually want.
