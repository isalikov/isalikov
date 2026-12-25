# isalikov — GitHub profile

Instructions for any AI coding agent working in this repository (Claude Code, Codex, Cursor,
Gemini CLI, Copilot, …). Claude Code reads this file through `CLAUDE.md`; other tools read
`AGENTS.md` directly.

This repository holds the owner's GitHub profile page. GitHub shows `README.md` on
https://github.com/isalikov. There is no website and no application code here.

## Hard rules

1. **Never run git commands.** No status, add, commit, diff, log, push, nothing.
   The owner handles all version control by hand.
2. **After every code change, end the reply with a suggested commit message.**
   The message must cover **all uncommitted changes in the working tree**, not just the last step:
   everything edited or created during the session plus files already untracked or modified
   when the session started (agents cannot run git, so keep track as you go).
   Format: Conventional Commits (`feat:`, `fix:`, `style:`, `refactor:`, `content:`, `chore:`, `docs:`).
   One-line subject (≤ 72 chars), optional short body. Put it in a fenced code block under
   a line that says `Suggested commit:`.
3. **Never run build or test commands.** No `astro build`, `npm run build`, `vitest`, `playwright`, etc.
   The only verification allowed is **typecheck**: `mise run check` (= `pnpm astro check`)
   and/or `pnpm tsc --noEmit`.
4. **Never start the dev server.** No `astro dev`, `astro preview`, `pnpm dev`, `mise run dev`, `mise run preview`.
   The owner runs it locally and reports what they see. Instead, tell the owner exactly what
   route, viewport or print preview to look at and what "correct" looks like.

If a command is blocked or not allowed, do not look for a workaround. Explain what you wanted
to check and ask the owner to run it.

## Conventions

- `README.md` is the product. It must read well on GitHub in light and dark themes, on desktop and mobile.
- Use GitHub-flavored Markdown. Use HTML only when Markdown cannot do the job.
- Use `pnpm` if a command needs a package runner; never `npm`, `yarn`, `bun` or `npx`.
  Do not install packages unless the owner asks.

## CV writing rules

- Bullets start with a strong verb, past tense (present for the current role). One idea per bullet,
  with an outcome or number where honest.
- No first-person pronouns, no buzzword lists, no "responsible for". 3–5 bullets per role.
- Never invent facts. Leave a `TODO` marker and say so if a date or number is missing.

## Workflow for a typical change

1. Read `README.md` and the `plain-writing` guide.
2. Make the change. Check each fact against its source.
3. Tell the owner what to look at in the rendered README.
4. End with the suggested commit message (rule 2).

## Detailed guides

Step-by-step guides live in `.claude/skills/*/SKILL.md`. They are plain Markdown and apply to
any agent; read the relevant one before starting:

- `.claude/skills/plain-writing/SKILL.md` — how to write any text a visitor reads (README, CV, page copy).
- `.claude/skills/github-profile-authority-page/SKILL.md` — profile structure and pinned projects.
  Ignore its "Arthur-specific" section.
- `.claude/skills/commit-message/SKILL.md` — commit message format and types.

## Tool-specific notes

- **Claude Code**: `CLAUDE.md` imports this file. Rules 1, 3 and 4 are enforced by a
  PreToolUse hook and permission rules in `.claude/settings.json`; rule 2 by a Stop hook.
  The guides above are also available as slash commands (`/plain-writing`,
  `/github-profile-authority-page`, `/commit-message`).
- **Other agents**: nothing is enforced mechanically. Follow the rules as written.
