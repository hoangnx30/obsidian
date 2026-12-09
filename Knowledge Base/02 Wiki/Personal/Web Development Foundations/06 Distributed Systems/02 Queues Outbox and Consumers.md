---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - distributed-systems
---

# Queue transactional outbox và consumer chống trùng

## Khoảng trống giữa commit và publish

Tạo order rồi gửi email trực tiếp có hai tình huống:

- Commit order xong, process chết trước gửi email: đơn có nhưng không có thông báo.
- Gửi email trước, transaction rollback: email thông báo một đơn chưa tồn tại.

Bài tập dùng **transactional outbox**: cùng transaction ghi order và một event vào bảng outbox; worker đọc event đã commit rồi gửi tới broker hoặc xử lý tiếp.

```text
Transaction DB: order + outbox event → commit
Publisher: đọc outbox → publish → nhận confirm → đánh dấu
Consumer: nhận message → ghi kết quả → ack
```

## Outbox không xóa mọi cửa sổ lỗi

Publisher có thể publish thành công rồi chết trước đánh dấu outbox. Event sẽ được gửi lại. Consumer có thể ghi kết quả thành công rồi chết trước ack. Message có thể được giao lại.

[RabbitMQ Confirms and Acknowledgements](https://www.rabbitmq.com/docs/confirms) phân biệt publisher confirm với consumer acknowledgement. Confirm ở publisher không chứng minh nghiệp vụ phía consumer đã hoàn tất. Đừng gán nhãn “exactly once” chỉ vì có broker và ack.

## Thiết kế consumer cho lab

Nếu tác dụng là ghi dữ liệu trong một DB:

```text
BEGIN
  ghi event_id vào processed_events với UNIQUE
  nếu là event mới: áp dụng thay đổi nghiệp vụ
COMMIT
ACK
```

Việc ghi dedupe và thay đổi nghiệp vụ phải có tính nguyên tử trong phạm vi đã chọn. Nếu chỉ đánh dấu đã xử lý trước rồi thực hiện tác dụng sau ở transaction khác, crash có thể làm mất công việc.

Với email, DB và nhà cung cấp email không có chung transaction. Dùng idempotency phía provider nếu có hoặc quy trình gửi/reconcile phù hợp; nếu không có thì phải thừa nhận cửa sổ có thể gửi trùng hoặc mất tùy thứ tự thiết kế. Trong lab, dùng email sink giả ghi theo event_id để tập phân tích trước.

## Queue cần vận hành

- Giới hạn concurrency và prefetch để consumer không giữ quá nhiều công việc.
- Retry tạm thời có giới hạn và độ trễ; tránh vòng lặp lỗi nóng.
- Dead-letter cho message không xử lý được; có cách điều tra và replay sau khi sửa.
- Theo dõi độ dài queue, tuổi message cũ nhất, thời gian xử lý và số lần retry.
- Thứ tự toàn queue không tự bảo đảm khi nhiều consumer và redelivery; nếu nghiệp vụ cần thứ tự theo order, thiết kế riêng theo khóa/version.

## Lab

1. Thêm outbox cùng transaction tạo đơn. Cố tình rollback; không có order lẫn event.
2. Dừng publisher sau publish nhưng trước đánh dấu; khởi động lại, quan sát event trùng.
3. Dừng consumer sau commit nhưng trước ack; tác dụng DB không được nhân đôi.
4. Tạo message không hợp lệ; chứng minh retry kết thúc và message có nơi điều tra.
5. Replay từ dead-letter theo quy trình có audit; kiểm tra dedupe vẫn đúng.

**Đạt:** với mỗi điểm crash, bạn chỉ ra record nào tồn tại, message có thể giao lại không và invariant nào bảo vệ kết quả.

## Liên hệ

Quay lại bài OS về shutdown và bài DB về transaction. Worker nhận tín hiệu dừng phải phối hợp với ack và khả năng giao lại, không chỉ đóng process cho nhanh.

## Câu hỏi mở

Khi event v2 thêm trường hoặc thay đổi ý nghĩa, consumer cũ sẽ làm gì? Dedupe key và thời gian lưu processed_events có phù hợp tuổi message có thể replay không?


## Evidence và đọc tiếp

- [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — dual write outbox và message trùng. Truy cập 2026-12-07.
- [RabbitMQ Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms) — ack confirm và redelivery. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
