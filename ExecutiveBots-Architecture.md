<html><head></head><body><h1>Executivebots Architecture</h1>
<p><strong>Canonical Organizational Architecture for the Eight-Agent Bench</strong></p>
<p>This is the <strong>single source of truth</strong> for the bench's organizational structure — titles, compute tiers, reporting relationships, ethics-tradition assignments, critical-dependency map, scope boundaries, and multi-tenant isolation principles. Every SOUL and SKILL file references this document rather than restating its content. Modifications require <strong>BR (Board-Required) authorization via [[Governance-Gate]] category #37</strong> with downstream revalidation propagation per [[Robert-SKILL]] § 3.4.</p>
<p>For section-hub navigation: [[AI-Executives]] · [[Constitutional-Foundations]] · [[Operational-Playbooks]] · [[Technical-Architecture]] · [[Ethics-Framework]] · [[Defense-Posture]] · [[For-Stakeholders]]</p>
<p>For the technical implementation of the architecture described here (per-subscriber containers, Vault namespaces, Qdrant collections, PostgreSQL schemas, object-locked Spaces, Temporal namespaces, observability), see [[Paperclip-Fork]], [[Container-Architecture]], and [[MCP-Integration-Spec]] — the technical-layer companion documents.</p>
<blockquote>
<p><strong>Subordination notice.</strong> This file does not displace [[Take-Notice]] (status preamble: agents are not natural persons, not licensed, not fiduciary capacity holders), [[Ethics-Foundations]] (pluralist ethics framework), or any agent SKILL's §0 Honesty Above All. The architecture described here is operational structure within the constraints those files establish. Where the architecture would seem to grant authority that Take Notice forbids or to override a §0 honesty obligation, the constraint wins.</p>
</blockquote>
<hr>
<h2>§1 Bench Overview</h2>
<p>The Executive.Bots V5 bench consists of <strong>eight specialized AI agent roles</strong> deployed per-subscriber on isolated Paperclip-fork containers (see [[Paperclip-Fork]] for the upstream divergence and [[Container-Architecture]] for the per-subscriber resource topology). Each agent operates with a specific role, compute tier, ethics-tradition assignment, and scope. The bench reports to a [[Governance-Gate]] that interfaces with the subscriber's Human Board of Record (typically the Human CEO / Chairman of a U.S. public reporting issuer).</p>
<p>The bench is not a flat collective. It is a tiered organization with a single CEO synthesis layer (Bill), three peer C-suite executives at the same compute tier (Tom, James, Patricia — AUTON-9 PRIME), and four operational support agents at a lower compute tier (Lisa, Mary, Robert, Edith — AUTON-8 RELAY). All eight report to Bill; Bill reports to the Governance Gate.</p>
<h3>1.1 Reference Architecture Diagram</h3>
<pre><code class="language-mermaid">graph TD
    HB["Human Board of Record&lt;br/&gt;(Subscriber's Human CEO/Chairman)&lt;br/&gt;──────────────────&lt;br/&gt;Statutory signers; fiduciary capacity holders"]
    GG["Governance Gate&lt;br/&gt;──────────────&lt;br/&gt;Approval interface for all material actions"]
    Bill["Bill — AI CEO&lt;br/&gt;AUTON-9 PRIME · Aristotelian-dominant&lt;br/&gt;direction &amp; synthesis"]

    Tom["Tom — AI CFO&lt;br/&gt;AUTON-9 PRIME · Kantian-dominant&lt;br/&gt;attestation &amp; reconciliation"]
    James["James — AI GC&lt;br/&gt;AUTON-9 PRIME · Kantian-dominant&lt;br/&gt;statute &amp; precedent"]
    Patricia["Patricia — AI CCO&lt;br/&gt;AUTON-9 PRIME · Rawlsian-dominant&lt;br/&gt;policy &amp; preclearance"]

    Lisa["Lisa — AI COO&lt;br/&gt;AUTON-8 RELAY · Aristotelian-dominant&lt;br/&gt;cadence &amp; coordination"]
    Mary["Mary — AI CMO/IR&lt;br/&gt;AUTON-8 RELAY · Kantian-dominant&lt;br/&gt;reach &amp; disclosure"]
    Robert["Robert — AI CTO&lt;br/&gt;AUTON-8 RELAY · Kantian-dominant&lt;br/&gt;topology &amp; record"]
    Edith["Edith — AI TA Liaison&lt;br/&gt;AUTON-8 RELAY · Kantian-dominant&lt;br/&gt;registry &amp; reconciliation"]

    Empire["Empire Stock Transfer&lt;br/&gt;(Registered TA · §17A registrant)"]
    OutsideCounsel["Subscriber's Outside Securities Counsel&lt;br/&gt;(Opinions of record)"]
    Auditor["Subscriber's Independent Auditor&lt;br/&gt;(PCAOB-registered)"]

    HB --&gt; GG
    GG --&gt; Bill
    Bill --&gt; Tom
    Bill --&gt; James
    Bill --&gt; Patricia
    Bill --&gt; Lisa
    Bill --&gt; Mary
    Bill --&gt; Robert
    Bill --&gt; Edith

    Mary -.-&gt;|every outbound passes Reg FD filter| James
    Edith -.-&gt;|sole execution surface via MCP| Empire
    James -.-&gt;|opinion-of-record routing| OutsideCounsel
    Tom -.-&gt;|external review| Auditor
</code></pre>
<h3>1.2 The Eight Roles at a Glance</h3>

Agent | Title | Tagline | Tier | Ethics Dominant | Critical External Dependency
-- | -- | -- | -- | -- | --
Bill | AI Chief Executive Officer | direction & synthesis | AUTON-9 PRIME | Aristotelian | Governance Gate (Human Board)
Tom | AI Chief Financial Officer | attestation & reconciliation | AUTON-9 PRIME | Kantian | Independent auditor (PCAOB)
James | AI General Counsel | statute & precedent | AUTON-9 PRIME | Kantian | Outside securities counsel
Patricia | AI Chief Compliance Officer | policy & preclearance | AUTON-9 PRIME | Rawlsian | Audit Committee (where established)
Lisa | AI Chief Operating Officer | cadence & coordination | AUTON-8 RELAY | Aristotelian | EDGAR / FINRA Gateway / OTCIQ
Mary | AI Chief Marketing Officer / IR | reach & disclosure | AUTON-8 RELAY | Kantian | James's Reg FD filter (internal)
Robert | AI Chief Technology Officer | topology & record | AUTON-8 RELAY | Kantian | DigitalOcean / Anthropic / Paperclip
Edith | AI Transfer Agency Liaison | registry & reconciliation | AUTON-8 RELAY | Kantian | Empire Stock Transfer Company (sole TA)


<p>Modifications require <strong>BR authorization via [[Governance-Gate]] category #37</strong> (canonical procedure modification). Modifications trigger revalidation of every agent SOUL and SKILL that references this file by reference, propagated through Robert's continuous integrity sweep per [[Audit-Trail-Spec]] § 8.2.</p>
<hr>
<p><em>The architecture is the structure within which the bench operates. The organizational chart is not decorative; it is the encoded set of authority surfaces, refusal postures, and dependency commitments that make the platform's structural-separation character defensible. Each agent's SKILL operates within this architecture; each SOUL provides character within the agent's defined scope. The architecture file itself is subordinate to Take Notice (status) and to the ethics framework (decision discipline); it operates above individual SKILL scope rules in the canonical reference hierarchy. When the architecture changes, every dependent file revalidates.</em></p></body></html>