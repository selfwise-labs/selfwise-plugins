# Message rules

- Status: proposed (a first draft, waiting for the owner's corrections)
- Created: 2026-12-20
- Last checked: 2026-12-20
- Owner: the selfwise-plugins repository (`selfwise-labs/selfwise-plugins`)
- For: every author of a chat message (Matrix, Slack), a thread reply, a status update or a reply in a session; the core rules in `SKILL.md` next to this file apply as well

## Summary

Problem: a chat message is read on a notification line or a phone, between other work, and a long or vague one costs the whole team time.

What was done: these rules apply the core rules to chat, and add what the owner corrected in earlier conversations (one decision per question, answerable with a letter). Unlike the page rules, they have no research of their own yet.

Result: ten message rules. Anything that needs more than a few lines goes on a page, and the message carries its link.

## The message rules

1. **The first line stands alone.** It is what a notification shows: the answer, the result, the decision needed or the blocker. "Done: the login fix is in pull request 12, all 144 tests pass" works; "Update" does not.
2. **One message, one subject, in the thread it belongs to.** A reply goes in the thread of the post it answers, never as a new post. A new subject opens a new post.
3. **Keep it to a few lines.** Anything longer than a phone screen, or anything with a diagram, goes on a page; the message gives the link and one sentence on what the page holds.
4. **Name the people who must act or decide, and only them.** A name notifies: use it to hand over work or ask for a decision, not to inform.
5. **A question asks for one decision, and can be answered in a word.** Give the options numbered or lettered, what each costs, a recommendation and why. Several open questions go as one numbered list of at most five, each with the reason it is asked. Do not ask what the reader has already answered or what has an obvious default: decide, and say the decision in one line.
6. **Report at milestones, not at every step.** Starting: one line on what you are about to do. Finished: what changed, the links (branch, pull request, page, release), the checks run with their result, and what is left undone.
7. **Every result carries its link.** A pull request, a page, a release or a log is linked, not described.
8. **Exact names go in code format.** File paths, branches, commands, ids and environment variables are written exactly, as `code`.
9. **Plain text, no headings.** A list only for several separate items; a table only for a small comparison that fits a phone screen. No message that only says "ok" or "thanks": a reaction does that.
10. **Add, do not repeat.** When a colleague has answered, add only what they do not know, or nothing.

## What these rules leave out

- How a team decides who takes a message, such as a reaction that marks who is working on it: that is each team's own convention.
- Research on chat writing: none was done; these rules come from the core rules and the owner's corrections, and are open to his changes.
