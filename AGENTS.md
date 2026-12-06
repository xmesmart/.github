# XmeSmart agent instructions

Reference baseline for adoption in individual repositories. This file is not automatically inherited by agents working in other repositories.

- Inspect local instructions, git status, branch and existing implementation before modifying anything. Continue from the existing project state; never reset unrelated work.
- Keep changes within the authorized scope. Do not silently replace frameworks, schemas or architecture.
- Default to local-only work. No push, merge, release, remote SSH, production SQL, deployment or infrastructure modification without explicit authorization for that operation.
- Do not expose secrets, credentials or user data. Do not read production credentials unnecessarily.
- Add focused tests and run relevant existing tests. Distinguish passed, failed and not-run checks; never fabricate verification.
- For migrations, provide compatibility, backup, rollback and dry-run considerations. Never assume a destructive migration is authorized.
- Use approved GitHub Actions pinned to verified full-length commit SHAs. Start with read-only workflow permissions and grant only necessary scopes.
- Finish with changed files, validation results, limitations, decisions, risks and next steps. Never claim a deployment or external operation occurred unless verified.
