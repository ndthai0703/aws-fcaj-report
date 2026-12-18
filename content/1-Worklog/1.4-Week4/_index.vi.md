---
title: "Nhật ký công việc Tuần 4"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Học cách điều tra lỗi sau khi triển khai.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Tìm một log group của Lambda và xác định các log stream trong đó. <br> - Dùng request ID để xác định thời điểm bắt đầu và kết thúc của một lần gọi hàm. | 19/10/2026 | 19/10/2026 | [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| 3 | - So sánh một request thành công với một lỗi ứng dụng. <br> - Đối chiếu status code và thời gian trên trình duyệt với log entry tương ứng. | 20/10/2026 | 20/10/2026 | [Lambda Logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) <br> <br> [HTTP status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status) |
| 4 | - Xem xét cách số lượng request và thời lượng ảnh hưởng đến workload. <br> - So sánh số lần invocation và thời lượng trong cùng một khoảng thời gian 5 phút. | 21/10/2026 | 21/10/2026 | [Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-view.html) |
| 5 | - So sánh việc scaling EC2 với tính đồng thời của Lambda. <br> - Ước tính có bao nhiêu request chồng lấp nếu mỗi giây có 10 request đến và mỗi request kéo dài 2 giây. | 22/10/2026 | 22/10/2026 | [Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html) |
| 6 | - Viết checklist để kiểm tra một trang web và API của trang đó. <br> - Thêm một health check riêng và chọn một metric cho cảnh báo lỗi. | 23/10/2026 | 23/10/2026 | [Metrics](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-metrics-view.html) <br> <br> [Alarms](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/ConsoleAlarms.html) |

### Kết quả đạt được tuần 4:

Một lỗi trên trình duyệt đã cho tôi một mốc thời gian để tìm trong log. Đây là điểm bắt đầu tốt hơn so với việc thay đổi cài đặt một cách ngẫu nhiên.


