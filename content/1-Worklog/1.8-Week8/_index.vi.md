---
title: "Nhật ký công việc Tuần 8"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Đóng gói Python API dưới dạng container và theo dõi một request từ API Gateway đến Lambda.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xác định handler và các dependency cần thiết để chạy Python API trên Lambda. <br> - Đối chiếu tên handler với file Python và liệt kê các package bắt buộc. | 16/11/2026 | 16/11/2026 | [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 3 | - Đọc Dockerfile và xác định điểm bắt đầu của ứng dụng. <br> - Kiểm tra thư mục làm việc và quyền đọc trên các tệp đã sao chép. | 17/11/2026 | 17/11/2026 | [Dockerfile](https://docs.docker.com/reference/dockerfile) <br> <br> [Lambda image](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) |
| 4 | - Theo dõi container image từ Docker đến Amazon ECR. <br> - So sánh digest đã push với image reference mà Lambda sử dụng. | 18/11/2026 | 18/11/2026 | [ECR push](https://docs.aws.amazon.com/AmazonECR/latest/userguide/docker-push-ecr-image.html) |
| 5 | - Đối chiếu các route của API Gateway với Lambda function. <br> - Xác định health route public và những route yêu cầu đăng nhập. | 19/11/2026 | 19/11/2026 | [HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-develop-integrations-lambda.html) |
| 6 | - Vẽ hai CloudFront origin cho các tệp web và các lần gọi API. <br> - Đánh dấu đường dẫn S3 mặc định và đường dẫn `/api/*` trên sơ đồ. | 20/11/2026 | 20/11/2026 | [Cache rules](https://docs.aws.amazon.com/cloudfront/latest/APIReference/API_CacheBehavior.html) <br> <br> [S3 origins](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |

### Kết quả đạt được tuần 8:

Tôi đã có thể theo dõi image từ ECR repository đến Lambda. Tôi cũng hiểu vì sao cần tự mở website sau khi push một bản build.


