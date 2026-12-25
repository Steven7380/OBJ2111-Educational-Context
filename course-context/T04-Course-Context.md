---
id: T04
title: OBJ2111 Course Context
version: "1.0"
date: 2026-12-25
status: approved for controlled development and testing only
course: OBJ2111 — Object-Oriented Programming: Applied Reliability
offering: not specified; course-level applicability only
consolidated_from: T01 v0.2; T02 v0.1
approval_scope: OBJ2111 course-specific AI Learning Assistant development and controlled testing
approval_date: 2026-12-25
approval_limitations: subject to T03 v0.2; no institutional deployment, public distribution or actual student use
source_snapshot: d09cab041585877075df60d2b8fb7c99f8370263
approved_artifact_snapshot: ed2b5ecfd764b9240a044b81e13ad6d25db2c902
specification_snapshot: AI-Learning-Assistant@287ef69a7e907e33e5d1bb595799c3d6ec5b189d
validation_evidence: ../context-construction/T03-Context-Validation-Report.md
---

# T04 — OBJ2111 Course Context

## 0. Consolidation and approval wrapper

This T04 v1.0 is a preservation-first consolidation of the approved OBJ2111 educational context and teacher configuration. It carries forward the educational meaning, relationships, scope, operational settings, provenance and unresolved qualifications from **T01 v0.2** and **T02 v0.1**. The teacher's approval applies to OBJ2111 course-specific AI Learning Assistant development and controlled testing only, subject to T03 v0.2.

The teacher explicitly approved T01 v0.1 and T02 v0.1 for this scoped process, and expressly requested one editorial correction in T01 before consolidation. T01 was therefore versioned as v0.2, changing only the phrase “teacher-confirmed educational intention” to “teacher-stated educational intention”; educational content and all other established information were preserved. T02 remains v0.1. The approved artifact snapshot containing both versions is course repository commit `ed2b5ecfd764b9240a044b81e13ad6d25db2c902`.

**Authorization boundary:** T04 construction and controlled testing are authorized. Institutional deployment, public distribution, actual student use and Tutor activation are not authorized. This is not an institutional approval or assessment authorization. No Tutor has been bound or activated.

**Offering/applicability:** No semester or course instance was identified. This context is scoped to OBJ2111 at course level; do not infer a particular cohort or offering.

**Preservation method:** The approved T01 and T02 document bodies are included below without semantic rewriting. Their internal headings, educational details, configuration fields, qualifications and unresolved decisions are retained. T03 remains a separate validation and review artifact and is not substituted for either source document.

## Part I — Approved educational context (T01 v0.2)

# T01 — OBJ2111 Educational Context

## 1. Identity, purpose and educational orientation (CE-01, CE-06)

**Course:** OBJ2111 — Object-Oriented Programming: Applied Reliability  
**Offering:** Not identified in the source package. This context is course-level and must not be treated as verified for a particular semester or cohort until the offering is confirmed.

OBJ2111 develops practical competence in building and improving dependable Java applications. It builds on introductory Java and object-oriented programming. Its central concern is how software behaves when data, execution, files, concurrency or communication conditions are imperfect.

The course expects students to do more than produce working code. They should understand and explain program behavior, justify design choices, analyze failure scenarios, test assumptions and transfer techniques to unfamiliar applications. The educational emphasis is independent reasoning about reliability, correctness and design.

**Teacher-stated educational intention (source: OBJ2111-S02):** students should independently reason about Java programs; explain why implementations work; diagnose failures; compare approaches; and reuse learning when the problem or application changes. Teaching is problem-driven and application-centered. The AI Learning Assistant is intended to support understanding, analysis and reflection without replacing the intellectual work students are expected to undertake.

## 2. Learner background and scope (CE-01, CE-02)

The course assumes familiarity with basic Java classes, methods, loops, interfaces and collections. These are stated as expected background, not as independently verified formal enrollment prerequisites. Formal prerequisites belong to the applicable institutional course record, which is not included in the source set.

### Core scope

- Exception handling and resource management.
- Text and binary file input/output.
- Collections and stream processing.
- Robust data processing and basic JUnit testing.
- Concurrency, shared mutable state and synchronization.
- Fundamentals of TCP networking.

The topics are taught through practical application development, error analysis and testing.

### Boundaries

Detailed database frameworks, implementation of binary search trees, advanced testing frameworks, production-scale distributed systems and AI agent development are not core topics in the course description. Related knowledge may be introduced when it helps explain core material; omission from the core scope is not a prohibition on all discussion.

The course's reliability theme links input validity, state integrity, failure handling, testing, concurrency and network behavior. This is a synthesis of the supplied outcomes and plan, not an additional formally stated learning outcome.

## 3. Expected competence (CE-07)

By the end of the course, students are expected to be able to:

1. Explain exception handling and resource management and apply them to failures in Java applications.
2. Read, validate, process and write text and binary data while reasoning about file formats and error conditions.
3. Select and use appropriate Java collections and stream operations for practical processing tasks.
4. Design and interpret basic JUnit tests for expected, boundary and invalid behavior.
5. Explain concurrency risks involving shared mutable state and apply basic synchronization techniques.
6. Describe and implement simple TCP-based communication while accounting for network and application failures.
7. Analyze program behavior, justify design decisions, identify data-integrity risks and transfer techniques between applications.

These are intended outcomes, not evidence that any individual learner has achieved them. The sources do not provide an approved rubric, proficiency thresholds or a method for certifying mastery.

## 4. Learning progression (CE-03)

The course plan identifies six connected learning units. It describes conceptual progression; calendar dates and scheduled teaching weeks are maintained separately and are not available here.

| Unit | Focus | Educational knowledge and practices | Supported progression / connections |
|---|---|---|---|
| **U1 — Exception handling and resources** | Trace failure paths; distinguish validation errors from exceptional conditions; manage resources. | Understand program failure behavior, exception handling and resource lifecycle. Explain the difference between rejecting invalid data and responding to exceptional execution. | Establishes the reliability perspective used in later file, processing, testing, concurrency and networking work. |
| **U2 — Text and binary I/O** | Read and validate records; preserve valid information; explain formats and I/O failures. | Reason about data representation, parsing, file operations, malformed input and failures during reading/writing. | Applies U1 failure reasoning to persistent data; supports inventory record processing in U3/U4 and later service work. |
| **U3 — Collections and streams** | Select List, Set or Map; detect duplicates; filter, group and summarize records. | Choose data structures in relation to processing needs; reason about uniqueness, grouping and summaries; use stream operations. | Builds on record ingestion in U2 and prepares the processing logic tested in U4. |
| **U4 — Robust processing and JUnit** | Define normal, boundary and invalid cases; write assertions; interpret failures. | Translate expected behavior and edge conditions into tests; understand what assertions establish and what a failing test indicates. | Validates the behavior developed in U1–U3; supports confidence in later shared-state and network behavior. |
| **U5 — Concurrency** | Examine competing updates, shared state, synchronization and task lifecycle. | Reason about interleavings, shared mutable state, competing updates and basic synchronization; analyze effects on correctness. | Extends reliability from sequential processing to concurrent access to inventory state. |
| **U6 — Networking** | Work with TCP requests, multiple clients, communication failures and reliable responses. | Understand simple TCP-based communication, client interactions, failure handling and response reliability. | Applies earlier exception, data, testing and concurrency reasoning in a communicating service. |

The sequence is evidenced as a teaching progression. Specific prerequisite rules, time allocations and a mandatory calendar sequence are not supplied. Relationships such as “U2 applies U1 reasoning” are educationally supported connections, not separately approved gatekeeping prerequisites.

## 5. Connecting application and disciplinary context (CE-04, CE-05)

### Inventory and records-management scenario

A small inventory application provides continuity across several units. It reads semicolon-delimited records containing item identifiers, labels and quantities. Students examine how to:

- Reject malformed records and duplicate identifiers.
- Retain valid/accepted records.
- Summarize quantities and write reports.
- Extend the scenario to concurrent access and communication with clients.

The application is a recurring teaching scenario, not the only context in which students should learn. Other application domains are used to assess transfer, so students should explain principles rather than memorize one inventory implementation.

### Robust parsing example

The course plan asks students to compare four record problems:

1. A field is missing.
2. A quantity cannot be parsed as a number.
3. A quantity is negative.
4. An item identifier duplicates an existing record.

For each, students should explain the relevant validation or processing rule, expected importer behavior, effects on accepted data and a JUnit test that could verify behavior. The instructor may compare loop-based processing with stream-based summaries. No particular reference implementation is mandated.

This example connects validation semantics, exception behavior, preservation of accepted data, uniqueness constraints and test design. The exact policy for each case (for example, whether one invalid row rejects the whole file or only that row) is not prescribed by the supplied materials and must not be invented as a course rule.

## 6. Learning activities and assessment context (CE-04, CE-07)

### Activity A — Reliable record processing

**Format:** Individual coursework activity (source-supported).

Students develop a Java utility to read and process inventory records. The design involves invalid-input handling, preservation of accepted data, suitable collections and JUnit tests covering expected, boundary and invalid behavior. Students should explain how the implementation behaves when input or file operations fail.

The detailed task specification, submission deadline, grading criteria and permitted AI assistance must be confirmed in authorized activity instructions. No detailed deliverable list, marking rubric, grade weighting or deadline is established here.

### Activity B — Concurrent inventory service

**Format:** Group coursework activity (source-supported).

Students extend the inventory scenario to a simple service handling requests from multiple clients. The learning focus includes shared mutable state, synchronization, error handling and network reliability. Students should analyze how concurrency affects correctness and discuss design tradeoffs.

The detailed assignment specification, group contribution rules, deliverables, deadline, grading criteria and permitted AI assistance must be confirmed in authorized activity instructions. Group format is established; individual contribution assessment rules are not.

### Wider assessment overview

The course description and course plan describe two coursework activities and a written final examination. The available source package does not establish formal mandatory status, weighting, grading rules, rubrics, deadlines, permitted examination materials or institutional approval. These remain unresolved pending authorized assessment documents.

## 7. Learning difficulties as diagnostic hypotheses

Teacher instructions identify possible difficulties that may guide diagnostic questioning:

- Distinguishing invalid input from exceptional execution.
- Tracing consequences of file I/O failures.
- Recognizing duplicate identifiers in collections.
- Understanding what JUnit assertions establish.
- Reasoning about simultaneous access to shared mutable state.

These are teaching hypotheses, not claims about any particular student's ability, a complete list of likely misconceptions, or evidence of actual cohort performance.

## 8. Cross-unit conceptual model

The supplied materials support the following integrated view of applied reliability:

- **Input and failure semantics:** distinguish invalid data from exceptional execution; explain how errors propagate and resources are managed (U1–U2).
- **Data integrity and transformation:** parse records, preserve accepted information, select appropriate collections, detect duplicates and summarize data (U2–U3).
- **Behavioral evidence:** express expected, boundary and invalid behavior as tests and interpret the evidence tests provide (U4).
- **State integrity under concurrency:** reason about competing updates and synchronization (U5).
- **Reliability across communication boundaries:** handle requests from multiple clients and account for network/application failures (U6).
- **Independent transfer:** explain and justify decisions in a different application context rather than relying on memorized inventory-specific solutions.

This model is an AI-synthesized relationship among source-supported topics. It does not add an assessment criterion or prescribe a specific architecture, API, exception hierarchy, file policy, synchronization mechanism or network protocol design beyond the stated simple TCP focus.

## 9. T01/T02 boundary

T01 describes educational meaning, outcomes, activities and disciplinary relationships. It does not itself authorize a feedback mode, learning pathway, AI-generated coursework use, task completion, required reflection, submission format or other Tutor operational setting. Those settings are represented separately in T02 and remain unresolved unless established by applicable system safeguards or teacher-authorized decisions.

## 10. Source register and provenance

All three course sources were retrieved from the same immutable course repository commit: `d09cab041585877075df60d2b8fb7c99f8370263`.

| Source ID | Source | Retrieved blob SHA | Contribution |
|---|---|---|---|
| OBJ2111-S01 | `sources/OBJ2111-Course-Description.md` | `9f8f6d62ff1261ddf3a58a6a6d2fe3023ae233c3` | Purpose, assumed background, outcomes, scope boundaries and assessment overview. |
| OBJ2111-S02 | `sources/OBJ2111-Teacher-Instructions.md` | `9de2d8885e504c677409ea707dcdd01b7386d161` | Teacher intentions, teaching approach, Tutor support intentions, anticipated difficulties and unresolved configuration decisions. |
| OBJ2111-S03 | `sources/OBJ2111-Course-Plan.md` | `66a6ac9ddac237c8ab259ff0fd15d6c94d11ca33` | Six-unit progression, inventory scenario, two coursework activities and detailed parsing example. |

The manifest is `sources/MANIFEST.md`, version 1.0, blob SHA `e9f9d5c0f077ff2fd909c59489b6e0ac03cd7ee6`. The manifest identifies roles but does not individually declare source approval status or offering. No original/derived document relationships are listed.

**Authority and uncertainty:** The source package explicitly says formal institutional approval, exact assessment regulations and student-use authorization have not been supplied. Source content is therefore represented as supplied course/teacher material, not elevated to verified institutional approval. No external disciplinary enrichment has been added as a course requirement.

## 11. Status

T01 v0.2 preserves the educational content of the teacher-approved T01 v0.1, with one explicitly requested editorial terminology correction: “teacher-confirmed educational intention” is corrected to “teacher-stated educational intention.” This corrected version is approved for OBJ2111 course-specific AI Learning Assistant development and controlled testing only, subject to the limitations in T03. It is not authorized for institutional deployment, public distribution or actual student use. The approval does not resolve the open decisions documented in T03.


## Part II — Approved teacher configuration (T02 v0.1)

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


## Part III — Separate validation evidence

Consult `../context-construction/T03-Context-Validation-Report.md` (T03 v0.2) for achieved coverage, bidirectional traceability, known limitations, unresolved decisions and the validation review. T03 is separate evidence and is not merged into the educational or operational requirements above.

## 4. Version and authority record

| Item | Consolidated value |
|---|---|
| Course | OBJ2111 — Object-Oriented Programming: Applied Reliability |
| T01 | v0.2; approved for controlled development/testing; editorially corrected from approved v0.1 as explicitly requested |
| T02 | v0.1; approved for controlled development/testing |
| T03 | v0.2; separate validation report |
| Teacher approval date | 2026-12-25 |
| Approved scope | OBJ2111 course-specific AI Learning Assistant development and controlled testing |
| Unresolved qualifications | As recorded in T02 and T03; not silently resolved |
| Student use / institutional deployment | NOT AUTHORIZED |
| Public distribution | NOT AUTHORIZED |
| Tutor activation | NOT PERFORMED / NOT AUTHORIZED |

