# JARVIS 3.1

This private repository keeps version history for reviewed files. The first commit sets up the repository. It contains no operating records or release backup.

## What belongs here

| Location | Purpose |
| --- | --- |
| `README.md` and `.gitignore` | Repository use and file selection |
| `development/` | Approved changes and design notes |
| `snapshots/` | Reviewed copies of selected configuration files |
| `releases/` | Accepted release files, coverage and recovery instructions |

The last three folders appear when they first contain approved files. The live sources remain authoritative. A historical copy cannot authorize an action or resume paused work.

## Preserve a change

1. Confirm the intended files and destination. Work in the dedicated operational Git folder. Keep credentials, private keys, personal files, raw logs, chat transcripts and live databases outside it.
2. Check the current branch and remote history. Record which source revision the change covers and what it excludes. Preserve an earlier version if rollback requires it.
3. Add only the approved file paths to the allowlist in `.gitignore`. For nested files, allow the parent directories individually. Review the staged file list and diff for sensitive content before committing.
4. Push the intended branch explicitly. Compare the remote commit ID with the local commit ID. The audit can independently fetch the same commit and compare its contents to the approved scope.

## Review or recover

Fetch the latest references with `git fetch origin`. Inspect history with `git log --oneline origin/main` and compare revisions with `git diff <earlier> <later>`. Review a file without changing the working folder with `git show <commit>:<path>`.

For a release, record the accepted revision, included files, source dates and cutoffs, exclusions, verification results and recovery steps. Verify the exact commit and contents before relying on it. For recovery, examine the selected version separately and reconcile newer live changes before any approved restoration. A successful push alone cannot prove recovery coverage.
