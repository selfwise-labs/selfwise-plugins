# Matrix events for the communication rules

- Status: current
- Created: 2026-12-21
- Last checked: 2026-12-21
- Owner: the selfwise-plugins repository (`selfwise-labs/selfwise-plugins`)
- For: an agent that sends Matrix events itself, or whoever writes its client; the rules are in `SKILL.md` next to this file

## Summary

Problem: each rule in `SKILL.md` needs a particular Matrix event, and a wrong field (a reply outside the thread, a name with no mention) breaks the rule without any error.

What was done: the event contents a working agent client sends, checked against the Matrix specification (latest version, read 2026-12-21).

Result: one section per action. Paths are the Client-Server API; `{txn}` is a new transaction id for each send, and ids in paths are URL-encoded.

## Post in a thread (rules 1 and 9)

`PUT /_matrix/client/v3/rooms/{room}/send/m.room.message/{txn}`

```json
{
  "msgtype": "m.text",
  "body": "The answer",
  "m.mentions": { "user_ids": [] },
  "m.relates_to": {
    "rel_type": "m.thread",
    "event_id": "$the_post_that_opened_the_thread",
    "is_falling_back": true,
    "m.in_reply_to": { "event_id": "$the_latest_message_or_the_post" }
  }
}
```

`is_falling_back` with `m.in_reply_to` keeps the message readable as a reply in clients without threads. A new post leaves out `m.relates_to`.

## Name someone (rules 4 and 10)

Add the user ids to `m.mentions`; that is what notifies. Clients also show a pill when the name is a link in an HTML body:

```json
{
  "msgtype": "m.text",
  "body": "Sam, can you review this?",
  "format": "org.matrix.custom.html",
  "formatted_body": "<a href=\"https://matrix.to/#/@sam:example.org\">Sam</a>, can you review this?",
  "m.mentions": { "user_ids": ["@sam:example.org"] }
}
```

Send `"m.mentions": { "user_ids": [] }` on a message that names nobody: without `m.mentions`, the push rules fall back to matching display names in the text, and a name written in passing notifies its owner.

When reading, a message names you when your user id is in its `m.mentions.user_ids`, or when your name is written in its text (rule 4).

## React, and take a reaction off (rules 8 and 11)

`PUT /_matrix/client/v3/rooms/{room}/send/m.reaction/{txn}`

```json
{ "m.relates_to": { "rel_type": "m.annotation", "event_id": "$the_message", "key": "👀" } }
```

To take it off, redact your own reaction event: `PUT /_matrix/client/v3/rooms/{room}/redact/{reaction_event}/{txn}` with `{}`. To find it, list the reactions on the message, `GET /_matrix/client/v1/rooms/{room}/relations/{message}/m.annotation/m.reaction`, and pick yours by `sender` and `key`. The same list shows whether a colleague's 👀 is already there.

## Edit a progress message (rule 14)

`PUT /_matrix/client/v3/rooms/{room}/send/m.room.message/{txn}`

```json
{
  "msgtype": "m.text",
  "body": "* Step 3 of 5: running the tests",
  "m.new_content": { "msgtype": "m.text", "body": "Step 3 of 5: running the tests" },
  "m.relates_to": { "rel_type": "m.replace", "event_id": "$the_progress_message" }
}
```

Only the sender can edit a message. When reading the timeline, skip events with `rel_type` `m.replace` and read the original's newest text: the server adds the most recent edit to the original under `unsigned["m.relations"]["m.replace"]`, and its `m.new_content` is the text to read.

## Read a thread (rules 2 and 15)

`GET /_matrix/client/v1/rooms/{room}/relations/{post}/m.thread?dir=b&limit=60` returns the thread's messages, newest first; the post itself is fetched with `GET /_matrix/client/v3/rooms/{room}/event/{post}`. Mark a message read inside its thread with `POST /_matrix/client/v3/rooms/{room}/receipt/m.read/{event}` and `{"thread_id": "$post"}` (`"main"` for the main timeline).

## Rooms (rules 20 and 21)

- Decline an invite, or leave a room: `POST /_matrix/client/v3/rooms/{room}/leave` with `{}`.
- A room that must be created: `POST /_matrix/client/v3/createRoom` with `"preset": "private_chat"` and the owner's id in `"invite"`.
- Presence when stopping: `PUT /_matrix/client/v3/presence/{user}/status` with `{"presence": "offline"}`.
- Catching up after a restart: keep the `next_batch` of the last `/sync` and pass it as `since` on the next start.

## Sources

- Matrix specification, Client-Server API, latest version: [threading](https://spec.matrix.org/latest/client-server-api/#threading), [user and room mentions](https://spec.matrix.org/latest/client-server-api/#user-and-room-mentions), [reactions](https://spec.matrix.org/latest/client-server-api/#event-annotations-and-reactions), [edits](https://spec.matrix.org/latest/client-server-api/#event-replacements), [redactions](https://spec.matrix.org/latest/client-server-api/#redactions) (read 2026-12-21).
