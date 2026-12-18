---
title: "Nhật ký công việc Tuần 3"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Tìm hiểu cách các route mạng và quyền truy cập cơ sở dữ liệu ảnh hưởng đến một ứng dụng web.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Vẽ một VPC với subnet public và subnet private. <br> - Gán cho mỗi subnet một dải địa chỉ riêng và ghi chú route table của subnet đó. | 12/10/2026 | 12/10/2026 | [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| 3 | - Theo dõi route mặc định đi qua internet gateway. <br> - Đánh dấu subnet nào có route đến gateway và subnet nào vẫn ở chế độ private. | 13/10/2026 | 13/10/2026 | [Gateways](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) <br> <br> [Subnets](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html) |
| 4 | - Xem lại các inbound rule của security group dành cho cơ sở dữ liệu. <br> - Xác định nguồn được phép truy cập database port và giải thích lý do. | 14/10/2026 | 14/10/2026 | [Quy tắc bảo mật](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html) |
| 5 | - So sánh một bản ghi quan hệ với một item trong DynamoDB. <br> - Xác định key và các thuộc tính tùy chọn trong một item mẫu. | 15/10/2026 | 15/10/2026 | [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |
| 6 | - Phác thảo một ví dụ nhỏ với hai chủ sở hữu và một số bản ghi. <br> - Chọn một key cho phép mỗi chủ sở hữu chỉ liệt kê các bản ghi của riêng mình. | 16/10/2026 | 16/10/2026 | [Data model](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-schemas.html) <br> <br> [Table keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html) |

### Kết quả đạt được tuần 3:

Subnet kiểm soát vị trí của một tài nguyên trên mạng. Ứng dụng vẫn phải kiểm tra bản ghi đó thuộc về người nào.


