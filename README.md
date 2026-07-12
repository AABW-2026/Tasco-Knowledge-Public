# AWA (Ask Windy Anything) — a governed enterprise-knowledge agent

**Live demo:** https://tasco-awa-dt.vercel.app/

AWA is our entry for the **Enterprise Knowledge & Secure AI Search** problem (Tasco Mobility
track, Agentic AI Build Week 2026). It is a chat interface backed by a tool-using LLM agent that
answers questions over a company's documents while enforcing who is allowed to see what — before
anything is retrieved, not after.

This repository is a **public explainer**. It shares our solution write-up and pitch deck only; the
application source code and datasets are not included. For the challenge this build answers, see
[`docs/PROBLEM.md`](docs/PROBLEM.md).

## What AWA does

- **Answers over a governed corpus.** Each user sees only their permitted documents, enforced
  *before* retrieval, so there is nothing to redact after the fact.
- **Computes exact figures via SQL** over a numeric layer built from the company's spreadsheets,
  with the generated query visible for audit.
- **Assembles decks and reports live** as structured, citable blocks beside the chat.
- **Extracts a session's method into a reusable Flow** — a versioned, human-approved recipe the
  agent recalls by judgment (a short trigger clause plus a body, no embeddings). Flows can take
  parameters and always pause for confirmation before running.
- **Governs reuse with a real approval ceremony** — comments, suggestions, a diffed new draft
  version, and a named approver resealing it.

One engine runs three isolated, independently seeded organizations from a single codebase, shipped
with a synthetic Vietnamese sample dataset so it runs end to end out of the box.

## The core idea: perimeter before retrieval

Most permission-aware RAG systems retrieve broadly and then filter or redact the results. AWA
inverts that: a user's search surface is narrowed to only what they may see *before* any retrieval
runs, so a document they cannot access is never a candidate in the first place. There is nothing to
leak because nothing out-of-scope ever enters the pipeline.

Access is decided by two axes plus two escape hatches:

- **Classification** on every document, table, and resource: `Public`, `Internal`, `Confidential`,
  `Restricted`, `Personal`.
- **Department and role** on every user, plus an optional per-user clearance list.

| Classification | Who sees it |
|---|---|
| Public / Internal | Everyone |
| Confidential | Own department, or Executive role, or an explicitly cleared department |
| Restricted | Executive role, or an explicitly cleared department (department membership alone is not enough) |
| Personal | The owner only — no role override, not even Executive |

This same predicate is enforced independently in three separate retrieval stacks (see below). Every
stack filters before exposure; none of them relies on a downstream redaction step.

## The agent and its tools

The chat agent is one bounded reasoning loop with a fixed step budget — no delegated sub-agents,
planner, or reflection loop. Every tool is handed the caller's already-resolved identity and scope;
nothing about permissions is re-derived from what the model or the browser claims.

| Tool | Purpose |
|---|---|
| `exec` | Restricted read-only shell (`rg`, `grep`, `ls`, `cat`, `find`, pipes) rooted at the caller's permitted view. Always on. |
| `search_files` | Accent-insensitive keyword search over the same view. Fallback when hybrid search reports low confidence. |
| `fusion_search` | Default retrieval: hybrid dense + lexical search over permission-scoped chunks, returning cited snippets. |
| `run_sql` | Read-only `SELECT` over the numeric layer (only the caller's allowed tables), query shown for audit. |
| `create_artifact` | Assemble a deck or report beside the chat as structured blocks; persists versions per chat. |
| `create_flow` | Save the session's method as an owner-only draft Flow. |
| `propose_flow_run` | Pause a matched parametric Flow for explicit confirmation before any step runs. |
| `connectors` | Call one of the caller's in-scope, already-built integrations. |
| `build_integration` | Author and publish a brand-new integration from a plain-language brief. |
| `web_search` | Read-only open-web search for questions the governed corpus cannot answer. |

## Three retrieval stacks, one perimeter

AWA reads knowledge three different ways, and each enforces the perimeter independently before any
content is exposed:

1. **Hybrid document search.** Dense (vector) and lexical arms are fused with reciprocal rank
   fusion and collapsed to one best chunk per document. A permitted-set filter is applied *first*,
   inside the query, so scoring only ever sees documents the user may access. Below a relevance
   floor it reports low confidence, which the agent treats as "fall back to keyword search," never
   as an access denial.
2. **Filesystem search.** `exec` and `search_files` are rooted at a per-user directory that
   materializes only the documents that user is cleared for — a closed view, freshly built each
   turn.
3. **Numeric SQL layer.** Exact figures come from read-only SQL over a per-request, perimeter-scoped
   in-memory database that only ever loads the caller's allowed tables. External access is disabled
   before any agent-authored query runs.

The three stacks share no ranking code. That redundancy is deliberate: each is a separate
enforcement point for the same access rule.

## The Flow system

A Flow is a governed, reusable recipe — conceptually a skill: a short "when to use this" trigger
plus a body, matched by the agent's own judgment against the current task, with no embeddings or
separate retrieval mechanism.

- **Extraction.** The agent turns its own tool-call history into steps, rules, and optional
  parameters, saved as an owner-only draft.
- **Recall and re-run.** Before multi-step work, the agent checks whether an approved Flow's trigger
  clause matches the task. A match is only a suggestion; the agent does not run it until the user
  explicitly invokes it. When invoked, it re-runs the steps against *current* data — a re-run, not a
  replay of stored output.
- **Parameters and confirm.** A Flow with parameters (a quarter, a date range) always pauses for an
  editable confirmation card before execution — even when every value could be inferred. There is no
  template-substitution engine; the model reads the confirmed values plus the step prose and
  substitutes by judgment.
- **Governance ceremony.** Comments and suggestions on a Flow; the owner folds accepted suggestions
  into a new draft version (the amended step keeps its previous text for a visible diff); approval
  seals it. Self-service writes go through the caller's own permissions; privileged transitions are
  gated in application code.

## Artifacts

`create_artifact` streams a deliverable to the client block-by-block and persists it. Calling it
again with the same title in the same chat is a revision (a new version under the same identity); a
different title is a distinct artifact. Artifacts are owner-only deliverables — never added back to
the knowledge corpus, and not retrievable by the agent. Sharing is a real access-widening grant: a
shared colleague can view, comment, and suggest, and the owner folds accepted suggestions into a
new version.

## Multi-organization isolation

One codebase runs three independently seeded tenants, each an isolated organization. The frontend
routes by organization, but the server always derives the tenant from the caller's verified
identity — never from the URL or request body. Generated data is namespaced per organization, and
row-level security layers organization scoping on top of the classification rule so that even a
known resource id cannot cross a tenant boundary.

## Integrations and ingestion

Both are real, and source credentials never reach the browser or the application database.

- **Agent-built integrations.** `build_integration` authors a brand-new workflow from a
  plain-language brief by driving a workflow-builder service in a nested, capped loop, then
  independently verifies the published endpoint before saving it. `connectors` then calls that live
  endpoint. Each integration carries a scope (personal / department / organization) that maps onto
  the same classification predicate.
- **Admin-reviewed ingestion.** External sources post normalized text into a review queue, where
  each item is auto-classified by an LLM and parked awaiting review. Nothing is retrievable until an
  organization admin approves it, at which point it is written into the governed corpus with a
  stable id and merged into per-user views.

## Status

Functionally complete and verified end to end with no mocked responses in the live path: governed
retrieval, SQL analytics, hybrid search, artifact generation, Flow extraction / recall / parameters,
the collaboration and approval ceremony, agent-built integrations, and admin-reviewed ingestion.
Not built: an employee-facing file-upload surface, and any realtime collaboration transport
(collaboration is refresh-based by design).

## The pitch deck

The full pitch deck — problem, solution, architecture, and demo results — is in
[`slides/awa-pitch-deck.pdf`](slides/awa-pitch-deck.pdf).

---

All rights reserved. This repository shares documentation and slides to explain our solution; it
does not grant a license to the described system or its source code.
