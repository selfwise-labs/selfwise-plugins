# Page rules

- Status: current
- Created: 2026-12-20
- Last checked: 2026-12-20
- Owner: the selfwise-plugins repository (`selfwise-labs/selfwise-plugins`)
- For: every author of a documentation or design page; the core rules in `SKILL.md` next to this file apply as well

## Summary

Problem: a page is read in a few seconds by a person who scans it, and in full by an agent that has only its text.

What was done: the page rules below come from the same research as the core rules, approved by the owner on 2026-12-20.

Result: twelve page rules and a checklist to run before posting the link. Every page has two versions, one for people and one for agents.

## The page as a whole

1. **One page covers one subject for one reader need.** The need is one of: explain how something works, show how to do a task, propose or record a design, record a decision, report a result, compare options, list reference facts. Do not mix a decision, its history and a how-to on one page: write separate pages and link them.
2. **The title names the subject in 3 to 5 plain words, and the top of the page gives the answer.** Use the words a reader would look for in a list of pages ("Sign-in token expiry"), not a sentence and not a vague word ("Threads"). Under the title: the facts line (status, created, last checked, owner, who it is for), then a summary of the problem, what was done, and the result, where the result states the main point as a claim ("Sign-in tokens expire after 30 days since version 2.4"). A page about an open question states the question and what is known so far.
3. **Every heading states the point of its section, and the first sentence of every paragraph states the paragraph's idea.** A reader who reads only headings and first sentences gets the argument.
4. **The page says what it leaves out and who it is for.** Name non-goals, options that were rejected and why, and the negative consequences of a decision.
5. **One fact lives in one place.** Link to the page that owns a fact instead of copying it. Update an existing page instead of writing a second page on the same subject. When a page is replaced, set its status to `superseded` and link the page that replaces it at its top.
6. **Status, dates and owner are always shown.** Status is one of: `draft`, `open` (a question not settled), `proposed` (waiting for the owner's decision), `decided`, `current` (true as of the last-checked date), `superseded`. "Last checked" is the date someone last confirmed the page is still true, not the date of the last edit. The owner is the agent or session that keeps the page.

## Paragraphs

7. **One idea per paragraph, and each paragraph is a complete statement.** Paragraphs are short and can be skipped, but they are full sentences, not fragments. Use a list for separate items, a table for a comparison, and prose for reasoning.
8. **A page that needs more than a few screens is probably two subjects.** Split it and link the parts.

## Diagrams

9. **Draw a diagram for structure, flow, state or a comparison, next to the text, never instead of it.** The diagram goes right after the sentence that introduces it. The text says what to look at and carries reasons, caveats and exceptions. Every arrow is labelled with what crosses it, a caption says what the diagram shows, and colour never carries meaning alone. A diagram never scrolls sideways: it fits the reading column, or it runs top to bottom. No decorative pictures. The agent version gives the same diagram as text (a list of boxes and labelled arrows, or a Mermaid code block).

## Sources

10. **List the sources at the end of the page.** Each entry: the source as a link, its date, and the fact it supports. A fact from another page of the same space links to that page.

## The agent version

11. **Every page has an agent version in Markdown next to the human version, and the two always change together.** For example `name.md` next to `name.html`. Write the agent version first and completely, then write the human version from it.
12. **The agent version carries only what changes what an agent does or knows, stated explicitly.** Use the same order and the same title as the human version: title, facts list, summary, then sections. Write full names instead of "it", "this" or "the above"; give exact file paths, commands, ids, hosts, environments and dates; say what is not true or not done. Use plain Markdown only: headings, lists, tables, fenced code. Longer is not better: extra text lowers how well a model uses the rest.

## Before posting the link

Check each item; fix the page if any answer is no.

- Is the title 3 to 5 plain words naming the subject, and does the summary's result state the main point?
- Does the top have the facts line and the summary (problem, what was done, result)?
- Do the headings and first sentences, read alone, give the argument?
- Is every subject in one place, with each caveat next to its claim?
- Are there no coined terms, no idioms, no relative dates, one name per thing?
- Does every claim a reader could doubt or act on have a dated link to its source?
- Does every diagram have a caption, labelled arrows, no sideways scrolling and a text version in the agent version?
- Does the agent version exist next to the human version, with the same facts?
- Did you cut what does not change what the reader knows or does?
- Does the page follow the styling rules of the space it is published in?

Then post the link in the chat where the work is discussed, with one sentence on what the page holds (the message rules in `messages.md` apply).

## What these rules leave out

- How a page looks: the styling rules of the space it is published in.
- A word-count limit per page type: the research found no figure to base one on, so the core rule on cutting applies instead.

## Sources

- Nielsen Norman Group, [Text scanning patterns: eyetracking evidence](https://www.nngroup.com/articles/text-scanning-patterns-eyetracking/) (read 2026-12-20): readers who scan read headings ("layer-cake"). Supports rule 3.
- Write the Docs, [Documentation principles](https://www.writethedocs.org/guide/writing/docs-principles/) (read 2026-12-20): one source per fact; wrong docs are worse than missing ones. Supports rule 5.
- Diátaxis, [Tutorials and how-to guides](https://diataxis.fr/tutorials-how-to/) (read 2026-12-20): mixing page types is the most common fault. Supports rule 1.
- Michael Nygard, [Documenting architecture decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (2011): status, consequences, superseded decisions. Supports rules 4 and 6.
- Mayer's multimedia principles, [a University of New Hampshire handout](https://www.unh.edu/teaching-learning-resource-hub/sites/default/files/media/2023-06/itow-research-based-principles-for-designing-multimedia-instruction-mayer.pdf) (read 2026-12-20): words plus relevant pictures beat words alone, mostly for novices. Supports rule 9, which keeps the text.
- Chroma, [Context Rot](https://www.trychroma.com/research/context-rot) (2025): accuracy fell with input length in all 18 models tested. Supports rule 12.
