---
title: "Why I stopped rewriting Tofia’s live meeting summaries"
description: "How I changed Tofia’s live summary to update individual points as new speech comes in."
project: tofia
lang: en
---

When I lose the thread in a meeting, I want to know what’s been decided and what’s still up for discussion. I built Tofia’s live summary so people could catch up while the meeting was still going.

## The first version rewrote the whole summary

Whenever a new transcript segment arrived, I summarized the conversation so far and replaced the summary on screen. It was a straightforward way to get the feature working. Every update produced a complete summary.

As meetings got longer, the repetition became obvious. A speaker could move a single deadline, and the model would still rewrite every other decision and discussion point.

## Asking the model what to update

I started sending the existing summary and the new transcript segment together. I asked the model to return a structured set of changes, which Tofia applies to the current summary. It can add a new decision or revise an earlier one.

This change cut LLM output tokens per meeting by **40%** compared with regenerating the full summary on every update.

Say the summary reads **“Launch on Friday.”** Someone then says, “Let’s share a progress update on Friday and launch on Tuesday if QA passes.” Tofia can revise that one item to **“Progress update on Friday. Launch on Tuesday if QA passes.”** The notes about owners and other agenda items can stay as they are.

## When a new decision replaces an old one

The tricky part is figuring out which existing item a speaker is changing. If Tofia adds Tuesday’s launch as a new item, the summary now shows two launch dates. Someone who opened it to catch up still has to figure out which date is current.

I came to think of the live summary as a set of notes that gets edited throughout the meeting. When a new segment comes in, the question I want the model to answer is **“What does this change about what we already know?”**
