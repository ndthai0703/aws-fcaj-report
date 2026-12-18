---
title: "Event 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# AWS re:Invent 2026 Watch & Build Party - Ho Chi Minh City

### Đề bài & Quy trình thực hiện (90 phút với Kiro và AgentWorks)

* **Mục tiêu đề bài:** Xây dựng hoàn chỉnh trang web bán các thiết bị công nghệ tân trang (laptop, điện thoại, máy tính bảng) dựa trên bộ đề và dữ liệu mẫu từ `kenzy-tran/take-ownership-challenge`, tuân thủ đúng tech stack và các tiêu chí kiểm thử trong thời gian giới hạn 90 phút.
* **Cách mình triển khai cùng Kiro + AgentWorks:**
  * Dùng **AgentWorks** ngay từ đầu để quét yêu cầu đề bài và xuất ra bộ tài liệu `agentworks-docs/requirements.md` cùng `execution-plan.md` trước khi sinh code.
  * Chia nhỏ từng phần theo đúng kế hoạch để hoàn thiện lần lượt từ backend, frontend cho đến viết test kiểm tra logic, đồng thời commit từng bước lên GitHub theo đúng quy định.

### Sản phẩm hoàn thiện

* **Backend (FastAPI + SQLAlchemy Core + SQLite):**
  * Quản lý môi trường bằng `uv` và chạy `app/seed.py` để nạp 10 sản phẩm mẫu vào SQLite.
  * Xây dựng các API route cho `products` và `orders`, tách riêng logic tính phí vận chuyển và kiểm tra tồn kho (`rules/shipping.py`, `rules/stock.py`).
  * Viết unit test bằng `pytest` trong `backend/tests/test_rules.py` để kiểm tra các quy tắc nghiệp vụ.
* **Frontend (React + TypeScript + Vite):**
  * Hoàn thiện đầy đủ luồng người dùng: `Home` (trang chủ), `Product` (chi tiết sản phẩm), `Cart` (giỏ hàng), `Checkout` (thanh toán), `Confirmation` (xác nhận đơn hàng).
  * Làm thêm phần trang quản trị gồm `AdminProducts` và `AdminOrders`, kèm unit test ở `frontend/tests/unit.test.tsx`.

### Rút kinh nghiệm sau thử thách
Làm bài trong 90 phút giúp mình thấy rõ sức mạnh của Kiro và AgentWorks khi cần dựng nhanh cả backend FastAPI lẫn frontend React. Tuy nhiên, mình cũng nhận ra AI chỉ hỗ trợ tăng tốc phần viết code, còn việc đọc kỹ đề bài, kiểm tra lại các route, logic tồn kho/ship hàng và tự test từng màn hình vẫn phải do mình tự kiểm soát để tránh lỗi sót trước khi nộp bài.

---

## Minh chứng tham gia sự kiện

![Ảnh tham gia sự kiện](/images/4-EventParticipated/event3-1.jpg)
![Ảnh tham gia sự kiện](/images/4-EventParticipated/event3-2.jpg)
