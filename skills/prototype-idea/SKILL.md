---
name: prototype-idea
description: Use when the user has an idea and wants a quick prototype to see it or check that it works ("prototype this", "quick prototype", "mock this up", "spike this"). Gives prototype-quality code and the steps to run the prototype or find it in the app.
---

# Prototype Idea

Build the smallest thing that lets the user see or check the idea. Speed is more important than polish.

## 1. Ask the key questions

- Ask one question per message, usually 3-5, 8 at most. Never ask what the code can answer. Decide small details yourself.
- Ask first what the prototype must prove, unless the idea already says it.
- Ask only about decisions that change what you build, for example the main flow and the tools to use.
- Cover different aspects of the idea, so that the user thinks about parts they did not consider, for example who uses the prototype, what success looks like, and the hardest case.
- When reasonable best-practice choices exist, for example which tool or library to use, give up to 3 distinct options plus "Other". Mark one option as recommended.
- When no best practice exists, for example what success looks like, ask an open question with no options.

## 2. State the assumptions

Decide all other details yourself. After the last answer, list the details as assumptions in one short message, then build.

## 3. Build

- Hardcoded data, stubs, and mocks are permitted.
- Do not write tests. Do not refactor nearby code. Do not commit.
- Put the prototype where the final code would live. Do not use a special prototype folder. If the prototype changes the running app, put the code behind a flag or on a separate route.

## 4. Run the prototype once

Run the main flow one time with the tools you have: a command, a `curl` request, a browser, or a simulator. If no tool can run the prototype, tell the user that you did not run the prototype. If a fix needs more than a quick change, stop and tell the user what is broken.

## 5. Tell the user how to use the prototype

- How to run the prototype: the exact command in a fenced `bash` block, or the steps to open the feature in the app (URL, screen, menu, flag).
- What to try, and what is fake or missing.
