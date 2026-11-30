---
name: handoff-task
disable-model-invocation: true
description: Use when the user wants to hand off one or more tasks from this session to other agents. Gives one self-contained, copy-ready prompt for each task.
---

# Handoff Task

Turn this session's context into one prompt for each task. Each prompt is for an agent that did not see this session.

## 1. Get the tasks

If the user gave tasks as arguments, use them. Otherwise, list the open tasks from this session as one-line items and ask the user which ones to hand off. Confirm the final list.

## 2. Collect context

For each task, find in this session: the goal, decisions and their reasons, the user's corrections and preferences, constraints, rejected approaches and why they failed, relevant files and commands, and open questions.

## 3. Filter

Keep an item only if the next agent would act differently without it. Mark each item as "user said" or "agent inferred". Copy shared context into each prompt that needs it.

## 4. Verify

Make sure that the paths, names, and commands still exist in the code. Remove stale items. If early context was lost to compaction, tell the user what may be missing.

## 5. Link the tasks

If the tasks depend on each other or touch the same files, add this to each prompt, for example "start after task 2 merges" or "do not edit `foo.ts`".

## 6. Present

Make the prompts the last output, with no text after them. For each task:

- a heading such as `### 1. <task title>`
- one line, outside the block, with the recommended model and effort and a short reason, for example "**Run with:** `sonnet`, medium effort. The task is well defined and touches one module."
- one block fenced with four backticks and tagged `markdown`, not indented, with only the prompt inside

Each prompt has these sections: Goal, Context, Decisions, Constraints, Do not, Relevant files, Done when, Open questions. Omit empty sections. Include all relevant context, at any length: the user will not read the prompt, so do not shorten it for a human reader. Do not refer to "this session" or "as discussed".

To choose the model, use standard (`sonnet` / `terra`) for clear, well-scoped tasks and strong (`opus` / `sol`) for design work, ambiguity, or wide changes. Recommend frontier (`fable` / `astra`) only when a strong model is likely to fail, and say why. Set effort from low (mechanical edits) to high (hard debugging or design).
