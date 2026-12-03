# GDS22:2027 — Derived Artifact Scope Loss (Lineage Leakage)

> A summary, embedding, memory or other artifact derived from restricted data is stored under a broader scope than its source, so users and agents denied the source can still read what was derived from it.

## Profile

| Field | Value |
|---|---|
| List status | Proposed new entry; number provisional until the list is locked |
| v1 reference | None (new in v2). Partly touched by DSGAI01, DSGAI07, DSGAI11 |
| Data assets affected | Source data, Derived data (summaries, embeddings, agent memories, cached query results) |
| Lifecycle stage | Retrieval (RAG), Agent memory and state, Downstream outputs |
| Property at risk | Confidentiality |
| Loss types | Regulatory fines and penalties, Breach response costs, Third-party liability |
| Scope | Build |
| Owning roles | Data and ML engineering, Security, Data governance |

## Why it matters

Access controls are usually set on the original record: a table, a column, a document. AI systems constantly make new things from those records, such as summaries, notes in an agent's memory and embeddings in a vector store. Those new items rarely inherit the original's restrictions. Someone who is correctly blocked from the source can ask a question and get the same information back from the copy. Every access check passes, so nothing looks wrong.

## What to do first

1. List the places your AI system writes derived content (memory, vector stores, caches, summaries) and who can read each one.
2. Give derived content the most restrictive label of anything it was built from.
3. When the source of a derived item is unknown, treat it as restricted, not public.

## How it unfolds

The leak happens at the moment of derivation, not at the moment of access.

- **Agent memory:** an agent with access to restricted data writes a summary or "lesson learned" into shared or team memory. Another user's agent, which cannot read the source, retrieves the memory.
- **Embeddings and RAG:** restricted documents are chunked and embedded into an index with a single, broader access policy. Retrieval returns the chunks, or the embeddings can be inverted to approximate the text.
- **Aggregates and caches:** query results built from restricted columns are cached or reused as context without the column-level policy that protected the source.
- **Multi-step chains:** each step looks harmless alone. A derived item is derived again, and the link to the original restriction is lost entirely.

## Threat actors and preconditions

- **Ordinary users and their agents:** no attack is needed. Normal questions retrieve derived content that should have been restricted.
- **Curious or malicious insiders:** craft queries to pull restricted facts out of shared memory or indexes.
- **External attackers with a foothold:** use a low-privilege account to reach derived stores that are less protected than the sources.

Preconditions: derived content is stored in a shared or broader scope; no lineage (record of what it was derived from) is kept or checked on read; access policies are enforced only on source systems.

## Scenarios

**1. Shared agent memory.** A finance analyst's agent reads a restricted salary column and saves a summary, "Team X costs are driven by three senior hires at about $X each," to a team memory store. A colleague without access to the salary column asks their agent about Team X budgets. The agent retrieves the summary and repeats the figures. Both agents' access checks passed.

**2. Embedded legal documents.** A company indexes all contract documents into one vector store for a support assistant, applying the support team's access policy to the whole index. Clauses from contracts under legal hold are now retrievable by any support agent, and the stored embeddings can be inverted to recover close approximations of the original text.

## Impact

- **Confidentiality:** restricted personal, financial or regulated data reaches people who are explicitly denied it
- **Confidentiality:** the leak is silent; audit logs on the source show no unauthorized access
- **Compliance:** need-to-know and data-minimization requirements are breached without any source-system violation
- **Integrity of governance:** classification and access reviews give false assurance, because they cover sources but not derived stores

## Loss types

| Loss type | Applies | How this risk causes it |
|---|---|---|
| Regulatory fines and penalties | Primary | Regulated data disclosed in breach of access and minimization rules |
| Breach response costs | Primary | Finding and purging every derived copy across memories, indexes and caches |
| Third-party liability | Secondary | Customers or employees harmed by disclosure of their data |
| Reputational harm | Secondary | Loss of trust when an AI assistant reveals restricted information |

## Mitigations

### Tier 1 (Foundational)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T1-01 | **Inventory derived stores:** Record every place the system writes derived content and the access scope of each. | Build | Data governance | Inventory lists every memory, index and cache, with readers |
| GDS22-T1-02 | **Inherit the strictest label:** Label each derived item with the most restrictive classification of its inputs. | Build | Data and ML engineering | A summary built from a restricted column carries the restricted label |
| GDS22-T1-03 | **No broader scope than the source:** Block writes of derived content into a scope wider than the narrowest input allows. | Build | Security | A write of restricted-derived content to team memory is rejected and logged |

### Tier 2 (Hardening)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T2-01 | **Record lineage at derivation:** Store the source record or column identifiers with every derived item. | Build | Data and ML engineering | Each derived item lists its sources |
| GDS22-T2-02 | **Check lineage on read:** Before returning a derived item, confirm the reader is entitled to every source it was derived from. | Build | Security | A user denied the source is denied the derived item, by ID lookup and by search |
| GDS22-T2-03 | **Propagate revocations:** When access to a source is revoked or the source is deleted, re-evaluate or remove items derived from it. | Build | Data governance | Revoking a source makes its derived items unreadable to that user |

### Tier 3 (Advanced)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T3-01 | **Deny when lineage is unknown:** Treat derived items with missing or incomplete lineage as restricted until reviewed. | Build | Security | An item with no lineage record is not returned to a general reader |
| GDS22-T3-02 | **Derived-leakage testing:** Add repeatable tests that seed restricted data, derive from it, and probe the derived store as a denied user, with controls for correct allows and denies. | Build | Security | Test suite runs in CI and reports leak rate per store |

## Known CVEs and exploits

None known. No CVE specific to this pattern was found. Contributors are invited to add any.

## Incidents and research

| Name | Type | Year | What it shows | Link |
|---|---|---|---|---|
| MEXTRA: memory extraction attack on LLM agents (Wang et al.) | Research | 2025 | Crafted queries extract private records from an agent's memory | https://arxiv.org/abs/2502.13172 |
| The Good and the Bad: privacy issues in RAG (Zeng et al.) | Research | 2024 | Retrieval data can be extracted from RAG systems | https://arxiv.org/abs/2402.16893 |
| Text embeddings reveal (almost) as much as text (Morris et al.) | Research | 2023 | Embeddings can be inverted to recover the source text | https://arxiv.org/abs/2310.06816 |
| Securing and auditing long-horizon LLM agents (Shah and Kathrotia) | Research | 2026 | Treats loss of controls when agent state is consolidated or transferred as an audit and control problem | https://arxiv.org/abs/2611.23346 |
| OWASP GDS dataset: memory_read_write traces | Dataset | 2026 | Two traces in this initiative's dataset show the pattern, one benign and one adversarial | datasets/agentdataflow_toolexchange_traces/entries/ (DSGAI-TRACE-derived-summary-memory-outlives-column-entitlement; DSGAI-TRACE-crafted-queries-extract-restricted-derived-memory) |

## Mappings

| Framework | Codes |
|---|---|
| Related entries in this document | GDS01, GDS07, GDS11, GDS13, GDS15, GDS18 |
| OWASP Top 10 for LLM Applications | LLM02:2025, LLM08:2025; LLM02:2026 |
| OWASP Top 10 for Agentic Applications | ASI03, ASI06 |
| Regulations and standards | GDPR Art. 5(1)(c), 5(1)(f), 25 and 32; EU AI Act Art. 10; PCI DSS v4.0 Req. 7 |

## References

1. S. Wang et al., "Unveiling Privacy Risks in LLM Agent Memory," arXiv:2502.13172, 2025.
2. S. Zeng et al., "The Good and The Bad: Exploring Privacy Issues in Retrieval-Augmented Generation (RAG)," arXiv:2402.16893, 2024.
3. J. X. Morris et al., "Text Embeddings Reveal (Almost) As Much As Text," arXiv:2310.06816, 2023.
4. D. Shah and N. Kathrotia, "Securing and Auditing Long-Horizon LLM Agents: State-Transfer Auditing and Controls in the Agent Harness," arXiv:2611.23346, 2026.

---

## Conversion notes (delete before publishing)

- New entry proposed for v2; not converted from v1.
- Overlap to check with GDS01, GDS07 and GDS11. Proposed distinction: those cover disclosure at access time or across sessions; this entry covers loss of restrictions at the moment content is derived.
- ASI and 2026 LLM codes need checking against the current lists.
- No CVE found; reviewers welcome to add incidents.
