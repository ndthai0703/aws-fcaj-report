---
title: "Week 6 Worklog"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

* Trace a photo and a question through the Python server to the Qwen3-VL API. Check what comes back before displaying it.


### Tasks to be carried out this week:
| Day | Task                                                                                                                                                                                                   | Start Date | Completion Date | Reference Material                        |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- | --------------- | ----------------------------------------- |
| 2   | - Inspect the project folders and the web server entry point. <br> - Find the request handler in web/server.py and list the inputs it expects.                                                            | 02/11/2026 | 02/11/2026     | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 3   | - Trace how the Python server sends a picture and a question to the Qwen3-VL endpoint. <br> - Check the model ID and how the request includes both text and an image.             | 03/11/2026 | 03/11/2026      | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) |
| 4   | - Test a short Vietnamese question using a sample image <br> - Keep the image ID and full response together for manual review. | 04/11/2026 | 04/11/2026      | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) <br> <br> [Test guide](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |
| 5   | - Compare an answer with the wording in the reference CSV.   <br> - Mark which details agree and which observations still need review.                            | 05/11/2026 | 05/11/2026     | [Python CSV](https://docs.python.org/3/library/csv.html) |
| 6   | - Record cases where different wording conveys the same idea. <br> - Write one example of a paraphrase and one of a factual mismatch.                                  | 06/11/2026| 06/11/2026      | [Test guide](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |


### Week 6 Achievements:

The model answered one image question in Vietnamese. Comparing the answer with the picture taught me why a successful API call is only the first check.