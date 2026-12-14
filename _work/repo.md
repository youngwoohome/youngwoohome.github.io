---
title: Repo
project: repo
description: How I built passage search, PDF-grounded autocomplete, and account-level AI quotas for Repo’s research writing workspace.
---

I built Repo so researchers can draft alongside their sources, open the evidence behind a citation, and decide whether it supports their argument. The web reader and browser extensions share the PDF viewer.

## Finding passages for a claim

I replaced generative citation search with BM25 keyword ranking and semantic retrieval using OpenAI’s `text-embedding-3-small`. A writer selects a claim and can jump to a highlighted excerpt in the original PDF before deciding which citation to insert. The search returns an empty list when no excerpt meets its relevance threshold. In a small development set, it found the expected paper for 17 of 18 positive examples and surfaced an excerpt on the expected page for 10. All eight unrelated examples returned empty lists.

## Completing a sentence with PDF evidence

The autocomplete uses the unfinished sentence and retrieved passages from the writer’s PDFs. I kept the existing text as a fixed prefix so accepting a suggestion inserts only the completion. Repo checks the proposed source anchors against the PDF before showing the suggestion. In a benchmark of 18 attempts in the web editor, 17 returned a suggestion. The median time from request to visible suggestion was **1.42 seconds**, with one model call per request.

## Enforcing account quotas under concurrent requests

I added atomic PostgreSQL quota reservations before Repo dispatches hosted AI requests. This keeps two requests from claiming the same remaining allowance. A concurrency test confirmed that simultaneous requests could only reserve what remained in the account’s quota.

## Showing verified key points while the overview generates

In the first version, the overview appeared only once the complete answer passed validation and was saved. In three production runs on the same paper, a fresh overview took about 30 seconds at the median. The model accounted for roughly 95% of the wait. I changed the server to release completed key points with verified source passages while the same model call finishes the rest. In a controlled test, the first clickable point appeared about two seconds before the full overview on both web and Chrome.

## Fixing a translation failure that only showed up in production

When whole-PDF translation started returning a 503, I traced the failure to the page counter that runs before queue admission. The production image had pruned the PDF parser as a development dependency. I moved it into the runtime install and added an image check that loads it. I verified locally, using production-only installs, that fresh PDFs could enter the queue from both the web and Chrome extension origins.
