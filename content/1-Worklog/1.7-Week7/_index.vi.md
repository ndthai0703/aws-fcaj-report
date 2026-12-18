---
title: "Nhật ký công việc Tuần 7"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Kiểm tra phần xem trước hình ảnh và giữ lại câu hỏi nếu request đến mô hình bị lỗi.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Chọn một ảnh mẫu trong trình duyệt. Kiểm tra phần xem trước và request API gửi đi. <br> - Chọn một hình ảnh thứ hai và kiểm tra xem phần xem trước đầu tiên có biến mất hay không. | 09/11/2026 | 09/11/2026 | [Xem trước tệp](https://developer.mozilla.org/en-US/docs/Web/API/File_API/Using_files_from_web_applications) |
| 3 | - Điều tra response bị từ chối quyền truy cập từ nhà cung cấp mô hình. <br> - Kiểm tra region của nhà cung cấp và quyền truy cập mô hình trước khi thử một key khác. | 10/11/2026 | 10/11/2026 | [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |
| 4 | - Kiểm tra một nhà cung cấp thay thế bằng một request mẫu. <br> - Ghi lại mô hình nào đã trả lời và response có bao gồm văn bản hay không. | 11/11/2026 | 11/11/2026 | [Groq vision](https://console.groq.com/docs/vision) |
| 5 | - Ghi lại model identifier và tìm hiểu giới hạn tốc độ. <br> - Ghi chú thời điểm nhận response 429 và hướng dẫn retry của nhà cung cấp. | 12/11/20265 | 12/11/2026 | [Giới hạn tốc độ](https://console.groq.com/docs/rate-limits) |
| 6 | - Lên kế hoạch cho thông báo retry nhưng vẫn giữ lại câu hỏi của người dùng. <br> - Giữ hình ảnh đã chọn và ngăn việc gửi lần thứ hai trong lúc đang chờ. | 13/11/2026 | 13/11/2026 | [Giới hạn tốc độ](https://console.groq.com/docs/rate-limits) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |

### Kết quả đạt được tuần 7:

Khi một nhà cung cấp từ chối request, thông báo lỗi của họ cho biết vấn đề liên quan đến quyền truy cập mô hình. Sau đó, thông báo giới hạn tốc độ cho thấy tôi cần giảm tần suất gửi request.


