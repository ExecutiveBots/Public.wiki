<html><head></head><body><h1>Container-Architecture</h1>
<p><strong>Per-Subscriber Container Deployment Topology</strong></p>
<p>Every Executive.Bots subscriber receives a dedicated container deployment with strict isolation from every other subscriber. This document specifies the per-subscriber resource topology, the cross-subscriber isolation guarantees, the lifecycle from provisioning through decommissioning, and the security posture.</p>
<p>The architecture is designed for the Caremark <em>Marchand</em> monitoring-system defense (per [[Defense-Posture]]). Cross-subscriber data exposure — even theoretical — would compromise the defense substrate. The architecture makes such exposure infeasible by construction, not merely by configuration.</p>
<hr>
<h2>Deployment Topology</h2>
<h3>Per-Subscriber Resources</h3>
<p>Each subscriber receives the following dedicated resources, provisioned during onboarding (per [[Subscriber-Onboarding-Playbook]] § 3):</p>

Resource | Purpose | Isolation mechanism
-- | -- | --
DigitalOcean droplet (or DOKS namespace) | Compute substrate for the eight-agent runtime, the Gate queue, the Temporal worker pool, and the audit-trail Layer A writer | Dedicated VM (droplet); or strict NetworkPolicy in DOKS preventing cross-namespace traffic
Vault namespace | Per-subscriber secrets: Empire MCP credentials, EDGAR CCC, audit-firm coordination tokens, Vault-issued service identities | Vault namespace boundary; no cross-namespace token issuance
Qdrant collection | Per-(subscriber, agent) embedding stores for memory and retrieval | Collection-name scoping enforced at the API layer; collection-level access tokens
PostgreSQL schema | Audit-trail Layer A; Gate queue state; Patricia's pre-clearance queue state; Lisa's calendar; per-agent operational state | Schema-level role-based access; no cross-schema queries
DigitalOcean Spaces buckets (× 2) | Audit-trail Layer B (warm storage; 90 days to 18 months); Audit-trail Layer C (cold WORM storage; 7+ years with object-lock compliance mode) | Per-bucket access policies; object-lock retention prevents modification or deletion within retention window
Temporal namespace | Workflow orchestration for periodic-report cycles, onboarding sequence, incident response | Namespace boundary enforced by Temporal cluster
Observability namespace | Langfuse traces; Helicone usage; Prometheus metrics; OpenTelemetry spans | Namespace separation; query-scope enforcement
Backup vault | Encrypted backups of Layer A PostgreSQL, Vault namespace state, configuration | Per-subscriber encryption key; cross-region replication for DR


<p>A full disaster-recovery specification is forthcoming as <code>Disaster-Recovery.md</code> (Tier 2 build queue).</p>
<hr>
<h2>Cross-References</h2>
<ul>
<li><strong>High-level architecture (Layer 1):</strong> [[Executivebots-Architecture]]</li>
<li><strong>Audit-trail technical spec:</strong> [[Audit-Trail-Spec]]</li>
<li><strong>CTO operational ownership:</strong> [[Robert-SKILL]]</li>
<li><strong>Onboarding sequence (Day 0 provisioning detail):</strong> [[Subscriber-Onboarding-Playbook]] § 3</li>
<li><strong>Cybersecurity incident response:</strong> [[Incident-Response-Matrix]] Track A</li>
<li><strong>MCP integration pattern:</strong> [[MCP-Integration-Spec]]</li>
<li><strong>Fork divergence from upstream:</strong> [[Paperclip-Fork]]</li>
</ul></body></html>