# StudioForYou Documentation

Studio management system for clients, trainers, and administrators, with mobile and web clients using a shared backend API.

## Project guides

| Topic | Read |
| --- | --- |
| Architecture and technology choices | [Architecture decisions](ADR-decisions) |
| Current working backend module map, data owners, and expected collaboration | [Backend modules](Backend-modules) |
| Proposed domain model and module ownership | [Domain model and modules](Domain-model-and-modules) |
| Proposed public operations, events and dependencies | [Module contracts](Module-contracts) |
| Proposed cross-module processes and diagrams | [Module workflows](Module-workflows) |
| Cloud architecture and environments | [Infrastructure](Infrastructure) |
| API contract and conventions | [API conventions](API-Convention) |
| API error catalogue | [API error codes](API-Error-codes) |
| Rules for contributors and AI assistants | [Shared context](Shared-context) |
| Using project context with an assistant | [AI context](AI-context) |

## Repository map

Each directory has a README describing its purpose, setup, and local guidance. Start with the README of the area you will work in.

| Area | Responsibility |
| --- | --- |
| [backend/](https://github.com/studioforyou/zpi-studio/blob/main/backend/README.md) | Backend API and business logic |
| [mobile/](https://github.com/studioforyou/zpi-studio/blob/main/mobile/README.md) | Flutter mobile application |
| [web/](https://github.com/studioforyou/zpi-studio/blob/main/web/README.md) | React web application |
| [infrastructure/](https://github.com/studioforyou/zpi-studio/blob/main/infrastructure/README.md) | Terraform configuration and infrastructure setup |
| [scripts/](https://github.com/studioforyou/zpi-studio/blob/main/scripts/README.md) | Shared helper scripts |
| [docs/](https://github.com/studioforyou/zpi-studio/blob/main/docs/README.md) | Contribution rules and naming conventions |

## Working on the project

- [Local database and migrations](Database-instructions)
- [Team workflow](https://github.com/studioforyou/zpi-studio/blob/main/docs/WORKFLOW.md)
- [Naming conventions](https://github.com/studioforyou/zpi-studio/blob/main/docs/NAMING_CONVENTIONS.md)
- [Tasks and priorities](https://github.com/studioforyou/zpi-studio/issues)
