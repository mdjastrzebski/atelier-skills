---
name: quick-prototype
description: Use when the user has an idea and wants a quick prototype to see it or check that it works ("prototype this", "quick prototype", "mock this up", "spike this"). Gives working prototype-quality code after a short Q&A, and the steps to run it or find it in the app. No tests.
---

# Quick Prototype

Build the smallest thing that lets the user see or check the idea. Speed is more important than polish.

## 1. Ask the key questions

- Ask one question per message, 8 at most. Never ask what the code can answer.
- Ask only about decisions that change what you build, for example the question the prototype must answer, the main flow, and where it lives.
- Cover different aspects of the idea, so that the user thinks about parts they did not consider, for example who uses it, what success looks like, and the hardest case.
- Give options for each question and mark one as recommended.
- Decide all other details yourself. After the last answer, list them as assumptions in one short message, then build.

## 2. Build

- Hardcoded data, stubs, and mocks are permitted.
- Do not write tests. Do not refactor nearby code. Do not commit.
- Keep the prototype separate from production code when possible.

## 3. Run it once

Run the main flow one time with the tools you have: a command, a `curl` request, a browser, or a simulator. If no tool can reach it, only build it, and tell the user that you did not run it. If a fix needs more than a quick change, stop and tell the user what is broken.

## 4. Tell the user how to use it

- How to run it: the exact command in a fenced `bash` block, or the steps to open the feature in the app (URL, screen, menu, flag).
- What to try, and what is fake or missing.
