---
type: index
status: active
created: 2026-12-06
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Cosmos DB Learning Index — Mục lục học từ cơ bản đến nâng cao

Phạm vi chính: **Azure Cosmos DB for NoSQL**. Ngôn ngữ: tiếng Việt; giữ thuật ngữ kỹ thuật tiếng Anh để tra cứu. Ví dụ cửa hàng online độc lập với M6.

## Bắt đầu ở đây

- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|Cosmos DB so với PostgreSQL]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Choosing Cosmos DB or PostgreSQL|Khi nên và không nên dùng từng database]]

- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Learning Roadmap|Lộ trình sáu chặng và điều kiện qua bài]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Knowledge Map|Bản đồ kiến thức tổng quan]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Study Glossary|Thuật ngữ]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài lab và capstone]]

## Các thư mục

| Thư mục | Nội dung | Trạng thái |
|---|---|---|
| [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/index|00 Start Here]] | Bắt đầu và bản đồ học | active |
| [[02 Wiki/Personal/Database/Cosmos DB/01 Foundations/index|01 Foundations]] | Nền tảng | active |
| [[02 Wiki/Personal/Database/Cosmos DB/02 Modeling and Partitioning/index|02 Modeling and Partitioning]] | Thiết kế dữ liệu và partition | active |
| [[02 Wiki/Personal/Database/Cosmos DB/03 SDK and Queries/index|03 SDK and Queries]] | SDK, query và index | active |
| [[02 Wiki/Personal/Database/Cosmos DB/04 Consistency and Transactions/index|04 Consistency and Transactions]] | Consistency, transaction và độ đúng | active |
| [[02 Wiki/Personal/Database/Cosmos DB/05 Events and Lifecycle/index|05 Events and Lifecycle]] | Sự kiện và vòng đời dữ liệu | active |
| [[02 Wiki/Personal/Database/Cosmos DB/06 Operations and Security/index|06 Operations and Security]] | Vận hành, bảo mật và phục hồi | active |
| [[02 Wiki/Personal/Database/Cosmos DB/07 Advanced/index|07 Advanced]] | Kiến trúc nâng cao | active |
| [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/index|08 Labs]] | Thực hành và capstone | active |

## Mục lục trực tiếp từng bài

### 00 Start Here

- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Choosing Cosmos DB or PostgreSQL|Khi nào nên dùng Cosmos DB, khi nào nên dùng PostgreSQL?]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Knowledge Map|Cosmos DB — Bản đồ kiến thức]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Learning Roadmap|Lộ trình học Cosmos DB từ cơ bản đến nâng cao]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Study Glossary|Thuật ngữ dùng trong guideline]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|Cosmos DB for NoSQL và PostgreSQL — So sánh theo nhu cầu]]

### 01 Foundations

- [[02 Wiki/Personal/Database/Cosmos DB/01 Foundations/Cosmos DB RU and Capacity|RU, throughput và cách suy nghĩ về chi phí]]
- [[02 Wiki/Personal/Database/Cosmos DB/01 Foundations/Cosmos DB Resource Model|Cosmos DB là gì và tổ chức tài nguyên thế nào?]]

### 02 Modeling and Partitioning

- [[02 Wiki/Personal/Database/Cosmos DB/02 Modeling and Partitioning/Cosmos DB Data Modeling|Thiết kế document theo access patterns]]
- [[02 Wiki/Personal/Database/Cosmos DB/02 Modeling and Partitioning/Cosmos DB Partition and ETag Deep Dive|Cosmos DB — Partition và _etag giải thích bằng ví dụ]]

### 03 SDK and Queries

- [[02 Wiki/Personal/Database/Cosmos DB/03 SDK and Queries/Cosmos DB Indexing and Query Tuning|Index và quy trình tối ưu query]]
- [[02 Wiki/Personal/Database/Cosmos DB/03 SDK and Queries/Cosmos DB Queries and Pagination|SQL query, partition routing và phân trang]]
- [[02 Wiki/Personal/Database/Cosmos DB/03 SDK and Queries/Cosmos DB SDK and CRUD|SDK, point read, create, replace, upsert và PATCH]]

### 04 Consistency and Transactions

- [[02 Wiki/Personal/Database/Cosmos DB/04 Consistency and Transactions/Cosmos DB Consistency and Sessions|Consistency và session token]]
- [[02 Wiki/Personal/Database/Cosmos DB/04 Consistency and Transactions/Cosmos DB Transactions and Idempotency|Transaction, bulk, idempotency và outbox]]

### 05 Events and Lifecycle

- [[02 Wiki/Personal/Database/Cosmos DB/05 Events and Lifecycle/Cosmos DB Change Feed|Change feed và consumer có thể chạy lại]]
- [[02 Wiki/Personal/Database/Cosmos DB/05 Events and Lifecycle/Cosmos DB TTL and Retention|TTL, soft delete và lưu giữ dữ liệu]]

### 06 Operations and Security

- [[02 Wiki/Personal/Database/Cosmos DB/06 Operations and Security/Cosmos DB Diagnostics and Throttling|Diagnostics, 429 và xử lý sự cố có bằng chứng]]
- [[02 Wiki/Personal/Database/Cosmos DB/06 Operations and Security/Cosmos DB Replication Backup and Recovery|Multi-region, backup và phục hồi]]
- [[02 Wiki/Personal/Database/Cosmos DB/06 Operations and Security/Cosmos DB Security and Identity|Identity, quyền dữ liệu và network]]

### 07 Advanced

- [[02 Wiki/Personal/Database/Cosmos DB/07 Advanced/Cosmos DB Advanced Architecture|Multi-tenant, migration, CQRS và search]]

### 08 Labs

- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài lab và capstone cửa hàng online]]

## Nguyên tắc học

1. Đọc bài giải thích, tự vẽ luồng và chạy lab trong môi trường thử.
2. Mọi quyết định phải gắn với access pattern, business invariant hoặc failure mode.
3. Ghi version SDK, môi trường, RU và latency khi thực hành; kết quả một lần chạy không là cam kết của dịch vụ.
4. Code và bài lab trong bộ này là minh họa/đề bài, chưa được chạy bởi tác giả trong lần biên soạn.
5. Thông số, availability, giá và compatibility cần kiểm tra lại trong tài liệu hiện hành trước khi triển khai.

## Tài liệu chính thức

- [Design and develop Cosmos DB solutions](https://learn.microsoft.com/en-us/training/paths/design-develop-azure-cosmos-db-database-solutions/) — học nền tảng và phát triển ứng dụng.
- [Secure, optimize and deploy](https://learn.microsoft.com/en-us/training/paths/secure-optimize-deploy-azure-cosmos-db-solutions/) — hướng đọc tiếp cho vận hành.
- [Cosmos DB documentation](https://learn.microsoft.com/en-us/azure/cosmos-db/) — tra cứu chi tiết theo API.

## Liên quan

- [[02 Wiki/Personal/Database/index|Database Study Area]]
- [[Database Transactions and ACID]]
- [[Database Sharding with PostgreSQL]]

## Evidence và phạm vi

Biên soạn từ cuộc trao đổi và Microsoft Learn, kiểm tra ngày 2026-12-06. Lộ trình, ví dụ và bài tập là tổng hợp của tác giả. Chưa có benchmark, cloud deployment hoặc chứng nhận thực hành. Các ghi nhận code M6 được giữ riêng tại [[M6 Cosmos Usage Notes]].

Cập nhật 2026-12-07: mục lục có tên riêng dễ tìm và liệt kê trực tiếp từng bài; bổ sung comparison/selection, giữ index.md làm đường vào tương thích.
