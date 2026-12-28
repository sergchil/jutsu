---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
disable-model-invocation: true
---

# How

<<<<<<< jutsu override
Explore the codebase to answer "how does X work?" questions. Produce architectural explanations at the level of a senior engineer onboarding onto a subsystem, enough to build a working mental model, not so much that it reads like annotated source code.

Every spawn is an `Agent` subagent with a read-only brief, which its prompt carries. Explorers get `subagent_type: Explore`, with search breadth `very thorough`, and use the `how explorer` line in `jutsu-models.md`. Every explainer gets `subagent_type: general-purpose` and uses the `how explainer` line. Each line's default is in [the runtime's Roles]({{plugin}}/skills/poteto-mode/references/runtime.md#roles). Set `model` and `effort` from that line, or from the default if the file or the line is missing. Omit both when the value is `inherit`. A role line that names a T3 target runs through `delegate_task` per [the runtime's Subagents]({{plugin}}/skills/poteto-mode/references/runtime.md#subagents).

## 1. Assess complexity
=======
Explore the codebase to answer "how does X work?" questions.
>>>>>>> upstream 5c659ccae591

If the scope is ambiguous, state your interpretation and explore. The user can redirect.

## 1. Explain

Spawn one Task subagent with `subagent_type: generalPurpose` and `readonly: true` that explores and explains in one pass. Give it the user's question and this brief:

> You are writing an architectural explanation for a senior engineer. Explore the codebase and write an explanation that a senior engineer unfamiliar with this area could read and walk away with a solid mental model. They should understand the architecture well enough to start working in it confidently. You have read-only access to the codebase.

## 2. Present

Present the subagent's output. Light edits for clarity or context from the conversation are fine. Do not substantially rewrite it.
