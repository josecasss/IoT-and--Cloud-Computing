# Rules for AI assistants working in this repository

These rules apply to any AI coding assistant (Claude Code, Codex, Copilot, Cursor, ...).

- **Never push to `main`, never commit on `main`, never merge into `main`.** `main` is protected and the push will be rejected.
- Before making changes, create or switch to a task branch (for example `task-3-mqtt-broker`) from the latest `main`.
- Push only that branch and open a pull request into `main`. The repo owner (@josecasss) reviews and merges it.
- Follow-up fixes for the same task go on the same branch, not a new one.
- Never force-push, never rewrite history on `main`, never delete branches you did not create.
- Deliverables and code are in English.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the step-by-step workflow.
