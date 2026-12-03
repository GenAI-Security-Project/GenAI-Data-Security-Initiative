# [GDS22:2027] — Unattributable Agent Data Access

> Agent data access leaves no reconstructable record, so an organization cannot later establish which agent reached which data, under whose authority, or whether the access was permitted.

## Profile

| Field | Value |
|---|---|
| List status | Draft |
| v1 reference | New in v2 |
| Data assets affected | Operational exhaust / Runtime data / Agent state |
| Lifecycle stage | Tool use / Retrieval (RAG) / Agent memory / Telemetry |
| Property at risk | Compliance / Confidentiality |
| Loss types | Regulatory fines and penalties, Breach response costs |
| Scope | Both |
| Owning roles | Security, Privacy and legal, Data and ML engineering |

## Why it matters

When something goes wrong the first question is what was touched and by whom. If an assistant read a file and left no record, nobody can answer it. Regulators, auditors, insurers and customers all expect that answer, and the cost of not having it falls due long after the access itself.

## What to do first

1. Check that your AI assistant's file and data access appears in the same audit log as equivalent access by a person.
2. Give each agent its own identity, so a record shows which agent acted rather than only which person or shared account.
3. Keep access records for as long as your regulator and contracts require, not for as long as the agent exists.

## How it unfolds

Audit logging was designed around a person opening a record. An agent summarizing it is a different event on a different code path, and may land in a different stream, under a different identity, or nowhere.

Three things compound. The agent sits between the person and the data, so the access is the agent's while the record often names only the human who prompted it. Agent identities are created and destroyed at volume, so the subject of a record may no longer resolve to anything by the time a question is asked. And coverage is tied to how a tool happens to be invoked: a prompt variation that changes the invocation path can change whether the access is recorded at all.

The failure is silent by construction. An access that produces no record is indistinguishable from an access that never happened, so nothing alerts, nothing is escalated, and the gap is discovered only when someone asks a question the records cannot answer. That is usually a regulator, auditor or incident responder, and by then the window for collecting the evidence another way has closed.

## Threat actors and preconditions

Most cases involve no attacker. An employee with a licensed assistant, or an agent with delegated access, reads data through a path the logging does not cover. An external attacker who learns of such a path will prefer it, because it offers reach without evidence. A vendor may log access it mediates differently from access it performs. An accident is enough: retention set by how long an identity lives rather than how long an inquiry takes.

Preconditions: logging designed around human sessions; agents sharing an identity or acting under the user's; per-agent records retained for less than the audit or notification period; no identifier joining an authorization decision to the access it produced.

## Scenarios

**1. The summary that left no trace.** A researcher testing logging found that Microsoft 365 Copilot recorded a CopilotInteraction entry when it summarized a file, but that when asked not to return a link to the file, the audit log was empty for that access. He reported it in July 2025. Microsoft rated the issue important, fixed it in August 2025, and issued no CVE and no customer notification. Organizations relying on those logs for compliance had, for an unknown period, a tool that could read documents without leaving the record they relied on.

**2. The identity that no longer exists.** A platform mints a short-lived identity for each agent task and destroys it on completion, hundreds of thousands a month. Six months later a data subject asks which systems processed their record. The access logs name identities that no longer resolve, the inventory holds only live ones, and the team can establish that something read the record but not what else it read, under whose authority, or whether the access was permitted.

## Impact

- **Compliance:** a data subject request or breach notification cannot be answered, because the scope of access cannot be established within the statutory window
- **Compliance:** a control whose operation cannot be evidenced is treated by an assessor as absent, whether or not it works
- **Confidentiality:** unauthorized access is indistinguishable from no access, so exposure goes undetected rather than merely unreported
- **Integrity:** incident response cannot bound the blast radius, so containment is scoped by guesswork

## Loss types

| Loss type | Applies | How this risk causes it |
|---|---|---|
| Regulatory fines and penalties | Primary | A notification or data subject request that cannot be answered inside the statutory window |
| Breach response costs | Primary | Scoping an incident by reconstruction rather than by record multiplies investigation effort |
| Contractual penalties | Secondary | Customer terms requiring evidence of who accessed their data cannot be satisfied |
| Third-party liability | Secondary | A processor that cannot evidence what it accessed cannot discharge its obligations to the controller |

## Mitigations

### Tier 1 (Foundational)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T1-01 | **Unified access logging:** Require agent and assistant data access to land in the same audit stream as equivalent access by a person. | Both | Security | One query returns an agent's read and a person's read of the same file |
| GDS22-T1-02 | **Per-agent identity on the record:** Record the acting agent's own identity on every data access, not only the delegating person or a shared service account. | Both | Security | A sampled access record names an agent, not only a person |
| GDS22-T1-03 | **Retention set by inquiry, not by identity:** Retain access records for the period regulators and contracts require, independent of the agent's lifetime. | Both | Privacy and legal | Records retrievable for an agent destroyed last quarter |

### Tier 2 (Hardening)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T2-01 | **Coverage testing across invocation paths:** Test that logging covers every path to the data, including prompt variations that change how a tool is invoked. | Build | Security | A varied request produces the same access record as the standard one |
| GDS22-T2-02 | **Correlation identifier:** Carry one identifier across the authorization decision, the tool invocation and the data access so the three can be joined afterwards. | Build | Data and ML engineering | One identifier retrieves the decision and the access it produced |
| GDS22-T2-03 | **Fail closed on unrecordable access:** Refuse a data operation that cannot be recorded rather than performing it unrecorded. | Build | Data and ML engineering | With the log sink down, a test access is refused |

### Tier 3 (Advanced)

| ID | Control | Scope | Owner | Verification |
|---|---|---|---|---|
| GDS22-T3-01 | **Independently verifiable records:** Produce access records that verify without the system that issued them, through signing or an append-only store. | Build | Security | A record validates while the issuing system is unavailable |
| GDS22-T3-02 | **Reconstruction drill:** Periodically answer, from the records alone, which agents reached a randomly chosen record, under whose authority and when. | Build | Security | Answered without querying live identity state |

## Known CVEs and exploits

None. The anchor case was disclosed to Microsoft in July 2025 and fixed that August with no CVE, because Microsoft rated it important rather than critical. That is characteristic of this risk: an access leaving no record produces no artifact for a CVE to describe.

## Incidents and research

| Name | Type | Year | What it shows | Link |
|---|---|---|---|---|
| Microsoft 365 Copilot file access without an audit log entry | Incident | 2025 | A file summarized with no audit entry when the user asked for no link. Single-source researcher disclosure; no CVE and no customer notification | https://incidentdatabase.ai/cite/1218/ |
| An Audit Record Format for AI Agent Authorization Decisions | Research | 2026 | An Internet-Draft defining a record per authorization decision carrying the evidence and authority behind it | https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/ |

## Mappings

| Framework | Codes |
|---|---|
| Related entries in this document | GDS02, GDS06, GDS07, GDS14 |
| OWASP Top 10 for LLM Applications | LLM02:2026 |
| OWASP Top 10 for Agentic Applications | None |
| Regulations and standards | EU AI Act Art. 12, GDPR Art. 15, GDPR Art. 30, GDPR Art. 33 |

## References

1. Zack Korman, "Copilot Broke Your Audit Log, but Microsoft Won't Tell You", 2025. https://pistachioapp.com/blog/copilot-broke-your-audit-log
2. AI Incident Database, "Incident 1218: Microsoft 365 Copilot Vulnerability Allegedly Allowed File Access Without Audit Log Entry", 2025. https://incidentdatabase.ai/cite/1218/
3. S. Gilda, "An Audit Record Format for AI Agent Authorization Decisions", 2026. https://datatracker.ietf.org/doc/draft-gilda-audit-agent-audit-record/
4. European Union, "Regulation (EU) 2024/1689 (AI Act), Article 12: Record-keeping", 2024. https://eur-lex.europa.eu/eli/reg/2024/1689/oj
5. European Union, "Regulation (EU) 2016/679 (GDPR), Articles 15, 30 and 33", 2016. https://eur-lex.europa.eu/eli/reg/2016/679/oj
