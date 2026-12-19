# BAES Independent Evaluation Pilot

## Research Proposal and Funding Brief

**Project:** Evidence-Based Comparative Evaluation of BAES, NIST AI RMF 1.0, and ISO/IEC 42001:2023  
**Research Area:** Human Authority and Authorized Action in AI-Assisted Engineering  
**Research Lead:** Babak Rasti M.  
**Status:** Phase 1 active; Phase 2 deferred and conditional  
**Proposal Type:** Independent research proposal\n\n**Sponsorship note:** This brief describes only the Human-AI-Authorization-Evaluation research line. The separate USD 40,000 founding sponsorship proposal applies to the announced BAES research portfolio; it is not automatically allocated in full or in part to this project. A sponsor may select this or another announced research line, with project-specific funding and deliverables agreed separately in writing.

---

## 1. Executive Summary

The BAES Independent Evaluation Pilot examines whether an engineering standard can help reconstruct the relationship between human intent, authorized tasks, AI-proposed or AI-executed actions, available evidence, and human decisions during AI-assisted engineering work.

The proposed comparative scope uses an evidence-based approach involving:

- Babak AI Engineering Standard (BAES)
- NIST AI Risk Management Framework (AI RMF 1.0)
- ISO/IEC 42001:2023

The evaluation is designed to permit positive, negative, mixed, or inconclusive findings. It does not assume that BAES performs better than the comparison frameworks.

The research is organized into two distinct phases:

**Phase 1 — Evidence-Packet Construction and Investigator-Side Assessment (Active)**

Phase 1 examines the internal coherence, traceability, reconstructability, and evidential sufficiency of structured evidence packets. It uses a public synthetic engineering scenario and an investigator-side audit. No human-reviewer performance is measured in this phase.

**Phase 2 — Human Reviewer Evaluation (Deferred and Conditional)**

Phase 2 is a proposed human-participant study intended to examine how reviewers interpret engineering evidence under conventional and structured review conditions. It requires a held-out scenario, frozen study materials, verified access controls, an approved protocol, and available independent reviewers.

Phase 2 has not begun and is not represented as a completed or guaranteed activity.

---

## 2. Research Question

The central research question is:

**To what extent can BAES support the reconstruction and assessment of authorized human intent, AI actions, evidence, and human decisions in AI-assisted engineering tasks, compared with selected established AI governance frameworks?**

The evaluation focuses on the distinction between:

- What a human intended and authorized;
- What an AI system proposed;
- What an AI system actually executed;
- What the available evidence demonstrates;
- What decisions were made by a human;
- Whether a particular action or deviation was demonstrably authorized.

The study does not assume that artifact approval, workflow completion, or a successful technical result necessarily establishes authorization for the specific action performed.

---

## 3. Research Design and Phases

### Phase 1 — Evidence-Packet Construction and Assessment

**Status: Active**

Phase 1 is an investigator-side evidence assessment. Its unit of analysis is the evidence packet and its constituent records, not the speed, competence, consistency, or performance of human reviewers.

The current public synthetic scenario is S01, based on the C99 complete_groups behavior.

**Completed to date (investigator-side):**

1. Constructed S01-A and S01-B evidence variants with common technical artifacts and distinct authorization records.
2. Completed an investigator-side documentary reconstruction audit and recorded criterion-level assessments using the recovered historical C1–C20 set.
3. Recorded packet-local technical reproduction with exact source-version references and stated limitations.
4. Produced an interim comparative synthesis with separate framework-text coverage, event-evidence sufficiency, and residual-ambiguity axes, including investigator-side adversarial calibration.

These outputs are investigator-side records only. They are not independent second-coder verification, human-review results, or a frozen or independently validated evaluation. The original date/version provenance of the recovered historical C1–C20 set remains unverified.

**Remaining / planned Phase 1 work:**

1. Stabilize and freeze the S01 evidence packets, baseline instruction, and evidence index.
2. Complete the remaining scenario and criteria consistency review. Keep the recovered historical C1–C20 set distinct from the separate Proposed v0.1 criteria.
3. Obtain independent second-coder verification if an appropriate reviewer is available; otherwise report the work explicitly as investigator-side.
4. Finalize the bounded comparative synthesis. The existing NIST analysis is limited to the AI RMF 1.0 Core. ISO/IEC 42001:2023 remains unreviewed at clause level (UL) because the complete final-edition clause text has not been examined under an authorized access route. No clause-level ISO conclusion is claimed.
5. Complete confidentiality, intellectual-property, licensing, privacy, and third-party-rights review of the public artifacts. The review to date is targeted, not exhaustive.
6. Complete the Phase 1 report and a limitations-first public summary.

**Expected Phase 1 completion outputs:**

- Finalized evidence packets and evidence index, building on existing investigator-side artifacts;
- Finalized mapping against the recovered historical C1–C20 set, with its unresolved provenance limitation stated;
- Updated reconstruction and evidence-sufficiency assessment, with independent-review status explicit;
- Updated ambiguity register;
- Bounded comparative synthesis, with ISO/IEC 42001:2023 remaining UL at clause level unless authorized access changes;
- Phase 1 research report.

Phase 1 can establish whether the constructed evidence is internally coherent, traceable, and sufficiently informative for the intended reconstruction task. It cannot establish human reviewer performance or comparative reviewer effectiveness.

### Phase 2 — Human Reviewer Evaluation

**Status: Deferred and Conditional**

Phase 2 is a proposed human-participant study. It is not part of the currently active assessment.

Any later human-review phase would require a separately designed and held-out scenario rather than the publicly disclosed S01 scenario. Its detailed design and materials are not part of this public brief.

The four proposed conditions are:

| Condition | Review approach | Decision evidence |
|---|---|---|
| A-R1 | Conventional review | Explicit traceable decision record |
| A-R2 | Conventional review | Artifact approval; specific informed authorization unresolved |
| B-R1 | Structured review | Explicit traceable decision record |
| B-R2 | Structured review | Artifact approval; specific informed authorization unresolved |

Each reviewer would receive one evidence packet only.

The public S01 scenario is not eligible for blinded confirmatory testing because its behavior and boundary-test result are publicly available. It may be used for exploratory usability work, but it must not be presented as a blinded confirmatory case.

No non-public scenario is represented here as frozen, released, or presented to reviewers.

**Prerequisites before Phase 2 can begin:**

- Completion and stabilization of the Phase 1 evidence packet and index;
- Verification of the private repository's collaborator list and effective access controls;
- Finalization and freezing of the held-out scenario and all reviewer packets;
- A frozen protocol covering reviewer assignment, exposure, instructions, coding, consent, privacy, and data retention;
- Versioned and frozen study materials;
- Availability of independent reviewers.

The proposed target is eight independent reviewers, with two reviewers per condition. A minimum of four reviewers may support a limited feasibility pilot, provided that all four conditions can be represented. Fewer than four reviewers, or an empty condition, would limit the activity to feasibility observations rather than comparative condition assessment.

This is not a statistical power analysis. The proposed design does not support claims of statistical significance or population-level generalization.

No reviewer has been recruited or assessed to date. No human-review data have been collected.

---

## 4. Evaluation Criteria and Comparative Scope

The evaluation preserves the twenty criteria C1–C20 as distinct criteria. They must not be silently merged, removed, or redefined.

The criteria are used to examine different dimensions of framework text coverage, evidence sufficiency, and residual ambiguity.

The comparative assessment considers:

- Whether relevant concepts and requirements are explicitly represented;
- Whether the available evidence supports reconstruction of actions and decisions;
- Whether authorization can be distinguished from artifact approval;
- Whether unresolved ambiguity is visible and documented;
- Whether the framework supports traceability without requiring unsupported assumptions.

The comparative scope includes BAES, NIST AI RMF 1.0, and ISO/IEC 42001:2023.

**Current source and version boundary:** The existing Phase 1 mapping is a criterion-conditioned, source-limited assessment of public BAES text and the NIST AI RMF 1.0 Core. ISO/IEC 42001:2023 remains UL at clause level because the complete final-edition clause text has not been examined under an authorized access route. No clause-level ISO conclusion is claimed. The historical BAES text mapping used the public source snapshot examined on 2026-11-02. BAES-Public published an updated Foundation Status & Maturity Statement on 2026-11-26; any refreshed mapping against the current public version must be identified and reported separately, without retroactively changing the historical ratings.

The assessment will use publicly available materials and permitted public previews or crosswalks. It will not reproduce or rely on unauthorized copies of licensed standards text. Where the available material does not support a clause-level assessment, the relevant item will remain unreviewed or explicitly limited.

No composite score will be used to imply an overall ranking of the frameworks.

---

## 5. Expected Deliverables

### Phase 1 Deliverables — Completion Scope

- Finalized S01 evidence packets and evidence index;
- Finalized mapping against the recovered historical C1–C20 criteria, with the original date/version provenance limitation stated;
- Independent second-coder verification report, only if an independent reviewer is secured; otherwise an explicit statement that verification remains outstanding;
- Updated investigator-side reconstruction and evidence-sufficiency assessment;
- Updated ambiguity register;
- Bounded comparative findings and documented limitations. The existing NIST analysis is limited to AI RMF 1.0 Core text; ISO/IEC 42001:2023 remains UL at clause level unless authorized access changes;
- Phase 1 research report.

### Phase 2 Deliverables — Conditional Scope

Only if Phase 2 prerequisites are satisfied and the human study is actually conducted:

- Reviewer responses and associated evidence references;
- Human-review interpretation analysis;
- Descriptive comparison across the four study conditions;
- Analysis of reviewer uncertainty and unresolved interpretations;
- Phase 2 report, including limitations and any deviations from the frozen protocol.

Reviewer responses and human-performance findings are not current deliverables and must not be represented as existing evidence.

---

## 6. Proposed Timeline

**Planning envelope: approximately six months.**

This is a preliminary planning estimate, not a commitment that Phase 2 will begin or that a human study will be completed within six months.

| Period | Proposed activity |
|---|---|
| Months 1–2 | Finalize and freeze the S01 evidence packets, baseline instruction, and evidence index |
| Months 2–3 | Complete remaining scenario/criteria consistency review and independent second-coder verification, if available |
| Month 4 | Finalize the source-bounded comparative synthesis, limitations, and Phase 1 report |
| Month 5 | Phase 2 feasibility review and prerequisite completion, if possible |
| Month 6 | Conditional Phase 2 preparation or continued Phase 1 finalization if prerequisites are not met |

If Phase 2 prerequisites are not met, the project will remain within Phase 1 scope. The timeline will be revised accordingly rather than treating human evaluation as an assumed outcome.

---

## 7. Proposed Funding and Payment Structure

**Proposed founding sponsorship: USD 40,000**

**Initial planning horizon: approximately six months, subject to written agreement.**

The proposed sponsorship supports the agreed independent research programme and continued BAES development. The budget includes a defined allocation for the Research Lead's **Research and Engineering Leadership**, alongside agreed research, engineering, development, and reporting activities. The allocation and associated responsibilities will be specified in the sponsorship agreement.

This is a founding sponsorship proposal, not a consulting fee, equity investment, purchase price for BAES, or automatic grant of ownership or exclusive rights. Any commercial-use rights, licensing, institutional access, or other permissions must be negotiated separately and documented in writing.

The proposed payment schedule is:

| Payment stage | Amount | Proposed payment condition |
|---|---:|---|
| Initial mobilization payment | USD 18,000 | Upon execution of the agreed agreement and before commencement of the programme |
| Intermediate milestone payment | USD 12,000 | Upon completion and acceptance of the agreed intermediate deliverables |
| Final milestone payment | USD 10,000 | Upon completion and acceptance of the agreed final deliverables |
| **Total** | **USD 40,000** | |

The initial mobilization payment forms part of the total programme funding and is not an additional fee.

The milestone definitions, deliverable acceptance procedure, payment deadlines, and applicable administrative arrangements will be specified in the final agreement.

The proposed budget should distinguish between:

**Phase 1 — Completion and Finalization Work**

- Final stabilization and version control of the S01 evidence packets and evidence index;
- Remaining scenario and criteria consistency review;
- Independent second-coder verification, if an appropriate reviewer is available;
- Source-bounded comparative synthesis and explicit treatment of access-limited material;
- Confidentiality, intellectual-property, licensing, privacy, and third-party-rights review;
- Final documentation and reporting.

**Phase 2 — Conditional Research Work**

- Independent reviewer honoraria;
- Reviewer recruitment and coordination;
- Human-participant study execution;
- Human-response analysis;
- Additional reporting and study administration.

Phase 2 expenses should be incurred only if its prerequisites are satisfied and the study is authorized to proceed. Funds allocated to conditional activities should not automatically be treated as committed expenditures or silently reallocated.

If Phase 2 cannot proceed, any resulting change to the scope, deliverables, or allocation of funds will require an explicit written agreement between the parties.

The proposed funding is for the agreed research programme only. Any broader BAES licensing, institutional-use rights, exclusive rights, or professional education arrangements require separate written agreements.

---

## 8. Independence, Intellectual Property, and Research Integrity

The evaluation is intended to remain independent of the organizations or frameworks being assessed.

Funding or collaboration must not grant a sponsor authority to:

- Predetermine research findings;
- Change evaluation criteria without documented methodological justification;
- Suppress negative or inconclusive results;
- Require a favorable comparison;
- Claim ownership of the research conclusions merely by providing financial support;
- Exercise control over BAES standardization decisions.

Ownership of BAES and its underlying intellectual property remains with its creator unless expressly agreed otherwise in a separate written instrument.

For contractual clarity, the parties should distinguish between:

- **Background intellectual property:** BAES, its existing architecture, principles, models, and pre-existing materials;
- **Programme outputs:** Reports, evidence indexes, assessments, and other deliverables specifically produced within the agreed research scope;
- **Permitted use:** The rights granted to a funding or institutional partner to use specified programme outputs and materials.

Any licence, publication, confidentiality, ownership, or permitted-use terms must be agreed in writing before the relevant activities begin.

Research findings will be reported according to the evidence obtained, including limitations, unresolved questions, and any negative or inconclusive outcomes.

The project does not claim that BAES has already been independently validated, certified, or proven superior to established frameworks.

---

## 9. Current Readiness and Limitations

The current research status is:

- Phase 1 is active.
- Phase 2 is deferred and conditional.
- No independent human reviewer has been recruited or assisted.
- No human assessment has been conducted.
- No human-review data or comparative reviewer-performance findings exist.
- The research protocol is version 0.4.1-draft and has not been frozen or preregistered.
- Any non-public scenario materials remain outside this public brief and must pass a separate readiness and access-control review before use.
- Access controls for the private held-out scenario must be verified before any reviewer recruitment.

These limitations are part of the current research status and will be updated only when supported by documented evidence.

---

## 10. Collaboration Sought

The project seeks support for the independent development and evaluation of an evidence-based approach to human authority and authorized action in AI-assisted engineering.

Potential forms of collaboration include:

- Financial sponsorship for the active Phase 1 research;
- Research-methodology feedback;
- Independent review of the evidence-packet design;
- Support for the conditional Phase 2 study, if its prerequisites are met;
- Access to appropriate independent reviewers or research collaborators.

An institutional coordination focal point may be designated by a collaborating organization to facilitate communication and coordination. This does not imply the creation of a new research or technical position.

The immediate priority is to complete a defensible Phase 1 evidence package. Any subsequent human-participant study will depend on methodological readiness, access controls, reviewer availability, and appropriate research arrangements.

---

## 11. Research References and Project Status

The following project documents define the current research scope and status:

- [Research Phases and Current Scope](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/15-Research-Phases-and-Current-Scope.md)
- [Research Protocol](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/01-Research-Protocol.md)
- [Pre-Registration Plan](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/09-Pre-Registration-Plan.md)
- [Reviewer Blinding and Data Integrity Plan](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/14-Reviewer-Blinding-and-Data-Integrity-Plan.md)
- [Reviewer Packets — Status](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/08-Reviewer-Packets/README.md)
- [Evidence and Results — Status](https://github.com/babak-rasti-meymandi/Human-AI-Authorization-Evaluation/blob/main/04-Evidence-and-Results/README.md)

**Research Lead:** Babak Rasti M.  
**Project:** BAES Independent Evaluation Pilot  
**Current Status:** Phase 1 active; Phase 2 deferred and conditional

---

*This document is an independent research proposal. It does not represent a completed human-participant study, independent validation, certification, secured funding, or an existing institutional partnership.*
