---
title: "Bản đề xuất"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Giải pháp AWS Serverless cho hồ sơ sức khỏe gia đình và hỏi đáp hình ảnh y tế

### 1. Tổng quan dự án
Một thành viên trong gia đình thường lưu ảnh đơn thuốc, ghi chú triệu chứng và lịch nhắc riêng biệt. Nếu hai người cùng đến một phòng khám, việc xác định ảnh nào thuộc về lần khám nào có thể trở nên khó khăn.

Tôi chọn xây dựng Medical VQA, một website quản lý sức khỏe gia đình dành cho người nói tiếng Việt. Người dùng chọn một hồ sơ, mở một lần khám và đặt câu hỏi về ảnh. Họ cũng có thể lưu câu hỏi cần hỏi thêm để mang theo trong lần hẹn tiếp theo.

### 2. Mục tiêu
### Vấn đề

Trong hầu hết gia đình, các tài liệu y tế như đơn thuốc, kết quả xét nghiệm và ghi chú của bác sĩ thường nằm rải rác trong thư viện ảnh điện thoại hoặc các tập hồ sơ giấy. Nếu hai người trong cùng nhà đến một phòng khám, tình trạng này nhanh chóng trở nên lộn xộn: người dùng có thể quên ảnh nào thuộc về lần khám nào hoặc không nhớ câu hỏi cần hỏi bác sĩ trong lần tiếp theo. Ngay cả khi đưa ảnh vào một cuộc trò chuyện AI thông thường, công cụ đó cũng không tách riêng hồ sơ gia đình, lưu ảnh bên cạnh cuộc trò chuyện hoặc cho phép kiểm tra lại lịch được quét trước khi tạo lời nhắc.

### Giải pháp

Tôi xây dựng **Medical VQA trên AWS**, một ứng dụng web serverless dành cho các gia đình nói tiếng Việt. Sau khi đăng nhập bằng **Amazon Cognito**, người dùng chọn hồ sơ thành viên, mở hoặc tải lên ảnh y tế và đặt câu hỏi bằng tiếng Việt. Backend Python (`web/server.py`) chạy trong container Docker trên **AWS Lambda** thông qua **Amazon ECR**, gửi ảnh và câu hỏi đến mô hình thị giác bên ngoài (**Qwen3-VL** hoặc **Groq**) và hiển thị câu trả lời cùng khung giới hạn ngay cạnh ảnh gốc. Người dùng cũng có thể kiểm tra đơn thuốc đã quét trước khi lưu lời nhắc qua email (do **Amazon EventBridge** và **Amazon SES** xử lý), đồng thời in bản tóm tắt lần khám trước khi đến phòng khám.

### Lợi ích và hiệu quả đầu tư
Thay vì phải tìm kiếm trong lịch sử trò chuyện hoặc album điện thoại trước mỗi cuộc hẹn, mọi thông tin được nhóm theo người và ngày khám. Việc sử dụng serverless tại Region Singapore (`ap-southeast-1`) cũng giúp tôi không phải trả chi phí cho một máy chủ EC2 nhàn rỗi cả ngày. Với lần chạy thử 30 ngày, khoảng 20 người dùng và 2.000 lượt gọi API, chi phí AWS là **0,00 USD** do nằm trong Free Tier và khoản tín dụng sinh viên 100 USD (API mô hình AI bên ngoài được tính riêng).

### 3. Kiến trúc giải pháp
Toàn bộ hệ thống chạy tại `ap-southeast-1` (Singapore) phía sau một URL **Amazon CloudFront**. Các tệp tĩnh được tải từ **Amazon S3** bằng Origin Access Control, trong khi các yêu cầu `/api/*` được chuyển đến **Amazon API Gateway** (HTTP API). Các route riêng tư kiểm tra JWT token của Cognito trước, sau đó chuyển yêu cầu đến container Python **AWS Lambda**. Lambda đọc và ghi dữ liệu lần khám trong **Amazon DynamoDB**, lưu các tệp tải lên riêng tư tại một đường dẫn S3 riêng và lấy khóa của nhà cung cấp AI từ **Systems Manager Parameter Store**. Nếu bật lời nhắc email, **EventBridge** sẽ gọi một Lambda thứ hai mỗi phút để gửi các lời nhắc đến hạn qua **Amazon SES**.

![Mô tả ảnh](/aws-fcaj-report/images/2-Proposal/architecture_aws.png)

### Các dịch vụ AWS được sử dụng
- **CloudFront và S3**: CloudFront phân phối website qua HTTPS và định tuyến lưu lượng `/api/*`. S3 tách các tệp công khai trong `web/` khỏi các thư mục riêng tư `uploads/` và `family/`.
- **Cognito và API Gateway**: Cognito xử lý đăng ký/đăng nhập và cấp JWT token. API Gateway kiểm tra các token này trên những route riêng tư như `/api/family` và `/api/history`.
- **Lambda, ECR và Parameter Store**: Backend Python chạy dưới dạng container image được đẩy lên ECR. Khóa API thị giác bên ngoài được lưu dưới dạng `SecureString` trong Parameter Store thay vì ghi trực tiếp vào mã nguồn.
- **DynamoDB**: Lưu hồ sơ gia đình, các lần khám, lịch sử trò chuyện và trạng thái đã gửi email nhắc nhở hay chưa.
- **EventBridge và SES (tùy chọn)**: Kiểm tra mỗi phút các lời nhắc dùng thuốc đến hạn và gửi email đến địa chỉ Cognito đã xác thực.
- **CloudShell, CloudFormation và CloudWatch**: Được sử dụng để chạy `deploy.sh`, quản lý `stack.yaml` / `registry.yaml` và kiểm tra log khi xảy ra lỗi.

### Thiết kế thành phần
Frontend có 4 tab chính (Hỏi đáp hình ảnh, Hồ sơ gia đình, Lời nhắc và Tóm tắt lần khám), hoạt động trên cả màn hình máy tính và điện thoại. Ở backend, Cognito chỉ cho biết *tài khoản nào* đã đăng nhập, vì vậy tôi vẫn phải liên kết từng bản ghi DynamoDB và khóa S3 với hồ sơ gia đình được chọn. Khi người dùng hỏi về một ảnh, Lambda gọi Qwen3-VL hoặc Groq và trả về cả nội dung tiếng Việt lẫn tọa độ khung giới hạn, để người dùng có thể bật hoặc tắt khung nhằm kiểm tra kết quả.

---

### 4. Triển khai kỹ thuật

**Các giai đoạn triển khai**
- **Tuần 1–4 (Kiến thức cơ bản về AWS):** Thực hành IAM role, S3 bucket riêng tư, subnet VPC và đọc log CloudWatch.
- **Tuần 5–6 (Prototype):** Kiểm thử `web/server.py` cục bộ với 35 ảnh mẫu và 235 câu hỏi tham chiếu, đảm bảo hệ thống có thể xử lý một ảnh hoàn toàn mới chưa từng xuất hiện.
- **Tuần 7–8 (API và Container):** Bổ sung xử lý xem trước ảnh và cơ chế thử lại khi gặp giới hạn HTTP 429, sau đó đóng gói Python API vào Docker và đẩy lên ECR phía sau API Gateway.
- **Tuần 9–12 (Xác thực, triển khai và sửa lỗi):** Kết nối kiểm tra Cognito JWT, kiểm thử khả năng tách biệt hồ sơ trong DynamoDB, triển khai lên CloudFront/S3 (đồng thời sửa lỗi quyền tệp HTTP 500 trên `/app/web/server.py`), sau đó kiểm thử lời nhắc EventBridge + SES và dọn dẹp tài nguyên thử nghiệm.

**Yêu cầu kỹ thuật**
Tôi cần Python, Docker, Lambda Web Adapter và AWS CLI/CloudShell để xây dựng và đẩy container thông qua `deploy/serverless/deploy.sh`. Ở phía AWS, cần thiết lập S3 OAC, HTTP API JWT authorizer, partition key/sort key của DynamoDB cho việc sở hữu nhiều hồ sơ, Parameter Store và xác thực SES sandbox. Ngoài AWS, hệ thống sử dụng khóa API Groq hoặc Qwen3-VL có hỗ trợ đầu vào hình ảnh.

---

### 5. Lộ trình và các mốc quan trọng
- **26/09 – 23/10 (Tuần 1–4):** Thiết lập tài khoản, kiểm tra Region Singapore, thực hành IAM, S3, VPC và CloudWatch.
- **24/10 – 06/11 (Tuần 5–6):** Viết proposal, ước tính ngân sách và xây dựng prototype Qwen3-VL cục bộ.
- **07/11 – 20/11 (Tuần 7–8):** Xử lý lỗi mô hình bên ngoài, thiết lập Dockerfile, đẩy image lên ECR và định tuyến API Gateway.
- **21/11 – 04/12 (Tuần 9–10):** Đăng nhập Cognito, kiểm thử tách biệt DynamoDB, xuất bản CloudFront và xử lý lỗi HTTP 500 trong CloudWatch.
- **05/12 – 19/12 (Tuần 11–12):** Kiểm tra giao diện di động, thử nghiệm email EventBridge + SES, demo cuối kỳ và dọn dẹp stack.

### 6. Ước tính ngân sách
Dựa trên mức giá của AWS Singapore (`ap-southeast-1`) và các ưu đãi Free Tier, chi phí ước tính cho khối lượng công việc thử nghiệm trong 30 ngày (khoảng 20 người dùng hoạt động và 2.000 lượt gọi API) như sau:

### Chi phí hạ tầng
- **S3 và CloudFront:** Lưu trữ 1 GB, 2.000 lượt đọc, 2 GB lưu lượng — **0,00 USD/tháng** (Free Tier).
- **Amazon ECR:** Container image 0,5 GB — **0,00 USD/tháng** trong Free Tier (khoảng 0,05 USD/tháng sau đó).
- **API Gateway và API Lambda:** 2.000 yêu cầu HTTP và 2.000 lượt gọi Lambda (4.000 GB-s) — **0,00 USD/tháng** (Free Tier).
- **EventBridge và Lambda nhắc nhở (tùy chọn):** Chạy mỗi phút tương đương 43.200 lượt kiểm tra/tháng (5.400 GB-s) — **0,00 USD/tháng** (Free Tier), dù tôi tắt rule ngay sau khi kiểm thử.
- **DynamoDB, SES và CloudWatch:** 5.000 lượt đọc, 1.000 lượt ghi, 100 email thử nghiệm, 0,1 GB log — **0,00 USD/tháng** (Free Tier).

**Tổng chi phí AWS:** **0,00 USD/tháng** phải trả trực tiếp (được bao phủ bởi Free Tier và khoản tín dụng sinh viên 100 USD). Khoảng 200 lượt gọi AI thử nghiệm được theo dõi riêng với nhà cung cấp mô hình.

### 7. Đánh giá rủi ro
- **Nhầm lẫn hồ sơ và quyền riêng tư:** Tôi chỉ sử dụng hồ sơ giả và ảnh mẫu trong quá trình kiểm thử, đồng thời kiểm tra mọi route riêng tư bằng hai tài khoản Cognito riêng biệt để đảm bảo các bản ghi được tách biệt.
- **Sai sót của AI và giới hạn tốc độ:** Vì mô hình thị giác có thể đọc sai ảnh hoặc gặp giới hạn HTTP 429, giao diện vẫn giữ ảnh gốc để người dùng kiểm tra hoặc chỉnh sửa thông tin trước khi lưu, đồng thời giữ câu hỏi trên màn hình để thử lại.
- **Chi phí AWS phát sinh:** Việc để rule EventBridge chạy mỗi phút hoặc giữ các image ECR cũ có thể tiêu tốn tín dụng, vì vậy tôi tắt lịch sau khi kiểm thử và xóa các stack không sử dụng.
