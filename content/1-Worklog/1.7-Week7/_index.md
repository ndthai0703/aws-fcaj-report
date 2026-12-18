---
title: "Week 7 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

\
### Week 7 Objectives:

* Check the image preview and keep the question available if a model request fails.

### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Select a sample photo in the browser. Check the preview and inspect the outgoing API request. <br> - Choose a second image and check that the first preview disappears.                                                                                                  | 09/11/2026 | 09/11/2026      | [File previews](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications) |
| 3   | - Investigate an access-denied response from the model provider. <br> - Check the provider region and model access before trying another key.                                              | 10/11/2026 | 10/11/2026      | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |
| 4   | -  Check an alternative provider with one sample request. <br> - Record which model answered and whether the response included text. | 11/11/2026 | 11/11/2026      | [Groq vision](https://console.groq.com/docs/vision) |
| 5   | - LRecord the model identifier and investigate rate limits. <br> - Note the time of the 429 response and the provider’s retry guidance.    | 12/11/20265 | 12/11/2026      | [Rate limits](https://console.groq.com/docs/rate-limits) |
| 6   | - Plan a retry message that preserves the user’s question. <br> - Keep the selected image in place and prevent a second send while waiting.                                                                                    | 13/11/2026 | 13/11/2026     | [Rate limits](https://console.groq.com/docs/rate-limits) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |


### Week 7 Achievements:

When one provider refused the request, its error message pointed to model access. Later, a rate-limit message meant I needed to slow down my requests.

