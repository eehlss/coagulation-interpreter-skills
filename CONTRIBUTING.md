# How to contribute

Do **not** push commits to `main`. The OpenHands GitHub Code Review automation only runs on pull requests labeled `openhands-review`. Direct pushes to `main` are invisible to that bot.

## Review loop

1. Branch from `main` (`feat/...` or `fix/...`).
2. Open a pull request against `main`.
3. Apply the label **`openhands-review`**.
4. Wait for the Canvas automation comment. Clinical rule changes still need Dr. Chukwuka before merge.

## What the bot reviews

Concise review of `SKILL.md` / `README.md` changes. It does not replace haematologist sign-off. No patient data in PRs.
