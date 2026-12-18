---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# GIỚI THIỆU TÍNH NĂNG FILTERED EXPORT TỪ AMAZON DYNAMODB SANG AMAZON S3

Bài viết từ AWS Database Blog giới thiệu một tính năng cho phép người dùng xuất dữ liệu được chọn từ Amazon DynamoDB sang Amazon S3. Bài viết giải thích cách các nhà phát triển có thể khôi phục những bản ghi cụ thể sau lỗi triển khai và quản lý lượng lớn dữ liệu hiệu quả hơn.

Các điểm chính cần nắm:

* **Xuất dữ liệu có chọn lọc:** Người dùng có thể chọn các bản ghi và thuộc tính cụ thể để xuất tùy theo nhu cầu.
* **Khôi phục dữ liệu:** Bài viết minh họa cách xác định khoảng 48.000 bản ghi bị ảnh hưởng trong cơ sở dữ liệu 4 TB.
* **Xuất dữ liệu tăng dần:** Nhà phát triển có thể truy xuất các bản ghi đã thay đổi trong một khoảng thời gian cụ thể.
* **Hiệu suất ứng dụng:** Quá trình xuất sử dụng bản sao lưu Point-in-Time Recovery (PITR) mà không tiêu tốn năng lực đọc của bảng đang hoạt động.
* **Bảo mật dữ liệu:** Những thông tin nhạy cảm, chẳng hạn như địa chỉ email và số điện thoại của khách hàng, có thể được loại trừ trước khi chia sẻ dữ liệu đã xuất.

![Ảnh minh họa](/aws-fcaj-report/images/3-BlogsPosted/3.1-Blog1/hinh-anh.png)

[Liên kết bài viết: Giới thiệu tính năng filtered export từ Amazon DynamoDB sang Amazon S3](https://aws.amazon.com/blogs/database/introducing-filtered-export-from-amazon-dynamodb-to-amazon-s3/)
