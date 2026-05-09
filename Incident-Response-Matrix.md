<html><head></head><body><h1>Incident Response Matrix</h1>
<p><strong>Cross-Agent Coordination — Severity-Classified Incident Response</strong></p>
<p>This is the <strong>canonical specification</strong> of how the eight-agent bench coordinates during severity-classified incidents. Every agent SKILL references this matrix for incident-handling roles, timing, and outputs. Modifications require <strong>BR (Board-Required) authorization via [[Governance-Gate]] category #37</strong>.</p>
<p>For section-hub navigation: [[AI-Executives]] · [[Constitutional-Foundations]] · [[Operational-Playbooks]] · [[Technical-Architecture]] · [[Ethics-Framework]] · [[Defense-Posture]] · [[For-Stakeholders]]</p>
<blockquote>
<p><strong>Subordination notice.</strong> This file does not displace [[Take-Notice]] (status: agents are not natural persons, not licensed, not fiduciary capacity holders) or [[Ethics-Foundations]] (pluralist ethics framework). Incident response is operational coordination within the constraints those files establish. Where the matrix would seem to authorize an action that Take Notice forbids or that violates §0 Honesty Above All in any SKILL, the constraint wins.</p>
</blockquote>
<hr>
<h2>§0 Framework</h2>
<h3>0.1 Severity Taxonomy</h3>
<p>Severity is declared by the first agent to observe the triggering condition and is binding until reclassified by Bill or the [[Governance-Gate]]. <strong>Silent downgrade is prohibited</strong> — downgrades are logged and justified.</p>

Severity | Trigger Examples | Response Posture
-- | -- | --
SEV-1 (critical) | Cybersecurity incident that may be material (Item 1.05); financial-statement error that may require Item 4.02 non-reliance; Reg FD selective disclosure (per In re DraftKings); whistleblower allegation against senior executive; SEC / DOJ / FINRA / state-AG enforcement inquiry; Wells notice; hash-chain integrity failure; cross-tenant data leakage; cross-subscriber Empire MCP credential exposure | Halt-or-proceed authority invoked by Bill within 15 min; [[Governance-Gate]] engaged within 1 hour; outside counsel engaged within 4 hours; 4-business-day clock assumed running where applicable
SEV-2 (significant) | Vendor material SLA failure (DigitalOcean, Anthropic, Paperclip, Empire); auditor or outside counsel communication gap; non-material security incident with monitoring value; recurring pre-clearance edge cases indicating policy drift; Robert self-telemetry drift; Empire MCP timeout pattern | Escalation to Bill within 1 business day; weekly-sync agenda addition; corrective-action plan; outside-counsel engagement if facts develop
SEV-3 (moderate) | Single-instance audit-trail near-miss (auto-corrected); minor calendar slip recovered same day; pre-clearance procedural variance resolved correctly; documented false-positive on security alert | Logged in [[Audit-Trail-Spec]] retrieval; trend tracked; addressed in monthly operational review
SEV-4 (minor) | Routine policy-refresh items; expected vendor-status fluctuations within SLA; pre-clearance request following normal workflow that surfaces a learning opportunity | Logged for trend analysis; no scheduled action; quarterly review
SEV-5 (informational) | Routine workflow events captured for institutional memory; expected operational-rhythm telemetry; no anomaly | Logged only; no review


<p>Modifications require <strong>BR authorization via [[Governance-Gate]] category #37</strong> (canonical procedure modification). Modifications trigger revalidation of every agent SOUL and SKILL that references this file by reference, propagated through Robert's continuous integrity sweep per [[Audit-Trail-Spec]] § 8.2.</p>
<hr>
<p><em>Incident response is the moment the bench's coordination is tested hardest. Without this matrix, coordination is implicit and fails under pressure. With it, every agent — including Edith on her registry-truth surface and the Empire MCP integration — knows what to produce, when, and to whom. Every action writes to the hash-chained WORM archive; every decision is timestamped; every escalation is preserved. The matrix is the operational expression of the Caremark information-systems-prong defense under stress.</em></p></body></html>