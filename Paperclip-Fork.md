<html><head></head><body><h1>Paperclip-Fork</h1>
<p><strong>Upstream Paperclip and the Executive.Bots Divergence</strong></p>
<p>Executive.Bots is built on a fork of the Paperclip platform. This document specifies what upstream Paperclip provides, what the Executive.Bots fork adds, modifies, or removes, and what upstream-compatibility commitments the fork maintains.</p>
<p>The fork is the engineering substrate; the constitutional and procedural documents (see [[Constitutional-Foundations]] and [[Operational-Playbooks]]) define what runs on it.</p>
<hr>
<h2>What Is Upstream Paperclip</h2>
<p>Paperclip is an open-source multi-agent platform for orchestrating LLM-grounded agents with persistent memory, workflow execution, and tool/MCP integration. Upstream Paperclip provides:</p>
<ul>
<li><strong>Agent runtime.</strong> LLM provider abstraction (Claude, GPT, etc.); per-agent prompt scaffolding; tool/function-call dispatch.</li>
<li><strong>Memory layer.</strong> Vector-store integration (typically Qdrant) for embedding-based retrieval; conversation-history persistence; cross-conversation memory.</li>
<li><strong>Workflow engine.</strong> Temporal-based orchestration of long-running, retry-safe agent workflows.</li>
<li><strong>MCP (Model Context Protocol) tooling.</strong> Standard interface for connecting agents to external systems (databases, APIs, file systems).</li>
<li><strong>Observability hooks.</strong> Tracing, metrics, logging integration points (Langfuse, Helicone, Prometheus, OpenTelemetry).</li>
<li><strong>Multi-agent coordination primitives.</strong> Inter-agent messaging; shared state; handoff patterns.</li>
</ul>
<p>Upstream Paperclip is general-purpose. It does not embed specific operational domains (no "this is for U.S. public-company issuers"), specific agent identities (no Bill / Tom / James / etc.), specific compliance frameworks (no Caremark / SOX / Reg FD discipline), or specific governance models (no Governance Gate; no SOUL/SKILL constitutional layer).</p>
<hr>
<h2>Why a Fork</h2>
<p>Three categorical reasons made forking necessary rather than building on top of upstream Paperclip:</p>
<h3>1. Per-Subscriber Isolation Was Insufficient Upstream</h3>
<p>Upstream Paperclip supports multi-tenancy at the application-tier level — typically through namespace separation in shared infrastructure. For U.S. public-company subscribers, this isolation level is <strong>operationally inadequate</strong>:</p>
<ul>
<li>Cross-subscriber data exposure (even theoretical) implicates Reg S-K Item 101 disclosure;</li>
<li>Caremark information-systems prong defense (per [[Defense-Posture]] § <em>Marchand</em>) requires demonstrable isolation;</li>
<li>17 C.F.R. § 240.17a-4(f) recordkeeping integrity requires WORM-enforced storage that upstream did not include.</li>
</ul>
<p>The fork moves isolation <strong>down the stack</strong> to per-subscriber dedicated DigitalOcean droplets (or DOKS namespaces with strict NetworkPolicy enforcement), per-subscriber Vault namespaces, per-subscriber Qdrant collections, per-subscriber PostgreSQL schemas, and per-subscriber Spaces buckets with object-lock compliance mode. See [[Container-Architecture]] for the topology.</p>
<h3>2. The Audit-Trail Layer Did Not Exist Upstream</h3>
<p>Upstream Paperclip provides observability hooks, not a <em>Marchand</em>-grade audit trail. The fork adds:</p>
<ul>
<li>Hash-chained per-(subscriber, agent) audit trails per [[Audit-Trail-Spec]] § 3;</li>
<li>Three-tier WORM topology (hot PostgreSQL / warm Spaces / cold Spaces with object-lock compliance mode) per [[Audit-Trail-Spec]] § 5;</li>
<li>Cross-record reference patterns including Edith's four-record sequence per [[Audit-Trail-Spec]] § 3.5;</li>
<li>Continuous integrity-verification sweep at five cadences (daily / weekly / monthly / quarterly / annual) per [[Audit-Trail-Spec]] § 8.2;</li>
<li>Retrieval API supporting § 220 demand response, Wells submissions, FRCP 37(e) litigation-hold operations per [[Audit-Trail-Spec]] § 7.</li>
</ul>
<p>This is not a feature; it is the substrate for the entire Caremark-defense posture.</p>
<h3>3. The Governance Gate Required New Architecture</h3>
<p>Upstream Paperclip allows agents to act autonomously within configured envelopes. For U.S. public-company subscribers, autonomous action on material matters is categorically unacceptable — every material action must pass through the Governance Gate per [[Governance-Gate]]. The fork adds:</p>
<ul>
<li>The 54-category action matrix with assigned authorization classes (PAWP / SA / DA / BR);</li>
<li>Five authorization roles (HBR, AC, DO, AA, BGR);</li>
<li>The queue mechanics with audit-trail capture at every state transition;</li>
<li>The cryptographic authorization-handle propagating through downstream systems;</li>
<li>The Break-Glass emergency procedures with mandatory post-invocation ratification.</li>
</ul>
<p>The Gate is the operational footprint of the Human Board of Record. Without it, Executive.Bots could not exist as a Caremark-compliant deployment.</p>
<hr>
<h2>Fork Divergence Map</h2>
<p>What changed relative to upstream Paperclip:</p>
<h3>Added (fork-specific)</h3>

Component | Description | Canonical reference
-- | -- | --
Per-subscriber container provisioning | Dedicated droplets / DOKS namespaces with strict isolation | [[Container-Architecture]] § Per-Subscriber Resources
Hash-chained audit trail | Per-(subscriber, agent) SHA-256 chain; three-tier WORM topology | [[Audit-Trail-Spec]]
Governance Gate | 54-category action matrix; 5 authorization roles; queue mechanics; authorization handle | [[Governance-Gate]]
SOUL/SKILL constitutional layer | Per-agent character / values + per-agent operational capabilities files | [[AI-Executives]]
Pluralist Western-canon ethics framework | Three-tradition framework with domain weighting and collision resolution | [[Ethics-Framework]]
Take Notice disclosure layer | Bench-wide AI-system disclosure; Reg S-K Item 101 / 1A integration | [[Take-Notice]]
Eight named agents | Bill, Tom, James, Patricia, Lisa, Mary, Robert, Edith with role differentiation | [[AI-Executives]]
Empire Stock Transfer MCP | Transfer-agent counterparty integration | [[MCP-Integration-Spec]]
Pre-clearance queue | Patricia-administered §16 / Rule 144 / Panuwat / Rule 10b5-1 queue | [[Pre-Clearance-Queue-Spec]]
Incident-response matrix | SEV-1 to SEV-5 classification across six tracks | [[Incident-Response-Matrix]]
Single-principal subscriber adaptations | Outside-counsel-as-recused-approver-substitute mechanics | [[Single-Principal-Subscriber-Appendix]]


<h3>Removed (fork-specific exclusions)</h3>
<p>The fork removes upstream features that conflict with operational requirements:</p>
<ul>
<li><strong>Direct external tool invocation without Gate authorization.</strong> Upstream allows agents to call external tools within configured envelopes; the fork requires every external transmission to carry a Gate-issued authorization handle.</li>
<li><strong>Cross-tenant analytics features.</strong> Upstream supports cross-namespace analytics by default; the fork strictly forbids this except for the platform-layer pattern detection scoped per [[Ethics-Foundations]] § 11.5.7 with explicit subscriber-boundary preservation.</li>
<li><strong>Soft-delete / overwrite primitives.</strong> Upstream allows deletion / mutation of memory entries; the fork's audit-trail layer is append-only with WORM enforcement, and even Layer A (hot) records are protected by hash-chain integrity verification.</li>
</ul>
<hr>
<h2>Upstream Compatibility Commitments</h2>
<p>The fork maintains the following upstream-compatibility commitments:</p>
<h3>What we keep compatible</h3>
<ul>
<li><strong>LLM provider abstraction.</strong> Compatible with upstream's provider interface; we contribute provider-related fixes and improvements upstream where they don't entangle fork-specific code.</li>
<li><strong>Temporal workflow patterns.</strong> Workflow definitions follow upstream conventions; integration changes are isolated to a fork-specific package.</li>
<li><strong>Qdrant memory schema.</strong> Embedding storage follows upstream patterns; per-subscriber collection isolation is added via collection-naming convention without schema modification.</li>
<li><strong>MCP protocol implementation.</strong> The MCP wire protocol matches upstream; fork-specific extensions (audit-trail-capture; authorization-handle propagation) are layered on top without breaking upstream interoperability.</li>
</ul>
<h3>What we don't keep compatible</h3>
<ul>
<li><strong>Authorization model.</strong> The Gate is fundamentally incompatible with upstream's per-tool authorization model. We do not attempt to upstream the Gate.</li>
<li><strong>Memory persistence model.</strong> Per-subscriber isolation is incompatible with upstream's namespace-based multi-tenancy. We do not upstream isolation changes.</li>
<li><strong>Audit-trail layer.</strong> WORM-enforced hash-chained records are incompatible with upstream's logging model. We do not upstream this.</li>
</ul>
<h3>Upstream contributions we make</h3>
<p>Where fork improvements are general-purpose and don't expose fork-specific architecture:</p>
<ul>
<li>LLM provider bug fixes;</li>
<li>Temporal workflow utility improvements;</li>
<li>Qdrant client robustness;</li>
<li>Observability instrumentation that benefits any deployment.</li>
</ul>
<p>We track upstream releases and merge non-conflicting changes typically within 30 days of upstream tag.</p>
<hr>
<h2>Repository Structure</h2>
<pre><code>Executive.Bots/                          (this repository — wiki)
├── docs/
│   ├── canonical/                       (the 25 canonical .md files)
│   │   ├── take-notice.md
│   │   ├── ethics-foundations.md
│   │   └── ... (23 more)
│   └── pdf/
│       └── Executive.Bots-Operational-Manual.docx

Executive.Bots-Platform/                 (separate repository — fork source)
├── upstream/                            (Paperclip upstream as submodule)
├── fork/
│   ├── isolation/                       (per-subscriber container provisioning)
│   ├── audit-trail/                     (hash-chained WORM)
│   ├── gate/                            (Governance Gate)
│   ├── soul-skill-loader/               (SOUL/SKILL file ingestion)
│   ├── ethics/                          (collision-resolution machinery)
│   ├── mcp/
│   │   └── empire/                      (Empire Stock Transfer integration)
│   └── agents/
│       ├── bill/
│       ├── tom/
│       ├── ... (six more agents)
└── deployments/
    ├── terraform/                       (per-subscriber infrastructure-as-code)
    └── helm/                            (DOKS namespace charts)

Executive.Bots-Subscriber-Configs/       (separate repository — per-subscriber configs)
├── subscriber-X/
│   ├── profile.yaml                     (Phase 0 dossier per onboarding playbook)
│   ├── gate-config.yaml                 (authorization roles; AA chains; BGR)
│   ├── pawp-parameters/                 (parameter docs for PAWP categories)
│   └── disclosure/                      (Take Notice variant; Item 101 / 1A language)
└── subscriber-Y/
    └── ...
</code></pre>
<p>The structure is illustrative — actual repository topology is implementation detail and may differ.</p>
<hr>
<h2>License Posture</h2>
<p>Upstream Paperclip license: <em>to be confirmed by repository maintainer.</em></p>
<p>Executive.Bots fork license: <em>to be specified by repository maintainer.</em> Recommended posture for the fork:</p>
<ul>
<li>Where upstream is permissively licensed (Apache 2.0 / MIT / BSD), the fork can adopt a compatible license. Apache 2.0 with attribution is conventional.</li>
<li>Where upstream is copyleft (GPL / AGPL), the fork inherits the obligations.</li>
<li>The constitutional and procedural documents (this wiki) may carry a separate license — Creative Commons Attribution 4.0 (CC BY 4.0) is conventional for documentation.</li>
</ul>
<p>Subscriber-specific configurations (the third repository above) are typically proprietary to each subscriber and not published.</p>
<hr>
<h2>Cross-References</h2>
<ul>
<li><strong>High-level architecture:</strong> [[Executivebots-Architecture]] (Layer 1 constitutional)</li>
<li><strong>Per-subscriber container topology:</strong> [[Container-Architecture]]</li>
<li><strong>MCP integration pattern:</strong> [[MCP-Integration-Spec]]</li>
<li><strong>Audit-trail technical specification:</strong> [[Audit-Trail-Spec]]</li>
<li><strong>CTO operational ownership:</strong> [[Robert-SKILL]] § 3</li>
<li><strong>Governance Gate (the autonomous-action constraint):</strong> [[Governance-Gate]]</li>
</ul></body></html>