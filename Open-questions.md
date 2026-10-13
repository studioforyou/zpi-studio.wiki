# Open questions

[Documentation home](Home) · [Workflow](https://github.com/studioforyou/zpi-studio/blob/main/docs/WORKFLOW.md)

This register preserves questions from the original documentation inspection at `f1d152d` on 2026-09-25 and records source changes found during migration on 2026-10-13. The statuses below distinguish missing evidence, historical concerns, and answers now available. Responsible roles identify who can resolve a question and do not assign work.

When resolving an entry, record the answer, date, and source decision; update the owning document. Keep the stable question ID. GitHub issues remain the source for task progress and assignment.

## Q-001 — Workshop identifiers

- **Status/source:** Source unavailable. The original draft recorded a title/description mismatch in issue #30; GitHub now reports that issue as deleted.
- **Impact:** The original workshop scope cannot be verified from the current issue. Do not treat the historical draft as course guidance.
- **Responsible role:** The team member responsible for the workshop, with instructor clarification if needed.
- **Next step:** Confirm whether this question is still relevant and locate current course guidance before updating workshop references.

## Q-002 — Sprint rules

- **Status/source:** Confirmation needed. The original preparation draft recorded instructor guidance as pending; the migration has no newer course source confirming sprint or assessment rules.
- **Impact:** Sprint cadence, deliverables, and assessment rules must not be invented. Separately scoped work can continue using the available task requirements.
- **Responsible role:** Instructors provide guidance; the team records its application to the project.
- **Next step:** Link current authoritative course guidance and update affected project documentation when available.

## Q-003 — Domain terminology

- **Status/source:** Source unavailable. The original glossary task was #21; GitHub now reports it as deleted. No glossary page was present in the Wiki at migration time.
- **Impact:** Contributors cannot find a maintained source of agreed domain definitions through the current navigation.
- **Responsible role:** Team members validating domain requirements and terminology.
- **Next step:** Locate the current glossary or agree where it will be maintained, then link it from Home. Until then, identify tentative definitions explicitly.

## Q-004 — Architecture decision acceptance

- **Status/source:** Review evidence to locate. [ADR-decisions](ADR-decisions) now contains the architecture summary linked to [#4](https://github.com/studioforyou/zpi-studio/issues/4). The historical ADR task #25 was deleted. The current Wiki table does not include decision statuses, acceptance dates, or review evidence.
- **Impact:** Listed choices, accepted decisions, and implemented capabilities can be confused.
- **Responsible role:** Team members reviewing architecture.
- **Next step:** Locate and link the decision evidence, or record the outstanding review through #4. Add statuses to the owning architecture records through that work; this migration does not assign acceptance.

## Q-005 — AI-tool branch prefixes

- **Status/source:** Historical concern. An earlier #42 draft used `codex/42-repository-context`; the migration branch uses `feature/42-repository-context-final`, which follows the existing [naming conventions](https://github.com/studioforyou/zpi-studio/blob/main/docs/NAMING_CONVENTIONS.md#1-branches).
- **Impact:** A tool-generated branch name can differ from the documented format. No tool-specific exception is established by this migration.
- **Responsible role:** Contributors using AI tools and team members maintaining contribution rules.
- **Next step:** Continue following the existing format. If a future task needs an exception, record the team decision in the owning convention before relying on it.

## Q-006 — Web application technology

- **Status/source:** Answer available in the Wiki. [ADR-005 in the architecture summary](ADR-decisions) lists React for the planned web client; the earlier README left React versus Flutter open. The web README now points to that source.
- **Impact:** The inspected branch still contains a placeholder; a listed architecture choice does not establish a web implementation.
- **Responsible role:** Team members maintaining web requirements and architecture.
- **Next step:** Follow the architecture source for the planned technology and resolve any acceptance-evidence gap under Q-004. Update implementation status with actual web code changes.
