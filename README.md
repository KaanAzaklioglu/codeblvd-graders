# codeblvd-graders

Append-only host for the compiled grader jars used by Codeblvd exercises.

Policy:

- Every version directory under `maven/` is immutable. A published version is never edited, replaced or deleted.
- New versions are added only by the `publish` workflow of the Codeblvd monorepo, through a deploy key that is scoped to this one repo.
- The jars are compiled from a private spec and contain no source code.
- Do not edit or delete anything here by hand. Student repos pin exact versions and SHA-256 hashes from this repo, so a change breaks them.
