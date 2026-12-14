---
title: Repo
project: repo
description: How I built passage retrieval, citation review, and PDF-grounded autocomplete in Repo.
---

## Taking the writer from a claim to the source passage

Finding the right paper is only one step. A writer still needs to see the passage and decide whether it supports the claim. I replaced generative citation search with BM25 keyword ranking and semantic retrieval using OpenAI’s `text-embedding-3-small`. Repo ranks passages for the selected claim and lets the writer open the exact excerpt in the original PDF before inserting a citation. It can return an empty list when every passage falls below the relevance threshold.

In a small development set, the search found the expected paper for **17 of 18 positive examples** and surfaced an excerpt on the expected page for **10 of 18**. All eight unrelated queries returned empty lists. I tracked paper and page hits separately because each tells you something different about how much work the writer still has to do.

## Completing a sentence with PDF evidence

The autocomplete uses the unfinished sentence and retrieved passages from the writer’s PDFs. I kept the existing text as a fixed prefix so accepting a suggestion inserts only the completion. Repo checks the proposed source anchors against the PDF before showing the suggestion. In a benchmark of 18 attempts in the web editor, 17 returned a suggestion. The median time from request to visible suggestion was **1.42 seconds**, with one model call per request.

## Showing the first cited finding sooner

The paper overview originally waited for the entire response to finish and pass validation. I changed it to display the first complete key point once its source passage passes validation, while the same model call generates the rest. In a controlled test on web and Chrome, the first clickable point appeared about two seconds before the full overview.

## Keeping concurrent requests within an account’s quota

Repo reserves quota in PostgreSQL before sending each hosted AI request. The reservation is atomic, so simultaneous requests cannot claim the same remaining allowance. I tested the reservation with concurrent requests.
