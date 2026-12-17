---
name: Message Agent Escalation Contact Tree
description: "Builds an escalation contact tree for a message agent: who it contacts, in what order, when you do not respond."
author: Aryanmouli Cherupalli
---

# Message Agent Escalation Contact Tree

Author: Aryanmouli Cherupalli

Theme: Message First Personal Agents and On Device AI

Builds an escalation contact tree for a message agent: who it contacts, in what order, when you do not respond.

## How to trigger this skill

**Command style**

- `/message-agent-escalation-contact-tree`
- `/message-agent-escalation-contact-tree` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Message Agent Escalation Contact Tree for this"
- "Builds an escalation contact tree for a message agent: who it contacts, in what order, when you do not respond."
- "Run /message-agent-escalation-contact-tree on my details"

**Help style** - hear what this skill does without running it:

- `/message-agent-escalation-contact-tree help`
- "What does /message-agent-escalation-contact-tree do?"
- "Explain the Message Agent Escalation Contact Tree skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. situations needing escalation
2. contacts and their roles
3. how long to wait before escalating

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank situations by urgency.
2. Assign first, second, third contact per situation.
3. Set wait times and message wording per step.
4. Add stop rule when someone responds.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MESSAGE AGENT ESCALATION CONTACT TREE RESULT
Escalation tree: <...>
Wait times: <...>
Message wording: <...>
Stop rule: <...>
```

## Honesty rules

- Escalation messages share minimum necessary detail; never broadcast private data to the whole tree.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Situations: home alarm, missed medication reminder for dad, payment approval stuck. Contacts: me, sister, neighbour.

Output:

```
MESSAGE AGENT ESCALATION CONTACT TREE RESULT
Escalation tree: Alarm: me, then neighbour, then sister. Dad medication: me, then sister. Payment stuck: me only
Wait times: Alarm 2 minutes between steps; medication 15 minutes; payment next morning
Message wording: Wording states situation, time, and one action needed; no extra private detail
Stop rule: First responder replies GOT IT and escalation stops for everyone
```
