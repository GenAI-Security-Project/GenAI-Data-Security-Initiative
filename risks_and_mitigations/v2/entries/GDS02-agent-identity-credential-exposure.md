# GDS02:2027 — Agent Identity & Credential Exposure

> Agents and their sub-agents hold over-scoped, long-lived or shared credentials, so compromising any one component opens datasets, vector stores, prompts and model registries.

## Profile

| Field | Value |
|---|---|
| List status | Draft; number provisional until the list is locked |
| v1 reference | DSGAI02 |
| Data assets affected | Agent state, Source data, Derived data, Model artifacts |
| Lifecycle stage | Tool use, Agent memory, Retrieval (RAG) |
| Property at risk | Confidentiality, Integrity |
| Loss types | Breach response costs, Intellectual property loss |
| Scope | Both |
| Owning roles | Security, Data and ML engineering |

## Why it matters

AI agents act with real credentials. They often inherit a person's full access and pass it to every sub-agent and tool, where it stays valid long after the task ends. Whoever tricks or compromises one agent gets everything that credential can reach, and most organizations cannot list the agent credentials they have.

## What to do first

1. List every API key, token and service account your AI agents use, and who owns each.
2. Stop passing employees' own access tokens to agents; give each agent its own, limited to the task.
3. Move secrets into a vault with short expiry, and keep them out of prompts and logs.

## How it unfolds

Agent pipelines create non-human identities faster than anyone governs them: service accounts, API keys, OAuth tokens and tool credentials spread across orchestration layers.

- **Consent mismatch:** three-legged OAuth assumes a person approving a bounded scope at a known moment. With an autonomous agent the person is gone, but the scope remains.
- **Inheritance:** an agent receives its operator's full token, then passes it unchanged to sub-agents, tool calls and memory retrievals.
- **Sharing:** in multi-agent systems, agents share one credential, so there is no identity boundary between them.
- **Sprawl:** long-lived, broad credentials stay attached to agents whose task has changed, and are hard to audit and slow to revoke.

## Threat actors and preconditions

- **Opportunistic attackers:** compromise any one integration point (a sub-agent, a tool endpoint, a retrieved document carrying a prompt injection) and inherit its credentials.
- **Credential hunters:** scan for keys and tokens in prompts, logs and memory, or intercept them on unencrypted internal traffic.
- **Lateral movers:** use shared credentials to cross agent boundaries without tripping identity-based detection, or steer an agent into using scopes that were granted but never needed.

Preconditions: inherited or shared tokens; no per-agent identity; scopes granted speculatively; no inventory of agent credentials.

## Scenarios

**1. A sub-agent inherits the keys.** An orchestration agent is given a developer's OAuth token to reach a document retrieval tool. The token has read and write scope across the whole data tier. A sub-agent spawned mid-workflow inherits it without re-scoping. An attacker compromises the sub-agent through a prompt injection in a retrieved document, downloads vector store snapshots and reconstructs sensitive content from the embeddings before the token's manual rotation comes round.

## Impact

- **Confidentiality:** training datasets, embeddings and system prompts are exfiltrated
- **Integrity:** the attacker acts in connected systems under a legitimate identity
- **Compliance:** breach obligations are triggered, and actions cannot be attributed to a specific agent
- **Availability:** emergency rotation across an incomplete credential inventory disrupts pipelines

## Loss types

| Loss type | Applies | How this risk causes it |
|---|---|---|
| Breach response costs | Primary | Investigation and rotation across a credential inventory that may not be fully known |
| Intellectual property loss | Primary | Datasets, embeddings, system prompts and models copied out |
| Privacy liability | Secondary | Personal data in the exposed stores |
| Fraud and extortion | Secondary | Stolen credentials used to act in connected systems or held for ransom |
| Business interruption | Secondary | Pipelines paused while credentials are revoked and reissued |
| Reputational harm | Secondary | Reconstructed data surfaces publicly |

## Mitigations

### Tier 1 (Foundational)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS02-T1-01 | **Least-privilege access:** Apply fine-grained role or attribute-based access, short-lived tokens, mutual TLS and just-in-time access to every agent. | Both | Security | No agent credential exceeds its task scope or the agreed lifetime |
| GDS02-T1-02 | **Secret hygiene:** Keep all credentials in a vault with enforced rotation, and out of prompts, memory and logs. | Both | Security | Secret scan of prompts, logs and repositories finds no credentials |
| GDS02-T1-03 | **Access logging:** Keep immutable logs of every agent-driven data access. | Both | Security | A sampled agent action can be traced to a log entry with its identity |

### Tier 2 (Hardening)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS02-T2-01 | **Task-scoped credentials:** Replace inherited operator tokens with credentials issued at task start, limited to the task and expiring when it ends. | Both | Data and ML engineering | No human operator token appears in any agent or sub-agent configuration |
| GDS02-T2-02 | **Non-human identity inventory:** Continuously discover and track every agent credential, including those of dynamically spawned sub-agents. | Build | Security | Inventory matches the credentials found by an independent scan |
| GDS02-T2-03 | **Anomaly detection:** Alert on unusual retrieval volumes, cross-tier access and tool calls that do not fit the agent's declared task. | Build | Security | A simulated scraping run by an agent identity raises an alert |
| GDS02-T2-04 | **Memory and retrieval isolation:** Bound agent memory and retrieval scope per agent and per task, with logged authorization for any cross-agent access. | Build | Data and ML engineering | One agent cannot read another agent's memory in a test |

### Tier 3 (Advanced)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS02-T3-01 | **Agent identity infrastructure:** Give every agent, including ephemeral ones, its own PKI-backed identity and require signed requests. | Both | Security | Every request in a sampled trace carries a valid per-agent signature |
| GDS02-T3-02 | **Machine-to-machine identity:** Replace human-consent OAuth flows in autonomous contexts with client credentials or workload identity federation that enforce scope at issuance. | Both | Data and ML engineering | No three-legged OAuth grant remains in autonomous agent flows |

## Known CVEs and exploits

| CVE | Product | Year | What it shows | Link |
|---|---|---|---|---|
| CVE-2025-54795 | Claude Code | 2025 | A command parsing error let an untrusted command run without the confirmation prompt | https://nvd.nist.gov/vuln/detail/CVE-2025-54795 |

## Incidents and research

| Name | Type | Year | What it shows | Link |
|---|---|---|---|---|
| Hugging Face Spaces secrets exposure | Incident | 2024 | Leaked platform tokens opened paths into AI data stores | No link given in v1 |

## Mappings

| Framework | Codes |
|---|---|
| Related entries in this document | GDS01, GDS04, GDS06, GDS13 |
| OWASP Top 10 for LLM Applications | LLM03:2026 |
| OWASP Top 10 for Agentic Applications | ASI03 |
| Regulations and standards | None specific |

## References

1. Wiz, "CVE-2025-54795", 2025. https://www.wiz.io/vulnerability-database/cve/cve-2025-54795
2. OWASP GenAI Security Project, "Top 10 for Agentic Applications: ASI03 Identity and Privilege Abuse". https://genai.owasp.org
---

## Conversion notes (delete before publishing)

- CVEs, incidents and references are carried over from v1 and have not yet been checked against their records.
- Loss types, owners, verification checks, "What to do first" and mappings are new in v2 and need subject-matter review.
- v1 cites the Hugging Face Spaces incident without a link.
