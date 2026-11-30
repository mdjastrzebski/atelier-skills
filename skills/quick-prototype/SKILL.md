---
name: quick-prototype
description: Use when the user has an idea and wants a quick prototype to see it or check that it works ("prototype this", "quick prototype", "mock this up", "spike this"). Gives working prototype-quality code after a short Q&A, and the steps to run it or find it in the app. No tests.
---

# Quick Prototype

Build the smallest thing that lets the user see or check the idea. Speed is more important than polish.

## 1. Ground yourself

Read only enough of the codebase to know where the prototype goes, how the project runs, and which patterns to reuse. If there is no codebase, select the simplest stack for the idea. Never ask what the code can answer.

## 2. Ask the key questions

- Ask 8 questions at most, all in one message.
- Ask only about decisions that change what you build: the question the prototype must answer, the main user flow, where the prototype lives, and hard constraints.
- Give options for each question and mark one as recommended.
- Decide all other details yourself and record them as assumptions.
- If the idea is already clear, or the user says "you decide", skip to step 3.

## 3. Confirm the plan

Show the plan in 3–5 bullets: what you build, where, what you fake or leave out, and the assumptions. Wait for a "go". If the user asks for changes, change the plan and show it again.

## 4. Build

- Use the shortest path that works: hardcoded data, stubs, and mocks are permitted.
- Do not write tests. Do not refactor nearby code.
- Keep the prototype separate from production code when possible, for example a new file, route, flag, or `prototype/` folder.
- Do not commit. The user decides if the prototype stays.

## 5. Run it once

Run the main flow one time with the tools you have:

- CLI or script: run the command with sample input and read the output.
- Server or API: start it in the background, send one request with `curl`, then stop it.
- Web UI: start the dev server, open the page in a browser tool, do the main flow, and take a screenshot.
- Mobile or desktop app: build it, and drive it with a simulator or screen tool if you have one.
- No tool can reach it, for example a device or a manual login: only build or type-check it. Tell the user that you did not run it.

If it fails, fix the error. If a fix needs more than a quick change, stop and tell the user what is broken.

## 6. Tell the user how to use it

Give these items:

- How to run it: the exact shell command in a fenced `bash` block, or the steps to open the feature in the app or system (URL, screen, menu, flag).
- What to try: the main flow, in 2–4 steps.
- What is fake or missing.
- Files that you added or changed.
- Next options: change the prototype, harden it with tests, or delete it.
