---
title: "How I made Repo’s paper overviews useful sooner"
description: "I traced the wait for a paper overview and changed Repo to show verified key points while the rest of the summary generates."
date: 2026-12-14 00:00:00 +0900
project: repo
lang: en
---

A Repo reader reported waiting close to a minute for a paper overview. The overview helps them find a paper’s main claims, methods, and results, with links back to the passages behind those points. Until the whole result was ready, the panel showed a loading indicator.

## Measuring the wait in the browser

I timed three fresh overviews of *Attention Is All You Need* and reopened each one after Repo saved it. Fresh runs took about 30 seconds at the median. Reopening took about 0.2 seconds. About 95% of the fresh wait was spent on the model call. Those runs gave me a trace of the ordinary path. The reported minute-long wait had no trace.

The provider already streamed its response. Repo discarded those increments and waited for the entire response to pass validation and be saved. By then, several key points had already been generated. I could make those points available earlier by changing when the server exposed them to the reader.

## Choosing when to show a point

I asked the model to generate the key points first. As each point finishes, the server checks that its cited lines exist and checks the numbers against the source. The browser checks the quoted text against the open PDF before displaying the point and its clickable citation. Existing status requests carry new points as they become available. The complete overview still goes through validation before Repo saves it and displays the remaining sections.

I used the same model call for the early points and the complete overview. That keeps the first point tied to the same response that produces the rest of the summary.

## Testing the first useful result

I used a test provider that emitted one valid point, paused, and then completed the summary. I also replaced the first upload response with a temporary error after the server accepted it. Both the web reader and the Chrome extension recovered by checking the existing job. In each test, Repo showed the first cited point at about 1.5 seconds and the full summary at about 3.6 seconds, with one PDF source upload and one model call.

Those times came from a controlled run. They demonstrate that someone can open the cited passage while the rest of the overview is still generating. For that interaction, the measure I care about is the time until the reader has a point they can use and a source they can check.
