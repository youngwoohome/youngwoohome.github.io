---
title: Tofia
project: tofia
description: Building real-time translation and incremental meeting summaries.
---

## What I built

Tofia translates speech as a multilingual meeting unfolds. It also keeps a running summary so someone who missed part of the conversation can catch up without waiting for the call to end.

## Updating the summary as people speak

I built a pipeline that applies structured updates when new transcript segments arrive. Each update works from the existing summary and the new material. The model can add a decision or revise an earlier point without generating the entire summary again.

## Starting the meeting

I prewarmed the WebSocket connection separately from the paid speech provider session. That makes it possible to set up the transport ahead of time and start the provider session when the meeting actually begins.
