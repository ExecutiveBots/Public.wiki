<html><head></head><body><h1>MCP-Integration-Spec</h1>
<p><strong>The Model Context Protocol Integration Pattern</strong></p>
<p>This document specifies the pattern by which Executive.Bots integrates with external counterparty systems via the Model Context Protocol (MCP). The Empire Stock Transfer MCP is currently the only consumer-facing MCP on the bench; this document generalizes its pattern so future MCP additions (regulator-portal MCPs, secondary-transfer-agent MCPs, clearinghouse MCPs, XBRL-validation MCPs) can be added without re-deriving the architecture.</p>
<hr>
<h2>What MCP Means in This Context</h2>
<p>The <strong>Model Context Protocol</strong> is a standard interface for connecting AI agents to external systems. In the Executive.Bots context, an MCP integration:</p>
<ol>
<li>Allows an agent to <em>transmit instructions</em> to a counterparty system;</li>
<li>Receives <em>acknowledgments and execution confirmations</em> back;</li>
<li>Captures the full transmission lifecycle in the audit trail per [[Audit-Trail-Spec]] § 3.5;</li>
<li>Carries the Gate-issued authorization handle from [[Governance-Gate]] § 8 through to the counterparty for non-repudiation;</li>
<li>Operates within per-subscriber credential isolation per [[Container-Architecture]].</li>
</ol>
<p>MCP is <strong>not</strong>:</p>
<ul>
<li>A general-purpose API client (those are direct service-to-service);</li>
<li>A tool-call mechanism for retrieving information (those are agent-internal);</li>
<li>A replacement for the Gate (every MCP transmission of a material instruction requires a Gate-issued handle).</li>
</ul>
<p>The MCP boundary is the boundary between the bench's internal trust domain and external counterparty trust domains. The audit-trail discipline at this boundary is correspondingly elevated.</p>
<hr>
<h2>The Empire Stock Transfer MCP (The Canonical Example)</h2>
<h3>What Empire Does</h3>
<p>Empire Stock Transfer is the subscriber's transfer agent — the SEC-registered entity (under § 17A of the Securities Exchange Act) responsible for maintaining the issuer's shareholder records, processing corporate actions, issuing and canceling certificates and DRS positions, coordinating with DTC for FAST agent operations, and supporting § 16 reporting on share movements.</p>
<p>Edith (the eighth agent on the bench; see [[Edith-SOUL]] · [[Edith-SKILL]]) is the only agent on the bench whose actions transmit through Empire. Every Edith-staged action that affects the registry — share issuance, legend removal, cancellation, split adjustment, name change, dividend record-date application, buyback execution recording, M&amp;A consideration share issuance, ATM offering takedown recording, DRS issuance, § 16 filer roster modification, DTC FAST election change, DTC chill / freeze coordination, NOBO list pull, escheatment classification — passes through the Empire MCP.</p>
<h3>The Four-Record Audit Sequence</h3>
<p>Per [[Audit-Trail-Spec]] § 3.5, every Edith → Empire transmission produces <strong>four sequential audit-trail records</strong>, hash-chained and cross-referenced:</p>
<pre><code>Record 1: edith.transmission.empire_mcp.queued
  - subscriber_id, agent_id=edith
  - authorization_handle_id (from Gate decision)
  - payload: the queued instruction
  - prior_record_hash linked to Edith's prior record in the chain
  
Record 2: edith.transmission.empire_mcp.acknowledged
  - cross_agent_handoff_record_id → Record 1
  - payload: Empire's acknowledgment with timestamp and latency_ms
  - Empire-side reference ID captured

Record 3: edith.transmission.empire_mcp.executed
  - cross_agent_handoff_record_id → Record 1
  - payload: Empire's execution confirmation
  - post-execution registry state captured (outstanding shares, treasury, restricted, §16 holders)
  
Record 4: edith.reconciliation.empire_post_execution
  - cross_agent_handoff_record_id → Record 1
  - reconciliation_record_id → Record 1 (closes the loop)
  - payload: registry-state diff, reconciliation outcome
  - any discrepancy escalation triggered here
</code></pre>
<p>A four-record sequence missing any record is a <strong>SEV-1 integrity event</strong> per [[Incident-Response-Matrix]] Track A. Robert's continuous integrity sweep (per [[Audit-Trail-Spec]] § 8.2) detects missing records on the daily / weekly cadence; James + outside counsel + outside audit firm engaged on detection.</p>
<h3>Per-Subscriber Credential Isolation</h3>
<p>Empire MCP credentials are subscriber-specific. There is no shared Empire credential across subscribers — each subscriber has its own Empire account / API key / mTLS client certificate set, provisioned during onboarding (per [[Subscriber-Onboarding-Playbook]] § 2.2), stored in the subscriber's Vault namespace (per [[Container-Architecture]] § Per-Subscriber Resources), and rotated quarterly per [[Robert-SKILL]] § 3.3.</p>
<p>A cross-subscriber credential exposure is operationally a SEV-1 incident:</p>
<ul>
<li>Robert detects via continuous credential-hygiene scan;</li>
<li>All affected subscribers' Empire credentials rotated immediately;</li>
<li>James + outside counsel posture for any potential disclosure obligation under SEC Rel. 33-11216 cybersecurity disclosure;</li>
<li>HBR briefed; AC briefed (where exists);</li>
<li>Empire counterparty notified.</li>
</ul>
<h3>Governance Gate Coupling</h3>
<p>Every Empire MCP transmission carries a Gate-issued authorization handle. The handle is hash-bound to the request payload and the approver decision, expiry-bounded (typically execution_window + 24 hours), and revocable between approval and execution per [[Governance-Gate]] § 8.</p>
<p>Empire's MCP endpoint validates handle structure on receipt; transmissions without a valid handle are rejected at Empire's interface (Checkpoint 2 per [[Operational-Manual]] § 4.2 two-checkpoint architecture). This makes the Gate's authorization the <em>necessary substrate</em> for any registry mutation; bypass would require simultaneous compromise of the Gate, the audit trail, AND the Empire counterparty validation — three independent layers.</p>
<h3>Failure Mode Taxonomy</h3>

Failure | Detection | Response
-- | -- | --
Empire returns acknowledgment timeout | Edith's transmission monitoring | Retry within Temporal workflow; SEV-2 if persistent; outside counsel notified if affecting time-bound corporate action
Empire returns execution failure | Record 3 captures error code | SEV-2; Edith retries with corrected instruction; Bill briefed if pattern emerges
Empire returns acknowledgment but no execution | Reconciliation step (Record 4) detects | SEV-2; investigation; Empire counterparty engaged
Edith transmits without authorization handle | Empire rejects at Checkpoint 2 | SEV-1 — the bench attempted unauthorized transmission; Robert + James + outside counsel; full forensic
Authorization handle expired between Gate and transmission | Empire rejects at Checkpoint 2 | Routine — re-staging with new Gate request
Authorization handle conditions not verified | Empire rejects at Checkpoint 2 | Routine — conditions surface to approver via request_more_info
Cross-subscriber credential exposure | Robert's credential-hygiene scan | SEV-1; full credential rotation; outside-counsel disclosure analysis
Audit-trail four-record sequence incomplete | Robert's continuous integrity sweep | SEV-1; halt Edith → Empire transmissions; investigate root cause; engage Empire counterparty
Hash-chain integrity break in Edith's chain | Robert's verification sweep | SEV-1 per [[Audit-Trail-Spec]] § 8.4; halt all Edith writes; full forensic; Caremark-defense impact assessment


<p>These integrations are in the platform-engineering roadmap. Each will require its own integration spec following this document's pattern, plus updates to [[Governance-Gate]] § 2.5 (new categories), [[Subscriber-Onboarding-Playbook]] (provisioning), [[Operational-Manual]] (cross-references), and the relevant agent's SKILL file (operational ownership).</p>
<hr>
<h2>Cross-References</h2>
<ul>
<li><strong>Edith's operational ownership of Empire MCP:</strong> [[Edith-SKILL]] § 7</li>
<li><strong>Audit-trail four-record sequence specification:</strong> [[Audit-Trail-Spec]] § 3.5</li>
<li><strong>Authorization-handle propagation:</strong> [[Governance-Gate]] § 8</li>
<li><strong>Per-subscriber credential isolation infrastructure:</strong> [[Container-Architecture]]</li>
<li><strong>Cybersecurity-incident response for credential exposure:</strong> [[Incident-Response-Matrix]] Track A</li>
<li><strong>CTO infrastructure ownership:</strong> [[Robert-SKILL]] § 3</li>
<li><strong>Onboarding provisioning of MCP credentials:</strong> [[Subscriber-Onboarding-Playbook]] § 2.2</li>
</ul></body></html>