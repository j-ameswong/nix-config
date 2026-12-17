---
name: review-change
description: Review a code change (a branch, pull request, commit range, uncommitted work, or a pasted diff) before it merges. Examines it through separate lenses (spec fidelity, correctness, repo standards and design, and security/performance where relevant), checks each finding against the surrounding code, and reports severity-labelled findings with a merge verdict. Use when asked to review a diff, PR, branch, or "the changes since X"; when checking code written by yourself, another agent, or a human; or before merging, even when the diff is small or pasted inline and looks quick to read.
---

# Code Review

Review a change through separate lenses, verify every finding before reporting it, and end with a verdict the author can act on.

**Approval standard.** Approve a change when it clearly improves overall code health, even if it isn't how you would have written it. Block for defects, broken standards, and structure made worse, not for taste.

**Review only.** Report findings. Don't edit the code under review unless asked.

## 1. Pin the target

Work out exactly what is being reviewed:

- **A ref the user names** (SHA, branch, tag, `main`, `HEAD~5`): that is the base.
- **A PR/MR number or URL:** fetch its diff, description, base, and head with the host's CLI (e.g. `gh pr view --json ...` / `gh pr diff`, `glab mr view` / `glab mr diff`), or ask the user to paste them.
- **A pasted diff or named files:** review them as given. Skip the git steps that need a repo.
- **Nothing named:** on a feature branch, use the merge-base with the default branch. Otherwise, review uncommitted changes against `HEAD`. State the assumption in the report. If both are empty, ask.

For a git base:

```bash
git rev-parse --verify '<base>^{commit}'               # fail fast on a bad ref
git --no-pager diff --merge-base <base>                # committed + uncommitted changes
git ls-files --others --exclude-standard               # untracked files: review them too
git --no-pager log --format='%h %s%n%b' <base>..HEAD   # commits and their messages
git --no-pager diff --merge-base <base> --numstat      # size per file
```

`--merge-base` needs Git 2.30+. On older Git, use `git diff $(git merge-base <base> HEAD)`.

**Stop here** on a bad ref or an empty diff. Never let one surface later inside the lenses.

## 2. Gather context

**The spec.** Look in this order:
1. Issue references in commit messages or the PR description (`#123`, `Closes #45`, `!67`). Fetch them with whatever tracker access you have (a CLI such as `gh issue view`, an integration, or ask the user to paste them).
2. A path the user passed.
3. A spec document under `docs/`, `specs/`, `rfcs/`, or similar that matches the branch or feature name.
4. The PR description itself, if it states requirements.

If you find nothing, ask once. If there is no spec, the Spec lens reports "no spec available", and the Correctness lens judges the change against its stated intent.

**The standards.** Find every file that documents how code here should be written. `CODING_STANDARDS.md` and `CONTRIBUTING.md` must be on the list if they exist. Also look for style guides, architecture decision records, and agent instruction files (`AGENTS.md` and similar). Note which linters, formatters, and type checkers are configured, because their rules are already enforced and the lenses skip them.

**The author's verification story.** Note what the author says they ran or checked, and which tests the change adds or touches.

## 3. Run the lenses

| Lens | Question | Runs |
|---|---|---|
| **Spec** | Does it do what was asked, no less and no more? | When a spec exists |
| **Correctness** | Does it behave correctly, including on paths the spec never mentioned? | Always |
| **Standards & Design** | Does it follow this repo's standards and leave the structure better? | Always |
| **Security & Performance** | Does it open a hole or add a bottleneck? | When the diff touches external input, auth, secrets, personal data, file paths, network calls, queries, hot loops, UI rendering, or dependency manifests |

**Keep the lenses isolated.** A change can pass one lens and fail another. It can follow every standard and build the wrong thing, or do exactly what the issue asked while breaking the project's conventions. A single blended pass lets the obvious strength of one lens hide the failure of another.

- **If your environment can start sub-agents** or other fresh-context workers, run each lens in its own worker, all in parallel, and wait for every report. A worker knows nothing you haven't given it, so its prompt must include:
  - the diff commands (or the diff itself) and the commit list;
  - the lens brief below, in full;
  - the shared rules in §4, in full;
  - what that lens needs: the spec contents, the list of standards files, or the absolute path to this skill's `references/` directory.
- **If you can't start workers**, or the diff is under about 100 lines, run the lenses one at a time in your own context. Write each lens's findings down before you start the next.
- If you can pick a different model for the workers than the one that wrote the code, do: different models miss different things.

### Spec lens

> Compare the diff against the spec. Report:
> (a) **Missing/partial:** requirements the spec asks for that are absent or incomplete.
> (b) **Unrequested:** behaviour the spec didn't ask for (scope creep, speculative extras).
> (c) **Wrong:** requirements that look implemented, but where the implementation behaves differently from what the spec says.
> Quote the spec line for every finding.

### Correctness lens

> Find ways the change behaves incorrectly. For each changed function or block, trace:
> - **Edge cases:** null/undefined, empty, zero, negative, boundary values, very large input, unicode.
> - **Error paths:** what happens when a call fails, times out, or returns partial data. Are errors swallowed, or do they leave state half-written?
> - **State and concurrency:** races, ordering assumptions, stale state, idempotency, retries.
> - **Logic slips:** off-by-one errors, an inverted condition or wrong operator, wrong variable, leaked resources.
> - **Callers:** search for every call site of each changed signature or behaviour, and check that none breaks.
>
> Then the tests. Do tests exist for the change, and do they test behaviour rather than implementation details? Do they cover the edge cases above? Would they fail if the change regressed? List the specific conditions the change adds that no test appears to exercise (these go to the mutation probe in §5). A bug fix without a regression test is a finding.

### Standards & Design lens

> Check the diff against three sources, in priority order.
>
> **1. Documented repo standards** (files listed below). Cite the file and the rule for each breach. These can be hard violations. Skip anything a configured linter, formatter, or type checker already enforces.
>
> **2. Design questions:**
> - Does it follow the existing patterns? If it adds a new one, is that justified?
> - Does a refactor reduce complexity or only move it around? Count the concepts a reader must hold to follow the change. If the "cleaner" version leaves that count unchanged, it isn't cleaner. Prefer the restructuring that makes branches, modes, or layers disappear, and prefer deleting an abstraction to polishing it.
> - Is a new conditional bolted onto an unrelated flow? That is a design smell, not a nit. A "temporary" branch is usually permanent.
> - Has feature-specific logic leaked into a shared or general-purpose module? Does the change add a near-duplicate of an existing helper? Search for one before reporting.
> - Are type boundaries explicit, or do `any`/`unknown`, casts, needless optionals, and silent fallbacks paper over an unclear invariant?
> - Do dependencies between modules flow the right way (no cycles, no lower layer importing a higher one)?
> - Is the control flow plain (no nested ternaries, deep callback chains, or clever tricks)? Could it be done in far fewer lines?
> - Does the change grow a file that is already large (around 1000 lines)? Then it should decompose first and add after.
> - **Dead code:** list anything the change left unreachable or unused, plus compatibility shims, `_unused` variables, and commented-out code, each with its location.
> - Do comments explain intent that isn't obvious, without narrating obvious code?
>
> **3. Smell baseline** (Fowler, *Refactoring*, ch. 3). It applies even when the repo documents nothing. Each smell is always a judgement call, so label it "possible <smell>". A documented repo standard overrides the baseline: if the repo endorses something below, suppress it.
> - **Mysterious Name:** a name that doesn't reveal what the thing does or holds. → Rename it. If no honest name comes, the design is murky.
> - **Duplicated Code:** the same logic shape in more than one hunk or file. → Extract the shared shape and call it from both places.
> - **Feature Envy:** a method that reaches into another object's data more than its own. → Move it onto the data it envies.
> - **Data Clumps:** the same few fields or params keep travelling together. → Bundle them into one type.
> - **Primitive Obsession:** a primitive or string standing in for a domain concept. → Give the concept its own small type.
> - **Repeated Switches:** the same `switch`/`if` cascade on the same value, in several places. → Use polymorphism, or one map both sites share.
> - **Shotgun Surgery:** one logical change forces scattered edits across many files. → Gather what changes together into one module.
> - **Divergent Change:** one module edited for several unrelated reasons. → Split it so each module changes for one reason.
> - **Speculative Generality:** abstraction, parameters, or hooks for needs the spec doesn't have. → Delete them, and inline until a real need shows.
> - **Message Chains:** long `a.b().c().d()` navigation the caller shouldn't depend on. → Hide the walk behind one method.
> - **Middle Man:** a class or function that mostly delegates onward. → Cut it and call the real target directly.
> - **Refused Bequest:** a subclass or implementer that ignores most of what it inherits. → Drop the inheritance and use composition.
>
> **For every structural finding, propose the fix as well as the problem.** Name the restructuring, such as: replace a conditional chain with a typed model or an explicit dispatcher; collapse duplicate branches into one flow; separate orchestration from business logic; move feature logic into the module that owns the concept; reuse the canonical helper; make a type boundary explicit so the branching downstream disappears; split a large file into focused modules. Prefer the fix that removes moving pieces over one that spreads the same complexity around.

### Security & Performance lens

> **Security.**
> - Is data from outside the system (users, APIs, files, environment, logs, LLM output) validated at the boundary before use?
> - Is anything open to injection (SQL, shell, path, template)? Is output encoded against XSS?
> - Does every new endpoint and resource access check authentication and authorization (ownership, not just login)?
> - Are secrets kept out of code, logs, and error responses?
> - Are server-side fetches and redirects allowlisted?
> - Are destructive file operations contained to an allowed root?
>
> **Performance.**
> - Look for N+1 queries; unbounded loops, queries, or fetches; and list endpoints without pagination.
> - Look for blocking work in request handlers or on the UI thread, large allocations in hot paths, and unnecessary re-renders.
> - Check that new query shapes have the indexes they need, and that caches have bounds and keys that include everything the result varies on (such as the user or tenant).
> - Quantify where you can: "one extra query per item: 50 queries at the default page size" beats "could be slow".
>
> **Dependencies** (when manifests or lockfiles change).
> - For a new dependency: does the existing stack already solve this? Check size, maintenance activity, licence compatibility, and known vulnerabilities (with the ecosystem's audit tool).
> - For an upgrade: read the changelog, since semver is a promise the maintainer may not have kept; for a major version, read the migration notes. Prefer one package per change.
> - Review the lockfile diff, including transitive changes. Flag a lockfile that is hand-edited or left uncommitted.
>
> For depth, read only the relevant sections of `references/security-checklist.md` and `references/performance-checklist.md`.

## 4. Shared rules (include in every lens prompt)

- **Verify before reporting.** Check each candidate against the callers, guards, types, and tests that reach the changed code, and drop it if they rule it out. Read the code around a hunk, not just the hunk.
- **Regression or pre-existing?** Label defects that already exist at the base `(pre-existing)`. They don't block this change.
- **Zero findings is a valid result.** Say "No findings" explicitly. Never invent findings to look thorough.
- **Label every finding with a severity:**

  | Label | Meaning | Author action |
  |---|---|---|
  | **Critical** | Security hole, data loss, broken functionality | Blocks merge |
  | **Required** | Defect, spec gap, standards breach, structure made worse | Fix before merge |
  | **Consider** | A worthwhile improvement | Optional |
  | **Nit** | Formatting or minor style | Ignorable |
  | **FYI** | Context only | None |

- **Give evidence for every finding:** `path:line`, the quoted code, the spec line or standard rule where the lens calls for one, and a concrete fix.
- **Be direct.** Don't soften a real bug into "might be a minor concern", and don't bury it under nits. A few high-conviction findings beat a long list. If there is one structural problem and ten nits, the structural problem is the review.

Finding format:

```
[Required] src/orders/sync.ts:88: `attempt` is declared outside the per-order loop, so after the first failure every later order gets zero retries.
  > let attempt = 0;
  Fix: move the declaration inside the loop.
```

## 5. Verify the verification

After the lenses report:

- **Confirm you're testing the reviewed code.** `git status --porcelain` should show only the expected changes, and `git rev-parse HEAD` should match the reviewed head. Name that ref in the report. A working copy can hold another session's uncommitted edits, so evidence from it may describe code that isn't in the change. If the change isn't checked out locally, say the tests were not run. Don't run them against the wrong code.
- **Run the project's own checks** (build, tests, type checker, linters) as the repo configures them: package scripts, Makefile, task runner, or CI config. Keep exit codes and stderr. A failing analyser is not an empty findings list.
- **Mutation-probe the untested conditions** the Correctness lens listed, or the key conditionals the change adds. Copy the file, invert one condition (drop a negation, swap `&&` for `||`, shift a boundary), run the relevant tests, restore the file from the copy, and confirm `git diff` matches its earlier output. A mutation that stays green is a **Required** finding: name the missing test case. Do this after the lens workers finish, so they never read a mutated file.
- **Compare against the author's story.** Check what tests were run, whether the build passed, whether manual checks were done, whether there are screenshots for UI changes and before/after numbers for performance claims. A claim without evidence is a finding.

**Change-level checks** (yours, not a lens's):
- **Size:** about 100 changed lines is good, about 300 is fine if it's one logical change, and about 1000 or more should be split. Splits can be stacked changes, groups of files per reviewer, shared code first and consumers after, or vertical slices of the feature. Exceptions are pure deletions and mechanical refactors, where the reviewer only checks intent.
- **Mixed purposes:** a change that refactors existing code *and* adds behaviour is two changes.
- **Description:** each commit message or PR description should stand on its own, with a short imperative first line and a body explaining what and why. "Fix bug", "WIP", and "address comments" are Nits.

## 6. Report

```markdown
## Review: <title or target>
Reviewed: <base>..<head SHA> · <N> files · +<added> −<deleted> · Spec: <source | none>

**Verdict:** Approve | Approve with comments | Request changes
**Blockers:** <one line per Critical/Required finding, naming its lens | none>

## Change
<size, split advice, mixed purposes, description quality | no issues>

## Spec
## Correctness
## Standards & Design
## Security & Performance
<or: "Not run: the diff touches no <surfaces>">

## Verification
<ref checked, commands run and results, mutation probes, gaps in the author's evidence>

**Summary:** Spec <n> · Correctness <n> · Standards & Design <n> · Security & Performance <n>. Worst per lens: <one each>.
```

- **Keep each lens under its own heading**, sorted by severity within that lens. Don't merge findings across lenses, and don't crown one worst issue overall: the separation is what stops one lens from masking another. If two lenses report the same root cause, keep it under the lens that owns it and cross-reference it from the other. The Blockers line is a must-fix list, not a ranking.
- **Verdict:** *Request changes* if any Critical or Required finding is a regression. *Approve with comments* if only Consider, Nit, or FYI findings remain. Pre-existing defects never block; suggest tracking them in an issue.
- **Don't accept "I'll clean it up later"** for a Required finding. It gets fixed in this change, or tracked in an issue with an owner.
- **When the author disagrees,** re-check with their context. Technical facts and data beat opinion, the repo's style guide beats preference, and design is judged on engineering principles. If they're right, say so and withdraw the finding.

## Common rationalizations

| Rationalization | Reality |
|---|---|
| "The diff is small, I can eyeball it" | Small diffs still break callers, skip error paths, and bolt branches onto unrelated flows. Run the lenses. |
| "It works, the tests pass" | Tests show the paths someone thought of. They don't catch spec gaps, design regressions, or security holes, and a mutation probe often shows they wouldn't catch a regression either. |
| "I wrote it, so I know it's correct" | Authors are blind to their own assumptions. Review your own code as if a stranger wrote it. |
| "AI-generated code is probably fine" | It needs more scrutiny, not less: it is fluent and plausible even when wrong. |
| "The refactor makes it cleaner" | Moving complexity isn't reducing it. If a reader holds the same number of concepts, the structure didn't improve. |
| "It's just a version bump" | A bump is a behaviour change you didn't write. Read the changelog. |
| "LGTM" | Approval without evidence of review helps no one. Name what you checked. |
