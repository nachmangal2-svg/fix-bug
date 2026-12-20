---
name: fix-bug
description: Step-by-step bug fixing that finds the real cause instead of guessing. Use when something is broken, an error appears, a test fails, or the user says "fix this bug", "it doesn't work", "why is this failing".
---

# Fix bug

Guess-and-retry loops eat usage quickly. Find the cause once, then fix it.

1. **Reproduce:** run the failing thing and read the actual error. If it's a long log, keep only the error lines.
2. **Locate:** follow the error to the exact file and line (`path:line`). Read only around that spot.
3. **One hypothesis:** say in one line what you think is wrong and why. Check it before changing code.
4. **Fix the root cause:** make the smallest change that fixes the cause, not just the symptom.
   If the broken function is shared, fix it in that one place, not at every caller.
5. **Verify:** run it again and show that it now works.
6. **Stop rule:** if two fixes in a row didn't work, stop and report what you learned and what you'd try next.
   Don't keep trying random changes.
