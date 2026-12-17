# Skills directory

This directory holds personal agent skills that work with any agent provider. Each top-level skill folder is a standalone copy of a skill from one of the upstream source folders, rewritten so it depends on no other skill and no single provider.

## Layout

| Path | What it is | Edit it? |
|---|---|---|
| `addyosmani/` | Upstream source, a git submodule of `addyosmani/agent-skills` | No |
| `mattpocock/` | Upstream source, a git submodule of `mattpocock/skills`; the skills are in its `skills/` folder | No |
| `cursor-plugins/` | Upstream source, a git submodule of `cursor/plugins`; the pstack skills are in its `pstack/skills/` folder | No |
| Every other folder | A standalone skill, converted from one of the sources | Yes |

Never edit the upstream folders. They are the reference for later updates. Make changes in the standalone copy.

`~/.agents` is a symlink to `agents/` in the nix-config repo, which versions both this directory and the global instructions. nix-config is cloned at `~/Documents/Projects/nix-config` on the laptop (`arch`) and at `~/nix-config` on the server (`homelab-pro`). Home Manager creates every link below from `home/agents.nix`, on both machines. The links point at the checkout, so edits apply at once. Commit and push them, then pull on the other machine. A new link needs a `home-manager switch`.

All three upstream sources are submodules pinned to the commit the standalone copies were made from. To see what changed upstream, run `git submodule update --remote agents/skills/<source>` from the nix-config root, diff the skill's upstream folder against the previous pin, and carry over what's worth keeping. Commit the new pin with the updated copies. After a fresh clone or a pull that moves the submodule, run `git submodule update --init`. In the repo the folder is named `agents/`, not `.agents/`. Codex treats `<repo>/.agents/skills` as project skills, so a `.agents/` folder would load every skill twice while you work in nix-config.

This file covers only this skills directory. Global standards for every project live in `~/.agents/instructions/global.md`. That file is deliberately not named AGENTS.md, so agents that load AGENTS.md from parent folders don't pick it up a second time. Each agent reads it from its own global location instead:

| Agent | Global location | Links to |
|---|---|---|
| Codex | `~/.codex/AGENTS.md` | `instructions/global.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` | `instructions/global.md` |
| Claude Code | `~/.claude/CLAUDE.md` | `instructions/claude.md`, which imports `global.md`; Claude-only lines go below the import |

Don't put global preferences in this file, and don't put skill-repo rules in `global.md`.

## Current skills

| Skill | Upstream source | User-only | Notes |
|---|---|---|---|
| `blast-radius` | `cursor-plugins/pstack/skills/blast-radius` | Yes | Removed links to `how`, `why`, `arena` and `unslop`. |
| `bro` | `cursor-plugins/pstack/skills/bro` | Yes | |
| `grilling` | `mattpocock/skills/productivity/grilling` | No | The sub-agent lookup is optional. |
| `handoff` | `mattpocock/skills/productivity/handoff` | Yes | `argument-hint` moved into the body. |
| `in-your-own-words` | `cursor-plugins/pstack/skills/in-your-own-words` | Yes | |
| `reflect` | `cursor-plugins/pstack/skills/reflect` | Yes | Removed hardcoded Claude Code and Cursor paths. |
| `reframe` | `cursor-plugins/pstack/skills/reframe` | Yes | Says so when it can't open links. |
| `review-change` | `addyosmani/skills/code-review-and-quality` + `mattpocock/skills/engineering/code-review` | No | A merge of the two. Renamed so it doesn't collide with Claude Code's built-in `/code-review`. |
| `sharpen` | `cursor-plugins/pstack/skills/sharpen` | Yes | |
| `unslop` | `cursor-plugins/pstack/skills/unslop` | Yes | Rules renumbered 1–28. Upstream numbering has gaps, kept for other pstack skills that cite rule numbers. |

Update this table whenever you add, rename, merge, or remove a skill.

## Skill format

A skill is a folder containing `SKILL.md`, plus optional `references/` and `agents/` folders.

### Frontmatter

```yaml
---
name: skill-name                 # must match the folder name
description: What it does. Use when ...
disable-model-invocation: true   # user-only skills only
---
```

- **`name`** must equal the folder name: lowercase, with hyphens between words.
- **`description`** is the only text an agent sees when it decides whether to load the skill. Say what the skill does, then when to use it, with the phrases a user would actually say. Don't write just "Use for /skill-name".
- **Other fields.** Beyond `name` and `description`, the open Agent Skills spec only defines `license`, `compatibility`, `metadata`, and `allowed-tools`. Don't add other provider-specific fields such as `argument-hint`. Put their meaning in the body instead, for example "If the user said what the next session is for, ...". The one exception is `disable-model-invocation`, below.

### User-only skills

A skill that should run only when the user asks for it gets all three of these. Each one covers different agents:

1. **For Claude Code:** `disable-model-invocation: true` in the frontmatter.
2. **For Codex:** `agents/openai.yaml` with implicit invocation turned off:
   ```yaml
   interface:
     display_name: "Skill Name"
     short_description: "One line, under about 60 characters"
   policy:
     allow_implicit_invocation: false
   ```
3. **For every other agent:** a description that ends "Use only when the user explicitly asks ...", with example phrases.

If the upstream skill had `disable-model-invocation: true` or `allow_implicit_invocation: false`, the copy is user-only. Skills that the agent should be able to start on its own (`grilling`, `review-change`) get none of the three.

### References

Put long checklists and lookup tables in `references/<name>.md` and link them from `SKILL.md`, so they load only when needed. Name a reference by its path relative to the skill folder. When `SKILL.md` gives a reference to a sub-agent, it passes the absolute path.

## Rules for independence

A skill must work when it is the only skill installed, in any agent.

- **No dependencies on other skills.** Don't route through, call, or "see" another skill. Either copy the part you need into the skill, kept short, or cut it. A citation like "write it through `unslop`" becomes a two-line plain-writing instruction.
- **No provider-specific tool names.** Write "load the skill", not "call the Skill tool". Write "your own skills directory", not `.cursor/skills/` or `~/.claude/skills/`. Write "a plugin or package cache", not `plugins/cache/`.
- **Optional capabilities stay optional.** Sub-agents, web access, and choosing a different model all need a fallback, for example: "If your environment can start sub-agents, run each in its own; otherwise run them one at a time and write each one's results down before the next."
- **Portable commands and paths.** Give alternatives for hosts and platforms (`gh` / `glab`; `$TMPDIR`, else `/tmp`, else `%TEMP%`). Note version requirements (`git diff --merge-base` needs Git 2.30+) and give the fallback.
- **No setup skills.** Remove lines such as "tell the user to run `/setup-...`". Say how to get the input directly, or ask the user.
- **Generic examples.** Replace examples tied to one upstream project's stack (such as "Solid versus React") with the general point.
- **Name collisions.** Check that a skill's name doesn't shadow an agent's built-in command. Claude Code has built-in `/code-review`, `/simplify`, `/security-review`, `/init`, `/loop`, and `/schedule`, among others.

## Converting an upstream skill

1. Read every file in the upstream skill, including `agents/`, `references/`, and anything it links to.
2. List its dependencies: other skills it names, provider-specific frontmatter or files, hardcoded paths, setup steps, and capabilities it takes for granted.
3. If a symlink exists, replace it with a real folder (`unlink <name> && mkdir <name>`). Never `rm -r` a symlinked path with a trailing slash, because that deletes the target's contents.
4. Write the copy, following the format and independence rules above. Keep the upstream wording wherever it is already independent.
5. Check it with the commands in "Checks" below.
6. Add or update its row in "Current skills".

## Merging two skills

This is what worked for `review-change`:

- **Take the process from one and the checks from the other.** `mattpocock/code-review` had the better procedure: a pinned diff, finding the spec and the standards, and separate lenses run in isolation. `code-review-and-quality` had the better checks: correctness, security, verifying findings against the code, severity labels, and mutation probes.
- **Resolve conflicts explicitly** and say how. Here, Pocock's "never re-rank across axes" met Osmani's "lead with what matters". The result: findings stay under their own lens, sorted by severity, with one must-fix Blockers line at the top.
- **Fill the gaps neither source covers.** Pocock's review had no bug-hunting axis at all.
- **Cut process written for human teams**, such as "respond within one business day", along with sections that repeat others (the Red Flags list).
- **Order steps so that parallel work can't collide.** The mutation probe edits files, so it runs after the parallel lens workers finish.

## Checks

Run these from this directory after any change:

```bash
# No symlinks should remain at the top level
find . -maxdepth 1 -type l

# Frontmatter: name matches the folder, and no fields outside the allowed set
python3 - <<'EOF'
import glob, os, re
allowed = {'name', 'description', 'license', 'compatibility', 'metadata', 'allowed-tools', 'disable-model-invocation'}
for p in sorted(glob.glob('*/SKILL.md')):
    d = os.path.dirname(p)
    fm = open(p).read().split('---')[1]
    keys = {l.split(':')[0] for l in fm.splitlines() if re.match(r'^[\w-]+:', l)}
    name = re.search(r'^name: (.*)$', fm, re.M).group(1)
    print(f"{d:20} name_ok={name == d} extra={sorted(keys - allowed) or '-'}")
EOF

# Every agents/openai.yaml parses, and user-only skills agree in both files
for f in */agents/openai.yaml; do python3 -c "import yaml; yaml.safe_load(open('$f'))" || echo "BAD $f"; done
grep -l 'disable-model-invocation: true' */SKILL.md | xargs -n1 dirname | while read s; do
  grep -q 'allow_implicit_invocation: false' "$s/agents/openai.yaml" 2>/dev/null || echo "missing openai.yaml policy: $s"
done

# Global instructions are linked into every agent
for l in ~/.codex/AGENTS.md ~/.config/opencode/AGENTS.md; do
  [ "$(readlink -f "$l")" = "$(readlink -f ~/.agents/instructions/global.md)" ] || echo "BROKEN global link: $l"
done
grep -qx '@~/.agents/instructions/global.md' ~/.claude/CLAUDE.md || echo "MISSING import in ~/.claude/CLAUDE.md"

# No leftover links to other skills or to one provider (review every hit; some are legitimate)
grep -rn -i -E 'argument-hint|\.cursor/|plugins/cache|Skill tool|setup-matt|setup-pstack' \
  $(find . -maxdepth 1 -mindepth 1 -type d ! -name addyosmani ! -name mattpocock ! -name cursor-plugins)
```
