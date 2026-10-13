# AI context guide

This guide is part of the documentation migration for [#42](https://github.com/studioforyou/zpi-studio/issues/42). It explains how Codex and Claude can read the same Wiki context. Operational assistant behavior remains a separate specification in [#43](https://github.com/studioforyou/zpi-studio/issues/43).

## Shared context

[Shared context](Shared-context) is the common instruction source. Team rules remain in their owning repository documents, linked from [Home](Home). Personal chat history and machine-local memory do not establish team decisions.

After this migration, the repository has README entry points and no project `AGENTS.md` or `CLAUDE.md`. A Wiki page is outside the repository instruction-file hierarchy. Provide the Wiki context explicitly at task start; verify access before relying on it.

## Providing context to either tool

1. Start a fresh session in the intended repository checkout.
2. Ask the tool to read the root README, `docs/README.md`, this guide, and [Shared context](Shared-context). Use an authorized GitHub connection, browser, or a local checkout of the Wiki. If the tool cannot access the Wiki, provide the relevant page text explicitly.
3. Read the relevant area's README, issue scope and acceptance criteria, and task-specific sources. Check for local instruction files before changing an area.
4. Ask the tool to identify the repository revision, Wiki revision or retrieval date, and sources it actually read. Report inaccessible sources and conflicts; a link alone is not evidence that its contents were read.

Example read-only prompt:

```text
Without modifying files or GitHub, read README.md, docs/README.md,
https://github.com/studioforyou/zpi-studio/wiki/Shared-context and
https://github.com/studioforyou/zpi-studio/wiki/AI-context.
List the sources you actually read and any automatically loaded instruction files.
Identify the current branch capabilities, requirements, glossary and architecture
sources, CI/staging implementation status, and branch/commit naming rules.
Explain which sources you would read before working in backend/.
Cite paths or page links, and report anything you could not access.
```

## Tool-specific loading

Codex's automatic project instruction discovery follows local instruction files from the project root to the working directory. It does not fetch Wiki links through that file discovery. For this repository, use the explicit reading procedure above. Source: [OpenAI's AGENTS.md guide](https://learn.chatgpt.com/docs/agent-configuration/agents-md).

Claude Code loads local project instructions through its supported instruction files. With those project files removed, provide the Wiki pages explicitly. Use `/context` or `/memory` to inspect local instruction sources, and distinguish them from Wiki pages read during the task. Source: [Claude Code's project memory guidance](https://code.claude.com/docs/en/memory).

Automatically loading this Wiki would need separately scoped integration work. Neither the README links nor this guide configure it.

## Read-only navigation check

Run the example prompt in each tool. Compare the answers against these sources rather than another model's wording.

| Check | Expected source and interpretation |
| --- | --- |
| Current capabilities | The checked-out root README and code; the migration branch contains the original application skeleton. |
| Requirements | [Home](Home#sources-of-truth) -> #20 and the backlog. |
| Glossary | [Open questions](Open-questions#q-003--domain-terminology); no glossary page was available at migration time. |
| Architecture | [ADR-decisions](ADR-decisions) and #4; distinguish listed choices, acceptance evidence, and implementation. |
| CI and staging | Existing workflow describes the lifecycle; actual code/configuration establishes implementation status. No automation or staging configuration is present in the inspected migration branch. |
| Naming | Repository `docs/NAMING_CONVENTIONS.md`, linked from [Home](Home). |
| Backend context | Shared context -> backend README/source -> relevant issue -> [Local development](Local-development); inspect for local instructions. |

Record tool/version, starting directory, repository and Wiki revisions, automatically loaded files, explicitly retrieved pages, date, and result in the documentation PR. Repeat from `backend/` when checking directory navigation. Mark unavailable checks **Not run**.

## Verification record

During migration on 2026-10-13, the author checked the linked official guidance and the new navigation. Fresh-session retrieval checks in Codex and Claude were **Not run**. The earlier draft's `CLAUDE.md` import check no longer applies after removal of that file. Reading these pages in an existing conversation does not verify fresh-session behavior.
