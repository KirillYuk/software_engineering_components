# Assignment 2 — Requirements and Use Cases (EARS + Gherkin + NFR)

## Goal

Structured requirements, use-case modeling, and traceability — focused **in depth on ONE core complex use case**.

## Mandatory Components

- **Use-Case Diagram** (PlantUML / Mermaid).
- **Scenarios in Gherkin** for the chosen complex use case (User Stories recorded directly as Gherkin scenarios).
- **Functional Requirements in EARS**.
- **Non-Functional Requirements (NFR)** — *Mandatory block; submission without NFR will NOT be evaluated*.
- **Out of Scope** section.
- **Traceability Matrix** (Markdown table mapping requirement IDs to scenarios/UCs).

> **Note on User Stories:** User Stories and Gherkin scenarios are treated as a **single unified artifact**. User Stories are written directly in Gherkin format (`Given / When / Then`); a separate "User Stories" section outside of Gherkin is **not** required.

---

## Procedural Order

1. **Use Cases (UC)** $\rightarrow$ Define actors, high-level use cases, and diagram.
2. **Scenarios (Gherkin)** $\rightarrow$ Select one complex UC and detail it with alternative and error paths.
3. **Requirements (EARS)** $\rightarrow$ Derive functional requirements directly from these scenarios.

---

## Tasks

### 1. Specification (`spec.md`)
- **Actors & Goals:** Define actors strictly based on domain analysis. 
  - The system itself is **NOT** an actor.
  - An external system/service is an actor **ONLY** if it independently initiates interaction with the system. Passive external APIs (e.g., payment gateways, delivery services, email services) are implementation details and must **NOT** be modeled as actors.
- **Use-Case Diagram (PlantUML / Mermaid):** Include `include`, `extend`, and actor generalization. Use Cases must represent high-level actor needs, not internal system actions (e.g., "validate parameters" or "check role" are internal operations, not UCs).
- **Single Complex Use Case Breakdown:** Select one primary, complex UC and write 2–3+ Gherkin scenarios (`Given / When / Then`) covering happy paths, alternative flows, and failure modes.
- **Functional Requirements (EARS):** Formulate unambiguous requirements (`WHEN <trigger>, the system SHALL <response>` / `WHILE <state>, ...`) derived strictly for the selected Gherkin scenarios.
- **Non-Functional Requirements (NFR) — MANDATORY:** 
  - Place in a dedicated block following functional requirements.
  - Every NFR must be explicit, unambiguous, and constrained by specific numerical bounds and metrics (e.g., target user personas, supported devices/platforms, load capacity with upper bounds, response times, security constraints, supported languages, tech stack).
  - *NFRs are NOT mapped onto the Use-Case diagram and are NOT included in the traceability matrix.*
- **Out of Scope:** Explicitly document features, flows, or integrations deliberately excluded from the current iteration, including justifications.

### 2. Traceability Matrix (`spec.md`)
- Construct a Markdown table mapping `Requirement ID ↔ Scenario / UC ID`.
- Structure relationships as **many-to-many** (not strict 1:1).
- Identify and explicitly justify any uncovered requirements or Use Cases.

### 3. Verification & Audit
- Audit EARS and NFRs for ambiguity and testability.
- Verify `include`, `extend`, and actor generalization logic.
- Compare actors and domain entities with the Assignment 1 Data Model; identify and document the **top 3 discrepancies**.

### 4. Defense Documentation (`DEFENSE.md`)
- Explain the boundaries chosen for the Gherkin scenarios.
- Document how edge cases, trade-offs, and ambiguous domain requirements were resolved.
- If AI assistance was utilized: ensure `spec.md` and `DEFENSE.md` reflect human decisions (AI serves only for gap analysis and option generation; final formulations and choices belong to the student per DoD §1).

---

## Indicators of Excellent Work

- Deep, multi-scenario breakdown of a single complex Use Case.
- EARS requirements are unambiguous, precise, and fully testable.
- NFRs are meaningful, well-structured, and strictly bound by concrete metrics.
- Genuine many-to-many traceability matrix.
- Actors and UCs are clean of internal implementation details.
- Full consistency with the Assignment 1 Data Model.

---

## Submission & Grading

### Entry Points
1. **GitHub Pull Request link.**
2. **DEFENSE:** Complete the provided template (Google Doc copy) or provide a custom `DEFENSE.md`.

### Deadline & Scoring
- **Deadline:** Saturday, October 24, 2026.
- **On-time submission:** Up to 16 points.
- **Late submission:** Up to 10 points.

*Full submission, code review, and resubmission rules are defined in **"Definition of Done — Full Versions (with AI / without AI)"**.*