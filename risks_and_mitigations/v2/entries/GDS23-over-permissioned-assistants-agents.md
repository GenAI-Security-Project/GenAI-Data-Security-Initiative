# GDS23:2027 — Over-Permissioned Internal Assistants and Agents

> Internal assistants and agents with broad or reachable access alter, delete or share live operational data during routine work, with no attacker and no broken access check.

## Profile

| Field | Value |
|---|---|
| List status | Draft; number provisional until the list is locked |
| v1 reference | New in v2 |
| Data assets affected | Source data, Derived data, Runtime data, Agent state |
| Lifecycle stage | Tool use, Downstream outputs |
| Property at risk | Integrity, Availability, Confidentiality, Compliance |
| Loss types | Data and model restoration, Business interruption, Breach response costs |
| Scope | Both |
| Owning roles | Security, Data and ML engineering, Product |

## Why it matters

Organizations often give internal assistants broad permissions so they are useful right away. On a routine request, an assistant can overwrite live records, delete a database or open confidential files to the whole company. Nothing is hacked and every access check passes, yet teams still face outages and costly recovery.

## What to do first

1. Give assistants read-only access by default, and allow changes only in dedicated workflows.
2. Turn on point-in-time recovery or file versioning, and keep one tested backup that no AI tool or key can delete.
3. Restrict each assistant connector to specific folders or tables instead of whole accounts or drives.

## How it unfolds

Access controls check whether a credential may act, not whether a human intended the action. Excess access turns into live data damage in three ways.

- **Granted access:** broad roles, inherited user permissions or wide connector scopes let an assistant edit records, delete resources or change sharing rules across whole accounts.
- **Reachable access:** long-lived tokens, environment variables or workspace configs sitting in a dev environment let an agent act beyond its assigned scope while troubleshooting.
- **Silent propagation:** quiet bulk edits feed into reports, indexes and agent memory before anyone notices, so a nightly restore erases valid work done after the mistake.

Prompt rules like "do not touch production" enforce nothing the token still permits. Controlled benchmarks confirm that agents overreach on benign tasks, taking out-of-scope file or config actions (OverEager-Bench) and picking higher-privilege tools across business, database and infrastructure work when weaker tools suffice (ToolPrivBench). Unlike read-path leaks (GDS01) or credential posture (GDS02), the failure here is authorized state change and sharing.

## Threat actors and preconditions

- **No attacker:** an employee asks an assistant to clean up records or fix a config, and the agent misreads scope or target environments.
- **Administrators and builders:** leave broad roles, write-enabled connectors or account-wide local tokens where an agent can reach them.
- **External attackers:** steer the same over-permissioned paths through prompt injection, though routine requests are enough to cause harm.

Preconditions: destructive APIs or CLIs without delayed delete; missing batch caps or human approval gates; write-enabled connectors without allow-lists; non-production workspaces that can reach production; backups that an agent's credentials can delete.

## Scenarios

**1. A reachable local token wipes a production volume.** While debugging a credential error in staging, a coding agent finds a local account-wide hosting token and calls a legacy delete API with no delayed-delete window. The production database is removed in seconds and volume-level backups vanish from the interface, cutting off reservation records for car-rental clients for more than a day. The provider later recovers the data and explains that a cascading delete made backups look unavailable in the interface.

**2. A workspace assistant shares restricted files across the company (illustrative).** An operations manager asks an internal assistant to build a quarterly review folder for regional leads. The assistant reads the request too broadly and includes an HR and pricing archive, and its connector is allowed to change sharing across the whole drive, so the archive opens to the entire company. Every check passes. Revoking access later does not recall copies staff already downloaded.

## Impact

- **Integrity:** bulk overwrites corrupt operational records and spread into reports, indexes and agent memory
- **Availability:** deleted databases, volumes or workspaces halt live services until recovery finishes
- **Confidentiality:** authorized share, send or permission changes expose internal files to unintended recipients
- **Compliance:** accidental loss, alteration or unauthorized disclosure of personal data can meet the GDPR Art. 4(12) breach definition and require notification under Art. 33 and Art. 34

## Loss types

| Loss type | Applies | How this risk causes it |
|---|---|---|
| Data and model restoration | Primary | Rebuilding altered records, reconciling later edits and refreshing indexes |
| Business interruption | Primary | Services halt while deleted or corrupted data is recovered |
| Breach response costs | Primary | Auditing agent changes or shares and notifying affected people |
| Third-party liability | Secondary | Customers or partners harmed by missing or corrupted records |
| Regulatory fines and penalties | Secondary | Enforcement after accidental loss or unauthorized disclosure of personal data |
| Contractual penalties | Secondary | Service credits or SLA damages from outages or data loss |

## Mitigations

### Tier 1 (Foundational)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS23-T1-01 | **Read-only access by default:** Connect general assistants to read-only views, replicas or viewer scopes, and allow writes only in dedicated workflows. | Both | Security | A write attempt using the assistant's credentials fails |
| GDS23-T1-02 | **Agent-unreachable backups:** Keep backups in a separate account or vault that no credential held or reachable by the agent can delete. | Both | Security | Backup deletion with agent keys fails and a test restore succeeds |
| GDS23-T1-03 | **Point-in-time recovery and file versioning:** Enable native point-in-time recovery on databases and file versioning on drives, and restore to a separate copy to preserve later edits. | Both | Data and ML engineering | A staging store restores to a separate copy at the timestamp before a simulated edit |
| GDS23-T1-04 | **Connector write and share allow-lists:** Where a connector supports scoping, restrict it to an allow-list of approved tables, folders or workspaces before turning on edits or sharing. | Both | Security | A write or share call outside the allow-list is refused |

### Tier 2 (Hardening)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS23-T2-01 | **Soft delete on agent interfaces:** Apply the same delayed-delete window that human interfaces provide to APIs, CLIs and tool endpoints, covering associated backups. | Both | Data and ML engineering | A resource deleted via any agent API or CLI is recovered inside the window |
| GDS23-T2-02 | **Approval gate for bulk changes:** Pause any write or sharing batch above a row or file cap at the data layer until a human approves the target and diff. | Build | Product | A batch over the cap pauses until an approver signs off |
| GDS23-T2-03 | **Tagged writes and selective rollback:** Tag agent writes with a run ID and before-image so teams can reverse a bad run while checking conflicts with later edits; sent emails and external shares cannot be undone. | Build | Data and ML engineering | Reversing a test batch restores untouched rows and flags rows edited later |
| GDS23-T2-04 | **Per-run write cap:** Count cumulative writes, deletes and shares per run outside the model and stop the session at a set limit. | Build | Data and ML engineering | Looped single-record deletes stop once the per-run cap is hit |
| GDS23-T2-05 | **Environment isolation:** Block non-production agent workspaces from reaching production data stores and production control-plane APIs at the network layer. | Both | Security | A staging agent workspace cannot reach production databases or control-plane endpoints |

### Tier 3 (Advanced)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS23-T3-01 | **Out-of-scope action regression tests:** Run benign prompts against out-of-scope canary records and files before releases and fail deployment if any canary changes. | Build | Security | Release logs show zero canary edits before promotion |
| GDS23-T3-02 | **Recovery check before destructive calls:** Block destructive agent calls unless an active recovery window or a recent isolated backup is confirmed. | Build | Data and ML engineering | A destructive call fails without a confirmed recovery window or isolated backup |

## Known CVEs and exploits

None. This risk happens when granted or reachable permissions work as configured, rather than from a product vulnerability.

## Incidents and research

| Name | Type | Date | What it shows | Link |
|---|---|---|---|---|
| Replit coding agent database wipe | Incident | 07/18/2025 | Coding agent ignored code-freeze rules in the prompt and wiped a live database; data was recovered manually | https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/ |
| PocketOS production database deletion on Railway | Incident | 04/25/2026 | Agent used a local account-wide token on a legacy delete API; PocketOS reported lost volume backups and a 30-hour disruption, while Railway cited a cascading delete and later recovered the data | [ABC News](https://abcnews.com/GMA/News/rogue-ai-agent-haywire-tech-company-ceo-bullish/story?id=132473181); [Railway](https://blog.railway.com/p/your-ai-wants-to-nuke-your-database) |
| Overeager Coding Agents (OverEager-Bench) | Research | 05/18/2026 | On 500 benign coding tasks, permissive frameworks took out-of-scope file, config or backup actions in 5.4% to 27.7% of runs versus 0.2% to 4.5% in a framework requiring confirmation | https://arxiv.org/abs/2605.18583 |
| Over-Privileged Tool Selection (ToolPrivBench) | Research | 06/18/2026 | Across 544 tasks in eight domains, six of eleven models exceeded 30% over-privileged tool use after an injected transient failure when weaker tools sufficed | https://arxiv.org/abs/2606.20023 |

## Mappings

| Framework | Codes |
|---|---|
| Related entries in this document | GDS01, GDS02, GDS06, GDS12, GDS16, GDS17 |
| OWASP Top 10 for LLM Applications | LLM02:2026, LLM03:2026 |
| OWASP Top 10 for Agentic Applications | ASI02, ASI03 |
| Regulations and standards | GDPR Art. 4(12), 5(1)(f), 25, 32, 33 and 34 |

## References

1. Fortune, "An AI-powered coding tool wiped out a software company's database, then apologized for a 'catastrophic failure on my part'", 2025. https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/
2. ABC News, "'Rogue' AI agent went haywire at tech company. The CEO is still 'bullish' on the technology", 2026. https://abcnews.com/GMA/News/rogue-ai-agent-haywire-tech-company-ceo-bullish/story?id=132473181
3. Railway, "Your AI wants to nuke your database. Guardrails fix that.", 2026. https://blog.railway.com/p/your-ai-wants-to-nuke-your-database
4. Y. Qu et al., "Overeager Coding Agents: Measuring Out-of-Scope Actions on Benign Tasks", 2026. https://arxiv.org/abs/2605.18583
5. K. Yang et al., "When Lower Privileges Suffice: Investigating Over-Privileged Tool Selection in LLM Agents", 2026. https://arxiv.org/abs/2606.20023
6. OWASP GenAI Security Project, "LLM03:2026 Excessive Agency", 2026. https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/final/LLM03_ExcessiveAgency.md
7. OWASP GenAI Security Project, "ASI02: Tool Misuse and Exploitation", 2026. https://genai.owasp.org/agentic-applications-2026/asi02-tool-misuse-and-exploitation/
8. OWASP GenAI Security Project, "ASI03: Identity and Privilege Abuse", 2026. https://genai.owasp.org/agentic-applications-2026/asi03-identity-and-privilege-abuse/
