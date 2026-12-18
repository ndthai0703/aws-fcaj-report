---
title: "Định tuyến API và phân phối HTTPS bằng API Gateway và CloudFront"
weight: 5
chapter: false
pre: " <b> 5.5. </b> "
---

### 1. Tạo HTTP API trong Amazon API Gateway
1. Mở **API Gateway** tại `ap-southeast-1` → **Create API** → chọn **HTTP API**.
2. Thêm một tích hợp trỏ đến hàm Lambda `medivqa-workshop-api` (định dạng payload `2.0`).
3. Trong mục **Authorization**, tạo một **JWT Authorizer** bằng URL Issuer của Cognito User Pool và sử dụng App Client ID làm audience.
4. Cấu hình các route:
   - **Route công khai (không có authorizer):** `GET /api/health`, `GET /api/auth-config`, `GET /api/dataset`.
   - **Route được bảo vệ (đã gắn JWT authorizer):** `/api/family`, `/api/history` và `ANY /api/{proxy+}`.

### 2. Tạo CloudFront Distribution
1. Mở **CloudFront** → **Create distribution**.
2. Đặt **Origin** đầu tiên là S3 bucket, chọn **Origin access control (OAC)**, sau đó dán bucket policy được tạo vào **S3 → Permissions → Bucket policy**. Đặt **Default root object** là `index.html` và ánh xạ behavior **Default (`*`)** đến S3 (`web/`).
3. Thêm **Origin** thứ hai trỏ đến URL endpoint của API Gateway, sau đó tạo **Behavior** thứ hai cho path pattern `/api/*` với chức năng caching bị tắt và chuyển tiếp các header `Authorization`.

### 3. Kiểm tra website đang hoạt động và mô hình Vision
Tôi đã mở URL CloudFront (`*.cloudfront.net`), đăng nhập bằng Cognito, tải lên một ảnh mẫu nằm ngoài 35 ảnh tham chiếu và đặt câu hỏi bằng tiếng Việt. Ứng dụng hiển thị câu trả lời bên cạnh ảnh gốc và hiển thị chính xác lớp phủ bounding box (lớp phủ này cũng có thể được tắt nếu mô hình gán nhãn sai một bộ phận cơ thể).

![AWS API CloudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_1.png)
![AWS API CloudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_2.png)
![AWS API CloudFront](/aws-fcaj-report/images/5-Workshop/5.5-api-cloudfront/aws_cf_3.png)
