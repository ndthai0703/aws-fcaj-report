---
title: "Event 2"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 4.2. </b> "
---

# FCAJ Community Day

### Lộ trình học AWS cho người mới bắt đầu

**(Diễn giả: Trương Minh Tuấn - Backend Developer, sinh viên ĐH FPT, thực tập sinh FCAJ)**

* **3 trang web chính nên tập trung:** Thay vì xem tutorial lan man trên mạng, Tuấn gợi ý người mới chỉ cần bám theo 3 trang này:
  * **AWS Study Group (First Cloud AI Journey):** Có các bài lab hướng dẫn từng bước bằng tiếng Việt, kèm group Facebook để hỏi khi kẹt lỗi.
  * **AWS Skill Builder:** Có lộ trình học theo từng role, bài quiz và phần ôn thi chứng chỉ (như AWS Cloud Practitioner CLF-C02 gồm 13 module).
  * **AWS Builder Center:** Nơi đọc bài viết, tham gia hackathon và kết nối với các nhóm sinh viên (Student Builder Group như HCMUTE, HUTECH...).
* **Mẹo nhận ưu đãi sinh viên:** Hiện tại tạo tài khoản AWS mới không cần thẻ tín dụng vẫn được nhận $200 credit miễn phí. Ngoài ra, nếu xác thực tài khoản sinh viên trên Builder Center (chỉ cần Gmail cá nhân kèm thẻ sinh viên hoặc thời khóa biểu, duyệt mất khoảng 3 ngày), bạn sẽ nhận được gói Skill Builder 1 năm miễn phí (bình thường tốn $449) và voucher $100 thi chứng chỉ.
* **Nhắc nhở quan trọng:** Làm lab xong nhớ dọn dẹp (clean up) hết tài nguyên. Tuấn kể có bạn trong team quên xóa nên bị trừ mất $60 chỉ trong 1 tuần từ gói $200 credit.

### Bài học từ việc xây dựng "Software Factory"

**(Diễn giả: Henry Đức Bùi - Head of Engineering tại CloudThinker)**

* **Năng suất thực tế với AI:** Team của anh có khoảng 5-6 người nhưng merge được gần 3.000 MR/PR trong 1 tháng (tầm 100 cái/ngày), và 94% trong số đó do AI tự review và merge.
* **Điểm nghẽn mới khi dùng AI:** Khi công ty chịu chi cho nhân viên dùng AI thoải mái ($200-$400/tháng) thì tiền token không còn là vấn đề nữa. Cái kẹt lúc này là **giới hạn của con người** (một người không thể ngồi duyệt cùng lúc 10 con AI chạy) và **giới hạn phần cứng/compute** (máy cá nhân và CI/CD bị quá tải khi chạy hàng chục nghìn test).
* **Cách team anh áp dụng vào quy trình làm việc:**
  * **Cho AI tham gia ngay từ lúc thảo luận:** Tính năng mới bắt đầu từ việc team nói chuyện với nhau chứ không đợi giao ticket. AI nghe cuộc trao đổi rồi xuất ra file HTML/sơ đồ để cả nhóm đọc và góp ý trước khi code.
  * **Đặt prompt mở:** Thay vì ép AI đi theo đúng 1 hướng mình nghĩ sẵn, nên để prompt mở (kiểu *"feel free to advise me"*) để AI tự đề xuất nhiều lựa chọn hơn.
  * **Dùng 1 thư mục điều khiển chung:** Thay vì mở từng repo riêng lẻ, anh tạo một thư mục `control` có file `agent.md` để AI tự quản lý nhiều repo và ghi chú lại bằng Markdown.
  * **Tạo niềm tin để AI tự merge:** Với mấy task bảo trì nhỏ (refactor, check bảo mật, sửa dưới 20 file), AI có thể tự làm và tự merge. Còn với phần giao diện (UI), AI phải tự bật server dev lên, chụp ảnh trước/sau hoặc quay video ngắn để người duyệt kiểm tra nhanh.
  * **Tối ưu tốc độ chạy test:** Team tự dựng server cache lại kết quả test (giảm ~76% thời gian chạy test) và dùng một server mạnh chung để chạy lint, type-check, giúp thời gian chờ CI giảm từ 5-15 phút xuống còn vài chục giây.

### Kinh nghiệm 3 tháng thực tập tại First Cloud Journey

**(Diễn giả: Phúc Khang - Thực tập sinh FCAJ, ngành Kỹ thuật phần mềm)**

* **Lý do chọn Serverless:** Vì học chuyên ngành phần mềm nên Khang không mạnh về mạng hay Linux (EC2, VPC). Bạn quyết định chuyển hướng sang làm game thẻ bài đối kháng thời gian thực bằng kiến trúc Serverless (Lambda, DynamoDB, API Gateway HTTP & WebSocket, Cognito, SQS, EventBridge, Amplify).
* **Những lỗi thực tế rất dễ gặp (mình thấy khá đáng nhớ để né):**
  * **Lỗi SQS Long Polling tạo "request ma":** Khang để một hàm Lambda cứ 20 giây lại hỏi SQS một lần để check hết giờ trong trận. Dù không có ai chơi, nó vẫn chạy ngầm và ngốn gần 863.000 request trong 1 tháng (suýt chạm trần 1 triệu request gói free tier). Sau đó bạn sửa bằng cách đổi sang dùng **EventBridge** làm bộ đếm canh giờ (watchdog).
  * **Phân quyền IAM (Least Privilege):** Lúc đầu bạn gom hết quyền vào chung 1 IAM Role cho tiện, nhưng làm đúng là mỗi Lambda phải có Role riêng với quyền tối thiểu.
  * **Không lưu key trực tiếp trong biến môi trường:** Không nên để private key hay secret key thẳng trong env của Lambda, mà nên dùng **Secrets Manager / KMS** cho thông tin nhạy cảm, còn cấu hình chung thì gom vào **SSM Parameter Store** cho đồng bộ.
  * **Lambda Versions & Aliases:** Trước đó cứ đẩy code mới lên nhánh dev là production cũng bị ảnh hưởng theo vì dùng chung `$LATEST`. Tách bằng Version và Alias giúp hai môi trường không đụng nhau.
  * **Đọc kỹ tài liệu & dùng IaC:** Dùng Next.js 19 deploy lên Amplify bị lỗi môi trường do chưa kiểm tra phiên bản hỗ trợ. Về sau nhóm cũng gom hết hạ tầng từ 3 tài khoản AWS về 1 tài khoản bằng **AWS CDK** và **CloudFormation** thay vì bấm tay trên console.

### AWS Lambda Web Function: Cách tiếp cận mới cho Serverless Web

**(Diễn giả: Thịnh Nguyễn - Cloud / DevOps Engineer)**

* **Hạn chế của Lambda truyền thống:** Kiểu cũ chạy theo cơ chế 1:1 (1 request = 1 microVM), nên khi lượng truy cập tăng đột ngột sẽ bị dính cold start nhiều. Ngoài ra phải đi qua API Gateway (tốn thêm phí và độ trễ) và bị tính tiền theo **wall-clock time** (tức là trong lúc Lambda ngồi chờ database trả dữ liệu về vẫn bị tính tiền).
* **Điểm mới của Lambda Web Function:**
  * Cho phép đóng gói cả backend (như Express, FastAPI) thành Docker container (tối đa 10 GB) rồi deploy thẳng lên, không cần API Gateway để định tuyến nữa.
  * **Xử lý đa luồng (Multi-concurrency):** Một microVM có thể gánh cùng lúc **128 request**. Trong phần demo, chỉ request đầu tiên bị cold start mất khoảng 1,86 giây, còn các request sau đã warm nên chỉ mất khoảng 138 ms.
  * **Bảo mật và tiết kiệm hơn:** Kết hợp với **CloudFront Origin Access Control (OAC)** để frontend gọi thẳng vào Lambda mà không cần mở public ra ngoài internet. Cách tính phí mới cũng chỉ tính theo thời gian CPU thực sự xử lý chứ không tính lúc ngồi chờ DB, giúp giảm khoảng 40-70% chi phí compute.
* **Khi nào vẫn nên dùng kiểu cũ:** Trong phần hỏi đáp, anh có lưu ý với các tác vụ nhỏ lẻ, đơn giản (như tạo link upload S3 hay gửi thông báo) thì Lambda truyền thống vẫn gọn và khởi động nhanh hơn.

### Xây dựng hệ thống bất đồng bộ trên Amazon SQS

**(Diễn giả: Cẩm Đào - Thực tập sinh FCAJ)**

* **Vấn đề gặp phải:** Lúc làm dự án AI đi thi hackathon, nhóm của Đào gọi thẳng từ API Service sang AI Service (dùng Amazon Bedrock) theo kiểu đồng bộ. Kết quả là người dùng phải đứng chờ rất lâu trên trang web, nếu lỡ tắt tab là mất luôn kết quả.
* **Giải pháp với SQS:** Đặt **Amazon SQS** làm hàng đợi trung gian giữa API Service (Producer) và AI Service (Consumer). Khi user gửi yêu cầu, API đẩy job vào SQS rồi trả về trạng thái `Pending` ngay lập tức, còn AI Service sẽ từ từ lấy ra xử lý sau.
* **Các khái niệm cốt lõi trong SQS:**
  * **Standard vs. FIFO:** Hàng đợi Standard cho tốc độ xử lý song song cao nhưng không đảm bảo đúng thứ tự; còn FIFO giữ đúng thứ tự nhờ `MessageGroupId` (nhưng tốc độ sẽ chậm hơn vì các message cùng nhóm phải chờ nhau).
  * **Visibility Timeout & Heartbeat:** Khi một worker đang xử lý message thì SQS sẽ tạm ẩn message đó đi để tránh bị xử lý trùng. Nếu tác vụ chạy lâu hơn dự kiến, cần dùng Heartbeat để gia hạn thêm thời gian.
  * **Long Polling (20 giây) & Dead-Letter Queue (DLQ):** Long polling giúp worker chờ tối đa 20 giây khi hàng đợi trống thay vì gọi hỏi liên tục gây tốn request. Còn DLQ dùng để chứa những message bị lỗi quá số lần thử lại, tránh làm nghẽn hệ thống.
  * **Mở rộng với SNS + SQS:** Khi cần một sự kiện gửi đến nhiều service khác nhau cùng lúc (như ghi log cho nhiều máy con), có thể dùng SNS điều phối vào nhiều SQS.

### Bắt đầu và duy trì đóng góp cho Mã nguồn mở 

**(Diễn giả: Hưng Trần - Senior Engineer tại NAB, Top 25 AWS CDK Contributor)**

* **Thực tế khi mới bắt đầu:** Đừng kỳ vọng gửi PR vào mấy dự án lớn (như Terraform, Kubernetes) là được duyệt ngay. Có những PR chỉ sửa vài dòng nhưng phải chờ cả nửa năm mới được merge, còn những issue dễ thường bị người khác "săn" mất chỉ sau 30-60 phút.
* **Cách có PR đầu tiên (giai đoạn 0 -> 1 PR):** Tìm các nhãn `good first issue`, hoặc một mẹo ít người để ý là làm **bulk refactor** (những thay đổi lớn có sẵn checklist và mẫu của maintainer trên Kubernetes hoặc Cilium, mình chỉ cần làm theo từng mục). Nên giữ PR thật nhỏ và dễ hiểu để người duyệt không ngại merge.
* **Tránh bị kẹt ở "good first issue hell" (giai đoạn 1 -> 20 PR):** Đừng nhảy qua lại giữa quá nhiều repo chỉ để lấy số lượng PR dễ. Hãy dùng 10-20 PR đầu để thử xem mình có thực sự hợp với dự án và cách làm việc của maintainer ở đó không.
* **Giữ thói quen lâu dài (từ 20 PR trở lên):** Điều bất ngờ là 90% đóng góp của anh vào AWS CDK không phải tính năng gì cao siêu, mà chỉ là **nâng cấp version và thêm AWS region mới**. Anh giữ thói quen làm đều khoảng 15 phút mỗi ngày (dù nhiều lúc gặp lỗi test kéo dài tới 4 tiếng). Mẹo của anh là theo dõi trang **AWS What's New** mỗi ngày để cập nhật tính năng mới sớm nhất rồi gửi PR cho CDK, Terraform hoặc Pulumi.
* **Thay đổi tư duy:** Không cần phải đọc hết toàn bộ tài liệu hay hiểu hết kiến trúc dự án rồi mới dám làm. Cứ chọn một issue đã được xác nhận, bắt tay vào sửa và học dần qua chính lỗi đó.

---

## Minh chứng tham gia sự kiện

![Ảnh tham gia sự kiện](/images/4-EventParticipated/event2-1.jpg)
![Ảnh tham gia sự kiện](/images/4-EventParticipated/event2-2.jpg)
