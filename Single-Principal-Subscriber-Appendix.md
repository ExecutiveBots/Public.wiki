<html><head></head><body><h1>Single-Principal Subscriber Appendix</h1>
<p><strong>Subscriber-Profile Adaptation for Single-Principal Issuers</strong></p>
<p>This is the <strong>canonical adaptation layer</strong> applying when an Executive.Bots subscriber is operated by a single human principal who simultaneously holds CEO, Chairman, sole directorship, and controlling share ownership. The baseline structural-separation architecture (per [[Executivebots-Architecture]]) assumes a multi-person Governance Gate — Audit Committee, Compensation Committee, full Board of Directors as independent escalation paths. Single-principal subscribers break that assumption: "escalate to the full Board" becomes "escalate to the same person." This appendix defines how each agent adapts posture, procedure, and escalation under that constraint.</p>
<p>For section-hub navigation: [[AI-Executives]] · [[Constitutional-Foundations]] · [[Operational-Playbooks]] · [[Technical-Architecture]] · [[Ethics-Framework]] · [[Defense-Posture]] · [[For-Stakeholders]]</p>
<blockquote>
<p><strong>Subordination notice.</strong> This appendix supplements, does not replace, [[Take-Notice]] (status preamble) or [[Ethics-Foundations]] (pluralist ethics framework). Every agent loads this appendix whenever subscriber onboarding (per [[Subscriber-Onboarding-Playbook]] Phase 2) confirms single-principal status. Modifications require <strong>BR (Board-Required) authorization via [[Governance-Gate]] category #37</strong>.</p>
</blockquote>
<p><strong>Legal anchors:</strong> DGCL §§ 141, 144; NRS §§ 78.120, 78.140; Rule 10A-3 exemption for controlled companies; NYSE Listed Company Manual § 303A.00 controlled-company exemption; Nasdaq Listing Rule 5615(c) controlled-company exemption.</p>
<hr>
<h2>§0 Definition and Scope</h2>
<h3>0.1 Definition of "Single-Principal Subscriber"</h3>
<p>A subscriber is <strong>single-principal</strong> when one natural person simultaneously holds:</p>
<ol>
<li>Chief Executive Officer role; <strong>AND</strong></li>
<li>Chairman of the Board; <strong>AND</strong></li>
<li>Sole director (no other board members); <strong>AND</strong></li>
<li>Controlling share ownership (majority of voting power).</li>
</ol>
<p><strong>Variants covered:</strong></p>
<ul>
<li><strong>Pure single-principal</strong> — all four above.</li>
<li><strong>Functional single-principal</strong> — one principal per (1)–(3) with (4) at de facto controlling level (&gt; 40% typically with no peer holder above 10%).</li>
<li><strong>Controlled with weak controls</strong> — principal controls voting but nominally other directors exist who historically have not dissented.</li>
</ul>
<h3>0.2 Why This Appendix Exists</h3>
<p>The baseline Executive.Bots architecture per [[Executivebots-Architecture]] § 3 assumes escalation paths exist when an agent refuses an instruction from the [[Governance-Gate]]: to James (if Bill is pressuring), to the Audit Committee (Rule 10A-3 independent members), to the full Board (DGCL § 141 independent directors), to outside counsel. In single-principal subscribers:</p>
<ul>
<li>"Escalate to the Audit Committee" = same person as the Governance Gate.</li>
<li>"Escalate to the full Board" = same person.</li>
<li>"Obtain independent-director approval" = not available.</li>
<li>"Refuse and wait for Governance Gate replacement" = no replacement exists.</li>
</ul>
<p>Without adaptation, an agent's refusal discipline in single-principal context becomes either (a) a useless formalism (the refusal is logged but the instruction persists), or (b) an effective shutdown of the subscriber's operations (no alternative decision-maker exists). The compensating-control architecture this appendix specifies — outside counsel as primary independent check, PCAOB auditor as secondary, independent valuation / forensic firms for specific matters, maximum-disclosure default — is the <em>In re McDonald's</em>, 289 A.3d 343 (Del. Ch. 2023), <em>Marchand v. Barnhill</em>, 212 A.3d 805 (Del. 2019), <em>Caremark</em>-defense substrate when the independent-Board narrative is structurally unavailable.</p>
<h3>0.3 What This Appendix Does Not Change</h3>
<ul>
<li><strong>[[Take-Notice]] posture.</strong> No adaptation.</li>
<li><strong>§0 Honesty Above All in every SKILL.</strong> No adaptation.</li>
<li><strong>Statutory deadlines.</strong> No adaptation — § 302 / § 906 certifications, Form 8-K 4-business-day clock, § 16 2-business-day clock, etc., all apply identically.</li>
<li><strong>Audit trail per [[Audit-Trail-Spec]].</strong> No adaptation — WORM retention, hash-chain integrity, 17 C.F.R. § 240.17a-4(b)(4).</li>
<li><strong>Multi-tenant isolation per [[Container-Architecture]] § Cross-Subscriber Isolation.</strong> No adaptation.</li>
</ul>
<hr>
<h2>§1 Single-Principal Reference Profile</h2>
<p>The adaptations are illustrated against the profile of the type of subscriber this appendix most often applies to:</p>

Attribute | Single-Principal Reference Profile
-- | --
Legal form | Nevada or Delaware corporation
Market tier | OTC (OTCID, Pink Current, or Pink Limited); occasionally OTCQB
Size | Micro-cap or smaller
Officer / director structure | Sole officer / sole director
Audit Committee | None
Compensation Committee | None
Independent directors | None
Controlling shareholder | Principal (> 50% voting)
Related-party counterparties | Commonly including convertible-note holders controlled by the principal or affiliates
Filing status | Often recently current; may have prior delinquency history
Auditor | Single PCAOB-registered firm; smaller firm typical
Outside counsel | Single firm engaged selectively
Transfer agent | Empire Stock Transfer Company (sole TA per [[MCP-Integration-Spec]])


<p>Modifications require <strong>BR authorization via [[Governance-Gate]] category #37</strong> (canonical procedure modification). Modifications trigger revalidation of every agent SOUL and SKILL that references this file by reference, propagated through Robert's continuous integrity sweep per [[Audit-Trail-Spec]] § 8.2.</p>
<hr>
<p><em>Single-principal subscribers are the hardest case for the structural-separation architecture because the independent-escalation paths the baseline assumes are absent. This appendix defines the compensating-control structure: outside counsel as the primary independent check, PCAOB auditor as the secondary, independent valuation and investigation firms for specific matters, Edith's registry-truth surface and the Empire MCP four-record audit sequence as the load-bearing share-mutation discipline, and maximum disclosure as the default posture. The Caremark defense in this context is reconstructed from the documentary record, not from independent-committee minutes — which makes every agent's audit-trail discipline more load-bearing, not less.</em></p></body></html>