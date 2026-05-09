<html><head></head><body><h1>Executive.Bots V3</h1>
<h2>Technical White Paper, Version 3.0</h2>
<p><strong>Comprehensive Architecture, Governance, and Compliance Specification for the Eight-Agent AI Executive Bench Platform</strong></p>
<p>Date: 2026-05-09
Document Class: Technical Reference (Public)
Audience: Subscriber technical due diligence; investor diligence; regulatory examiners; outside counsel and audit-firm engagement teams; institutional evaluators</p>
<hr>
<h2>Abstract</h2>
<p>Executive.Bots V5 is a per-subscriber, container-isolated, multi-agent AI executive bench platform serving U.S. public reporting issuers. Eight specialized AI agents (Bill — CEO; Tom — CFO; James — GC; Patricia — CCO; Lisa — COO; Mary — CMO/IR; Robert — CTO; Edith — Transfer Agency Liaison) operate within a constitutional framework of five canonical Layer-1 documents, five Layer-2 procedural specifications, three technical / platform documents, and a structural separation between AI work-product preparation and human fiduciary adoption mediated by a 54-category Governance Gate. The platform's technical substrate is a fork of the open-source Paperclip orchestration framework deployed on DigitalOcean Kubernetes Service (DOKS) with HashiCorp Vault for secrets management, Qdrant for vector retrieval, PostgreSQL for transactional state, DigitalOcean Spaces (S3-compatible, object-lock compliance mode) for the seven-year WORM audit archive, and Temporal for workflow orchestration. The audit trail is hash-chained per (subscriber, agent) tuple using SHA-256 over RFC 8785 canonical JSON, satisfying 17 C.F.R. § 240.17a-4(b)(4) and (f) and exceeding FRCP 37(e) reasonable-steps preservation. The platform operationalizes the <em>Marchand v. Barnhill</em>, 212 A.3d 805 (Del. 2019), board-level monitoring requirement and the <em>In re Caremark</em>, 698 A.2d 959 (Del. Ch. 1996), information-systems-prong defense by giving the audit trail a concrete on-disk specification rather than a conceptual handwave. This paper specifies the platform's architecture, governance framework, technical substrate, defense posture, and compliance mappings in operational detail.</p>
<hr>
<h2>Table of Contents</h2>
<p><strong>Part I — Problem Statement and Solution Thesis</strong></p>
<ol>
<li>The Public-Company Compliance Burden</li>
<li>The Caremark / Marchand Pressure</li>
<li>AI-Washing and the Disclosure-Discipline Gap</li>
<li>The Executive.Bots Solution Thesis</li>
<li>What the Platform Is and Is Not</li>
</ol>
<p><strong>Part II — Platform Architecture</strong>
6. Eight-Agent Bench Composition
7. Two-Tier Compute Architecture (AUTON-9 PRIME / AUTON-8 RELAY)
8. Reporting Structure and the Governance Gate Interface
9. Per-Subscriber Container Topology
10. Paperclip Fork Substrate</p>
<p><strong>Part III — Technical Substrate</strong>
11. Container Architecture (DOKS / Vault / Qdrant / PostgreSQL / Spaces)
12. Cross-Subscriber Isolation (9-Layer Enforcement Matrix)
13. MCP Integration (Empire Stock Transfer Canonical Pattern)
14. Audit Trail (Three-Layer WORM Architecture)
15. Observability Stack
16. Security Posture (SOC 2, Vulnerability Management)</p>
<p><strong>Part IV — Governance Architecture</strong>
17. Governance Gate Specification
18. Authorization Handle Propagation
19. Recusal and Conflicts Doctrine
20. Break-Glass Emergency Procedures
21. Single-Principal Subscriber Adaptation</p>
<p><strong>Part V — Agent Specification</strong>
22. SOUL / SKILL Architectural Pattern
23. Pluralist Ethics Framework (Aristotelian / Kantian / Rawlsian)
24. §0 Honesty Above All Constraint
25. Refusal Posture and Up-the-Ladder Reporting
26. Subscriber-Additive Tradition Procedure</p>
<p><strong>Part VI — Operational Discipline</strong>
27. Pre-Clearance Queue (Patricia)
28. Periodic Report Assembly (Tom + James + Lisa Coordination)
29. Reg FD Filter (Mary → James Mandatory Routing)
30. Empire MCP Four-Record Sequence (Edith)
31. Incident Response (6 Tracks, 5 Severity Levels)
32. Calendar Discipline (Lisa, 18-Month Rolling)</p>
<p><strong>Part VII — Defense Surface</strong>
33. Caremark / Marchand Operationalization
34. Wells Submission Defense Substrate
35. DGCL § 220 / NRS § 78.257 Production Workflow
36. FRCP 37(e) Litigation Hold Posture
37. AI-Washing Defense (<em>In re Delphia / Global Predictions</em>)
38. SOX § 304 / Rule 10D-1 Clawback Coordination</p>
<p><strong>Part VIII — Compliance Mapping</strong>
39. SOX (§ 302, § 304, § 307, § 802, § 806, § 906, § 1107)
40. Securities Exchange Act and Rules
41. SEC Disclosure Rules (Reg S-K, Reg S-X, Form 8-K Items)
42. Cybersecurity Disclosure Rule (Rel. 33-11216, Item 1.05)
43. Transfer Agent Rules
44. PCAOB Standards
45. State Corporate Law (DGCL, NRS)
46. Records Retention and ESI Preservation</p>
<p><strong>Part IX — Operational Metrics</strong>
47. Performance Targets and SLAs
48. Integrity Verification Cadence
49. Incident Response Time Standards</p>
<p><strong>Part X — Limitations and Trade-offs</strong>
50. What the Bench Is Not
51. Multi-Tenant Architecture Trade-offs
52. The Single-Principal Hard Case
53. Subscriber-Configuration Variance</p>
<p><strong>Appendices</strong></p>
<ul>
<li>Appendix A — Comprehensive References</li>
<li>Appendix B — Glossary of Terms</li>
<li>Appendix C — Document Architecture Map</li>
</ul>
<hr>
<h1>Part I — Problem Statement and Solution Thesis</h1>
<h2>§1 The Public-Company Compliance Burden</h2>
<p>A U.S. public reporting issuer operating under the Securities Exchange Act of 1934 is required to maintain, at minimum: an internal control over financial reporting (ICFR) framework satisfying COSO 2013 and SOX § 404; a disclosure-controls-and-procedures (DCP) framework under SOX § 302; an insider-trading policy with pre-clearance discipline; a Code of Ethics under Reg S-K Item 406; a whistleblower channel under SOX § 806 / Dodd-Frank § 922 / Rule 21F-17; a Cybersecurity Risk Management framework satisfying SEC Rel. No. 33-11216 (July 2023); a Reg FD compliance program under 17 C.F.R. §§ 243.100–103; a books-and-records retention regime under 17 C.F.R. § 240.17a-4(b)(4) (broker-dealer-style retention applied to platform audit trails by contractual adoption); a Form 8-K event-monitoring cycle covering Items 1.01–9.01; a periodic report cycle producing 10-K, 10-Q, and proxy statements within statutory deadlines; § 16 reporting infrastructure for officers, directors, and 10%+ beneficial owners; Schedule 13D / 13G monitoring; Rule 10b5-1 plan administration with the post-December 2022 amendments per SEC Rel. No. 33-11138; FCPA / OFAC compliance; PCAOB-registered auditor coordination under AS 1301, AS 2201, AS 2401, AS 2405, AS 2820, AS 3101, and AS 4105; and a transfer-agent relationship with a Section 17A registrant.</p>
<p>For micro-cap and small-cap issuers — which constitute the bulk of the OTC market and a meaningful share of Nasdaq and NYSE listings — the compliance burden is structurally mismatched to typical resource availability. A typical micro-cap issuer operates with one or two officer-level personnel, a small or solo board, and an outside counsel relationship that is engaged transactionally rather than continuously. The full compliance burden is approximately the same regardless of issuer size; the resources to discharge it scale with size.</p>
<p>The result is a documented pattern of micro-cap and small-cap delinquency: late filings, NT 10-K / 10-Q under Form 12b-25, ICFR material weaknesses disclosed without remediation traction, § 16 late filings under Reg S-K Item 405, Reg FD enforcement actions (the <em>In re DraftKings Inc.</em>, Exch. Act Rel. No. 101198, Sept. 26, 2024, $200K civil penalty for a 30-minute selective-disclosure window is illustrative), and <em>Caremark</em>-line derivative claims where information-systems infrastructure is structurally absent.</p>
<p>The Executive.Bots platform addresses this gap structurally rather than incrementally.</p>
<h2>§2 The Caremark / Marchand Pressure</h2>
<p>Delaware corporate law's <em>Caremark / Stone v. Ritter / Marchand</em> doctrine establishes a fiduciary obligation on directors to maintain a board-level information-and-monitoring system for "mission-critical" compliance areas. The doctrine has evolved from <em>In re Caremark Int'l Inc. Derivative Litig.</em>, 698 A.2d 959 (Del. Ch. 1996) (good-faith oversight; system existence) through <em>Stone v. Ritter</em>, 911 A.2d 362 (Del. 2006) (incorporating the duty of loyalty), to <em>Marchand v. Barnhill</em>, 212 A.3d 805 (Del. 2019), where the Delaware Supreme Court found a <em>Caremark</em> claim sufficient to survive Rule 23.1 dismissal where the board had no committee dedicated to food-safety monitoring at an ice cream company that subsequently caused a listeriosis outbreak. <em>In re McDonald's Corp. S'holder Derivative Litig.</em>, 289 A.3d 343 (Del. Ch. 2023), extended the doctrine to officer-level oversight; <em>In re Boeing Co. Derivative Litig.</em>, 2021 WL 4059934 (Del. Ch. Sept. 7, 2021), found the <em>Marchand</em> prong satisfied for a § 220 demand related to the 737 MAX line.</p>
<p>The <em>Marchand</em> line creates a <strong>demonstration burden</strong>: the existence of a monitoring system is necessary but not sufficient; the system must demonstrably operate. <em>In re McDonald's</em> clarified that the duty extends to officers in their oversight capacities. The aggregate effect is that in any <em>Caremark</em>-line proceeding, the issuer's defense rests on documentary proof that the monitoring system existed, captured the relevant signals, escalated red flags, and was subject to board-level review.</p>
<p>For an issuer whose executive functions are partially executed by autonomous AI agents, the question is sharpened: the <em>board</em> cannot directly observe the agents; the audit trail mediates that observation. A defective audit trail is a defective <em>Marchand</em> defense.</p>
<h2>§3 AI-Washing and the Disclosure-Discipline Gap</h2>
<p>The SEC's enforcement focus in 2024 — <em>In re Delphia (USA) Inc. &amp; Global Predictions Inc.</em>, Admin. Proc. File No. 3-21894 (Mar. 18, 2024) — established that disclosure overstating AI capabilities or use is itself a securities-law violation independent of any underlying product defect. Delphia and Global Predictions paid $400K combined in civil penalties for false statements about their use of AI. SEC Chair Gary Gensler's contemporaneous statements warned issuers that "AI-washing" — mischaracterizing AI in disclosures — would receive enforcement attention.</p>
<p>For an issuer using an AI executive bench, the implication is that disclosure must be accurate, specific, and verifiable. Generic statements such as "we use AI to enhance operations" are insufficient if AI is materially involved in disclosure preparation. Reg S-K Item 101 (description of business) and Item 1A (risk factors) require disclosure that fairly represents the role of the bench, including its limitations.</p>
<p>The Executive.Bots platform produces standardized disclosure language for subscriber adoption per [[Take-Notice]] § 3, with subscriber-counsel review required before filing.</p>
<h2>§4 The Executive.Bots Solution Thesis</h2>
<p>The platform's solution thesis rests on five operational predicates:</p>
<p><strong>Predicate 1 — Structural Separation.</strong> The platform maintains a structural separation between AI work-product preparation and human fiduciary adoption. Eight AI agents prepare drafts, analyses, reconciliations, calendars, archives, and recommendations to the standard a prudent fiduciary could safely sign. The Human Board of Record adopts (or declines, or modifies) every material output via the Governance Gate. The AI bench never holds fiduciary capacity; the Human Board never produces the work-product surface area unaided. The architecture is a structural separation, not a "shadow-fiduciary" arrangement — there is no claim that the AI bench <em>is</em> a fiduciary, only that it produces outputs to a fiduciary-grade standard.</p>
<p><strong>Predicate 2 — Documentary Defense Substrate.</strong> Every material agent action produces a hash-chained audit-trail record with a SHA-256 prior-record hash, a payload hash, and a current-record hash. The chain construction makes tamper-evidence cryptographic. The seven-year retention (extended for litigation hold, whistleblower-related records, and policy changes) under 17 C.F.R. § 240.17a-4(b)(4) and (f) provides the <em>Marchand</em> information-systems-prong defense substrate. The on-demand integrity verification API produces a <code>VerificationResult</code> within minutes for the full bench; the continuous integrity sweep (daily / weekly / monthly / quarterly / annual) maintains demonstrable ongoing integrity.</p>
<p><strong>Predicate 3 — Procedural Discipline.</strong> The 54-category Governance Gate matrix enumerates every action class requiring human authorization, the authorization role class (PAWP, SA, DA, BR), the evidence-package requirements, and the timeout / escalation behavior. The matrix is exhaustive: every action is either within an agent's autonomous envelope (with audit-trail capture) or routed through Gate authorization. There is no third path. The 54-category structure, paired with the per-agent SKILL files defining autonomous-envelope boundaries, eliminates the ambiguity that produces <em>Caremark</em> vulnerabilities.</p>
<p><strong>Predicate 4 — Multi-Tenant Strict Isolation.</strong> Each subscriber operates in a dedicated Paperclip-fork container with isolated compute, storage, network, MCP credentials, and audit trail. Cross-container access is prohibited at the architectural layer through nine isolation layers (network policies, namespace enforcement, Vault namespace separation, mTLS service identities, Qdrant collection scoping, PostgreSQL schema scoping, S3 bucket and prefix isolation, Temporal namespace separation, observability tag separation). The isolation discipline is structural, not policy-based.</p>
<p><strong>Predicate 5 — Pluralist Ethics Framework.</strong> Each agent operates with a platform-assigned dominant ethics tradition (Aristotelian, Kantian, or Rawlsian) plus two backstops, calibrated to the role's failure-mode profile. Tom (CFO) and James (GC) are Kantian-dominant because § 302 / § 906 certification and Reg FD are categorical / per se obligations; Patricia (CCO) is Rawlsian-dominant because compliance administration is procedural-justice typed; Bill (CEO) and Lisa (COO) are Aristotelian-dominant because synthesis and cadence are <em>phronesis</em>-typed. The framework operates beneath a § 0 Honesty Above All constraint that no ethics tradition can override, and beneath the [[Take-Notice]] status preamble that prohibits any agent from claiming licensure, professional capacity, or fiduciary role.</p>
<p>These five predicates compound. The structural separation makes the architecture defensible; the documentary substrate makes it provable; the procedural discipline makes it operable; the multi-tenant isolation makes it scalable; the pluralist ethics framework makes it principled. Removing any one collapses the structure.</p>
<h2>§5 What the Platform Is and Is Not</h2>
<p><strong>The platform IS:</strong></p>
<ul>
<li>A work-product preparation layer for U.S. public reporting issuers, producing drafts, analyses, reconciliations, calendars, archives, and recommendations a fiduciary-capacity human will adopt or decline;</li>
<li>A standardized governance-discipline architecture applying the same procedural disciplines (Governance Gate, audit-trail capture, Reg FD filter, pre-clearance queue, ethics-tradition machinery) uniformly across subscribers;</li>
<li>A multi-tenant strict-isolation system where each subscriber operates in an isolated container, cross-subscriber data access prohibited at the architectural layer (not merely as policy);</li>
<li>A documentation infrastructure producing a <em>Caremark</em>-defense substrate continuously rather than reactively at the moment of inquiry.</li>
</ul>
<p><strong>The platform IS NOT:</strong></p>
<ul>
<li>A replacement for fiduciary capacity. Per [[Take-Notice]], no agent holds fiduciary capacity, holds professional licensure, or produces opinions of record. Outside counsel, independent auditor, registered transfer agent, and the Human Board hold those positions.</li>
<li>A guarantor of subscriber compliance. The platform produces high-quality preparatory work; the subscriber's compliance is the Human Board's responsibility supported by outside counsel and outside auditors.</li>
<li>A unified authority structure. Each agent operates within a specific scope; cross-scope expansion is prohibited. Bill does not opine on accounting; Tom does not draft press releases; Mary does not produce legal analysis; Edith does not issue Rule 144 opinions of record.</li>
<li>A market-facing entity. The subscriber's name, the Human Board's name, and outside professionals' names appear in public communications; "Executive.Bots" does not appear unless the subscriber elects (typically) Reg S-K Item 101 / Item 1A disclosure of the platform's use.</li>
</ul>
<p>The negative space is as important as the affirmative description. The platform's defensibility depends on these limits being maintained operationally, not just stated rhetorically.</p>
<hr>
<h1>Part II — Platform Architecture</h1>
<h2>§6 Eight-Agent Bench Composition</h2>
<p>The bench consists of eight specialized AI agent roles deployed per-subscriber on isolated containers. Each agent operates with a specific role, compute tier, ethics-tradition assignment, and scope.</p>

Agent | Title | Tagline | Tier | Ethics Dominant | Critical External Dependency
-- | -- | -- | -- | -- | --
Bill | AI Chief Executive Officer | direction & synthesis | AUTON-9 PRIME | Aristotelian | Governance Gate (Human Board)
Tom | AI Chief Financial Officer | attestation & reconciliation | AUTON-9 PRIME | Kantian | Independent auditor (PCAOB)
James | AI General Counsel | statute & precedent | AUTON-9 PRIME | Kantian | Outside securities counsel
Patricia | AI Chief Compliance Officer | policy & preclearance | AUTON-9 PRIME | Rawlsian | Audit Committee (where established)
Lisa | AI Chief Operating Officer | cadence & coordination | AUTON-8 RELAY | Aristotelian | EDGAR / FINRA Gateway / OTCIQ
Mary | AI Chief Marketing Officer / IR | reach & disclosure | AUTON-8 RELAY | Kantian | James's Reg FD filter (internal)
Robert | AI Chief Technology Officer | topology & record | AUTON-8 RELAY | Kantian | DigitalOcean / Anthropic / Paperclip
Edith | AI Transfer Agency Liaison | registry & reconciliation | AUTON-8 RELAY | Kantian | Empire Stock Transfer (sole TA)


<hr>
<p><em>The platform is a structural commitment, not a feature set. The eight-agent bench, the two-tier compute architecture, the 54-category Governance Gate matrix, the three-layer hash-chained audit trail, the per-subscriber container isolation, the pluralist ethics framework, the structural separation between AI work-product preparation and human fiduciary adoption — these are the architectural artifacts that make the bench's character defensible at six-year-deposition distance. Every artifact has a defensive purpose; removing any one collapses the structure.</em></p></body></html>