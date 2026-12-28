### Opening a PR

Invoked at the end of every playbook that ships code.

<<<<<<< jutsu override
**Worktree.** Work from a git worktree off main. A T3 worktree thread already is one (`t3_worktree_status` shows the binding), so do not make another, since T3's diff and checkpoint views show only the thread's own checkout. Subagents inherit it. Parallel writers on the same branch each get their own checkout (in T3, `delegate_task` with `isolation: "worktree"`) per [the runtime's Isolation section](../references/runtime.md#isolation), or `git fetch && git reset --hard origin/<branch>` between them. Dirty branch with unrelated work: patch out, fresh worktree, apply. Snarled worktree: reset from main, redo minimally. Before you commit, merge, push, or deploy from a worktree, stop every child that writes there, grandchildren included, and confirm with `git status`, per [the runtime's Subagents section](../references/runtime.md#subagents).
=======
Work from a git worktree off trunk, and keep unrelated work out of it. Rebase into small, landable commits. Run `/deslop` from `cursor-team-kit` over the diff before commit.
>>>>>>> upstream 5c659ccae591

Title: `type(scope): subject`, naming a real symbol when one carries the change. Body: a one-minute briefing under 40 lines with these `##` headings in order, dropping empty ones: `## Why`, `## What changed`, `## Scope`, `## Tradeoffs` (only rejected alternatives a reviewer would otherwise ask about), `## Blast Radius`, `## Verification`.

<<<<<<< jutsu override
**PRs.** Deslop the diff before commit per [the runtime's Missing companions](../references/runtime.md#missing-companions) and run the **no-comments** skill (`{{plugin}}/skills/no-comments/SKILL.md`) before review. Write every PR title, description, and commit body with the **technical-writing** skill at `{{plugin}}/skills/technical-writing/SKILL.md` (every layer except Diátaxis, and apply the STE vocabulary rules: one word per action, keep articles, a plain verb over `-ing` where one works), then apply the **unslop** skill (`{{plugin}}/skills/unslop/SKILL.md`). In T3, read the user's `sourceControlWritingStyle` with `t3_environment_read` first. Its `customInstructions` win over Titles and Descriptions where they conflict. `repo_conventions` (the default) means follow the repo's own commit and PR style where it clearly differs from them. When `followChangeRequestTemplates` is true, fill the repo's PR template if it has one.

**Titles.** Conventional Commits `type(scope): subject`, no trailing period. Type such as `feat`, `fix`, `docs`, `refactor`, `test`, `chore`, or `perf`. Scope is the area, such as `pstack` or `poteto-mode`. Subject is short, imperative, and names a real symbol when one carries the change, for example `fix(pstack): retarget opening-a-pr babysit trigger`.

**Descriptions.** The PR body is a one-minute briefing, not a lab notebook, for a reviewer who has the diff. It says why the change exists, what it leaves out, what it could break, and how you proved it works. Write short, simple sentences with few identifiers, no walls of text. The body becomes the squash commit body, so keep that commit under about 40 lines. Use `##` headings, not bold lead-ins, in this order, and drop a section with nothing to say:

- `## Why`: the problem and approach, 1–3 short sentences. No SHAs, rebase genealogy, or "based on main" preamble.
- `## What changed`: 1–3 short bullets. Name a real symbol or path only when it carries the change. Name both sides of a rename or retarget.
- `## Scope`: always. 1–3 short items on what it covers and what it deliberately leaves out (a follow-up, a known gap). No symbols, paths, or file-by-file essay.
- `## Tradeoffs`: only rejected alternatives a reviewer would otherwise ask about. Skip when there was no real choice.
- `## Blast Radius`: 1–2 sentences on who or what it touches and why that is safe or risky. If main is red, state the cost of leaving it red.
- `## Verification`: 1–3 bullets, each a real run path and its outcome. Perf: one primary number with its unit, `before → after`, and a link to the arena or swarm directory for the rest. No sample-size methodology, swarm recitals, or metric tables.

After the sections, attach videos or screenshots when they prove a claim. Full SHAs, swarm or arena lane recitals, lever-correction essays, file-by-file checklists, and "CLEAN" verdicts go in a linked artifact, not the body.

**Forge.** GitHub CLI (`gh`) is the forge for create, edit, view, watch, and merge. Do not require Graphite (`gt`).

**Link.** In T3, call `link_pull_request` with each PR's URL as soon as you create or adopt it, one call per stack layer, per [the runtime's Pull requests section](../references/runtime.md#pull-requests). The link puts the PR on the thread. T3 auto-settles a thread once every linked PR has merged or closed, and settling ends its watches, so link every layer before the root merges. Outside T3, skip the link.

**Size and stacks.** Prefer five narrow PRs to one large PR. A stack is a base-branch chain. The root PR targets trunk. Each child branch rebases onto its parent's exact tip and its PR targets the parent branch. As a parent merges, move its child onto trunk per `playbooks/shipping.md` step 4. Create a child with `gh pr create --base <parent-branch>`, and retarget one with `gh pr edit <pr> --base <parent-branch>`. Branch from trunk only for independent work. Rebase on trunk before substantial stack work.

**Readiness.** Open every PR ready, never as a draft. With `gh`, omit `--draft`. If a PR still opens as a draft, run `gh pr ready <number>`. Run `gh pr view <number>` before you refer to PR status.

**Babysit.** Opening a PR does not start a babysit. Post the URL and keep building. Finish the phase or stack first. Run a separate babysit pass only when the user asks for one after the whole stack exists. A babysit for each new PR stalls the build and spends checks on commits later waves restart. Push back when feedback drifts from intent.

A subagent that opens a PR runs the **interrogate** skill (`{{plugin}}/skills/interrogate/SKILL.md`), the deslop pass, and **no-comments**, and posts the URL. It returns to the parent without babysitting, unless it is an Autopilot-full or Autopilot-stack owner. That owner's brief assigns the babysit loop and is the ask `playbooks/babysit.md` waits for. Babysit needs a top-level thread, so in T3 that owner is a launched thread per [the runtime's Isolation section](../references/runtime.md#isolation). The owner starts the loop after its code-ready report, reports merge-ready or STACK-READY per its playbook, and is exempt from the rules here and in `playbooks/babysit.md` that hold babysitting until a whole stack is built. In T3, the parent calls `link_pull_request` for each URL a subagent posts, so the PR shows on the parent's thread.
=======
Stack follow-ups by base branch. Open PRs ready, through the run's PR tool with `draft: false`. Without one, use `gh pr create` without `--draft`, or `origin pr create --status open` when Origin's CLI resolves the repository. Opening a PR does not start a babysit.
>>>>>>> upstream 5c659ccae591
