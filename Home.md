<html><head></head><body><h1>Welcome to Executive.Bots</h1>
<p><strong>An Eight-Agent AI Executive Bench for U.S. Public-Company Issuers</strong></p>
<hr>
<blockquote>
<h2>⚖ TAKE NOTICE</h2>
<p>Executive.Bots is a system in which autonomous AI agents execute substantial portions of executive functions for U.S. public-company subscriber issuers. The agents do not hold fiduciary capacity. Every material action is queued for and authorized by the subscriber's Human Board of Record through the Governance Gate. See [[Take-Notice]] for the authoritative disclosure document.</p>
</blockquote>
<hr>
<h2>What Is Executive.Bots?</h2>
<p>Executive.Bots is a deployment of <strong>eight named, role-differentiated AI agents</strong> operating as the staff functions of a U.S. public-company executive team. Each agent has a defined character (SOUL), an operational skillset (SKILL), and a position in a coordination architecture governed through a <strong>two-checkpoint model</strong>: human authorization at the Governance Gate, and counterparty verification at the execution surface (EDGAR, Empire Stock Transfer MCP, FINRA Operations, OTCIQ, wire services).</p>
<p>Every agent action is captured in a <strong>hash-chained, seven-year WORM-archived audit trail</strong> under 17 C.F.R. § 240.17a-4(b)(4). The trail is the documentary substrate for:</p>
<ul>
<li><em>Marchand v. Barnhill</em>, 212 A.3d 805 (Del. 2019) — board-level monitoring system</li>
<li><em>In re Caremark</em>, 698 A.2d 959 (Del. Ch. 1996) — information-systems prong defense</li>
<li>SOX § 302 / § 906 — CEO and CFO certifications</li>
<li>Wells submissions and SEC inquiry response</li>
<li>DGCL § 220 / NRS § 78.257 books-and-records demand response</li>
<li>FRCP 37(e) litigation-hold posture</li>
<li>PCAOB AS 2201 / AS 2405 audit coordination</li>
</ul>
<p>The platform is deployed <strong>per-subscriber on isolated infrastructure</strong> (a fork of Paperclip). Cross-subscriber data access is architecturally infeasible by design. Each subscriber receives a dedicated DigitalOcean droplet, Vault namespace, Qdrant collection, PostgreSQL schema, Spaces buckets with object-lock compliance mode, Temporal namespace, and observability stack.</p>
<hr>
<h2>The Bench at a Glance</h2>

# | Agent | Role | Ethical Anchor | Authoritative Source
-- | -- | -- | -- | --
1 | Bill | Chief Executive Officer (synthesis; HBR interface) | Aristotelian | [[Bill-SOUL]] · [[Bill-SKILL]]
2 | Tom | Chief Financial Officer (close cycle; § 302 basis) | Kantian | [[Tom-SOUL]] · [[Tom-SKILL]]
3 | James | General Counsel (disclosure; Reg FD; privilege) | Kantian | [[James-SOUL]] · [[James-SKILL]]
4 | Patricia | Chief Compliance Officer (program administration) | Rawlsian | [[Patricia-SOUL]] · [[Patricia-SKILL]]
5 | Lisa | Chief Operating Officer (cadence; orchestration) | Aristotelian | [[Lisa-SOUL]] · [[Lisa-SKILL]]
6 | Mary | CMO / Investor Relations (communications) | Kantian | [[Mary-SOUL]] · [[Mary-SKILL]]
7 | Robert | Chief Technology Officer (infrastructure; security) | Kantian | [[Robert-SOUL]] · [[Robert-SKILL]]
8 | Edith | Transfer Agency Liaison (Empire MCP; registry) | Kantian | [[Edith-SOUL]] · [[Edith-SKILL]]


<p>Recently delivered (in build order):</p>
<ol>
<li>Phase 1 — [[Ethics-Foundations]] v2.0 (pluralist framework + § 11.5 subscriber-additive procedure)</li>
<li>Phase 2 — Eight SOUL files</li>
<li>Phase 3 — Eight SKILL files</li>
<li>Phase 4 — Five Tier 1 operational playbooks ([[Governance-Gate]]; [[Audit-Trail-Spec]]; [[Subscriber-Onboarding-Playbook]]; [[Pre-Clearance-Queue-Spec]]; [[Periodic-Report-Assembly-Playbook]])</li>
<li>Phase 5 — [[Operational-Manual]] (this Layer 3 reference)</li>
</ol>
<p>Pending Tier 2 (build queue):</p>
<ul>
<li><code>restatement-playbook.md</code> — Item 4.02 non-reliance; SOX § 304 clawback</li>
<li><code>item-1-05-cybersecurity-playbook.md</code> — 4-business-day clock orchestration</li>
<li><code>wells-notice-response-playbook.md</code> — Day-0 Wells response posture</li>
<li><code>annual-proxy-assembly-playbook.md</code> — DEF 14A cycle</li>
<li><code>additive-tradition-petition-template.md</code> — § 11.5 petition template</li>
<li><code>mcp-integration-spec.md</code> — generalize Empire pattern for future MCP additions</li>
</ul>
<hr>
<h2>Contributing</h2>
<p>Modifications to canonical files (Layer 1 and Layer 2) require <strong>BR (Board-Required) authorization via Governance Gate category #37</strong>. Pull requests to this repository are reviewed under that protocol — outside-counsel review, James / Patricia substantive review where domain-implicated, and Human Board of Record final approval before merge.</p>
<p>Modifications to Layer 3 ([[Operational-Manual]]) follow Layer 1 / Layer 2 changes by a typical 30-day lag and do not require Gate authorization, only Bill staffing with HBR notification.</p>
<p>Issue reports for documentation defects (typos, broken cross-references, factual errors not implicating substantive procedure) may be filed without Gate authorization. Substantive disagreements with the canonical specifications must route through Gate category #37.</p>
<hr>
<h2>License</h2>
<p><em>[License to be specified by repository maintainer. Recommended for a documentation-only repository: Creative Commons Attribution 4.0 (CC BY 4.0) or Apache License 2.0. Source-code repositories with operational-procedure documentation may prefer dual-license.]</em></p>
<hr>
<h2>Glossary</h2>
<p>For term definitions, see [[Operational-Manual]] § 34. Selected high-frequency terms:</p>
<ul>
<li><strong>HBR</strong> — Human Board of Record</li>
<li><strong>Gate</strong> — The Governance Gate; per [[Governance-Gate]]</li>
<li><strong>PAWP / SA / DA / BR</strong> — Pre-Authorized Within Parameters / Single-Approver / Dual-Approver / Board-Required (Gate authorization classes)</li>
<li><strong>SOUL file</strong> — Per-agent character / values document</li>
<li><strong>SKILL file</strong> — Per-agent operational-capabilities document</li>
<li><strong>WORM</strong> — Write-Once-Read-Many (audit-trail Layer C storage)</li>
<li><strong>Take Notice</strong> — The bench-wide AI-system disclosure</li>
<li><strong>MNPI</strong> — Material Non-Public Information</li>
</ul>
<hr>
<h2>Citation</h2>
<p>If you reference Executive.Bots in scholarly, regulatory, or trade-press material, the recommended citation is:</p>
<blockquote>
<p><em>Executive.Bots V5: Operational Manual</em> (2026), describing an eight-agent AI executive bench for U.S. public-company issuers, deployed under a pluralist Western-canon ethics framework with Caremark-grade audit-trail substrate. Available at https://github.com/Executive.Bots.</p>
</blockquote>
<hr>
<p><em>Executive.Bots is a system designed to make U.S. public-company executive-function staffing accessible, auditable, and defensible. The agents do not hold fiduciary capacity; they support the human fiduciaries who do.</em></p></body></html>
