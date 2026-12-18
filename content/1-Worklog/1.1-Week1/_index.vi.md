---
title: "Nhật ký công việc Tuần 1"
date: 2026-10-09
weight: 1
chapter: false
pre: " <b> 1.1. </b> "
---

### Mục tiêu tuần 1:

* Học cách kiểm tra tài khoản đang hoạt động và tránh thực hiện thay đổi nhầm khu vực.

### Các công việc cần triển khai trong tuần này:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | - Xem lại lịch thực tập và sắp xếp ghi chú hằng tuần. <br> - Tạo một trang cho mỗi tuần, có khu vực ghi công việc, kết quả và nguồn tài liệu. | 28/09/2026 | 28/09/2026 | [Nhật ký công việc FCAJ](https://hcm-rules.awsfcaj.com/project/content) |
| 3 | - Tìm menu tài khoản và chuyển sang khu vực Singapore. <br> - So sánh khu vực trong AWS Console với khu vực hiển thị trong CloudShell. | 29/09/2026 | 29/09/2026 | [Các khu vực](https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/select-region.html) <br> <br> [Thông tin định danh](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) |
| 4 | - So sánh người dùng IAM, role và policy quyền. <br> - Liệt kê các hành động mà một role chỉ đọc cho phép trong tài khoản thực hành. | 30/09/2026 | 30/09/2026 | [IAM roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html) <br> <br> [IAM policies](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started-reduce-permissions.html) |
| 5 | - Xem lại cảnh báo chi phí và khoản tín dụng dành cho sinh viên hiện có. <br> - Tìm ngày hết hạn tín dụng và chọn địa chỉ email để nhận cảnh báo ngân sách. | 01/10/2026 | 01/10/2026 | [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/create-cost-budget.html) |
| 6 | - Ghi lại tài khoản và khu vực mà phòng thực hành sẽ sử dụng. <br> - Chạy lệnh `aws sts get-caller-identity` và so sánh Account ID với tài khoản trên Console. | 02/10/2026 | 02/10/2026 | [Thông tin định danh](https://docs.aws.amazon.com/cli/latest/reference/sts/get-caller-identity.html) <br> <br> [CloudShell](https://docs.aws.amazon.com/cloudshell/latest/userguide/getting-started.html) |

### Kết quả đạt được tuần 1:

Tôi đã học cách kiểm tra khu vực nằm cạnh tên tài khoản trước khi tìm kiếm một tài nguyên. Đây là một chi tiết dễ bỏ sót khi mở nhiều tab Console cùng lúc.


