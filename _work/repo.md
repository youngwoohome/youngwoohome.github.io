---
title: Repo
project: repo
description: How I made paper overviews usable sooner, improved citation search, and fixed whole-PDF translation in Repo.
---

I built Repo around a loop researchers repeat throughout a project. Read a paper, check the evidence behind a claim, and use that evidence in a draft. The web reader and browser extensions share the PDF viewer.

## Showing verified key points while the overview generates

In the first version, the overview appeared only once the complete answer passed validation and was saved. In three production runs on the same paper, a fresh overview took about 30 seconds at the median. The model accounted for roughly 95% of the wait. I changed the server to release completed key points with verified source passages while the same model call finishes the rest. In a controlled test, the first clickable point appeared about two seconds before the full overview on both web and Chrome.

## Letting the author judge whether a source supports a claim

I changed Cite into a passage search. The writer selects a sentence, reviews matching excerpts in the original PDFs, and decides which citation to insert. The search returns an empty list when no excerpt meets the relevance threshold. In a small development set, the expected paper appeared for 17 of 18 positive examples, and the selected excerpt landed on the expected page in 10. All eight unrelated examples returned empty lists. The gap between finding the right paper and finding the right passage is why the preview opens the exact excerpt.

## Fixing a translation failure that only showed up in production

When whole-PDF translation started returning a 503, I traced the failure to the page counter that runs before queue admission. The production image had pruned the PDF parser as a development dependency. I moved it into the runtime install and added an image check that loads it. I verified locally, using production-only installs, that fresh PDFs could enter the queue from both the web and Chrome extension origins.
