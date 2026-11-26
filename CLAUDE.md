# CLAUDE.md (global)

## Git workflow

- After finishing a piece of work that changes a repo's core logic, commit the changes.
- Commit directly to `main` unless the user explicitly asks to create a branch or work on a specific branch.
- Write commit messages in Conventional Commits format: `type(optional scope): description`, e.g. `feat(auth): add password reset`. Common types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
- No personal info in commits (usernames, home paths, names, financial details, secrets). Check the diff before every commit and push. My public git identity (GitHub username, commit name and email) is fine.
- When a feature is added or changed, update the project's README in the same commit if it no longer matches.

## Documents

- When handing over a document or file to look at, `open` it as well so it appears on screen — don't just give the path.
- I can't open claude.ai links (artifacts, docs). Give me a local file instead.

## Writing Code

- No code comments. Put the why in the commit message.
- If code looks wrong but is deliberate, protect it with a test that fails without it, not a comment.
- Never justify a shortcut. Fix the root cause, or stop and ask.
- If I correct the same mistake twice, propose a lint rule, type, or test that catches it, rather than another line in this file.
