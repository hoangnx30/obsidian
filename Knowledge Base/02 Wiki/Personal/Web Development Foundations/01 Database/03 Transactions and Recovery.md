---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - database
---

# Transaction concurrency và phục hồi dữ liệu

## Invariant trước transaction

Invariant là điều phải luôn đúng sau mỗi giao dịch hoàn tất. Với cửa hàng: stock không âm; một đơn đặt thành công phải có đủ items; không tạo đơn lần hai khi cùng thao tác bị gửi lại.

Transaction gom thay đổi thành một đơn vị commit/rollback. Nó không tự biết mọi invariant của nghiệp vụ. Xem nền tảng đầy đủ tại [[Knowledge Base/02 Wiki/Personal/Database Transactions and ACID]] và [[Knowledge Base/02 Wiki/Personal/PostgreSQL MVCC and Transaction Isolation]].

## Race condition bán món hàng cuối

Cách lỗi: hai request cùng đọc stock = 1, đều quyết định có hàng, rồi cùng ghi stock = 0. Tránh tách kiểm tra và cập nhật nếu có thể dùng một câu lệnh có điều kiện.

```sql
BEGIN;
UPDATE products
SET stock = stock - 1
WHERE id = 1 AND stock >= 1
RETURNING id, price_cents;
-- Ứng dụng phải kiểm tra có đúng một hàng trả về.
-- Nếu không có: ROLLBACK và báo hết hàng.
-- Nếu có: INSERT orders và order_items bằng giá vừa đọc.
COMMIT;
```

Đây là khung minh họa cho một sản phẩm. Với nhiều sản phẩm, giao dịch phải rollback nếu bất kỳ dòng nào không đủ hàng; dùng thứ tự khóa nhất quán để giảm deadlock. Không gọi cổng thanh toán trong lúc giữ khóa database.

## Isolation cần hiểu đến đâu

Trong PostgreSQL, Read Committed có snapshot theo câu lệnh; Repeatable Read giữ góc nhìn dữ liệu ổn định hơn trong transaction; Serializable có thể hủy giao dịch khi phát hiện lịch chạy không an toàn. Xem [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html).

Lab hai session quan trọng hơn học thuộc tên: cho A đọc, B sửa và commit, rồi A đọc lại; ghi kết quả theo isolation level. Với lỗi serialization/deadlock, thường cần retry **toàn bộ transaction** từ dữ liệu đầu vào hợp lệ, có giới hạn. Chưa biết kết quả COMMIT do đứt kết nối là tình huống khác: cần tra cứu danh tính thao tác, không retry mù.

## Durability và backup khác nhau

[WAL](https://www.postgresql.org/docs/current/wal-intro.html) ghi log thay đổi trước các trang dữ liệu tương ứng để phục hồi sau crash. Nhưng database ghi sai do bug vẫn có thể được lưu rất bền vững.

[Backup và restore](https://www.postgresql.org/docs/current/backup.html) giải quyết việc phục hồi bản dữ liệu. Replica có thể sao chép cả thao tác xóa nhầm, nên không thay thế backup. Học hai câu hỏi:

- **RPO:** chấp nhận mất tối đa bao nhiêu dữ liệu theo thời gian?
- **RTO:** chấp nhận mất bao lâu để khôi phục hoạt động?

## Lab

1. Hai cửa sổ psql cùng mua sản phẩm stock = 1. Kết quả mong muốn: một thành công, một hết hàng, stock = 0.
2. Cố tình làm INSERT item thất bại sau khi trừ stock. Sau rollback, stock phải trở về ban đầu.
3. Cho A giữ khóa chưa commit; để B cập nhật cùng hàng. Quan sát B chờ; kết thúc A rồi ghi kết quả.
4. Trong database lab, tạo bản dump và restore sang **database mới**. So sánh số hàng, tổng tiền và constraint; không chỉ kiểm tra có file backup.
5. Ghi lại thời gian restore thực đo và dữ liệu nào sẽ mất nếu dùng bản backup đó.

**Đạt:** chứng minh invariant bằng hai request đồng thời, giải thích kết quả unknown khi mất kết nối, có biên bản restore.

## Câu hỏi mở

Sau commit nhưng trước gửi email thì process chết: ai gửi lại? Đây là cầu nối tới outbox ở chặng hệ thống phân tán, không phải lý do kéo email vào transaction SQL.


## Evidence và đọc tiếp

- [PostgreSQL Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) — isolation và retry. Truy cập 2026-12-07.
- [PostgreSQL WAL](https://www.postgresql.org/docs/current/wal-intro.html) — crash recovery. Truy cập 2026-12-07.
- [PostgreSQL Backup and Restore](https://www.postgresql.org/docs/current/backup.html) — chiến lược sao lưu và phục hồi. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
