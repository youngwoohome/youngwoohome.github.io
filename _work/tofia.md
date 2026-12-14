---
title: Tofia
project: tofia
description: How I built Tofia for multilingual meetings, reduced summary output tokens by 40%, and evaluated when to suggest replies.
---

## Updating decisions as the meeting changes

The first implementation regenerated the whole summary after each new transcript segment. A speaker could move one deadline and cause every other point to be rewritten. I changed the pipeline to pass the existing summary and the new speech to the model and apply the structured updates it returns.

If a launch moves from Friday to Tuesday, adding Tuesday as a new item would leave two dates in the summary. The update needs to revise the original decision. Compared with full regeneration, structured updates used **40% fewer LLM output tokens per meeting**.

## Preparing the connection before the call

I moved WebSocket setup ahead of the meeting and kept it independent of the paid speech provider session. The transport is ready ahead of time, and Tofia starts the paid session when the meeting begins.

## Testing which turns warrant a reply

A suggestion after a casual acknowledgment can interrupt a meeting. I used Devin to iterate on a reply filter, then compared the versions on the same 490-turn meeting replay. In one comparison, the share of displayed suggestions judged unnecessary fell from **15% to 9%**. The rate varied across runs of that replay.
