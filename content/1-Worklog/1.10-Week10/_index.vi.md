---
title: "Nhật ký công việc Tuần 10"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Sử dụng một lần triển khai hoàn chỉnh để tìm ra những lỗi mà quá trình kiểm thử cục bộ chưa phát hiện.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Kiểm tra tên file ZIP và tìm deployment script. <br> - Chạy kiểm tra tính toàn vẹn của archive và xác nhận script nằm trong `deploy/serverless`. | 30/11/2026 | 30/11/2026 | [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |
| 3 | - Xem lại cài đặt mô hình và chạy quá trình build container. <br> - Kiểm tra output của quá trình build và ghi lại tag trước khi push image. | 01/12/2026 | 01/12/2026 | [Dockerfile](https://docs.docker.com/reference/dockerfile) <br> <br> [ECR push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) |
| 4 | - Kiểm tra ECR digest và các stack event. Xác minh các tệp web trên S3 thông qua CloudFront. <br> - Kiểm tra để đảm bảo một phiên trình duyệt mới tải đúng bản phát hành mới nhất. | 02/12/2026 | 02/12/2026 | [Stack errors](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/troubleshooting.html) <br> <br> [Invalidation](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation_Requests.html) |
| 5 | - Theo dõi response HTTP 500 đến lỗi quyền truy cập file trong Lambda. <br> - Tìm đường dẫn gây lỗi trong log và so sánh với thư mục làm việc của container. | 03/12/2026 | 03/12/2026 | [Lambda logs](https://docs.aws.amazon.com/lambda/latest/dg/monitoring-cloudwatchlogs.html) |
| 6 | - Xem lại cách sửa quyền trong Dockerfile và việc kiểm tra endpoint. <br> - Kiểm thử lại health endpoint và ghi lại status code sau khi thay đổi. | 04/12/2026 | 04/12/2026 | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) [Hướng dẫn kiểm thử](https://docs.aws.amazon.com/lambda/latest/dg/testing-guide.html) |

### Kết quả đạt được tuần 10:

CloudWatch cho thấy Python không thể mở file server. Một dòng log đó đã giải thích tại sao stack vẫn hiển thị trạng thái tốt trong khi website trả về HTTP 500.


