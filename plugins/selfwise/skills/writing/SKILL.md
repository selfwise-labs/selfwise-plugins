---
name: writing
description: The writing rules for anything another person or agent reads - chat messages (Matrix, Slack, a reply in a session) and documentation or design pages. Use before writing a page, a status update, a question, a pull request body or any message that reports work.
---

# Writing rules

- Status: current
- Created: 2026-12-20
- Last checked: 2026-12-20
- Owner: the selfwise-plugins repository (`selfwise-labs/selfwise-plugins`)
- For: every author, human or agent, of a message or a page that someone else reads

## Summary

Problem: messages and pages written by several agents and sessions each followed their own habits, and the reader has little time.

What was done: research on how people read on screens, on presentation methods, on diagrams and on writing context for models was checked against the owner's draft rules, and the owner approved the result on 2026-12-20. The rules were then split by medium.

Result: ten core rules for every medium, below, plus the rules of the medium:

- A message (chat, a thread reply, a status update, a question): read `messages.md` next to this file.
- A page (documentation, a design, a report, a comparison): read `pages.md` next to this file.

## The core rules

1. **The point comes first.** The first sentence gives the answer, the result or the question; background follows only if the reader needs it.
2. **Use plain words and short sentences.** Prefer common words, active voice and a named actor ("the reviewer opens the pull request", not "the pull request is opened"). Keep a sentence under about 25 words. Standard technical terms (container, pull request, OAuth) are plain for an engineer and stay.
3. **Do not coin terms, and use one name per thing.** No invented labels, idioms or figures of speech. Use the names the code, the docs and the owner already use; define a project term the first time it appears; never call one thing by two names.
4. **Write dates as YYYY-MM-DD and never use relative time.** Not "now", "recently", "last week" or a season: they are wrong a day later. A time of day carries its time zone.
5. **Keep a neutral tone.** Report, do not sell or perform: no "powerful", "seamless", "simply", "easy", no "Great question", no "I hope this helps".
6. **Keep each subject in one place.** A caveat sits right after the claim it limits. Do not leave a subject and come back to it later (subject A, B, A's caveat, C, B's caveat is wrong).
7. **State the claim, then one concrete example.** The example uses real names, paths, commands and numbers. No beginner walkthrough: the reader is an experienced engineer.
8. **Link every claim a reader could doubt or act on.** Decisions, numbers, outside facts and quotes get a link to the primary source, with its title or a description as the link text (never "here") and its date. Put the key fact next to the link, because an agent may not be able to open it. Mark your own inference as inference.
9. **Say what is not done, not known or not checked.** Never claim a check that did not run. A result names what was left out and why.
10. **Cut after the first draft.** Remove every sentence that does not change what the reader knows or does.

## What these rules leave out

- How a page looks: that belongs to the place the page is published in.
- A checker that refuses text: the owner decided on 2026-12-20 not to build one for now.

## Sources

- Nielsen Norman Group, [How Users Read on the Web](https://www.nngroup.com/articles/how-users-read-on-the-web/) (1997): 79% of users scanned; concise text +58% usability, neutral tone +27%. Supports rules 1, 5 and 10.
- Microsoft, [Global communications writing tips](https://learn.microsoft.com/en-us/style-guide/global-communications/writing-tips) (read 2026-12-20): "Use one word for a concept", avoid idioms. Supports rule 3.
- Google, [Developer documentation style guide: dates and times](https://developers.google.com/style/dates-times) (read 2026-12-20). Supports rule 4.
- Castro-Alonso et al., [a 2021 review of the multimedia principles](https://pmc.ncbi.nlm.nih.gov/articles/PMC7940870): related information placed together helps (effect size about 0.6 to 0.7). Supports rule 6.
- Anthropic, [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (2025): aim for "the smallest set of high-signal tokens". Supports rule 10.
- The research report behind all of these, "Writing for engagement and agents" (2026-12-20), is not published.
