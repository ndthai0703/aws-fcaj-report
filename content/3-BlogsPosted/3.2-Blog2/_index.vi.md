---
title: "Blog 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.2. </b> "
---
# THEO DÕI AWS LAMBDA DURABLE FUNCTIONS VỚI DURABLE EXECUTION TELEMETRY EXPORTER

Bài viết từ AWS Compute Blog giới thiệu Durable Execution Telemetry Exporter, một công cụ giúp các nhà phát triển theo dõi các hàm AWS Lambda Durable. Công cụ này hỗ trợ theo dõi tiến trình của các workflow chạy lâu, xác định lỗi và hiểu thời gian thực hiện của từng bước.

Những điểm chính:

* Theo dõi quá trình thực thi: Nhà phát triển có thể theo dõi tiến trình của workflow qua nhiều lần Lambda được gọi.
* Phát hiện lỗi: Exporter ghi lại các bước thất bại, thông báo lỗi và những lần thử lại để đơn giản hóa việc xử lý sự cố.
* Giám sát hiệu năng: Nhà phát triển có thể xác định bước nào mất nhiều thời gian nhất và tìm cơ hội cải thiện.
* Tích hợp CloudWatch: Theo mặc định, các bản ghi thực thi được tự động gửi đến Amazon CloudWatch Logs.
* Lưu trữ dữ liệu linh hoạt: Có thể lưu các bản ghi thực thi trong Amazon S3 hoặc DynamoDB để phân tích thêm.

[Liên kết bài viết gốc: Theo dõi AWS Lambda Durable Functions với Durable Execution Telemetry Exporter](https://aws.amazon.com/blogs/compute/observing-aws-lambda-durable-functions-with-the-durable-execution-telemetry-exporter/)
