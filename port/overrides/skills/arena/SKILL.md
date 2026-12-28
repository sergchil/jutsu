---
name: arena
description: "Spawn N parallel candidates at the same task, pick a base, graft the strongest parts of the losers into it. Use for /arena, 'arena this', 'throw it in the arena', or when one attempt at a non-trivial artifact would lock in the wrong shape."
disable-model-invocation: true
---

# Arena

Open a todolist with one entry per phase (Frame, Fan out, Cross-judge, Pick, Graft, Verify) before launching anything.

## Phase A: Frame

Every candidate gets the same prompt, so the prompt is the contract.

1. State the artifact each candidate is producing.
2. Derive the rubric, 3-6 concrete gradeable criteria for what success looks like on *this* task. It is the picker's tool in Phase D. Candidates only see the task.
<<<<<<< jutsu override
3. Pick the runners. Use the `arena runners` line in `jutsu-models.md`, setting each seat's `model` and `effort` from its entry. If the file or that line is missing, run one each on the line's defaults in [the runtime's Roles]({{plugin}}/skills/poteto-mode/references/runtime.md#roles). An `inherit` entry in this line or the cross-judge line means the parent model, so omit `model` and `effort` for it. An entry that names a T3 target runs through `delegate_task` per [the runtime's Subagents]({{plugin}}/skills/poteto-mode/references/runtime.md#subagents). If a T3 entry cannot run (outside T3, or its provider is off in T3's settings), run that seat on its line's Claude default and say the panel lost its cross-family seat. Spawn more runners when the arena covers multiple design directions. Use the same model N times when the work is generation-bound rather than judgment-sensitive.
4. Give each candidate its own output location (a git worktree from your HEAD where possible, created before you spawn per [the runtime's Isolation]({{plugin}}/skills/poteto-mode/references/runtime.md#isolation), otherwise `/tmp/arena-<slug>/candidate-<n>/`), per the **separate-before-serializing-shared-state** principle (`{{plugin}}/principles/principle-separate-before-serializing-shared-state.md`). Do not use `Agent` `isolation: "worktree"`. It branches from the remote default branch. A seat that runs through `delegate_task` gets `isolation: "worktree"` instead, which starts from your local commit without uncommitted edits, so commit what the seats need first.
=======
3. Pick the runners from the `arena runners` line in `~/.cursor/rules/pstack-models.mdc`, by default `claude-fable-5-2-high`, `claude-opus-5-5-high-fast`, and `gemini-4-neon-xhigh`. An `auto` or `inherit-parent` entry is the parent model, so omit `model` and spawn `generalPurpose`. If the Task tool rejects a slug, use the nearest valid slug of the same family or drop the seat, keep at least two runners, and say so. Families go by prefix, and the longest match wins: `claude-fable-*`, `claude-*`, and `gemini-*`, after dropping a leading `cursor-`. Any other slug's family is its text before the first hyphen. Spawn more for multiple design directions, and repeat one model when the work is generation-bound, not judgment-sensitive. Pick each subagent's reasoning level per the Subagents section of the **poteto-mode** skill.
4. Give each candidate its own output location (a git worktree where possible, otherwise `/tmp/arena-<slug>/candidate-<n>/`), per the **separate-before-serializing-shared-state** principle skill.
>>>>>>> upstream 5c659ccae591

## Phase B: Fan out

Spawn all N subagents in one message with `run_in_background: true` and each seat's `model` and `effort`, each with the task, the path to the shared grounding, its own output path, and instructions to produce the artifact and a short rationale naming the alternatives it considered and what it rejected. Never put `$(...)` or shell-expanding backticks in a brief a candidate pastes into a command.

If a candidate produces no output, proceed with N-1 and note the dropout.

## Phase C: Cross-judge

<<<<<<< jutsu override
With one runner there is nothing to compare. Skip Phase C and Phase E, read the one candidate yourself against the rubric in Phase D, and verify it in Phase F. This is the default for `architect`, which runs one runner.

After all Phase B candidates complete, choose one model from the `arena cross-judge pool` line in `jutsu-models.md`. If the file or that line is missing, choose from the line's defaults in [the runtime's Roles]({{plugin}}/skills/poteto-mode/references/runtime.md#roles). Prefer a non-Claude T3 target when the pool has one, else a different model family from the parent's. When the judge and the parent are both Claude models, as with the defaults, record in the synthesis note that they share one vendor, per the Model diversity note in the runtime's Roles. Spawn one judge subagent on that model with a read-only brief, at `high` effort or above. It sees the rubric and the candidates by path label, scores each criterion, and recommends a base with rationale. It runs in parallel with your reading in Phase D. Don't spawn it while candidates are still writing.
=======
After all Phase B candidates complete, spawn one readonly judge from the `arena cross-judge pool` line in `~/.cursor/rules/pstack-models.mdc`, by default `claude-opus-5-5-high-fast`, `gemini-4-neon-xhigh`. The judge is never from the parent's vendor, and Fable counts as Claude for that check, so use the first entry from another vendor. An `auto` or `inherit-parent` entry is the parent model. If you do not know the parent's model, use the first real slug and say that the vendor check did not run. If the Task tool rejects a slug, use the nearest valid slug of the same family, then the next such entry, or skip the judge, and say so. While you read in Phase D, the judge scores each candidate, by path label, on each rubric criterion and recommends a base.
>>>>>>> upstream 5c659ccae591

## Phase D: Pick a base

Read every candidate end to end before picking. Score each against the rubric criterion by criterion, not on holistic feel, and compare with the cross-judge when Phase C ran one. Agreement on the base confirms the pick. Disagreement means one of you is biased or the rubric was ambiguous. Read both rationales before deciding.

Pick the base a future maintainer can extend most easily without breaking invariants. When two feel tied, prefer the cleaner boundary or smaller API, per the Laziness Protocol (`{{plugin}}/principles/principle-laziness-protocol.md`).

## Phase E: Graft

Walk each losing candidate once more for what is worth porting into the base, usually one or two things per candidate, not most of it. Fold each graft in by hand, per the **redesign-from-first-principles** principle (`{{plugin}}/principles/principle-redesign-from-first-principles.md`), so the result stays coherent under one mental model. Don't paste mechanically.

If the candidates converge on one shape, that is strong agreement. Note it, and whether the runners shared one vendor, and ship the consensus shape. No graft is needed. If they wildly diverge, Phase A was under-specified. Reframe and re-run rather than averaging the divergence.

## Phase F: Verify

Verify the synthesized artifact like any other output, per the **prove-it-works** principle (`{{plugin}}/principles/principle-prove-it-works.md`). If verification finds a problem the arena missed, either Phase A was wrong (re-frame and re-run) or a candidate caught it and you missed the graft (go back to Phase E). Don't paper over it.

## Outputs

<<<<<<< jutsu override
One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict, each graft with its source candidate, what was rejected and why, any convergence or dropouts, the model and effort each seat and the judge actually ran at, and the verification result.
=======
One synthesized artifact, with a short synthesis note alongside naming the base and why, the cross-judge's verdict or that Phase C skipped the judge, each graft with its source candidate, what was rejected and why, any convergence or dropouts, and the verification result.
>>>>>>> upstream 5c659ccae591
