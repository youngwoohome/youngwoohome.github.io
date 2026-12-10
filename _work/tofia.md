---
title: Tofia
project: tofia
description: Building Tofia’s live meeting assistant and using coding agents to evaluate reply suggestions and verify new translation outputs.
---

## What I built

I founded Tofia as a subscription product for multilingual meetings. It translates speech and keeps a running summary so people can catch up while the call is still in progress. [Tofia plans](https://tofia.ai/#pricing)

## How I worked with coding agents

### Deciding when to suggest a reply

A suggestion can interrupt the meeting if it appears after a casual acknowledgment or a rhetorical question. I used Devin to iterate on the reply filter and the streaming card, and used the same **490-turn meeting replay** to see what changed.

In one comparison on that meeting, the share of displayed cards judged unnecessary fell from **15% to 9%** after filtering turns that did not warrant a spoken reply and suppressing bare acknowledgments. The rate varied across repeat runs, so this is a result for that replay. In a separate streaming run on the same workload, the median time to first visible text was **1.35 seconds**, while the complete card was ready at **1.70 seconds**. The interface held partial text until the model returned its grounding status.

### Verifying Turkish captions from audio to screen

When customers asked for Turkish, I added it to the translation options for web and desktop. I used Codex to run a **ten-minute English-to-Turkish test** with audio from a [public GitLab meeting](https://www.youtube.com/watch?v=lBVtvOpU80Q), then replayed the captured events through Tofia’s caption renderer.

The replay kept **82 source utterances paired across 123 bilingual caption groups**, with no missing pairs or duplicate display rows. Reviewing the translations exposed issues the structural checks could not see, including inconsistent technical terminology and a version identifier rendered with a decimal comma. The test gave me a repeatable way to check whether both the caption pairing and the meaning held up. [Tofia’s supported languages](https://tofia.ai/#supported-languages)

## Updating the summary as people speak

I built a pipeline that applies structured updates when new transcript segments arrive. Each update works from the existing summary and the new material. The model can add a decision or revise an earlier point without generating the entire summary again.

## Starting the meeting

I prewarmed the WebSocket connection separately from the paid speech provider session. That makes it possible to set up the transport ahead of time and start the provider session when the meeting actually begins.

## How I worked with coding agents

### Deciding when to suggest a reply

A suggestion can interrupt the meeting if it appears after a casual acknowledgment or a rhetorical question. I used Devin to iterate on the reply filter and the streaming card, and used the same **490-turn meeting replay** to see what changed.

In one comparison on that meeting, the share of displayed cards judged unnecessary fell from **15% to 9%** after filtering turns that did not warrant a spoken reply and suppressing bare acknowledgments. The rate varied across repeat runs, so this is a result for that replay. In a separate streaming run on the same workload, the median time to first visible text was **1.35 seconds**, while the complete card was ready at **1.70 seconds**. The interface held partial text until the model returned its grounding status.

### Verifying Turkish captions from audio to screen

When customers asked for Turkish, I added it to the translation options for web and desktop. I used Codex to run a **ten-minute English-to-Turkish test** with audio from a [public GitLab meeting](https://www.youtube.com/watch?v=lBVtvOpU80Q), then replayed the captured events through Tofia’s caption renderer.

The replay kept **82 source utterances paired across 123 bilingual caption groups**, with no missing pairs or duplicate display rows. Reviewing the translations exposed issues the structural checks could not see, including inconsistent technical terminology and a version identifier rendered with a decimal comma. The test gave me a repeatable way to check whether both the caption pairing and the meaning held up. [Tofia’s supported languages](https://tofia.ai/#supported-languages)
