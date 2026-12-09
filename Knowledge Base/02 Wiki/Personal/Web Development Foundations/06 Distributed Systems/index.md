---
type: index
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - distributed-systems
---

# Hệ thống phân tán thực dụng

## Vị trí trong lộ trình

[[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Database → Mạng → Hệ điều hành → Thiết kế và kiểm thử → Bảo mật → Phân tán]]

**Đầu vào:** Hiểu transaction, network timeout, process crash và kiểm thử failure cases.

## Thứ tự đọc

| Bài | Nội dung | Trạng thái tài liệu |
|---|---|---|
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/01 Partial Failures Retries and Idempotency\|Partial failure và retry]] | Unknown outcome, retry budget, idempotency key và receipt. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/02 Queues Outbox and Consumers\|Queue outbox và consumer]] | Atomic outbox, confirm/ack, dedupe, redelivery và dead-letter. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/03 Consistency Replication and Coordination\|Consistency và điều phối]] | Replica lag, read-your-writes, CAP, cache race, consensus và lease. | active |

Mỗi bài có phần giải thích, ví dụ, lab, tiêu chí hoàn thành và câu hỏi mở. Status `active` nói tài liệu dùng được; không có nghĩa bạn đã hoàn thành bài học.

## Cách học chặng này

1. Đọc một bài và tự vẽ lại cơ chế không nhìn tài liệu.
2. Làm lab bằng dữ liệu giả trong môi trường riêng; lưu lệnh, kết quả và điều còn chưa hiểu.
3. Trả lời câu hỏi mở bằng lập luận hoặc một thí nghiệm nhỏ.
4. Kiểm tra điều kiện qua chặng dưới đây; quay lại bài tương ứng khi chưa đủ bằng chứng.

**Điều kiện qua chặng:** Cắt response sau commit không tạo đơn trùng; crash publisher/consumer không nhân đôi tác dụng DB; nêu rõ giới hạn với tác dụng bên ngoài như email.

## Phần đào sâu sau khi đạt nền

Saga/compensation khi có nhiều dịch vụ; schema evolution của event; partitioning/sharding; quorum và clock; consensus sâu hơn sau khi cần vận hành.

Các mục đào sâu là hướng mở rộng, không phải bài bắt buộc hoàn thành trước khi sang chặng tiếp theo. Với các chủ đề như auth, input và test, áp dụng ngay từ đầu khi xây ứng dụng; thứ tự chặng là thứ tự đào sâu.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Database/04 Scaling/index|Kho bài replication và sharding]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|Dự án thực hành xuyên suốt]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Theo dõi tiến độ và bằng chứng]]

## Evidence

Nội dung và thứ tự học được biên soạn theo yêu cầu người dùng ngày 2026-12-07. Nguồn kỹ thuật và ngày truy cập nằm trong từng bài; danh mục tập trung tại [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|Nguồn của lộ trình]].

## Câu hỏi cần giải quyết

Bạn có thể tái hiện một failure case ở chặng này và giải thích bằng cơ chế vừa học không? Nếu chưa, ghi phần vướng vào tracker thay vì đánh dấu đã hiểu.
