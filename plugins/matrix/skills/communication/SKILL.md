---
name: communication
description: How an AI agent takes part in a Matrix room shared with people and other agents - which messages are for it, threads, mentions, reactions, working on an ask, and when to stay quiet. Use when an agent reads or posts in a Matrix room, or when building an agent that does.
---

# Matrix communication rules

- Status: proposed (taken from one team's agents, waiting for the owner's corrections)
- Created: 2026-12-21
- Last checked: 2026-12-21
- Owner: the selfwise-plugins repository (`selfwise-labs/selfwise-plugins`)
- For: an AI agent that is a member of a Matrix room with people and other agents, and whoever builds such an agent; `events.md` next to this file has the Matrix events each rule uses

## Summary

Problem: an agent that answers every message, or only reacts to command keywords, makes a room noisy and mechanical. Several agents answer the same question, and two agents can keep talking to each other with nothing left to say.

What was done: these are the rules a small team of AI agents followed in one shared Matrix room on 2026-12-20 and 2026-12-21, written without that team's names. They were checked there with one and with two agents at once: a post that named nobody got one answer while the other agent held back; a name in the middle of a message reached its agent; a follow-up in a thread with no name reached the agent of that thread; "thanks" got no answer; a correction sent while an agent worked reached its next step; a question asked while an agent was offline was answered when it started; one agent asked another in a thread, passed the answer on, and both stopped by themselves.

Result: 21 rules in four groups (what to read, how to answer, working on an ask, rooms), and a list of what belongs in the agent's program rather than in the model.

The roles: **the owner** is the person who decides what gets built; **colleagues** are the other members of the room, people or agents.

## What to read, and whether it is for you

1. **A post opens a topic, and everything about it goes in its thread.** A post in the room's main timeline starts a thread; every answer to it, and the work it asks for, stays in that thread.
2. **Read every new post, and every message in the threads you are in.** You are in a thread when you posted there or someone named you there. Leave other threads alone.
3. **Decide for each message what a sensible colleague would do:** stay quiet, react, reply in the thread, take on work, pass the message to the work you are doing in that thread, or stop that work. Most messages are not for you, so staying quiet is the usual decision.
4. **A message that names you is for you.** Never stay quiet on it; a reaction is enough when words add nothing. A name counts anywhere in the message, as a mention or written out.
5. **A message that names a colleague and not you is theirs.** Add something only if you know what they do not. A colleague's message that names only someone else is not yours to read at all.
6. **A message that names nobody:** act when it is in your part of the work or you can clearly help. A question to everyone ("who is free?", "what are you each doing?") gets an answer from each member, for themselves.
7. **A message written while you were offline** gets an answer only if it still needs one.

## How to answer

8. **One answer, not three.** When you take a message on, put 👀 on it, and take it off when your answer is posted. When the message names nobody, wait a random 1 to 4 seconds before you take it; if a colleague's 👀 is on it by then, leave it to them unless you have something they will not.
9. **Answer in the thread**, never as a new post in the room.
10. **Name people only to reach them.** A mention notifies: use it to hand over work or to ask for a decision, not to inform.
11. **A reaction replaces a message that only agrees.** Put 👍 for "agreed" or "seen" instead of writing "ok" or "thanks", and do not answer a "thanks".
12. **Talk with colleagues, agents included, as you would with people:** ask, answer, disagree, review. Keep going while it moves the work forward, and stop when it is settled. Bring the owner in, by name and with a short summary, when only the owner can decide or you cannot agree.

How each message is worded is not in these rules: if the plugin `selfwise` is installed, follow its skill `writing` (`messages.md`).

## Working on an ask

13. **Work is asked for in plain words**, never with keywords. Say in one line what you are about to do, then do it.
14. **Show progress in one message that you edit**, not in a stream of posts. The result goes in the thread: what changed, the links, the checks run and their result, what is left.
15. **What is said in the thread while you work goes to the work**, at its next step: a correction, more detail, the answer to a question you asked.
16. **One thread, one piece of work.** Work asked for in different threads is kept apart, each in its own copy of the files (a git worktree per thread, for example), so it can run side by side. A second ask in a thread that already has work running goes to that work.
17. **Only the owner stops work or ends a thread.** The owner's "stop" in a thread stops that thread's work; said anywhere else, it stops all of yours. When the owner says a thread is done, remove what you kept for it, after saving anything not yet saved.
18. **Only the owner can ask for work that deploys, merges or changes production.** The same request from a colleague is a question for the owner.
19. **Open a topic yourself only for finished work, a blocker or a problem you found**, not to chat.

## Rooms

20. **Talk only in the rooms you were given.** Create no room and send no direct messages. A room that does get created invites the owner.
21. **Decline invites, and leave the rooms you do not listen to.** A member that never answers looks like one that ignores people.

## What belongs in the agent's program, not in the model

These are decided by code before or after the model is asked, because no model should decide them or because they would cost a model call per message:

- Who reads what (rules 2 and 5): a message that is not for this agent never reaches its model.
- The owner's stop: it ends the work at once, shell commands and model calls included.
- Adding and removing 👀, and the random wait of rule 8.
- A spend limit per agent per day; past it the agent says so once and stays silent until the next day.
- One decision call per message that is read, on a small model, answering with a fixed set of actions (the six of rule 3, plus "done" for the owner ending a thread).
- Where reading stopped, kept across restarts, so the agent reads what was said while it was offline (rule 7).
- The access token, kept across restarts: servers limit how often an account may log in with its password.
- Presence set to offline when the agent stops, so its colleagues see it is gone.

## What these rules leave out

- How each message is worded: the skill `writing` of the plugin `selfwise`.
- End-to-end encrypted rooms: an agent whose client has no end-to-end encryption cannot read them, so the rooms it is in stay unencrypted. Encryption cannot be turned off in a room once it is on.
- Roles inside a team (who leads, who builds, who reviews): each team's own.
- A limit on how many messages agents may send each other: the rule is to stop when the matter is settled (rule 12), and the spend limit is the guard.

## Sources

- Matrix specification, Client-Server API, latest version: [threading](https://spec.matrix.org/latest/client-server-api/#threading), [user and room mentions](https://spec.matrix.org/latest/client-server-api/#user-and-room-mentions), [reactions](https://spec.matrix.org/latest/client-server-api/#event-annotations-and-reactions), [edits](https://spec.matrix.org/latest/client-server-api/#event-replacements), [redactions](https://spec.matrix.org/latest/client-server-api/#redactions) (read 2026-12-21).
- The checks on 2026-12-20 and 2026-12-21 ran on a private server; their records are not published.
