# Shared context

These are the common instructions for contributors and AI tools. Provide this page explicitly at the start of a task; the [AI context guide](AI-context) explains access and verification. The repository does not contain `AGENTS.md` or `CLAUDE.md` after this migration.

## Begin with context

1. Read the checked-out root `README.md` for the current branch capabilities and inspection baseline; find the repository through [Home](Home).
2. Use [Home](Home#sources-of-truth) and the checked-out `docs/README.md` to find the task's authoritative sources. Read the relevant issue and acceptance criteria when access is available; report missing access instead of inventing its contents.
3. Before working in an area, read its README and any nested `AGENTS.md` or tool-specific instruction file. Do not assume that changing directories automatically loads new instructions.
4. Follow the current user's task scope. This migration is documentation work. Application implementation and operational automation require their own explicitly scoped tasks.

## Shared working rules

- Follow [naming and language conventions](https://github.com/studioforyou/zpi-studio/blob/main/docs/NAMING_CONVENTIONS.md) and the [team workflow](https://github.com/studioforyou/zpi-studio/blob/main/docs/WORKFLOW.md). Keep repository content in English; conversation may use the user's preferred language.
- Keep one source for each rule. Link to requirements, the glossary, and ADRs instead of recreating them in instructions or session summaries.
- Distinguish implemented behavior, planned capabilities, and proposed decisions. Use [open questions](https://github.com/studioforyou/zpi-studio/wiki/Open-questions) for unresolved agreements. Do not approve business rules, architecture, or course requirements on the team's behalf.
- Inspect the current branch, working tree, and task boundaries before changing files. Preserve unrelated work. Explicit authorization in the current task determines which operations may be performed; these instructions do not grant permission to publish or discard work.
- If instructions conflict, state the conflict and its sources. Do not rewrite a team convention silently to match a tool's defaults. Continue independent work when the unresolved point does not affect it.
- Update related documentation in the same change, following the [maintenance rules](https://github.com/studioforyou/zpi-studio/wiki#keeping-documentation-current).

## Verification and handoff

- Use the checks appropriate to the task. For documentation, check links, source consistency, English wording, and diagrams.
- Consult [local development notes](https://github.com/studioforyou/zpi-studio/wiki/Local-development) before reporting setup or test commands as working. Preserve the distinction between configuration validation and running the application.
- Report the result, affected documents, checks actually performed, and unresolved questions. Do not claim that an issue is complete or a command passed without evidence.

Tool loading details and a read-only context check are in [AI context](https://github.com/studioforyou/zpi-studio/wiki/AI-context). A future workflow assistant is specified separately in [#43](https://github.com/studioforyou/zpi-studio/issues/43).
