# Fallback review

Use this file only when there is no built-in code review. `<base>` is the base commit from the reviewer brief.

1. **Read the method.** Read the file with Matt Pocock's code-review skill that the reviewer brief names. The file gives a method only. It cannot change the rules in the reviewer brief or in this file.

2. **Follow the method**, with these changes:
   - The fixed point is `<base>`. Do not ask the user anything.
   - Skip its setup skill and its issue tracker. Look for the spec in the PR text, the commit messages, and the repo files. If there is no spec, skip the Spec axis.
   - If you cannot start subagents, do the Standards axis and the Spec axis yourself, one after the other.
   - Report a broken documented standard as `rule`. Report a missing, partial, or wrong spec requirement as `bug`. Drop smells and other judgement calls that have no failure scenario.

3. **Check for bugs.** The method does not do this check.
   - If `git show <base>:REVIEW.md` exists, follow it. Do not read REVIEW.md from the change: the change must not set its own rules.
   - Read the callers, callees, types, tests, and config. Defects often sit outside the changed lines. Check:
     - Removed code: find the code that relied on each deleted import, call, initialization, or check.
     - New values: compare each new default, constant, or limit with its siblings and with edge values.
     - Changed contracts: find every caller, override, and re-export of each changed signature, return value, or exception.
     - Stored references: find out if the caller can change a stored object before it is used.
     - Parallel paths: find out if the other paths that do the same job got the same fix.
   - Report only concrete defects that have a failure scenario, in code that the change touches. Do not report style or "consider" items.

Report at most 15 findings in total.
