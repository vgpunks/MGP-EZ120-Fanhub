# Notes for Claude

## Pull requests

- When a change is done and its checks pass, open a pull request against `main` and squash-merge it without asking first.
- Checks pass when: every Python file compiles (`python3 -m py_compile`), any tests in the repository pass, every CI check on the pull request's head commit has succeeded, and GitHub reports the pull request as mergeable (`mergeable_state` is `clean`).
- Don't merge if a check failed or is still running, if there are conflicts, if a reviewer requested changes, or if the change is risky or ambiguous: fix the cause, or report it and ask.
- Merge with `gh api -X PUT repos/vgpunks/MGP-EZ120-Fanhub/pulls/<n>/merge -f merge_method=squash`.

## Zip files

- Don't build zip files (packaged releases or addon zips) unless the user asks for one.
