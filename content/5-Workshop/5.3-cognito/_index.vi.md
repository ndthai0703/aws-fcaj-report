---
title: "Thiết lập xác thực người dùng bằng Amazon Cognito"
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

### 1. Tạo Cognito User Pool
1. Mở console **Amazon Cognito** tại Singapore và nhấn **Create user pool**.
2. Chọn **Email** làm tùy chọn đăng nhập và bật tính năng tự đăng ký kèm mã xác minh email.
3. Trong phần **App integration**, tạo một **App client** công khai (không sử dụng client secret vì frontend chạy trên trình duyệt) và thiết lập Cognito hosted domain, ví dụ: `medivqa-workshop-auth`.
4. Ghi lại **User Pool ID**, **App Client ID** và **Cognito Domain**. Chúng ta sẽ thêm các giá trị này làm biến môi trường trong Lambda và trong JWT authorizer của API Gateway.

### 2. Xác minh tài khoản và khả năng tách biệt hồ sơ
Sau khi triển khai frontend, tôi đăng ký hai tài khoản thử nghiệm riêng biệt trong các cửa sổ ẩn danh và tạo hai hồ sơ gia đình trong Account 1. Mỗi hồ sơ chỉ hiển thị các lần khám của chính hồ sơ đó, đồng thời Account 2 không thể truy cập các bản ghi hoặc tệp tải lên S3 của Account 1.

![AWS Cognito](/aws-fcaj-report/images/5-Workshop/5.3-cognito/aws_cognito_1.png)
![AWS Cognito](/aws-fcaj-report/images/5-Workshop/5.3-cognito/aws_cognito_2.png)
