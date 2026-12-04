---
name: lesson
description: Log a lesson learned on this project in LESSONS.md. Use when something surprising happened - a bug that took more than one try, review or client feedback, a wrong estimate, a tool or deploy gotcha, a design choice the client rejected - or when the owner says "remember this".
---

# Log a lesson

1. Write the lesson in one or two plain sentences: what to do (or avoid) next time, and why.
   A lesson is advice for the future, not a diary entry. Skip it if it is obvious or already in
   `LESSONS.md` or `.claude/playbooks/`.
2. Decide its reach: `this project only`, `every project`, or `every <kind> project`
   (for example "every restaurant site", "every React Native app").
3. Add it at the top of the list in `LESSONS.md`:
   ```
   ## YYYY-MM-DD · <stage: plan|design|build|review|deploy|maintain|client> · <short title>
   - What happened: <one line, with a file, PR or Sentry link if there is one>
   - Lesson: <the advice>
   - Applies to: <reach>
   - Status: new
   ```
4. Never write secrets, keys, passwords or client personal data in a lesson.
5. Commit it with the work it came from.
