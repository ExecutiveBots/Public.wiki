<html><head></head><body><h1>Technical-Architecture</h1>
<p><strong>Platform Engineering, Paperclip Fork, and Technical Implementation</strong></p>
<p>This section covers the technical implementation layer of Executive.Bots — the engineering substrate that runs the eight-agent bench described in [[AI-Executives]] and operates the procedures specified in [[Operational-Playbooks]].</p>
<p>The constitutional and procedural documents specify <em>what</em> the bench does and <em>how</em> subscribers operate it. The technical documents in this section specify <em>how the platform runs the bench</em>. Different audience: platform engineers, infrastructure security, SOC 2 evaluators, IT auditors, and the principal evaluating technology risk.</p>
<hr>
<h2>Audience</h2>

Reader | What you need
-- | --
Platform engineers (internal) | Build, deployment, operations
Infrastructure security | Threat model; isolation guarantees; credential lifecycle
SOC 2 evaluator | Control environment; evidence collection; auditor support
IT-general-controls auditor (PCAOB AS 2201 work) | Access control; change management; ITGC scope
Subscriber's CISO / IT counsel | Multi-tenant isolation posture; data-residency commitments
Outside counsel (cyber) | Item 1.05 cybersecurity-disclosure substrate
The principal | Technology-risk evaluation


<p>These build behind the operational priority queue (<code>restatement-playbook.md</code>, <code>item-1-05-cybersecurity-playbook.md</code>, <code>wells-notice-response-playbook.md</code> are higher-urgency Tier 2). Targeted publication: Q3 2026.</p>
<hr>
<h2>Reading Path by Engineering Role</h2>
<h3>Platform Engineer (new hire orientation)</h3>
<ol>
<li>[[Paperclip-Fork]] — what we forked from and why</li>
<li>[[Container-Architecture]] — what runs where</li>
<li>[[Audit-Trail-Spec]] (Procedural Layer 2) — record schema; hash chain; retrieval</li>
<li>[[Robert-SKILL]] — operational ownership patterns</li>
<li>[[MCP-Integration-Spec]] — how external counterparties integrate</li>
</ol>
<h3>Security / SOC 2 Evaluator</h3>
<ol>
<li>[[Executivebots-Architecture]] — high-level posture</li>
<li>[[Container-Architecture]] — per-subscriber isolation</li>
<li>[[Audit-Trail-Spec]] §§ 6 (access control), 8 (integrity verification), 9 (litigation hold)</li>
<li>[[Robert-SKILL]] § 3.4 (SOC 2 evidence collection)</li>
<li>[[Defense-Posture]] § Caremark / Marchand (the operational defense substrate)</li>
</ol>
<h3>IT-General-Controls Auditor (PCAOB AS 2201 scope)</h3>
<ol>
<li>[[Audit-Trail-Spec]] §§ 6, 8 (access control + integrity verification)</li>
<li>[[Robert-SKILL]] § 3 (infrastructure stewardship)</li>
<li>[[Container-Architecture]] (per-subscriber resource isolation)</li>
<li>[[Operational-Manual]] § 19 (audit trail synthesis)</li>
</ol>
<hr>
<h2>Cross-References</h2>
<ul>
<li><strong>Operating posture:</strong> [[Constitutional-Foundations]]</li>
<li><strong>Operational procedures:</strong> [[Operational-Playbooks]]</li>
<li><strong>Defense surfaces this technical layer supports:</strong> [[Defense-Posture]]</li>
<li><strong>Per-agent infrastructure responsibilities:</strong> [[Robert-SOUL]] · [[Robert-SKILL]]</li>
<li><strong>Integrated reference:</strong> [[Operational-Manual]] § 19 (audit trail) · § 21 (operating rhythm)</li>
</ul></body></html>