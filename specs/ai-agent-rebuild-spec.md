# AI Agent Product Spec: JTBD Feedback Intelligence Platform

This document is intentionally organized using progressive disclosure.

- Layer 1 gives the shortest end-to-end executive view.
- Layer 2 explains the end-to-end system design in more detail.
- Layer 3 describes the end-to-end operating model and product behavior.
- Layer 4 is the detailed reference section for data model, interactions, APIs, and technical constraints.

Read top to bottom. Each layer adds detail without changing the core product rules.

## Layer 1: Executive Overview

### What This Product Does

This product ingests large volumes of unstructured customer feedback, turns that feedback into discrete analyzable items, synthesizes account-specific Jobs-To-Be-Done (JTBDs) from the ground up, and visualizes demand over time in a heatmap.

The heatmap is the core output:

- each row is a synthesized JTBD
- each column is a time bucket such as week, month, quarter, or year
- each cell intensity reflects the number of feedback items attached to that JTBD in that period

### Core End-to-End Flow

1. A user uploads a CSV or connects PostHog feedback.
2. The system infers field mappings from messy source columns into a canonical schema.
3. The user reviews and edits the proposed mappings.
4. The system stores the raw source records and metadata.
5. The system filters spam, junk, non-product noise, and obvious prompt-injection style content.
6. The system splits valid feedback into discrete feedback items.
7. The system generates embeddings for each accepted feedback item.
8. The system compares each item against existing JTBDs for that same account.
9. If a close JTBD match exists, the item is assigned to it.
10. If no close match exists, the system generates a new JTBD and stores its embedding.
11. The system aggregates feedback counts by JTBD and time bucket for the heatmap.
12. Users browse the heatmap, the JTBD list, and the feedback browser, then manually correct assignments or edit JTBDs as needed.

### Hard Product Rules

- JTBDs are account-specific and must never be shared across customers.
- The assignment unit is the split `feedback_item`, not the raw source row.
- Each `feedback_item` may have exactly one active JTBD assignment at a time.
- A raw source record may split into multiple `feedback_items`, so one raw source record may indirectly contribute to multiple JTBDs through its child items.
- Manual re-tagging of a feedback item is allowed and must preserve assignment history.
- Manual re-tagging does not permanently lock an item from future automatic reassignment.
- Manual JTBD edits must trigger background re-embedding and background re-scoring of previously assigned feedback items.
- The original end-user submission date is the key time field for analysis.
- If the original submission date is missing, the record should still import with a warning.
- Records missing the original submission date should be excluded from time-bucketed heatmap aggregation until resolved.
- Feedback may carry an explicit `is_praise` tag for praise-specific reporting.
- `is_praise = true` does not exclude a feedback item from JTBD matching or JTBD generation by default.
- All LLM prompts should live in separate plain-text files, not inline application code.
- Prompt files should be easy to review, easy to diff, highly observable, and fast to change.
- Prompt construction should use limited dynamic interpolation and avoid large hidden code-generated prompt assembly.

### Core Product Principle

The system should treat raw feedback as evidence and synthesized JTBDs as the durable analysis layer.

### V1 Success Definition

V1 is successful when a user can import messy customer feedback, confirm field mappings, process the data into discrete feedback items, map those items to account-specific JTBDs, and explore demand over time through a fast JTBD heatmap and supporting browsers.

## Layer 2: End-to-End System Design

### Primary Users

- an operator who uploads or syncs customer feedback
- a product or research user who analyzes JTBD demand over time
- an admin who configures models, embeddings, prompts, and provider credentials

### Primary Product Surfaces

- CSV upload and field mapping flow
- JTBD heatmap page
- JTBD browser page
- feedback browser page
- admin settings for models, embeddings, and prompts

### End-to-End System Model

The system is best understood as six logical layers:

1. Source ingestion
2. Canonical storage
3. AI processing
4. JTBD assignment and synthesis
5. Aggregation and query
6. User-facing analysis and correction

### End-to-End Subsystems

#### 1. Source Ingestion

Accepts raw feedback from:

- CSV uploads
- PostHog feedback integration

Its job is to normalize messy source data into a canonical format without losing the original raw evidence.

#### 2. Canonical Storage

Stores:

- import sessions
- raw source rows
- split feedback items
- JTBDs
- assignment history
- embeddings
- prompt versions
- provider configurations
- processing status and warnings

#### 3. AI Processing

Performs:

- low-quality feedback screening
- intent splitting
- embedding generation
- JTBD generation

This work must run asynchronously outside the request path.

#### 4. JTBD Assignment and Synthesis

Takes each accepted `feedback_item` and either:

- attaches it to the closest same-account JTBD above threshold
- or creates a new JTBD from that item when no suitable match exists

#### 5. Aggregation and Query

Produces fast, queryable data for:

- heatmap counts
- JTBD list counts
- filterable feedback browsing

#### 6. User-Facing Analysis and Correction

Lets users:

- browse JTBDs
- inspect underlying evidence
- manually move a feedback item to a different JTBD
- manually edit a JTBD
- see reprocessing status after manual changes

### End-to-End Happy Path

1. User uploads a CSV.
2. System profiles the file and proposes column mappings.
3. User confirms mappings.
4. System creates an import job and stores raw source rows.
5. Background workers screen and split the feedback.
6. Accepted split items receive embeddings.
7. Items are matched to same-account JTBDs or cause new JTBDs to be created.
8. Heatmap aggregates refresh.
9. User explores the heatmap, clicks into a JTBD, and inspects the supporting feedback items.
10. User manually corrects a feedback assignment or edits a JTBD if needed.
11. Background reprocessing updates embeddings, assignments, and aggregates.

### Product Scope

In scope for V1:

- CSV upload
- PostHog ingestion
- field mapping inference and review
- raw source record preservation
- quality tagging
- intent splitting
- embedding generation
- JTBD matching and JTBD generation
- heatmap page
- JTBD browser
- feedback browser
- manual re-tagging
- manual JTBD editing with background reprocessing
- provider and prompt configuration
- high-volume asynchronous processing

Out of scope for V1:

- perfect deduplication between similar JTBDs
- advanced taxonomy governance workflows
- advanced BI reporting beyond the core product surfaces
- sophisticated causal inference or trend explanation
- deep permission modeling beyond account isolation

### Technology Stance

This spec is intentionally stack-agnostic. The next AI coding agent should choose implementation technologies that satisfy the logical, performance, and product requirements in this document without assuming a specific framework or hosting model.

### Prompt Design Principle

Prompts are one of the most dynamic parts of this platform and should be treated as first-class product assets rather than buried implementation details.

Required principle:

- store prompts in separate plain-text files
- keep prompts readable without reading application code
- keep dynamic interpolation minimal and explicit
- avoid assembling prompts through large amounts of hidden code
- make prompt changes highly observable and easy to review

## Layer 3: End-to-End Build Blueprint

### 1. Canonical Lifecycle of a Feedback Record

The canonical lifecycle is:

1. `feedback_import`
2. `feedback_source_record`
3. quality screening
4. one or more `feedback_items`
5. feedback item embedding
6. JTBD match or JTBD generation
7. active JTBD assignment
8. aggregate refresh
9. analyst review and optional manual correction

### 2. Processing Stages

#### Stage A: Raw Ingestion

Goal:

- ingest source data safely
- normalize fields
- preserve raw evidence

Input:

- CSV rows or PostHog feedback records

Output:

- stored `feedback_source_records`
- import warnings and status metrics

Required behavior:

- validate mapping for `raw_feedback_text`
- attempt to capture the original end-user `submitted_at`
- continue importing when `submitted_at` is missing
- flag missing `submitted_at` records with a warning
- preserve original source row JSON

#### Stage B: Quality Screening

Goal:

- separate useful product feedback from unusable input

Input:

- `feedback_source_records`

Output:

- accepted records for intent splitting
- tagged low-quality or irrelevant records

Required behavior:

- tag spam
- tag junk or empty content
- tag obvious non-product noise
- tag obvious prompt-injection or AI-instruction style content
- retain all records for auditability even when rejected

#### Stage C: Intent Splitting

Goal:

- convert a raw source record into one or more discrete, analyzable feedback items

Input:

- quality-approved source records

Output:

- one or more `feedback_items`

Required behavior:

- preserve source linkage
- preserve original metadata
- split multi-request feedback into separate items
- set `item_type`
- set `is_praise` when applicable
- favor precision over aggressive over-segmentation

#### Stage D: Feedback Item Embeddings

Goal:

- make each accepted `feedback_item` vector-searchable

Input:

- accepted `feedback_items`

Output:

- embedding rows for each item

Required behavior:

- use admin-configured embedding provider and model
- store provider, model, and version metadata

#### Stage E: JTBD Matching

Goal:

- attach a feedback item to the best existing JTBD for the same account when similarity is high enough

Input:

- embedded `feedback_items`

Output:

- active assignment to an existing JTBD
- or a JTBD generation task

Required behavior:

- search only within the same account
- compare cosine similarity to a configurable threshold
- assign only one active JTBD per feedback item
- preserve assignment history

#### Stage F: JTBD Generation

Goal:

- create a new JTBD from an unmatched feedback item

Input:

- unmatched `feedback_item`

Output:

- new account-specific `job_to_be_done`
- example quotes
- JTBD embedding
- active assignment from the source feedback item to the new JTBD

Required behavior:

- use a configurable prompt
- load the prompt from a separate plain-text file rather than inline code
- return structured JSON
- store prompt and model provenance

#### Stage G: Aggregation

Goal:

- keep heatmap and list queries fast

Input:

- active feedback item to JTBD assignments

Output:

- time-bucketed JTBD aggregates
- list counts and supporting summary data

Required behavior:

- aggregate by JTBD and time bucket
- respect account boundaries
- exclude records without usable `submitted_at` from time buckets

### 3. Manual Operations and Reprocessing

#### Manual Feedback Re-Tagging

User action:

- analyst moves a `feedback_item` from one JTBD to another

System response:

- mark the old assignment inactive
- create a new active assignment row
- mark the assignment as `manual_override`
- refresh affected aggregates

Important rule:

- a manual override is auditable but not permanently sticky
- a future automatic reprocessing job may move the item again if the product triggers reprocessing later

#### Manual JTBD Editing

User action:

- analyst edits a JTBD name or description

System response:

- save the edited JTBD immediately
- enqueue a background job to regenerate that JTBD embedding
- after the new JTBD embedding is ready, re-score previously assigned feedback items in the background
- update active assignments if similarity results change
- preserve assignment history
- refresh affected aggregates

### 4. Time and Reporting Rules

The system should use the original end-user submission date as the reporting date whenever available.

Default reporting assumptions:

- timezone: `America/New_York`
- weekly bucket start: Monday

If `submitted_at` is missing:

- import the record anyway
- show a warning in import status and relevant UI
- exclude the record from time-bucketed heatmap aggregation until resolved

### 5. Scale and Parallelization Model

This system must handle imports of 100,000+ records.

The design must separate:

- user-facing application behavior
- background processing behavior

The background subsystem is responsible for:

- queueing
- batching
- retries
- rate limiting
- concurrency
- provider backoff
- stage progress tracking
- aggregate refreshes

Acceptable V1 tradeoff:

- parallel workers may create similar JTBDs at the same time
- near-duplicate JTBDs are acceptable in V1
- throughput matters more than perfect taxonomy hygiene in the first version

Required safeguards:

- idempotent job design where practical
- retry with backoff
- dead-letter handling
- import-level progress tracking
- stage-level metrics

### 6. Suggested Build Order

1. persistence layer and canonical schema
2. CSV upload and field mapping review UI
3. raw import pipeline and import status page
4. feedback source record browsing
5. quality screening and intent splitting
6. feedback item browser
7. provider settings and prompt settings
8. embeddings and JTBD matching
9. JTBD generation
10. JTBD browser
11. heatmap page
12. manual correction flows
13. aggregate and worker hardening

## Layer 4: Detailed Reference Specification

### 1. Domain Model

Core entities:

- `accounts`
- `users`
- `feedback_imports`
- `feedback_source_records`
- `feedback_items`
- `jobs_to_be_done`
- `jtbd_examples`
- `feedback_item_jtbd_matches`
- `embedding_vectors`
- `provider_configs`
- `processing_jobs`

### 2. Recommended Data Structures

#### `feedback_imports`

Purpose:

- track a single CSV upload or external sync run

Suggested fields:

- `id`
- `account_id`
- `source_type`
- `source_name`
- `uploaded_by_user_id`
- `status`
- `original_filename`
- `row_count`
- `started_at`
- `completed_at`
- `mapping_config_json`
- `warning_summary_json`
- `error_summary_json`

#### `feedback_source_records`

Purpose:

- store the raw imported row or event before splitting

Suggested fields:

- `id`
- `account_id`
- `feedback_import_id`
- `external_source_id`
- `source_type`
- `source_name`
- `submitted_at`
- `title`
- `raw_feedback_text`
- `url`
- `product_surface`
- `source_location`
- `source_metadata_json`
- `source_row_json`
- `warning_flags_json`
- `user_external_id`
- `user_uuid`
- `account_external_id`
- `billing_account_uuid`
- `payment_tier_name`
- `arr_value`
- `software_version`
- `release_number`
- `language_code`
- `ingestion_status`
- `created_at`

Important notes:

- `submitted_at` means when the end user originally submitted the feedback, not when the system ingested it
- if `submitted_at` is missing, the row should still persist and carry a warning
- all metadata beyond `raw_feedback_text` is optional in V1

#### `feedback_items`

Purpose:

- store each discrete intent-level item produced from a source record

Suggested fields:

- `id`
- `account_id`
- `feedback_source_record_id`
- `item_index_within_record`
- `submitted_at`
- `normalized_text`
- `item_type`
- `is_praise`
- `quality_status`
- `quality_reason`
- `title`
- `product_surface`
- `source_location`
- `url`
- `user_uuid`
- `account_external_id`
- `payment_tier_name`
- `arr_value`
- `software_version`
- `release_number`
- `metadata_json`
- `embedding_status`
- `jtbd_status`
- `created_at`

Important notes:

- each `feedback_item` should inherit the original `submitted_at` when available
- each `feedback_item` can have only one active JTBD assignment at a time
- `is_praise` exists for reporting and does not exclude the item from JTBD generation or JTBD matching by default

#### `jobs_to_be_done`

Purpose:

- store the account-specific JTBD taxonomy synthesized from feedback

Suggested fields:

- `id`
- `account_id`
- `short_name`
- `description`
- `status`
- `created_from_feedback_item_id`
- `generation_model`
- `generation_prompt_version`
- `confidence_score`
- `canonical_embedding_status`
- `metadata_json`
- `created_at`
- `updated_at`

Important notes:

- JTBDs are account-scoped
- JTBD names should be conversational and short
- JTBD descriptions should be detailed enough to guide future matching and analyst understanding

#### `jtbd_examples`

Purpose:

- store representative feedback quotes that explain a JTBD

Suggested fields:

- `id`
- `jtbd_id`
- `feedback_item_id`
- `example_quote`
- `rank`
- `created_at`

#### `feedback_item_jtbd_matches`

Purpose:

- preserve assignment history while exposing one active assignment per feedback item

Suggested fields:

- `id`
- `feedback_item_id`
- `jtbd_id`
- `match_type`
- `similarity_score`
- `decision_model`
- `decision_prompt_version`
- `is_active`
- `assigned_by_user_id`
- `superseded_at`
- `created_at`

Important notes:

- this table is history, not just the latest state
- only one row should be active for a given `feedback_item_id` at a time
- manual re-tagging should inactivate the prior row and create a new active row

#### `embedding_vectors`

Purpose:

- store embeddings for feedback items and JTBDs in a provider-agnostic way

Suggested fields:

- `id`
- `account_id`
- `entity_type`
- `entity_id`
- `provider_key`
- `model_key`
- `dimensions`
- `embedding_vector`
- `created_at`

Important notes:

- keep embeddings versioned by provider and model
- choose storage that supports efficient vector similarity search
- JTBD edits should create a fresh active JTBD embedding version

#### `provider_configs`

Purpose:

- store account-scoped model and embedding provider configuration

Suggested fields:

- `id`
- `account_id`
- `provider_type`
- `provider_name`
- `base_url`
- `api_key_encrypted`
- `model_name`
- `is_default`
- `is_active`
- `settings_json`
- `created_at`
- `updated_at`

#### `processing_jobs`

Purpose:

- track asynchronous work, retries, failures, and stage progress

Suggested fields:

- `id`
- `account_id`
- `job_type`
- `entity_type`
- `entity_id`
- `status`
- `attempt_count`
- `scheduled_at`
- `started_at`
- `completed_at`
- `last_error`
- `metadata_json`

### 3. Canonical Field Mapping

#### Goal

Users will upload messy CSVs with arbitrary headers. The system must infer likely mappings and let the user confirm or correct them quickly.

#### Canonical Fields

Required in V1:

- `raw_feedback_text`

Required for full time-based analytics:

- `submitted_at`

Optional supported fields:

- `title`
- `user_uuid`
- `account_id`
- `account_external_id`
- `payment_tier_name`
- `billing_account_uuid`
- `arr_value`
- `source_name`
- `source_location`
- `product_surface`
- `url`
- `software_version`
- `release_number`

#### Mapping Strategy

Use a layered approach:

1. header-name matching
2. synonym dictionary
3. value-shape detection
4. sample-value semantic classification
5. confidence scoring

Guidance:

- use deterministic heuristics first
- use LLM assistance only as a fallback or confidence booster
- detect common shapes such as UUIDs, URLs, dates, currency, free text, and version strings

#### Mapping UI Requirements

- show source columns
- show proposed canonical field
- show confidence score
- show sample values
- clearly mark required versus optional mappings
- allow user overrides
- allow dropping irrelevant columns
- persist the final mapping configuration for reproducible imports
- surface warnings when `submitted_at` is unmapped or missing

### 4. Ingestion Sources and Adapter Contract

Required V1 sources:

- CSV upload
- PostHog feedback integration

Recommended logical adapter interface:

- `fetch()`
- `normalize()`
- `validate()`

Each source should normalize into the same canonical record shape before downstream processing.

### 5. JTBD Matching and Generation Specification

#### Matching Rules

1. Compute an embedding for the `feedback_item`.
2. Search only JTBD embeddings from the same account.
3. Rank matches by cosine similarity.
4. If the top match is above the configured threshold, assign the item to that JTBD.
5. If no match clears the threshold, generate a new JTBD.

#### Threshold Rules

- store the threshold in admin settings
- start with one default threshold
- allow later per-account tuning if needed

#### Duplicate JTBD Rule

Do not over-engineer duplicate prevention in V1.

Allowed behavior:

- two workers may generate very similar JTBDs in parallel
- duplicates can be merged later in a future version

#### JTBD Generation Output Contract

The JTBD generation prompt should be editable in admin settings.

The source of truth for the prompt should still be a separate plain-text prompt file rather than an inline application string.

Expected JSON shape:

```json
{
  "short_name": "Help me organize feedback by product area",
  "description": "Users want a fast way to group and analyze incoming feedback by the feature or surface it came from so they can identify patterns without manually tagging every record.",
  "example_quotes": [
    "I need to see which requests are coming from the dashboard vs onboarding.",
    "Can you break this down by feature area?",
    "We get lots of feedback but I can't tell where it came from."
  ]
}
```

### 6. Detailed UI Specification

#### Upload and Mapping Flow

Required interactions:

- upload CSV
- inspect detected headers and sample rows
- review proposed field mappings
- correct mappings
- drop irrelevant columns
- confirm and start import
- see import status, warnings, and counts

Important behaviors:

- `submitted_at` warnings must be visible
- the user should understand which columns drive downstream analysis

#### Heatmap Page

This is the core value page of the product.

Required behaviors:

- show JTBD rows
- show time bucket columns
- default to weekly grain
- allow week, month, quarter, and year toggles
- bucket by `submitted_at`
- use `America/New_York` timezone by default
- use Monday as the default start of week
- color each cell by the count of attached feedback items
- clicking a cell opens a detailed JTBD view filtered to that period
- records missing `submitted_at` should not be counted in the heatmap and should be surfaced separately as warnings

#### JTBD Browser Page

Required behaviors:

- list all JTBDs for the current account
- show count of attached feedback items
- support search by JTBD name
- support sorting
- support filtering
- allow manual editing of JTBD name and description
- show reprocessing state after a JTBD edit

Suggested columns:

- JTBD name
- total feedback count
- last seen date
- top source or surface
- created date

#### Feedback Browser Page

Required behaviors:

- list individual `feedback_items`
- support live filtering
- support sorting
- handle 10,000+ rows responsively
- allow manual re-tagging to a different JTBD
- show current active JTBD assignment
- show assignment history when needed

Required filter in V1:

- original end-user submission date

Optional filters when metadata exists:

- `is_praise`
- account tier
- ARR
- product surface
- source location
- source type
- software version
- release number
- quality status
- item type
- JTBD

#### Shared Filtering Model

Use one common filtering and sorting approach across:

- heatmap
- JTBD browser
- feedback browser

Reason:

- consistent UX
- faster iteration
- fewer query mismatches

#### Admin and Settings

The system must be provider-agnostic.

Required capabilities:

- add or update one or more LLM providers
- add or update one or more embedding providers
- configure API keys, model names, and base URLs
- set account defaults
- edit prompts without code changes
- view prompt files clearly and directly
- understand which prompt file is active for each task
- change prompt content quickly without digging through application code

At minimum, these prompts should be editable:

- quality screening
- intent splitting
- JTBD generation
- JTBD matching adjudication if added later

Prompt requirements:

- prompts should live in separate plain-text files
- prompts should remain readable on their own, without requiring a reader to mentally reconstruct hidden code-generated context
- prompt rendering should use a small explicit set of dynamic variables
- prompt logic should prefer simple template substitution over complex prompt-building code

All prompt-driven outputs should store prompt version provenance, including enough metadata to identify the exact prompt file and version used.

### 7. Service and API Surface

Minimum endpoints or equivalent service methods:

- `POST /imports/csv`
- `POST /imports/:id/confirm-mapping`
- `GET /imports/:id/status`
- `GET /feedback-items`
- `GET /feedback-items/:id`
- `POST /feedback-items/:id/reassign-jtbd`
- `GET /jtbds`
- `GET /jtbds/:id`
- `PUT /jtbds/:id`
- `GET /heatmap`
- `GET /provider-configs`
- `POST /provider-configs`
- `PUT /provider-configs/:id`
- `GET /prompts`
- `PUT /prompts/:key`

Background worker entry points:

- `ingestSourceRecord`
- `screenFeedbackQuality`
- `splitFeedbackIntoItems`
- `generateItemEmbedding`
- `matchItemToJtbd`
- `generateJtbdFromItem`
- `generateJtbdEmbedding`
- `regenerateJtbdEmbedding`
- `reprocessEditedJtbd`
- `rescoreFeedbackItemsForEditedJtbd`
- `updateAggregates`

### 8. Query, Performance, and Aggregation

#### General Rules

- push filtering and sorting to the persistence/query layer
- avoid loading large raw datasets into browser memory
- use cursor pagination for large lists
- use virtualization for tall tables and dense grids
- use aggregate tables or equivalent precomputed structures for heatmap reads

#### Likely Index or Access Patterns

- `feedback_items(account_id, submitted_at)`
- active assignment lookup by `feedback_item_id`
- aggregate lookup by `account_id`, `jtbd_id`, `time_grain`, and `time_bucket_start`
- optional metadata indexes only for fields actually exposed in the product
- vector index or equivalent similarity acceleration for JTBD embeddings

#### Aggregation Strategy

Maintain precomputed aggregates keyed by:

- `account_id`
- `jtbd_id`
- `time_grain`
- `time_bucket_start`

Add additional aggregate dimensions only when performance data justifies them.

### 9. Observability and Auditability

Must-have operational features:

- import progress reporting
- warning counts
- failure reporting
- per-stage counters
- prompt version tracking
- provider and model tracking
- retry logs
- raw response capture for debugging where safe
- prompt file and prompt version tracking
- visibility into the final rendered prompt where safe and appropriate for debugging

Every AI-derived artifact should be traceable back to:

- source feedback item
- account
- provider
- model
- prompt version
- prompt file identity
- timestamp

### 10. Security and Multi-Tenancy

Minimum requirements:

- all primary records are account-scoped
- imports and outputs are isolated by account
- provider API keys are encrypted at rest
- admin settings are restricted to the appropriate admin role for that account or platform

### 11. Acceptance Criteria for V1

V1 is successful when:

- a user can upload a messy CSV and confirm field mappings
- the system preserves raw source records and source metadata
- the system uses the original end-user submission date throughout analysis and visualization when it is available
- records missing the original end-user submission date are imported with a visible warning rather than rejected
- valid feedback is split into discrete `feedback_items`
- low-quality records are tagged, not lost
- accepted feedback items receive embeddings
- JTBDs are account-specific
- each feedback item has exactly one active JTBD assignment at a time
- feedback items are matched to existing JTBDs or cause new JTBDs to be created
- users can manually re-tag feedback items to a different JTBD
- JTBDs have names, descriptions, and example quotes
- feedback items can be explicitly tagged with `is_praise`
- users can manually edit JTBDs and those edits trigger background re-embedding and background re-scoring of previously assigned items
- the heatmap shows JTBD rows over weekly time buckets
- the user can toggle to month, quarter, and year
- all major views are filterable and sortable by original submission date, with optional extra filters when metadata exists
- large lists remain responsive
- provider and prompt settings are configurable by admin
- large imports run through background workers instead of blocking the UI

### 12. Remaining Open Questions

Data question:

- if ARR is present, should it be stored as raw numeric value, normalized bands, or both?

Governance question:

- are there compliance, retention, or redaction requirements for storing raw customer feedback, prompt outputs, and embeddings?

### 13. Final Guidance for the Next AI Coding Agent

When building this system:

- optimize for a reliable canonical pipeline first
- keep the UI thin and fast
- keep heavy processing off the request path
- preserve raw evidence and prompt provenance at every stage
- treat prompt files as first-class assets: plain text, separate from code, minimally dynamic, and easy to inspect
- treat JTBDs as account-specific taxonomy
- preserve one active JTBD assignment per feedback item while keeping full history
- accept temporary JTBD duplication in exchange for throughput in V1
- treat the heatmap and JTBD synthesis layer as the center of the product
