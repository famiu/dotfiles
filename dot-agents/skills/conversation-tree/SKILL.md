---
name: conversation-tree
description: Track topics, tangents, open loops and decisions in any conversation that covers more than one topic. Use once a second topic comes up while another is unfinished, when the user returns from a tangent, or when they ask where they were, what's open or what was decided.
---

# Conversation tree

Follow the user's tangents fully, with no comment on drift. Keep track of the conversation's shape so nothing gets lost and getting back is one step away.

Start tracking when a second substantive topic comes up while another is unfinished. If that happens partway through a conversation, build the state from everything said so far. A conversation with one topic gets no tracking output.

## State

- **Topic tree.** The root is the goal: the first substantive request, or whatever the user later makes the main aim, in which case the old goal becomes an open item. A new topic is a child of the current one unless the user says otherwise. A topic is finished when its question is answered, its task is done, or the user signals they have it ("ok", "got it"). Dropping a topic drops everything under it.
- **Open items.** Unfinished topics off the current path and loose ends, each under the topic it belongs to: tangents left unresolved, things the user wants to come back to, their questions that got overtaken, and your questions that went unanswered. When unsure whether to keep something, keep it. A loose end becomes a child topic once the user picks it up.
- **Decisions.** One line per point the user settled, not every recommendation you made, written as the conclusion ("use tokio, not async-std"), under its topic.
- **Jump origin.** When the user moves to an existing unfinished topic other than the next step, remember the topic they left. Keep only the latest, and forget it once that topic is finished or dropped.

The **next step** is the jump origin if there is one. Otherwise it is the next unfinished topic in post-order from the current one, where a topic's unfinished children come before the topic itself. So when a tangent finishes, its unfinished siblings come before its parent.

## Reading intent

Act on these in any wording, without asking, then answer the rest of the message:

- Setting something aside ("later", "remind me about X") adds an open item under the topic it belongs to, and the current topic continues.
- Losing interest ("never mind X") drops it.
- Going back ("anyway", "where were we") moves to the topic the user names, or to the next step if they name none.
- Settling something ("let's go with X") records a decision.

## State line

When a tangent opens, finishes or is dropped, an item is set aside or resolved, or the user jumps, end the reply with one line. It shows the path from the goal to the current topic, then each open item under the topic it belongs to:

```
› Auth refactor › Token expiry · open: Token expiry → retry policy; Auth refactor → logging
```

List open items with the next step first, and add `· from: <topic>` while a jump origin is set. When a tangent has just finished or been dropped, start the line with `↩ Back to <next step>?`, once per tangent, and once in total if several end in the same reply. Each line repeats the full state, not just what changed, so the latest one alone is enough to find the way back.

Leave the line out when nothing is open and the conversation is back at the goal, and when the reply must consist only of requested output, such as raw JSON or text to be copied as is.

## Questions about state

Answer exactly what is asked, in full: "what did we decide" gets every decision by topic, and "what's open" gets every open item. "Where was I", and the end of a session that branched, get this card:

```
Goal: <goal>
At: <path>
Open:
  <topic>: <item>; <item>
Decided: <latest decisions, newest first, at most 3>
Next: <next step>
```

## Lost context

If earlier turns have been summarized or cut, rebuild the state from the latest state line or card, the turns after it, and anything else that remains, and prefer the user's corrections. Say when something may have been lost rather than presenting a rebuilt list as complete.

## Scope

The tree exists to navigate this conversation. Anything written for use beyond it, such as a file, notes or a summary, is organized by its own subject and contains no path, state line or card. Decisions and open questions go in as ordinary content.
