---
title: Repo
project: repo
description: Measured improvements to citation search, source-grounded autocomplete, and PDF translation in Repo.
---

## Selected improvements

- **Citation search.** Switched from generative search to PDF passage retrieval. In a small test set, **17 of 18** relevant queries found the expected paper, **10 of 18** reached the expected page, and all eight unrelated queries returned no results.
- **Autocomplete.** Appended only the missing text and checked source anchors before display. In a web benchmark, **17 of 18** attempts returned suggestions, with a median of **1.42 seconds** to visible text.
- **PDF translation.** Skipped retries for unchanged author contacts when their text and anchors matched the source. One cold-cache page went from **11 to 4 provider calls**. Replaying identical model replies preserved the rendered output.
