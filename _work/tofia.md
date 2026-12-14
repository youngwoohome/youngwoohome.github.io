---
title: Tofia
project: tofia
description: How I built Tofia for multilingual meetings, reduced summary output tokens by 40%, and used coding agents to evaluate product changes.
---

## What I built

I founded and built Tofia for multilingual meetings. It provides translated captions, voice translation, and a running summary people can use to catch up during a call. By December 2026, Tofia had reached **2,000 monthly active users and 200+ paying customers**. [Tofia plans](https://tofia.ai/#pricing)

## Updating the summary as people speak

Each update gives the model the existing summary and the new transcript segment. The model can add a decision or revise an earlier point. Applying these structured changes used **40% fewer LLM output tokens per meeting** than regenerating the full summary on each update.

## Starting meetings faster

I prewarm the WebSocket connection separately from the paid speech provider session. The transport can connect ahead of time, and Tofia only opens the paid session when the meeting begins.

## How I worked with coding agents

### Deciding when to suggest a reply

A suggestion can interrupt the meeting if it appears after a casual acknowledgment or a rhetorical question. I used Devin to iterate on the reply filter and the streaming card, and used the same **490-turn meeting replay** to see what changed.

In one comparison on that meeting, the share of displayed cards judged unnecessary fell from **15% to 9%** after filtering turns that did not warrant a spoken reply and suppressing bare acknowledgments. The rate varied across repeat runs, so this is a result for that replay. In a separate streaming run on the same workload, the median time to first visible text was **1.35 seconds**, while the complete card was ready at **1.70 seconds**. The interface held partial text until the model returned its grounding status.

### Verifying Turkish captions from audio to screen

When customers asked for Turkish, I added it to the translation options for web and desktop. I used Codex to run a **ten-minute English-to-Turkish test** with audio from a [public GitLab meeting](https://www.youtube.com/watch?v=lBVtvOpU80Q), then replayed the captured events through Tofia’s caption renderer.

The replay kept **82 source utterances paired across 123 bilingual caption groups**, with no missing pairs or duplicate display rows. Reviewing the translations exposed issues the structural checks could not see, including inconsistent technical terminology and a version identifier rendered with a decimal comma. The test gave me a repeatable way to check whether both the caption pairing and the meaning held up. [Tofia’s supported languages](https://tofia.ai/#supported-languages)
