---
description: Validate changes and create a GitHub pull request
agent: build
---

Prepare a GitHub pull request for the current branch.

Follow this workflow:

1. Determine the current branch and target base branch.
2. Refuse to continue if the current branch is the repository's protected
   default branch.
3. Inspect the complete diff against the base branch.
4. Check for:
   - unrelated changes
   - debug code
   - generated or sensitive files
   - missing tests
   - breaking API changes
5. Run the repository's required formatting, linting, type-checking,
   testing, and build commands as documented in AGENTS.md.
6. Do not suppress, skip, or modify failing checks merely to create the PR.
7. Generate:
   - a concise conventional PR title
   - a structured PR description
   - testing evidence
   - risks and review notes
8. Show the proposed title and body before creating the PR.
9. Ask for explicit approval before:
   - pushing the branch
   - creating the pull request
10. After approval:

- push the current branch
- create the pull request using GitHub CLI
- return the pull request URL

Use a draft pull request unless the user explicitly requests a ready-for-review
pull request.

Never merge the pull request.
Never force-push.
Never include credentials, secrets, or sensitive files.
