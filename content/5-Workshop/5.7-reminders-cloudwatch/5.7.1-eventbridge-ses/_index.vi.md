---
title: "EventBridge và Amazon SES"
weight: 7.1
chapter: false
pre: " <b> 5.7.1. </b> "
---

1. Mở **Amazon SES** tại `ap-southeast-1` → **Verified identities**, sau đó xác minh cả email người gửi và email người nhận thử nghiệm (bắt buộc khi SES đang ở chế độ sandbox).
2. Tạo một Lambda function nhẹ thứ hai (`medivqa-reminder-worker`) với các biến môi trường `TABLE`, `POOL` và `SENDER`. Function cần có quyền đọc/cập nhật DynamoDB, tra cứu email Cognito và gọi `ses:SendEmail`.
3. Mở **Amazon EventBridge → Rules → Create rule**, chọn **Schedule** (`rate(1 minute)`) và đặt Lambda nhắc nhở làm target.
4. Trên ứng dụng, tôi đã tải lên một đơn thuốc mẫu, điều chỉnh thời gian được đề xuất, lưu lịch nhắc và xác nhận email đến hộp thư thử nghiệm đúng vào phút đã lên lịch theo `UTC+7`, không bị gửi trùng.

![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-1.png)
![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-2.png)
![AWS ReminderWorker](/aws-fcaj-report/images/5-Workshop/5.7-reminders-cloudwatch/5.7.1-eventbridge-ses/aws_5-7-3.png)
