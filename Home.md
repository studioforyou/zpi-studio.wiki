# ZPI Studio documentation

The Wiki holds the project's detailed guides and shared context. Repository READMEs provide directory entry points, while the existing workflow and naming rules remain under `docs/`. Issues and PRs define task scope, progress, and acceptance criteria.

The migration is part of [#42](https://github.com/studioforyou/zpi-studio/issues/42) and [PR #182](https://github.com/studioforyou/zpi-studio/pull/182). The new repository README navigation is available once that PR is integrated. The guides describe the application skeleton inspected at `f1d152d`; later implementation must be checked against its own source and verification evidence.

## Reading paths

| Question | Start here |
| --- | --- |
| What does this repository contain? | [Repository](https://github.com/studioforyou/zpi-studio) -> the relevant directory and its README. |
| How do I contribute? | [Workflow](https://github.com/studioforyou/zpi-studio/blob/main/docs/WORKFLOW.md) -> [naming conventions](https://github.com/studioforyou/zpi-studio/blob/main/docs/NAMING_CONVENTIONS.md) -> the relevant issue. |
| How do I inspect or run the skeleton? | [Local development](Local-development), including its verification limitations. |
| Which context should an AI tool read? | [Shared context](Shared-context) -> [AI context](AI-context) -> task-specific sources. |
| Where are the architecture notes? | [Architecture decisions](ADR-decisions) -> [#4](https://github.com/studioforyou/zpi-studio/issues/4). |
| Where are the requirements? | [Requirements transfer task #20](https://github.com/studioforyou/zpi-studio/issues/20) -> the resulting [backlog](https://github.com/studioforyou/zpi-studio/issues). |
| Which information is missing or unresolved? | [Open questions](Open-questions), with the source and next resolution step for each entry. |

## Repository areas

| Directory | Responsibility |
| --- | --- |
| [backend/](https://github.com/studioforyou/zpi-studio/tree/main/backend) | Spring Boot API skeleton. |
| [mobile/](https://github.com/studioforyou/zpi-studio/tree/main/mobile) | Flutter application skeleton. |
| [web/](https://github.com/studioforyou/zpi-studio/tree/main/web) | Web application area; the inspected branch contains a placeholder. |
| [infrastructure/](https://github.com/studioforyou/zpi-studio/tree/main/infrastructure) | Cloud infrastructure area; local Compose configuration is at the repository root. |
| [scripts/](https://github.com/studioforyou/zpi-studio/tree/main/scripts) | Reserved for shared helper scripts. |
| [docs/](https://github.com/studioforyou/zpi-studio/tree/main/docs) | Existing contribution rules and the README navigation introduced by PR #182. |

## Sources of truth

| Information | Authoritative source |
| --- | --- |
| Task scope, assignment, progress, and acceptance criteria | GitHub issues and their associated PRs. |
| Implemented behavior | Versioned code/configuration and actual verification evidence. |
| Directory responsibilities and branch capabilities | Repository READMEs, updated with the relevant code changes. |
| Contribution process | Repository [WORKFLOW.md](https://github.com/studioforyou/zpi-studio/blob/main/docs/WORKFLOW.md). |
| Language and naming rules | Repository [NAMING_CONVENTIONS.md](https://github.com/studioforyou/zpi-studio/blob/main/docs/NAMING_CONVENTIONS.md). |
| Shared instructions and how to provide them to AI tools | [Shared context](Shared-context) and [AI context](AI-context). |
| Setup guidance and verification limits | [Local development](Local-development). |
| Architecture rationale | The existing [architecture summary](ADR-decisions) and its source discussion in [#4](https://github.com/studioforyou/zpi-studio/issues/4). |
| Requirements and priorities | The backlog populated through [#20](https://github.com/studioforyou/zpi-studio/issues/20). |
| Missing domain glossary and other unresolved agreements | [Open questions](Open-questions); no glossary page was present in this Wiki at migration time. |

Describe source conflicts with links. An issue's status does not replace checking the implementation or artifact. The architecture summary lists choices and rationale but does not currently record acceptance dates or review evidence; this migration preserves that page and does not establish those statuses.

## Keeping documentation current

- The author updates affected repository READMEs and project guides with the related change; the reviewer checks links and consistency.
- Wiki edits are published independently of a code PR. Link the relevant Wiki revision or page diff from the PR and coordinate the Wiki update with integration. A Wiki edit is not included automatically in the repository diff.
- Keep each rule in its owning source. Link to the workflow, naming conventions, requirements, glossary, and architecture records instead of copying them into other pages.
- Update navigation when a page or directory changes. Wiki links must point to Wiki pages or explicit repository URLs, rather than paths that only work inside a repository checkout.
- Distinguish implemented behavior, planned capabilities, and proposed decisions. Record **Proposed**, **Accepted**, or **Superseded** with a date and review/discussion evidence for decision records; track implementation separately.
- Record missing decisions in [Open questions](Open-questions), with their source, impact, responsible role, and next step. When resolved, update the owning source and link the answer from the register. Keep assignments and active work in GitHub.
- Report setup and test results with their source revision and limitations. Check links, English wording, and any diagrams used; a documentation migration does not establish that the application or AI loading checks passed.
