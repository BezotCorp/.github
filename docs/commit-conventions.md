# Commit conventions

## Commit classification

Only the following commit types are allowed:

- `feat:` — Introduction or extension of a feature.
- `chore:` — Technical maintenance, reorganization, refactoring or internal improvement without introducing a new feature.
- `fix:` — Correction of a defect already present on an integration branch (`dev` and/or `main`).

Commit classification must reflect the purpose of the change relative to the integrated state of the project, rather than the intermediate steps of its development.

Correcting a defect introduced during the development of a change that has not yet been integrated does not constitute a `fix:`. Such corrections belong to the corresponding `feat:` or `chore:`.

When a feature has already been partially integrated, correcting a defect in its integrated implementation constitutes a `fix:`.

## Commit organization

Commits must prioritize architectural and functional coherence.

Interdependent changes should be grouped together when separating them would introduce incomplete implementations, inconsistent states or artificial intermediate changes.

The commit history should represent the evolution of the project rather than the intermediate mistakes and corrections made during development.
