# Contributing

`main` is protected. Nobody pushes to it directly. Every change goes in through a pull request that @josecasss reviews and approves.

## How to send a change

1. Start from the latest `main`:
   ```bash
   git checkout main
   git pull
   ```
2. Create a branch for your task, for example `task-3-mqtt-broker`:
   ```bash
   git checkout -b task-3-mqtt-broker
   ```
3. Commit your changes on that branch and push the branch:
   ```bash
   git push -u origin task-3-mqtt-broker
   ```
4. Open a pull request into `main` on GitHub and wait for the review.
5. If changes are requested, keep committing on the **same branch**. The pull request updates by itself. Do not open a new branch for fixes to the same task.

One branch per project task. When the task is merged, tick it in the README roadmap.

## If you use an AI assistant (Claude, ChatGPT, Copilot, ...)

Give it these rules, or point it to [AGENTS.md](AGENTS.md):

- Never push to `main` and never merge into `main`.
- Never force-push and never delete branches you did not create.
- Always work on a task branch and open a pull request into `main`.
