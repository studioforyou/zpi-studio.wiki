# AI context guide

Use this guide with Codex or Claude. [Shared context](Shared-context) defines the common working rules.

## Start a session

1. Provide the URLs or contents of [Home](Home), [Shared context](Shared-context), and this guide. Ask the assistant to read them.
2. Confirm which pages and local instruction files the assistant actually read. If a source is inaccessible, provide its contents or resolve access before relying on it.
3. Provide the task and ask the assistant to read the READMEs for the relevant directories, source files, and technical guides.

Verify access to Wiki pages explicitly, alongside any local instruction files loaded by the tool. A link alone does not confirm that its contents were read.

## Assistant procedures

| Request | Steps | Result |
| --- | --- | --- |
| Understand a task | Read its scope and acceptance criteria; identify sources, dependencies, and missing information. | Scope summary and relevant files |
| Start work | Inspect the branch and existing changes; confirm the base branch and prepare a task branch within the authorized scope. | Local working context ready |
| Prepare commits and a pull request | Review the actual diff; group related changes; draft commit messages and the PR description using project conventions. | Reviewable local changes and publication drafts |
| Review documentation | Check links, source consistency, and agreement with code and configuration. | Findings with source references |
| Hand off work | Report the result, checks, unresolved questions, and pending approvals. | Concise handoff |

Apply the approval and conflict rules in [Shared context](Shared-context) throughout these procedures.

## Check the context

Ask the assistant:

> Without changing files or remote resources, list the sources you actually read and distinguish automatically loaded instructions from explicitly retrieved Wiki pages. Identify the architecture, API, infrastructure, workflow, and naming sources. Explain which actions require user approval and report missing or conflicting information.

Compare the answer with the source documents. Record unavailable checks as not run; do not infer successful loading or application verification from the presence of a link.