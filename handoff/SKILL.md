---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
metadata:
  version: "1.1"
---

Write a handoff document that lets a fresh agent, with none of this conversation, continue the work.

1. **Focus.** If the user passed arguments, they describe what the next session will do: tailor the document to that work and leave out what it won't need.
2. **Write the document.** Cover what the next agent needs to act:
   - the goal, and where the work stands now
   - decisions made, with the reason behind each
   - the next concrete step, and any open questions
   - gotchas found along the way
   - **Suggested skills**: only when a skill fits the next session's work, name it and say when to invoke it. Leave the section out otherwise.

   Point to existing artifacts (PRDs, plans, ADRs, issues, commits, diffs) by path or URL, so the handoff holds only what lives nowhere else.

   Replace secrets and personal data (API keys, passwords, emails, names) with `<REDACTED>`.
3. **Output it** in one fenced code block the user can copy whole. If the document itself contains code fences, use a four-backtick outer fence so the inner ones don't close it.
4. **Offer to save it** to the OS temp directory (`$TMPDIR`, else `/tmp`), outside the workspace. If the user accepts, write the file and print its full absolute path.

Done when the user has the copyable block, and, if they chose to save it, the file's absolute path.
