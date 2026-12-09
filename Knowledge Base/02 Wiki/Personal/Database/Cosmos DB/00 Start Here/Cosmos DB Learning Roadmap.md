---
type: workflow
status: active
created: 2026-12-06
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Lộ trình học Cosmos DB từ cơ bản đến nâng cao

## Cách dùng guideline

Đây là lộ trình cá nhân, không phải chứng chỉ hay cam kết học xong trong một thời gian cố định. Ví dụ xuyên suốt là cửa hàng online: customers, orders, inventory và products. Đi từ bài giải thích tới lab; chỉ đánh dấu hoàn thành khi giải thích và tái hiện được hành vi.

## Trước khi bắt đầu — Vì sao chọn database này?

Đọc [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|so sánh PostgreSQL]] và [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Choosing Cosmos DB or PostgreSQL|tiêu chí chọn database]]. Viết một use case phù hợp và một use case không nên ưu tiên Cosmos, kèm lý do về query/transaction/scale.

## Chặng 1 — Nắm nền tảng

Đọc Resource Model → RU and Capacity → Data Modeling. **Đầu ra:** sơ đồ account/database/container/item, 5 access patterns và schema đơn hàng. **Qua chặng:** giải thích được vì sao schema linh hoạt vẫn cần validation, RU khác RU/s và vì sao không bắt đầu bằng chọn key theo cảm tính.

## Chặng 2 — Làm việc với dữ liệu

Đọc SDK and CRUD → Queries and Pagination → phần partition của Deep Dive. **Đầu ra:** CRUD đúng địa chỉ, lịch sử đơn có phân trang, so sánh point read và query. **Qua chặng:** đọc sai key được chẩn đoán đúng, hiểu replace/upsert/PATCH khác nhau. Làm lab 1–2.

## Chặng 3 — Thiết kế và tối ưu

Đọc hết Data Modeling, Deep Dive và Indexing and Query Tuning. **Đầu ra:** hai phương án key, baseline query và thay đổi index có số đo. **Qua chặng:** giải thích hot partition, trade-off embed/reference và transaction scope. Làm lab 3.

## Chặng 4 — Bảo vệ độ đúng

Đọc Consistency and Sessions → phần ETag của Deep Dive → Transactions and Idempotency. **Đầu ra:** tái hiện lost update, conflict 412, rollback batch và request lặp. **Qua chặng:** phân biệt consistency, concurrency, atomicity và idempotency. Làm lab 4–6.

## Chặng 5 — Bất đồng bộ và vòng đời

Đọc Change Feed → TTL and Retention. **Đầu ra:** projection có thể rebuild, retry không đếm trùng, chính sách soft delete/TTL. **Qua chặng:** giải thích consumer bị dừng lâu thì sao, latest version thiếu thông tin nào. Làm lab 7.

## Chặng 6 — Vận hành và kiến trúc nâng cao

Đọc Diagnostics → Security → Replication Backup and Recovery → Advanced Architecture. **Đầu ra:** runbook, ma trận quyền, phục hồi thử và ADR cho một thiết kế. **Qua chặng:** nêu failure modes, chi phí, RPO/RTO và rollback. Làm lab 8 và capstone.

## Nhịp học gợi ý

Mỗi buổi: 20–30 phút đọc, phần còn lại thực hành và ghi nhật ký. Đây là gợi ý tổ chức, không phải ước lượng độ khó chính thức. Nếu chưa có cloud lab, hoàn thành thiết kế trên giấy nhưng để trạng thái chưa kiểm chứng với những bài yêu cầu dịch vụ thật.

## Tự đánh giá

- [ ] Chặng 1 — Nền tảng và mô hình.
- [ ] Chặng 2 — CRUD/query.
- [ ] Chặng 3 — Key/index.
- [ ] Chặng 4 — Concurrency/transaction/retry.
- [ ] Chặng 5 — Event/lifecycle.
- [ ] Chặng 6 — Operations/advanced.
- [ ] Capstone — Có bằng chứng cho các invariant đã chọn.

Tránh học thuộc giới hạn rời rạc. Hãy trả lời: yêu cầu nào dẫn tới quyết định này, failure nào nó xử lý, còn failure nào chưa xử lý?

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Design and develop learning path](https://learn.microsoft.com/en-us/training/paths/design-develop-azure-cosmos-db-database-solutions/)
- [Secure optimize deploy](https://learn.microsoft.com/en-us/training/paths/secure-optimize-deploy-azure-cosmos-db-solutions/)
