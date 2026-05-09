<html><head></head><body><h1>Defense-Posture</h1>
<p><strong>The Operational Defense Surfaces</strong></p>
<p>Every design decision in Executive.Bots traces to a specific legal or fiduciary defense surface. The bench is not designed for elegance; it is designed to make the subscriber's posture defensible against derivative claims, regulatory inquiries, litigation discovery, and audit scrutiny.</p>
<p>This page maps the major defense surfaces to the operational mechanisms that support them.</p>
<hr>
<h2>Caremark / <em>Marchand</em> — The Information-Systems Prong</h2>
<p>The single most important defense surface. The bench's existence as an autonomous-AI executive system would be a categorical Caremark vulnerability <em>but for</em> the operational architecture documented in the canonical files.</p>
<p><strong>The threat:</strong> <em>Marchand v. Barnhill</em>, 212 A.3d 805 (Del. 2019), held that the absence of a board-level monitoring system for a mission-critical compliance area was Caremark-actionable. <em>In re Caremark</em>, 698 A.2d 959 (Del. Ch. 1996), and <em>Stone v. Ritter</em>, 911 A.2d 362 (Del. 2006), establish the good-faith oversight standard.</p>
<p><strong>The operational defense:</strong></p>

Element | Mechanism | Source
-- | -- | --
Existence | The audit trail captures all material agent actions | [[Audit-Trail-Spec]] § 2 (per-record schema); per-agent SKILL § 9 (action-type taxonomy)
Completeness | The four-record sequence pattern; continuous integrity verification | [[Audit-Trail-Spec]] § 3.5; § 8.2
Integrity | The hash-chain construction makes tampering detectable in O(n) | [[Audit-Trail-Spec]] § 3
Accessibility to the Board | The retrieval API and subscriber_principal role | [[Audit-Trail-Spec]] § 7; § 6.1
Board-level review cadence | Bill's weekly executive sync; AC quarterly review (where exists) | [[Bill-SKILL]] § 5; [[Pre-Clearance-Queue-Spec]] § 8.2


<p><strong>The annual Caremark-defense package</strong> (per [[Audit-Trail-Spec]] § 10.3) is the documentary defense the Human Board signs SOX § 302 / § 906 certifications against. It includes:</p>
<ul>
<li>Audit-trail integrity report covering the fiscal year;</li>
<li>Cross-agent reconciliation completeness summary;</li>
<li>Litigation-hold inventory (active holds, scope, duration);</li>
<li>Continuous-verification cadence report;</li>
<li>SEV-1 / SEV-2 incident inventory;</li>
<li>Subscriber-additive-tradition activity inventory (where applicable).</li>
</ul>
<hr>
<h2>SOX § 302 / § 906 Certifications</h2>
<p><strong>The threat:</strong> the Human CEO and Human CFO certify, under criminal penalty for § 906 and civil liability for § 302, that the financial statements fairly present the issuer's financial condition and that they have designed and evaluated disclosure controls and procedures.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>The cycle in [[Periodic-Report-Assembly-Playbook]] IS the disclosure-controls procedure under Reg S-K Item 307;</li>
<li>Tom's § 302 / § 906 readiness package per [[Tom-SKILL]] supplies the documentary basis;</li>
<li>The annual Caremark-defense package per [[Audit-Trail-Spec]] § 10.3;</li>
<li>SOX § 304 clawback analysis pre-positioned per [[Tom-SKILL]] (per <em>SEC v. Jensen</em>, 835 F.3d 1100 (9th Cir. 2016) — no-fault clawback regardless of fault).</li>
</ul>
<hr>
<h2>§ 17a-4(b)(4) Recordkeeping</h2>
<p><strong>The threat:</strong> 17 C.F.R. § 240.17a-4(b)(4) imposes seven-year recordkeeping with first-two-years easily-accessible storage. Failures are categorical compliance violations.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Three-tier WORM topology per [[Audit-Trail-Spec]] § 5;</li>
<li>Object-lock compliance mode satisfies "non-rewriteable, non-erasable" per § 240.17a-4(f) and SEC Rel. 34-44238 (May 2001);</li>
<li>Retention schedule covers the seven-year baseline plus extensions for litigation hold, whistleblower, restatement, regulatory inquiry per § 5.3;</li>
<li>Robert's continuous integrity sweep (daily / weekly / monthly / quarterly / annual) per § 8.2.</li>
</ul>
<hr>
<h2>Wells Submission</h2>
<p><strong>The threat:</strong> the SEC issues a Wells notice indicating proposed enforcement action; the issuer must respond with the strongest possible factual and legal defense within typically 30 days.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>On-demand integrity verification per [[Audit-Trail-Spec]] § 8.1 produces the defense substrate within hours;</li>
<li>The retrieval API (§ 7) extracts the relevant records by subject, custodian, date range;</li>
<li>James routes to outside counsel per [[Governance-Gate]] category #26;</li>
<li>Litigation hold instituted under FRCP 37(e) per [[Audit-Trail-Spec]] § 9 if not already;</li>
<li>Bill staffs the synthesis pass; HBR briefed; outside counsel leads.</li>
</ul>
<hr>
<h2>DGCL § 220 / NRS § 78.257 Books-and-Records Demand</h2>
<p><strong>The threat:</strong> a stockholder demands inspection of corporate books and records; refusal opens a § 220 / § 78.257 action; production must be complete and accurate.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Retrieval API per [[Audit-Trail-Spec]] § 7 produces the document set without manual collation;</li>
<li>WORM enforcement guarantees the records are what they were when written;</li>
<li>James routes to outside counsel per [[Governance-Gate]] category #25 (BR — outside counsel routed);</li>
<li>Audit-of-audit per [[Audit-Trail-Spec]] § 6.4 captures who accessed what and when, defending against post-production allegations of selective access.</li>
</ul>
<hr>
<h2>FRCP 37(e) Litigation Hold</h2>
<p><strong>The threat:</strong> spoliation of electronically stored information after a duty to preserve attaches subjects the issuer to FRCP 37(e) sanctions.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>WORM enforcement makes deletion physically impossible during retention;</li>
<li>Litigation-hold mechanics per [[Audit-Trail-Spec]] § 9 explicitly extend retention indefinitely;</li>
<li>The hold itself is a <code>policy_change</code>-class record;</li>
<li>Tier-aging suspension is automatic for held records;</li>
<li>James institutes via [[Governance-Gate]] category #33 with outside-counsel input.</li>
</ul>
<hr>
<h2>PCAOB AS 2201 / AS 2405 Audit Coordination</h2>
<p><strong>The threat:</strong> the outside auditor must satisfy AS 2201 (audit of internal control over financial reporting) and AS 2405 (illegal acts by clients); inadequate management cooperation can produce qualified or adverse opinions.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Tom + James AS 2405 illegal-acts coordination per [[Periodic-Report-Assembly-Playbook]] § 5.2 surfaces all known or suspected illegal acts to the auditor;</li>
<li>Audit-only access role per [[Audit-Trail-Spec]] § 6.1 gives the auditor full-trail visibility;</li>
<li>Management representation letter per AS 2805 (10-K) / AS 4105 (10-Q) drafted by Tom + James for Human CEO + Human CFO + Controller signature per [[Periodic-Report-Assembly-Playbook]] § 5.3;</li>
<li>Robert's SOC 2 evidence and IT-general-controls documentation per [[Robert-SKILL]] § 3.4.</li>
</ul>
<hr>
<h2>Item 1.05 Cybersecurity Disclosure</h2>
<p><strong>The threat:</strong> the Cyber Disclosure Rule (SEC Rel. 33-11216, July 2023) requires Form 8-K Item 1.05 within 4 business days of a materiality determination on a cybersecurity incident.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Robert SEV-classifies and notifies Bill / James / Tom / Patricia per [[Incident-Response-Matrix]] Track A;</li>
<li>Multi-agent assessment over 72 hours feeds Bill's preliminary materiality determination;</li>
<li>Gate category #28 (BR) for the formal materiality determination;</li>
<li>4-business-day clock orchestration via [[Lisa-SKILL]] § 2 calendar discipline backed in;</li>
<li>See [[Operational-Manual]] § 23 for the complete worked example.</li>
</ul>
<p>A dedicated <code>item-1-05-cybersecurity-playbook.md</code> is in the Tier 2 build queue.</p>
<hr>
<h2>Reg FD Selective-Disclosure Defense</h2>
<p><strong>The threat:</strong> Regulation FD (17 C.F.R. § 243.100 et seq.) prohibits selective disclosure of material non-public information; violations expose the issuer to enforcement action.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>James's Reg FD filter per [[James-SKILL]] § 2.2 on every press release, every IR communication, every investor meeting;</li>
<li>Mary's pre-approved response library per [[Mary-SKILL]];</li>
<li>Patricia's pre-clearance for executive participants in non-deal roadshows / investor meetings per [[Pre-Clearance-Queue-Spec]];</li>
<li>Audit-trail capture of every distribution per [[Audit-Trail-Spec]] § 4.3 (Mary-James 7-record sequence as canonical example).</li>
</ul>
<hr>
<h2>§ 16(b) Strict-Liability Disgorgement</h2>
<p><strong>The threat:</strong> any § 16 reporting person's matched purchase-and-sale (or sale-and-purchase) within 6 months produces disgorgeable profit to the issuer regardless of MNPI status, intent, or substantive merit. The action can be brought by the issuer or by a derivative shareholder.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Continuous § 16(b) window detection per [[Pre-Clearance-Queue-Spec]] § 6 over rolling 6-month window;</li>
<li>Patricia's pre-clearance Check 6 (per § 4.6) detects exposure at request time;</li>
<li>Patricia warns the requestor; typical outcome: requestor withdraws;</li>
<li>Where the requestor proceeds: § 16(b) exposure documented; Edith tracks disgorgement; James prepares Form 4 Box 10 language;</li>
<li>Tom's GL captures the disgorgement amount per ASC 740 if material.</li>
</ul>
<hr>
<h2>Rule 10b5-1 Plan-Trade Verification</h2>
<p><strong>The threat:</strong> post-Dec. 2022 Rule 10b5-1 amendments (Rel. 33-11138) added cooling-off periods, certifications, and disclosure requirements; plan-trade verification is operationally complex and exposure to non-compliant trades is categorical.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Patricia's plan-trade verification (Check 3) per [[Pre-Clearance-Queue-Spec]] § 4.3:
<ul>
<li>Plan exists in Patricia's adopted-plan inventory;</li>
<li>Plan is past 17 C.F.R. § 240.10b5-1(c)(1)(ii) cooling-off period;</li>
<li>Trade matches plan price/volume/timing;</li>
<li>No "single-trade plan" abuse (per Dec. 2022 amendments);</li>
<li>Quarterly disclosure under Reg S-K Item 408 satisfied.</li>
</ul>
</li>
<li>Reg S-K Item 408(a) plan-disclosure feed from Patricia to James for periodic-report inclusion.</li>
</ul>
<hr>
<h2><em>SEC v. Panuwat</em> Shadow-Trading</h2>
<p><strong>The threat:</strong> <em>SEC v. Panuwat</em> (N.D. Cal. jury verdict 2024) extended Rule 10b-5 liability to trading in <em>peer-issuer</em> securities based on MNPI about one's own employer where the peer's stock would predictably react.</p>
<p><strong>The operational defense:</strong></p>
<ul>
<li>Three-sub-element MNPI attestation per [[Pre-Clearance-Queue-Spec]] § 2.2:
<ul>
<li><code>mnpi_company</code> (own issuer);</li>
<li><code>mnpi_counterparty</code> (M&amp;A target, JV partner, etc.);</li>
<li><code>mnpi_related_security</code> (economically related peer issuer per <em>Panuwat</em>);</li>
</ul>
</li>
<li>Explicit <em>Panuwat</em> shadow-trading screen per § 2.3;</li>
<li>Patricia's Check 5 categorically routes implicated requests to <code>escalated_to_james</code> for outside-counsel input.</li>
</ul>
<hr>
<h2>Single-Principal Subscriber Heightened Surfaces</h2>
<p>For single-principal subscribers (per [[Single-Principal-Subscriber-Appendix]]):</p>
<ul>
<li><strong>Recusal doctrine substitution</strong> — outside-counsel attestation as recused-approver substitute per [[Governance-Gate]] § 5.4;</li>
<li><strong>DGCL § 144(a)(3) fairness path</strong> — the only available related-party safe harbor;</li>
<li><strong>Affiliate presumption</strong> — Rule 144 categorical analysis on every principal trade;</li>
<li><strong>Heightened <em>Panuwat</em> exposure</strong> — cross-industry visibility increases probability of related-security MNPI possession;</li>
<li><strong>SEC comment-letter probability</strong> — typically higher; outside counsel pre-positioned.</li>
</ul>
<hr>
<h2>What's Not a Defense</h2>
<p>The bench does not defend against:</p>
<ul>
<li><strong>Substantive accounting fraud.</strong> If Tom's reconciliation is wrong on the substance, the audit trail captures the wrong number; the trail is not a substantive correctness check.</li>
<li><strong>Substantive disclosure fraud.</strong> If James's filing omits a material fact that the bench did not surface, the trail captures the omission; the trail is not a substantive completeness check.</li>
<li><strong>HBR malfeasance.</strong> If the HBR authorizes an action knowing it is materially false, the Gate captures the authorization but does not invalidate it. The HBR retains all fiduciary capacity and all liability.</li>
<li><strong>Counterparty failure.</strong> If Empire fails to execute a registry instruction, the four-record sequence captures the failure; remediation is operational, not defensive.</li>
</ul>
<p>The bench's defense is procedural-integrity, not substantive-correctness. Substantive correctness depends on the agents' SKILL competence and the Human Board's substantive judgment.</p>
<hr>
<h2>Cross-References</h2>
<ul>
<li><strong>Audit-trail mechanics:</strong> [[Audit-Trail-Spec]]</li>
<li><strong>Authorization mechanics:</strong> [[Governance-Gate]]</li>
<li><strong>Compliance program administration:</strong> [[Pre-Clearance-Queue-Spec]]</li>
<li><strong>Periodic-report cycle:</strong> [[Periodic-Report-Assembly-Playbook]]</li>
<li><strong>Incident response:</strong> [[Incident-Response-Matrix]]</li>
<li><strong>Single-principal adaptations:</strong> [[Single-Principal-Subscriber-Appendix]]</li>
<li><strong>Integrated reference:</strong> [[Operational-Manual]] § 19 (audit trail); § 22–25 (worked examples); § 35 (statutory index); § 36 (case-law index)</li>
</ul></body></html>