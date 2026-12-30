# AIDB Universal Memory Roadmap

**Product direction:** universal, model-agnostic memory and knowledge infrastructure for AI agents.
**Status:** approved direction; implementation remains staged and evidence-gated.
**Baseline reviewed:** `main` at `2f87cfefa90f0cd28739b72ab0751454d1a20244` (2026-12-30).

This roadmap turns the product direction into a sequence of independently reviewable engineering outcomes. It complements [the implementation checklist](IMPLEMENTATION_ROADMAP.md), [the one-stop substrate scope](one-stop-agent-substrate.md), and [the accepted decision log](decision-log.md). It does not upgrade proposed capabilities into shipped claims.

## 1. Product outcome

AIDB is to become a universal, interoperable memory and knowledge substrate that different AI agents and applications can use without sharing a model provider, framework, programming language, database engine, or deployment environment.

AIDB is the durable knowledge layer, not an AI model or an agent runtime. It should preserve and make retrievable the information agents need across sessions, model changes, framework migrations, and independently operated nodes.

The product must support:

- **Durable memory:** retain useful context, experiences, decisions, and learned knowledge beyond an individual conversation or model session.
- **Evidence-grounded knowledge:** represent source material, observations, extracted facts, interpretations, hypotheses, decisions, and contradictions as distinguishable, attributable records.
- **Relationships and history:** preserve typed links, lineage, revisions, temporal validity, supersession, and change history.
- **Artifacts:** preserve original bytes for text, structured data, code, documents, images, audio/video, archives, and opaque binary content; transformations remain explicit and provenance-linked.
- **Interoperability:** expose stable, versioned, language-neutral semantics with adapters for agent frameworks and programming languages.
- **Privacy and ownership:** support local-first operation, explicit authorization, scoped visibility, export, deletion, and recovery.
- **Distributed operation:** eventually allow selected data to be chunked, placed, replicated, retrieved, and recovered across independently operated nodes.
- **Progressive retrieval:** return the smallest sufficient authorized context first, with links to detail and evidence rather than dumping entire stores into model context.

## 2. Core architecture boundaries

Keep the core small and dependable. Optional modules must not become hidden dependencies of basic storage or retrieval.

| Boundary | Responsibility | Required contract properties |
|---|---|---|
| Identity | Stable identities for nodes, agents, records, artifacts and relationships | Opaque, portable, collision-resistant, independently versioned |
| Memory and knowledge | Records, typed content, temporal state and lifecycle | Explicit semantics, revisions, provenance and supersession |
| Relationships | Typed links and graph traversal | Stable endpoints, direction, metadata and referential integrity |
| Provenance and trust | Origin, author, method, evidence and confidence | Distinguish observation from inference; never promote untrusted claims silently |
| Artifact storage | Byte-preserving objects and derived outputs | Size, media type, digest, lineage, visibility and safe handling |
| Retrieval | Exact, filtered, full-text, semantic and graph-assisted retrieval | Capability discovery, authorization before ranking, bounded results and evidence links |
| Interchange | Portable export/import and migration | Versioned formats, stable IDs, integrity checks, atomic restore and legacy policy |
| Authorization | Identity, ownership, visibility and operation permissions | Default deny at trust boundaries; no transport-level token treated as agent identity |
| Adapters | Language, framework, model and transport integration | Version negotiation, conformance tests and explicit capability limits |
| Distribution | Placement, replication, synchronization and recovery | Cryptographic node identity, explicit partial replication, conflict and deletion semantics |

Search engines, embedding models, parsers, OCR, transcription, model providers, and framework-specific memory abstractions are optional adapters. A node must remain useful without them.

## 3. Delivery sequence and exit gates

### Phase 0 — Establish a trustworthy baseline

**Outcome:** every implementation decision is grounded in current source, tests, branch state and CI.

Work:
- Refresh current-main CI and establish the actual test/lint baseline.
- Inventory open PRs by overlap, freshness, mergeability, CI and unique value.
- Reconcile stale documentation snapshots with current source only where verified facts materially changed.
- Keep one bounded owner and one reviewable branch per implementation lane.

Exit gate:
- Current main has a recorded commit SHA and observed CI state.
- Active PRs have a documented disposition or next action.
- No old branch or stale audit is treated as current evidence.

### Phase 1 — Finish the portable integrity foundation

**Outcome:** AIDB can move a home between implementations without leaking storage-local IDs or silently weakening integrity.

Work:
- Complete the accepted `aidb-home-v2` contract under D1–D4.
- Add schema migrations and write paths for stable artifact, relationship and agent IDs.
- Define public/private visibility and export rules for portable entities.
- Add per-record canonical digests and separate artifact-payload digests.
- Preserve the v1 reader and make legacy integrity status explicit.
- Verify all records, payloads and references before an atomic import.

Exit gate:
- Golden fixtures cover v1 and v2, cross-reference preservation, public/private profiles, unknown extensions, tampering, malformed input and migration.
- Import failure leaves the destination unchanged.
- Export → import → export preserves semantic identity and declared profile.
- Python CI matrix passes; no integrity claim is made from documentation alone.

**Current known starting point:** `aidb/canonical.py` has canonical JSON and record-digest primitives, but they are not wired into the home envelope. An earlier schema-foundation branch (`feat/aidb-home-v2-foundation`, commit `7354f1f`) is 88 commits behind current main and was previously observed with 11 failures / 539 passes on its own base. It is historical input to review, not a merge candidate. Reuse only changes that survive a fresh review and tests on current main.

### Phase 2 — Complete the universal memory and knowledge model

**Outcome:** agents can store, update, retrieve and explain durable memory without conflating evidence, interpretation and generated suggestions.

Work:
- Define stable common record envelopes and typed extension schemas.
- Formalize episodic, semantic, procedural, working and project memory as interoperable concepts or profiles, not provider-specific formats.
- Define temporal validity, confidence semantics, source attribution, supersession and contradiction links.
- Complete portability decisions for epistemic and collaboration table families.
- Implement safe memory lifecycle operations: create, revise, archive, expire, retract and delete, with audit semantics.
- Add compact summaries and evidence-linked progressive disclosure.

Exit gate:
- Cross-language fixtures describe identical semantics.
- Tests cover source/derived lineage, conflicting evidence, stale knowledge, revision races, authorization and deletion.
- Retrieval can return a summary with verifiable links to full records and sources.
- Memory behavior is demonstrated without requiring a specific model or embedding provider.

### Phase 3 — Deliver reliable retrieval

**Outcome:** agents can retrieve relevant authorized knowledge efficiently and understand why each result was returned.

Work:
- Establish a stable retrieval request/response contract.
- Deliver exact lookup, metadata filters, pagination and relationship traversal first.
- Add optional full-text and semantic adapters behind capability discovery.
- Make ranking explainable through matched fields, provenance, recency and policy signals.
- Add token/context budgets, cancellation, bounded work and source-linked summaries.
- Measure quality with multilingual, temporal, adversarial and permission-separated fixtures.

Exit gate:
- Retrieval conformance tests pass across at least two independent adapters or implementations.
- Unauthorized records cannot influence results or leak through counts, snippets, embeddings or error differences.
- Quality and performance are measured on published representative datasets; no unsupported universal-recall claims.

### Phase 4 — Make AIDB usable by every agent ecosystem

**Outcome:** any agent can use the same core semantics through documented integration surfaces.

Work:
- Freeze language-neutral schemas, error semantics, ownership, byte handling and version negotiation.
- Specify an adapter contract and capability registry.
- Deliver a minimal independent client in a second language before expanding bindings.
- Add framework adapters only as thin translations to the canonical contract.
- Evaluate established agent interoperability protocols for transport/control-plane integration without making them the canonical data model.
- Keep the draft C header separate from a stable ABI until compiled conformance tests exist.

Exit gate:
- An independent client can discover a node, authenticate, read/write authorized records, retrieve knowledge and handle version/capability errors.
- Shared conformance fixtures pass in the reference implementation and independent client.
- Optional adapters can be absent without breaking core storage.

### Phase 5 — Deliver distributed memory

**Outcome:** agents and nodes can share selected knowledge across independently operated infrastructure.

Work:
- Define cryptographic node identity, key rotation, revocation and trust bootstrap before peer authorization.
- Specify chunk identity, manifests, content addressing, placement, replication and retrieval.
- Define partial replication, availability, conflict resolution, tombstones, deletion propagation and recovery.
- Treat discovery as untrusted, expiring hints; never equate TLS with authorization.
- Keep control-plane discovery separate from the data plane.
- Build deterministic multi-node simulations and failure injection before public deployment.

Exit gate:
- Multi-node conformance tests cover partitions, retries, duplicate delivery, corrupt chunks, unavailable replicas, stale manifests, key revocation and recovery.
- Replication scope and privacy are explicit per node and content.
- Data integrity and authorization survive node failure and reconnect.
- Performance claims are backed by reproducible benchmarks.

### Phase 6 — Improve intelligence and controlled evolution

**Outcome:** AIDB can improve retrieval and maintenance without silently rewriting trusted knowledge or bypassing review.

Work:
- Detect stale, duplicated, contradictory and poorly supported records.
- Propose merges, summaries, indexes, schemas and retrieval-policy improvements as attributable candidates.
- Evaluate changes against fixed baselines and representative test corpora.
- Isolate experiments, record provenance, require approval for high-risk changes, and support rollback.
- Monitor quality regressions after promotion.

Exit gate:
- Improvements are reproducible and measurable against a baseline.
- No agent-generated hypothesis becomes accepted knowledge without the declared evaluation/approval policy.
- Rollback, audit and recovery are tested.

### Phase 7 — Production and ecosystem readiness

**Outcome:** AIDB can be operated safely and predictably by individuals, teams and service operators.

Work:
- Complete threat modelling, authorization review, secrets handling, rate/size limits, observability and backup/restore procedures.
- Define supported deployment profiles and resource budgets.
- Publish install, upgrade, migration, backup, restore and disaster-recovery guides.
- Establish release versioning, compatibility policy, support matrix and security-response process.
- Benchmark representative small, medium and large deployments before publishing capacity claims.

Exit gate:
- Security review and operational acceptance checklist pass.
- Upgrade, rollback, backup and restore are exercised.
- Supported environments and limitations are published.
- No production-readiness claim exceeds the tested deployment profile.

## 4. Engineering rules for every phase

1. **Contract before implementation:** write behavior and negative cases before changing persisted or public boundaries.
2. **Stable identity:** never expose SQLite rowids as portable identity.
3. **Evidence before trust:** preserve provenance and uncertainty; distinguish accepted decisions from proposals.
4. **Privacy before retrieval:** authorization must constrain candidate selection and every derived result.
5. **No silent loss:** preserve unknown optional data where the contract allows it; reject unsupported required semantics explicitly.
6. **Atomicity:** multi-record imports and migrations either complete or leave the original state intact.
7. **Compatibility:** version storage, interchange and wire contracts independently; never silently reinterpret v1.
8. **Optional intelligence:** model providers, embeddings and parsers are adapters, not core requirements.
9. **Measured scale:** use benchmarks and failure tests rather than extrapolated capacity claims.
10. **Honest handoffs:** record exact commits, commands, observed results, limitations and next actions.

## 5. Immediate execution queue

1. **Audit current main and the v2 branches.** Recheck CI, inspect the historical v2 foundation against current main, and recover only safe, testable pieces.
2. **Build v2 stable identity migration.** Ensure new writes populate IDs, backfills are deterministic, uniqueness is enforced, and import/snapshot round trips preserve them.
3. **Wire canonical record and blob digests.** Extend projections only after the stable-ID and portability contract is testable.
4. **Implement v2 export/import and verification.** Keep v1 behavior explicit and atomic.
5. **Close portability decisions.** Decide epistemic and collaboration families using visibility, privacy, provenance and recovery requirements.
6. **Move to memory semantics and retrieval.** Build on the now-portable data contract rather than inventing a parallel memory store.

## 6. What this roadmap does not claim

This roadmap is a product and delivery plan, not proof of implementation. AIDB's current Python/SQLite code is an experimental single-node reference implementation. Distributed storage, universal agent compatibility, a stable C ABI, production-grade multi-tenant authorization, provider-independent semantic search, and autonomous self-evolution remain future outcomes until their code, tests, conformance evidence and operational reviews exist.
