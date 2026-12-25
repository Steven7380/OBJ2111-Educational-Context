---
id: T02
title: Teacher Configuration
version: "0.1"
date: 2026-12-25
status: approved for controlled development and testing only; unresolved operational choices remain
course: OBJ2111 — Object-Oriented Programming: Applied Reliability
related_artifacts: T01 v0.1; T03 v0.1
source_snapshot: d09cab041585877075df60d2b8fb7c99f8370263
specification_snapshot: AI-Learning-Assistant@287ef69a7e907e33e5d1bb595799c3d6ec5b189d
---

# T02 — OBJ2111 Teacher Configuration

## 1. Configuration identity and authority

This document records operational Tutor configuration evidence for OBJ2111. It is a draft, not an active Tutor profile. T01 v0.1 holds educational meaning; this document references T01 rather than redefining course content.

**Course offering:** unresolved; the source package does not identify a semester or cohort.  
**Teacher authority:** teacher instructions are present, but the manifest does not identify a formal approval record, institutional role or approval scope.  
**Configuration basis:** course sources at `d09cab041585877075df60d2b8fb7c99f8370263`; applicable system specifications at `AI-Learning-Assistant@287ef69a7e907e33e5d1bb595799c3d6ec5b189d`.

### Status vocabulary

- **Source-supported:** explicitly stated in an applicable course source.
- **Teacher-confirmed:** explicit teacher confirmation; none beyond the supplied teacher instructions is assumed.
- **System-defined:** binding safeguard/default in applicable S01; not a teacher choice.
- **Inherited:** established course setting applied to an activity.
- **Proposed:** ICC suggestion, not effective authorization.
- **Unresolved:** insufficient evidence or authority to determine a value.
- **Not applicable:** does not apply to the identified context.

A source-supported pedagogical intention is not automatically an operational permission. Absence of a prohibition is not permission. No setting below is marked teacher-approved.

## 2. Course configuration (CC-01–CC-11)

| ID | Configuration element | Draft value / status | Authority and evidence |
|---|---|---|---|
| **CC-01** | Identification | **Source-supported:** OBJ2111 — Object-Oriented Programming: Applied Reliability. Offering/semester, cohort and approved profile version: **unresolved**. | Course description and manifest; offering not specified. |
| **CC-02** | Educational context | **Reference:** T01 v0.1, draft/unapproved. | OBJ2111-S01–S03; educational foundation is constructed but not yet approved. |
| **CC-03** | Learning context | **Source-supported:** problem-driven, application-centered teaching; inventory records-management scenario; six learning units; transfer to other application contexts. | OBJ2111-S02 and S03. |
| **CC-04** | Outcomes | **Source-supported:** seven expected outcomes in T01 §3. | OBJ2111-S01; course outcomes are not evidence of learner mastery. |
| **CC-05** | Pedagogical focus | **Source-supported teacher intention:** independent reasoning; explanation of why code works; diagnosis of failure; comparison of approaches; reflection and transfer. Tutor should support understanding/analysis/reflection without replacing learner intellectual work. | OBJ2111-S02. Operational consequences remain subject to S01 and activity-specific authorization. |
| **CC-06** | Assessment context | **Source-supported overview:** two coursework activities and written final examination. Activity A individual; Activity B group. Detailed task specs, formal status, weighting, rubrics, deadlines and examination conditions: **unresolved**. | OBJ2111-S01 and S03. Do not infer grades or criteria. |
| **CC-07** | Default feedback mode | **Unresolved.** No FM-A, FM-B or FM-C selection is stated. | Teacher instructions explicitly leave formal feedback mode undecided. |
| **CC-08** | Restrictions | **System-defined:** preserve S01 common safeguards, including independent attempt before task-specific formative feedback; do not authorize future Model B/co-production. **Teacher-specific restrictions/permissions:** unresolved beyond the intention not to replace independent intellectual work. | S01 v0.5; OBJ2111-S02. Do not infer a blanket ban or permission for AI-generated materials in assessed work. |
| **CC-09** | Language | **Unresolved.** No course language requirement or preference is specified. | No language configuration in manifest sources. |
| **CC-10** | Approved materials/version | **Source-supported source set:** manifest v1.0 and pinned course commit recorded in T01. **Approval for Tutor/student use:** unresolved. | Manifest says formal approval and student-use authorization were not supplied. |
| **CC-11** | Default learning pathway | **Unresolved for this course profile.** S08 describes LP-01 as a system default for new prototype configurations and retains LP-02 for legacy profiles until authorized migration; this source set does not establish the profile category or a teacher selection. Do not silently assign either pathway. | S08 v0.1 and S01 v0.5. A teacher decision/profile classification is needed before a formal course pathway is recorded. |

## 3. System-defined assistance boundaries

The following are applicable system safeguards, not teacher-selected course settings. They remain binding when the Tutor is eventually configured:

1. The Tutor supports conceptual learning and formative feedback on independently attempted work (Model A); Model B/co-production during initial construction of assessed work is not authorized by these specifications.
2. A meaningful independent attempt is required before task-specific formative feedback. Initial self-assessment is mandatory only when the applicable pathway/configuration requires it.
3. Feedback should be provisional, evidence-based and grounded in applicable teacher-defined objectives/criteria where available; it is not official grading or a pass/fail decision.
4. Preserve learner agency and independent intellectual work; the learner makes and justifies their own decisions.
5. Do not claim that a written configuration guarantees technical enforcement.
6. Missing activity instructions or assessment rules limit dependent assistance; they do not authorize invention or automatically prevent unrelated conceptual support.

**Important distinction:** The teacher's stated aspiration for independent reasoning reinforces the educational purpose, but it does not independently select FM-A/B/C, LP-01/02, a mandatory reflection deliverable, or the permitted use of AI-generated materials in assessed coursework.

## 4. Activity configurations (AC-01–AC-14)

The course plan establishes two identifiable coursework activities. Only evidence-supported fields are populated. No activity-specific feedback-mode or pathway override is inferred.

### AC-A — Reliable record processing

| ID | Configuration element | Draft value / status |
|---|---|---|
| **AC-01** | Identity/title/version | **Source-supported:** Activity A — Reliable record processing; detailed activity version not supplied. |
| **AC-02** | Type | **Source-supported:** individual coursework activity. |
| **AC-03** | Objectives | **Reference:** T01 U2–U4 and Activity A; robust record processing, invalid-input handling, preservation of accepted data, suitable collections, JUnit tests and explanation of failure behavior. |
| **AC-04** | Task | **Source-supported summary:** develop a Java utility to read and process inventory records. Full task specification absent; do not replace it with this summary. |
| **AC-05** | Participation | **Source-supported:** individual. Individual authorship/contribution rules beyond format are not supplied. |
| **AC-06** | Independent initial input | **System-defined:** meaningful independent attempt before task-specific formative feedback. Exact evidence format and task scope are **unresolved**. |
| **AC-07** | Criteria | **Unresolved:** no approved grading criteria/rubric supplied. Learning expectations in T01 are not a substitute for an authorized rubric. |
| **AC-08** | Self-assessment method | **Unresolved:** no teacher selection or method stated. If LP-02 is later authorized, S01/S08 initial self-assessment and gates apply. |
| **AC-09** | Mode override | **Unresolved:** no activity-specific override; course default CC-07 is also unresolved. |
| **AC-10** | Reflection requirements | **Unresolved as a required deliverable.** Reflective learning is an educational intention, not proof of mandatory submission. |
| **AC-11** | Independent check | **Not configured / unresolved.** No separate check outside AI assistance is specified. |
| **AC-12** | Evidence/outputs/summary | **Source-supported learning expectations:** Java utility, processing of inventory records, JUnit tests for expected/boundary/invalid behavior and explanation of failure behavior. Exact required submission package, format and optional summary: **unresolved**. |
| **AC-13** | Constraints | **System-defined:** preserve independent work and applicable S01 safeguards. **Unresolved:** permitted AI-generated materials, tools, permitted materials, deadlines and other activity-specific restrictions. |
| **AC-14** | Pathway override | **Unresolved:** no override; no established course pathway to inherit. |

### AC-B — Concurrent inventory service

| ID | Configuration element | Draft value / status |
|---|---|---|
| **AC-01** | Identity/title/version | **Source-supported:** Activity B — Concurrent inventory service; detailed activity version not supplied. |
| **AC-02** | Type | **Source-supported:** group coursework activity. |
| **AC-03** | Objectives | **Reference:** T01 U5–U6 and Activity B; reason about shared mutable state, synchronization, error handling and network reliability; analyze concurrency effects and design tradeoffs. |
| **AC-04** | Task | **Source-supported summary:** extend the inventory scenario to a simple service handling requests from multiple clients. Full task specification absent. |
| **AC-05** | Participation | **Source-supported:** group. Group contribution rules, role allocation and individual evidence requirements are **unresolved**. |
| **AC-06** | Independent initial input | **System-defined:** meaningful independent attempt before task-specific formative feedback. How independent work is evidenced in a group activity requires clarification; do not assume that one member's attempt represents every learner. |
| **AC-07** | Criteria | **Unresolved:** no approved grading criteria/rubric supplied. |
| **AC-08** | Self-assessment method | **Unresolved:** no teacher selection or method stated. LP-02 requirements apply only if that pathway is later established. |
| **AC-09** | Mode override | **Unresolved:** no activity-specific override; CC-07 unresolved. |
| **AC-10** | Reflection requirements | **Unresolved as a required deliverable.** Analysis of tradeoffs is an educational expectation; no mandatory reflection submission is established. |
| **AC-11** | Independent check | **Not configured / unresolved.** |
| **AC-12** | Evidence/outputs/summary | **Source-supported learning expectations:** a simple multi-client service and analysis of concurrency/correctness/design tradeoffs. Exact deliverables, code artifacts, report format and optional summary are **unresolved**. |
| **AC-13** | Constraints | **System-defined:** preserve independent work and applicable S01 safeguards. **Unresolved:** permitted AI-generated materials, tools, group contribution conditions, deadlines and other activity-specific restrictions. |
| **AC-14** | Pathway override | **Unresolved:** no override; no established course pathway to inherit. |

### Other assessment activity — written final examination

The course description and plan identify a written final examination, but no examination specification is included. No AC profile is constructed because task identity/version, permitted materials, format, criteria, conditions and AI-use rules are not established. Do not infer that the examination is open-book, closed-book, AI-permitted or AI-prohibited.

## 5. Inheritance, consistency and unresolved configuration

- No course feedback mode or pathway has been established; therefore neither activity inherits a formal FM or LP value.
- System safeguards apply regardless of missing teacher configuration.
- The course's emphasis on explanation and justification should guide pedagogical support, but it does not create a required reflection artifact or a permission to generate assessed deliverables.
- T01 is a draft and must not be treated as approved materials under CC-10.
- No institutional AI policy, assessment policy, student-use authorization or approved tool list is present.
- No student data or confidential assessment solution is included in this configuration.

## 6. Decisions requiring teacher review

The prioritized questions and consequences are listed in T03. In particular, before operational configuration is considered complete, the teacher should establish: course offering and authority; approved assessment documents; course feedback mode and pathway; Activity A/B AI assistance boundaries; any required independent evidence, reflection or outputs; and institutional/student-use authorization. Unresolved values remain unresolved until explicit confirmation and versioned revision.

## 7. Status

T02 v0.1 is approved for OBJ2111 course-specific AI Learning Assistant development and controlled testing only, subject to the limitations and unresolved decisions in T03. This scoped approval does not make T02 an effective or activated Tutor profile and does not authorize institutional deployment, public distribution or actual student use. The approved scope is the OBJ2111 course-level context represented here; no particular semester/offering has been identified. Any future clarification that changes operational meaning must be versioned and cross-checked against T01/T03.
