# Contributing to XAOL Software Studio

XAOL Software Studio is founded and solely owned by **Ian Miguel Delgado Huitrón** (`@iamhuitron`). External contributors and developers participate strictly as project-based collaborators under commission or milestone agreements.

## Access Model

- Organization-level administration and repository creation are restricted exclusively to `@iamhuitron`.
- Default repository permission across the organization is set to `none`.
- Collaborators receive scoped access only to the specific repository assigned to their project, revoked upon project closeout and final handover.

## Git & Pull Request Workflow

1. Create a focused branch from `main` using a descriptive prefix (`feat/`, `fix/`, `docs/`, `refactor/`, `test/`).
2. Keep commits atomic and follow Conventional Commits (`<type>(<scope>): <imperative summary>`).
3. Do not push directly to `main`, force-push, or alter CI/branch protection rules.
4. Open a Pull Request targeting `main` describing the change, verification steps run, and any migration or environment impact.
5. All Pull Requests require review and approval from `@iamhuitron` (`CODEOWNERS`) before merging.

## Quality Standards

- Ensure lint, tests, and production builds pass before requesting review.
- Keep documentation, commit messages, and code comments concise, sober, and free of emojis.
- Never commit secrets, `.env` files, credentials, or client data.

## Confidentiality & Intellectual Property

All code, designs, client records, and internal documentation created within `@Xaol-Studio` repositories are confidential. Intellectual property and deliverable ownership are governed by the signed project collaborator agreement executed prior to work kickoff.
