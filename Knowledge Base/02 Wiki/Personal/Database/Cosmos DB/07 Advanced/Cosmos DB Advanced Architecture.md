---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Multi-tenant, migration, CQRS và search

## Định hướng

Phần này học sau CRUD, partition, ETag và transaction. Đây là các thiết kế tổng hợp, không phải yêu cầu phải bật mọi tính năng.

### Multi-tenant

Với cửa hàng dạng SaaS, mỗi shop là tenant. So sánh tách account/container/partition bằng isolation, quy mô tenant, vận hành và chi phí. Một tenant cực lớn có thể cần chiến lược khác tenant nhỏ. CustomerId trong một shop phải có scope rõ; không mặc định mã giống nhau ở mọi shop chỉ một khách.

### Migration

Ví dụ muốn đổi `/customerId` sang key chi tiết hơn: lập target schema, backfill, bắt thay đổi tiếp tục phát sinh, đối chiếu, cutover và rollback. Nếu dual-write, mô tả lỗi một bên thành công, một bên thất bại. Không coi đổi partition key là PATCH một field bình thường.

### CQRS và materialized views

Nguồn đơn tối ưu ghi theo order; read model tối ưu lịch sử theo customer. Ghi rõ độ trễ, cách xử lý delete, checkpoint và rebuild. Read model tăng tốc đúng access pattern nhưng làm kiến trúc nhiều trạng thái hơn.

### Stored procedures, triggers và UDF

Đọc thêm phạm vi thực thi/transaction, giới hạn tài nguyên và SDK trước khi đặt logic ở database. Cân nhắc khả năng debug, deploy, version và portability. Không mặc định trigger được chạy ở mọi đường ghi nếu client không cấu hình gọi nó.

### Vector/full-text/hybrid search

Cosmos hỗ trợ lưu và tìm vector cùng document theo vector policy/index. [Vector search](https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search)

Ví dụ tìm sản phẩm theo ý nghĩa: lưu nội dung, embedding và embeddingModelVersion. Đánh giá recall, latency, RU và filter quyền; gần nhau theo vector không chứng minh người dùng được phép đọc. So sánh exact/approximate bằng bộ câu hỏi thật. Full-text/hybrid là nhánh đọc tiếp, cần kiểm tra support/config hiện hành; phần này chưa cung cấp hướng dẫn triển khai chi tiết các tính năng đó.

## Bài tập

Chọn một chủ đề và viết ADR một trang: vấn đề, hai phương án, trade-off, failure modes, cách đo, migration và rollback. Không cần đổi hệ thống chỉ để hoàn thành bài.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Hierarchical keys](https://learn.microsoft.com/en-us/azure/cosmos-db/hierarchical-partition-keys)
- [Vector search](https://learn.microsoft.com/en-us/azure/cosmos-db/vector-search)
- [Modeling](https://learn.microsoft.com/en-us/azure/cosmos-db/model-partition-example)
