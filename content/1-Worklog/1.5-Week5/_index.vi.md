---
title: "Nhật ký công việc Tuần 5"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Chọn tính năng đầu tiên, phác thảo các dịch vụ AWS cần thiết và ước tính chi phí cho một thử nghiệm nhỏ.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Liệt kê những vấn đề một gia đình gặp phải khi lưu trữ hồ sơ y tế. <br> - Mô tả cách một người có thể tìm lại đơn thuốc cũ trước một lần khám. | 26/10/2026 | 26/10/2026 | [Thiết kế AWS](https://docs.aws.amazon.com/wellarchitected/latest/framework/framework.html) |
| 3 | - Phác thảo luồng đi từ trình duyệt qua API Gateway và Lambda đến mô hình hình ảnh. <br> - Đánh dấu ranh giới AWS và thể hiện nơi mô hình bên ngoài nhận hình ảnh. | 27/10/2026 | 27/10/2026 | [HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) <br> <br> [Biểu tượng AWS](https://aws.amazon.com/architecture/icons/) |
| 4 | - Kiểm tra 35 hình ảnh mẫu và 235 bản ghi câu hỏi. <br> - Đối chiếu image ID với các dòng câu hỏi và đánh dấu những tên tệp bị thiếu. | 28/10/2026 | 28/10/2026 | [Python CSV](https://docs.python.org/3/library/csv.html) |
| 5 | - Phân tách các câu trả lời tham chiếu trong CSV khỏi các phản hồi mới của mô hình. <br> - Theo dõi trường response để kiểm tra xem nội dung hiển thị có đến từ mô hình hay không. | 29/10/2026 | 29/10/2026 | [Python CSV](https://docs.python.org/3/library/csv.html) <br> <br> [Qwen vision](https://docs.modelstudio.console.alibabacloud.com/en/model-studio/vision) |
| 6 | - Ước tính mức sử dụng hằng tháng cho một nhóm kiểm thử nhỏ và so sánh với khoản tín dụng AWS hiện có. <br> - Ước tính dung lượng lưu trữ hình ảnh, số lần gọi API và số email trong một thử nghiệm kéo dài 30 ngày. | 30/10/2026 | 30/10/2026 | [Ước tính chi phí](https://docs.aws.amazon.com/pricing-calculator/latest/userguide/getting-started.html) |

### Kết quả đạt được tuần 5:

Tôi đã chọn một câu hỏi cho bản demo đầu tiên: ứng dụng có thể trả lời khi người dùng tải lên một bức ảnh mà ứng dụng chưa từng thấy hay không?


