---
title: "Nhật ký công việc Tuần 6"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6:

* Theo dõi một bức ảnh và một câu hỏi qua Python server đến Qwen3-VL API. Kiểm tra dữ liệu trả về trước khi hiển thị.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra các thư mục của dự án và điểm bắt đầu của web server. <br> - Tìm request handler trong `web/server.py` và liệt kê các input mà handler yêu cầu. | 02/11/2026 | 02/11/2026 | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 3 | - Theo dõi cách Python server gửi hình ảnh và câu hỏi đến Qwen3-VL endpoint. <br> - Kiểm tra model ID và cách request bao gồm cả văn bản lẫn hình ảnh. | 03/11/2026 | 03/11/2026 | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) |
| 4 | - Kiểm thử một câu hỏi ngắn bằng tiếng Việt với một hình ảnh mẫu. <br> - Lưu image ID cùng toàn bộ response để kiểm tra thủ công. | 04/11/2026 | 04/11/2026 | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) <br> <br> [Hướng dẫn kiểm thử](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |
| 5 | - So sánh câu trả lời với nội dung trong CSV tham chiếu. <br> - Đánh dấu những chi tiết trùng khớp và những nhận xét vẫn cần được xem xét. | 05/11/2026 | 05/11/2026 | [Python CSV](https://docs.python.org/3/library/csv.html) |
| 6 | - Ghi lại các trường hợp khác nhau về cách diễn đạt nhưng truyền tải cùng một ý. <br> - Viết một ví dụ về diễn đạt lại và một ví dụ về sự không khớp về mặt thông tin. | 06/11/2026 | 06/11/2026 | [Hướng dẫn kiểm thử](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Kết quả đạt được tuần 6:

Mô hình đã trả lời một câu hỏi bằng tiếng Việt về một hình ảnh. Việc so sánh câu trả lời với hình ảnh giúp tôi hiểu rằng một lần gọi API thành công mới chỉ là bước kiểm tra đầu tiên.


