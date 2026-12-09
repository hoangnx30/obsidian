---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - software-design-and-testing
---

# Nghiệp vụ module và hợp đồng giao tiếp

## Thiết kế bắt đầu từ hành vi

Yêu cầu “làm API tạo đơn” chưa nói đủ. Cần hỏi: ai được tạo, giá lấy ở đâu, hết hàng xử lý thế nào, gửi lại request có tạo đơn nữa không, có được hủy đơn đã thanh toán không?

Viết invariant và trạng thái trước khi chia folder. Ví dụ vòng đời lab:

```text
pending → paid
pending → cancelled
paid không được quay về pending bằng API cập nhật thông thường
```

Đây là quy tắc của bài tập, không phải mô hình chung cho mọi cửa hàng. Khi có refund, cần bổ sung trạng thái và nghiệp vụ riêng.

## Ranh giới module

Một cấu trúc minh họa:

```text
orders/
  domain/          quy tắc và trạng thái đơn
  application/     điều phối use case
  adapters/        HTTP, database, email
```

Tên thư mục không tạo ra thiết kế tốt. Điều cần kiểm tra là: quy tắc hủy đơn có nằm rải trong controller, component và SQL không? Đổi nhà cung cấp email có buộc sửa quy tắc stock không?

- **Cohesion:** những phần cùng thay đổi vì một nghiệp vụ nên ở gần nhau.
- **Coupling:** mỗi dependency tạo chi phí phối hợp khi thay đổi.
- **Encapsulation:** interface che được quyết định nội bộ, thay vì chỉ bọc một lời gọi.
- **Dependency inversion:** logic cốt lõi có thể gọi một contract do nó cần, adapter bên ngoài cung cấp triển khai.

Không cần tạo interface cho mọi hàm. Bắt đầu bằng module đơn giản; thêm ranh giới khi có thay đổi, dependency hoặc khả năng kiểm thử thật sự cần cô lập.

## Contract giữa frontend và backend

Ví dụ tự thiết kế, chưa phải API đã triển khai:

```text
POST /orders
Input: danh sách product_id và quantity
Identity: lấy từ session đã xác thực
Price: server đọc dữ liệu giá hợp lệ
Success: 201 với order_id
Out of stock: mã lỗi nghiệp vụ ổn định
Duplicate operation: áp dụng contract idempotency ở chặng phân tán
```

Định nghĩa kiểu dữ liệu, trường bắt buộc, giới hạn, lỗi và compatibility. TypeScript type không tự validate JSON từ network ở runtime. Không nhận user_id hay price do client gửi rồi coi đó là sự thật có thẩm quyền.

## Quyết định thiết kế cần review

[Google Code Review Guide](https://google.github.io/eng-practices/review/reviewer/looking-for.html) là tài liệu đọc về design, functionality, complexity và tests. Áp dụng bằng cách kiểm tra một diff có làm đúng nhu cầu và có dễ hiểu hơn cho người tiếp theo không; tránh thêm abstraction chỉ vì có thể cần trong tương lai.

## Lab

1. Viết bảng trạng thái và các chuyển trạng thái được phép cho order.
2. Viết contract tạo/hủy đơn: input, identity, output, lỗi, transaction boundary.
3. Tách một hàm quyết định có được hủy đơn khỏi HTTP và DB; test bằng dữ liệu thuần.
4. Thay adapter gửi email bằng bản ghi nhận trong bộ nhớ; quy tắc hủy đơn không đổi.
5. Viết một quyết định ngắn: vấn đề, hai lựa chọn, lựa chọn hiện tại, hệ quả và dấu hiệu cần xem lại.

**Đạt:** người khác đọc contract có thể triển khai client và dự đoán các trường hợp lỗi mà không phải xem toàn bộ backend.

## Câu hỏi mở

Một modular monolith đã đủ cho dự án chưa? Việc tách service giải quyết nhu cầu deploy/ownership nào, và tạo thêm thất bại mạng nào?


## Evidence và đọc tiếp

- [Google Code Review Guide](https://google.github.io/eng-practices/review/reviewer/looking-for.html) — tiêu chí review thiết kế và độ phức tạp. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
