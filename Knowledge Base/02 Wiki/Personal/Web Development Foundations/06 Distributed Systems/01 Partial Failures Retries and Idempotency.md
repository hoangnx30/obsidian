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

# Thất bại từng phần retry và idempotency

## Khi hệ thống có hơn một tiến trình

Browser, API và DB đã là các thành phần giao tiếp qua mạng. Không cần microservices mới gặp vấn đề phân tán. Tình huống khó là một phía không biết phía kia đã làm xong chưa.

```text
Client → API → DB commit thành công
Client ← kết nối bị mất trước khi nhận response
Client thấy timeout, nhưng đơn đã tồn tại
```

“Không nhận được thành công” khác “biết chắc thao tác thất bại”. Retry thao tác ghi cần một danh tính nghiệp vụ ổn định.

## Retry có điều kiện và ngân sách

[AWS về timeout, backoff và jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) là điểm đọc cho việc tránh khuếch đại tải khi hệ thống lỗi. Chỉ retry lỗi được contract cho là có thể tạm thời; giới hạn số lần, tổng deadline và dùng backoff có jitter. Nhiều tầng cùng retry có thể nhân số lượt gọi.

Bài tập số học: 3 tầng, mỗi tầng tối đa 3 lần gọi kể cả lần đầu, có thể tạo 27 lượt ở tầng cuối. Đặt nơi chịu trách nhiệm retry thay vì bật ở mọi SDK và service mà không tính tổng.

## Contract idempotency mẫu

Đây là thiết kế lab cần triển khai và kiểm thử, không phải snippet production:

```text
Khóa: (actor_id, operation_type, idempotency_key) có UNIQUE
Lưu thêm: fingerprint input, trạng thái và kết quả nghiệp vụ
Cùng key, cùng input → trả lại cùng kết quả đã hoàn tất
Cùng key, khác input → báo xung đột
Key mới → thao tác mới
```

Nếu order và receipt nằm cùng DB, thiết kế chúng commit trong cùng transaction. UNIQUE xử lý hai request đồng thời tranh cùng key; xử lý lỗi insert conflict theo đúng semantics DB và đọc lại receipt sau khi giao dịch cạnh tranh hoàn tất.

Không ghi receipt “thành công” trước rồi tạo order ở transaction khác. Không xóa key quá sớm so với khoảng thời gian client có thể gửi lại. Nếu thao tác liên quan nhà cung cấp thanh toán, cần dùng danh tính thao tác/khả năng idempotency của phía đó và cơ chế reconciliation; transaction local không bao trùm hệ thống bên ngoài.

## Trạng thái đang chạy

Cần định nghĩa client nhận gì khi request đầu vẫn đang chạy: chờ có giới hạn, 202 kèm đường tra cứu, hoặc trạng thái xung đột được mô tả. Bản ghi in-progress để lại sau crash phải có cách phục hồi, không khóa nghiệp vụ mãi mãi.

Việc replay kết quả cũng phải kiểm tra identity/quyền phù hợp; idempotency key không phải vé để đọc response của user khác.

## Lab

1. Gửi cùng key tuần tự hai lần: một order, một lần trừ stock.
2. Gửi cùng key đồng thời: invariant vẫn giữ.
3. Dùng key cũ với quantity khác: không lặng lẽ trả một đơn không khớp input.
4. Cho DB commit rồi cắt response bằng cơ chế lỗi trong app lab; retry phải tìm lại kết quả.
5. Dừng process ở các điểm trước/sau commit; viết kết quả dự kiến và đo thực tế.

**Đạt:** bảng failure case chỉ rõ biết thất bại, biết thành công hay chưa biết; mỗi trạng thái có cách phục hồi.

## Câu hỏi mở

Idempotency key nên sống bao lâu? Một nút bấm hai lần có cùng ý định hay là hai lần mua hợp lệ? Cần quyết định từ sản phẩm và contract client.


## Evidence và đọc tiếp

- [AWS Timeouts Retries and Backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — retry budget và jitter. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
