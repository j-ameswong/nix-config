# Global standards

My defaults for every project and every agent. A project's own AGENTS.md or CLAUDE.md overrides these where they conflict.

<!--
Editing rules for this file:
- It loads into every session in every project. Keep it under about 100 lines.
- Durable personal defaults only. Project facts go in that project's AGENTS.md; procedures go in skills.
- Provider-neutral wording. Claude-only lines go in claude.md, next to this file, below its import.
- Give each rule its reason. Cut any line an agent would follow anyway.
- This is the canonical copy. nix-config's home/agents.nix links ~/.codex/AGENTS.md and ~/.config/opencode/AGENTS.md to it, and ~/.claude/CLAUDE.md to claude.md, which imports it.
-->

## Communication

## Workflow

- Project tools come from the project's `devenv.nix`. When a tool is missing, add it there instead of installing it globally (`npm -g`, `pip install`, `pacman`, `apt`), so every machine and worktree gets the same toolchain. If the project has an `.envrc`, run tools with `direnv exec . <cmd>`, because agent shells often don't load direnv on their own.
- Dev services depend on how the work is laid out. In a git worktree (`git rev-parse --git-dir` differs from `git rev-parse --git-common-dir`), run them on Unix sockets with their state kept inside the worktree, so parallel worktrees don't collide on ports or data. When working one branch at a time, use fixed TCP ports for convenience.

## Code

## Git

- Commit messages follow Conventional Commits: `type(scope): summary`, for example `fix(shell): link kitty terminfo into ~/.terminfo`. Add a body only when the summary can't carry context that is essential, and keep it to a few short lines.
- No AI co-author or "Generated with" trailers.

## Safety
