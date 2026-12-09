---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
aliases:
  - "M6 Cosmos DB Knowledge Map"
---

# Cosmos DB — Bản đồ kiến thức

Ngày tổng hợp: 2026-12-06. Phạm vi chính: Azure Cosmos DB for NoSQL. Bản đồ học cá nhân dựa trên Microsoft Learn. Ví dụ và nội dung chung độc lập với M6; quan sát mã nguồn dự án được giữ tại [[M6 Cosmos Usage Notes]].

Liên quan: [[02 Wiki/Personal/Database/Cosmos DB/index|Lộ trình Cosmos DB]].

Đọc chuyên sâu: [[02 Wiki/Personal/Database/Cosmos DB/02 Modeling and Partitioning/Cosmos DB Partition and ETag Deep Dive|Partition và ETag chuyên sâu]] — giải thích độc lập với M6, dùng ví dụ đơn hàng và tồn kho.

## 1. Nền tảng

- Cosmos DB là cơ sở dữ liệu phân tán được Azure quản lý; phân biệt các API/sản phẩm tương thích thay vì áp dụng mọi giới hạn NoSQL cho tất cả.
- Resource hierarchy: account → database → container → item JSON. Container có partition key, indexing policy, TTL và cấu hình throughput tùy mô hình.
- Document có id và dữ liệu nghiệp vụ. Metadata quan trọng: _etag để kiểm soát phiên bản, _ts là thời điểm sửa theo Unix seconds, không phải lịch sử tạo nghiệp vụ bất biến.
- Danh tính item trong container là cặp partition-key value và id; cùng id có thể tồn tại ở hai logical partition khác nhau.
- Schema linh hoạt vẫn cần validation, schemaVersion và quy ước null/missing/date/unit.

## 2. Mô hình dữ liệu và partition

- Thiết kế theo access patterns: point reads, danh sách theo dự án, thống kê, ghi đồng thời và retention.
- Embed cho dữ liệu nhỏ, đọc cùng và cùng vòng đời; reference cho collection tăng không giới hạn hoặc cập nhật độc lập.
- Denormalization giảm truy vấn nhưng cần đồng bộ và đối soát. Cosmos SQL JOIN chủ yếu xử lý mảng trong item, không thay thế relational joins giữa container.
- Logical partition chứa các item cùng partition-key value; physical partitions do Cosmos quản lý.
- Chọn partition key có cardinality cao, phân bố storage/RU đều, ổn định và phù hợp đường đọc chính. Country/status có thể ít giá trị; id phân tán tốt nhưng có thể gây fan-out khi đọc theo project.
- Giới hạn thông thường cho full logical partition: 20 GB, 10.000 RU/s; physical partition: 50 GB, 10.000 RU/s. Hierarchical partition keys cần diễn giải theo full key/prefix, không áp dụng máy móc giới hạn prefix.
- Hierarchical/synthetic partition keys và time buckets xử lý tenant lớn hoặc dữ liệu tăng dài hạn. Cần đánh đổi routing, transaction scope và truy vấn liên bucket.
- Thay partition-key value của item cần thao tác chuyển dữ liệu; thay định nghĩa partition key cần kế hoạch container đích/migration hoặc khả năng dịch vụ phù hợp, không phải PATCH thông thường.

## 3. RU và chi phí

- RU là chi phí một operation; RU/s là throughput. Point read item 1 KB thường 1 RU dưới Session/Eventual; kích thước, consistency, indexing và query shape ảnh hưởng chi phí.
- Manual provisioned, autoscale và serverless có mô hình thanh toán/giới hạn khác nhau. Autoscale không tự sửa hot partition.
- Database shared throughput tiết kiệm khi nhiều container ít tải nhưng chia sẻ tài nguyên; dedicated container throughput tăng khả năng cô lập.
- Tổng chi phí còn có storage/index, regions, backup và network. Đo requestCharge theo use case, không dự đoán chỉ từ số lượng documents.

## 4. CRUD và query

- Ưu tiên point read bằng id + partition key khi biết cả hai; query WHERE id không tự trở thành point read.
- Create thể hiện chỉ tạo mới; replace thay toàn bộ item; upsert tạo hoặc thay thế; PATCH cập nhật đường dẫn; delete cần đúng partition key.
- Upsert không tự merge object và có thể ghi đè dữ liệu từ bản stale. PATCH không đảm bảo luôn rẻ RU hơn replace.
- Parameterized SQL, projection, partition-scoped queries, continuation tokens và kiểm soát concurrency là các kỹ thuật chính.
- OFFSET lớn thường tốn RU; continuation token phụ thuộc query/SDK và không nên được client tự diễn giải. Một page có thể rỗng nhưng vẫn còn continuation.
- fetchAll phù hợp tập dữ liệu hữu hạn; dữ liệu lớn nên đọc từng trang và xử lý tăng dần.
- null khác missing; dùng IS_NULL và IS_DEFINED phù hợp. Chuẩn hóa ngày/giờ và đơn vị timestamp.
- PATCH nested paths cần parent tồn tại; array index là vị trí hiện tại, không phải business identity. Escape JSON Pointer khi field chứa / hoặc ~.

## 5. Index và tối ưu

- Indexing policy: included/excluded paths, range, composite và các loại index chuyên biệt theo tính năng.
- Composite index cần thiết cho ORDER BY nhiều properties; có thể cải thiện filter/order theo nhiều trường.
- Đo RU, query/index metrics, retrieved/output document count, request diagnostics và p95/p99 trước khi tối ưu.
- Index tăng tốc truy vấn nhưng tốn storage và write RU; index transformation cần theo dõi.

## 6. Consistency, concurrency và transaction

- Năm mức: Strong, Bounded Staleness, Session, Consistent Prefix, Eventual. Chọn theo yêu cầu dữ liệu và latency/availability.
- Session cung cấp các bảo đảm trong session; nhiều Functions instance/client cần hiểu propagation của session token để giữ read-your-writes xuyên request.
- Strong consistency không loại bỏ lost update trong chuỗi read-modify-write; _etag/If-Match hoặc atomic operation vẫn cần thiết.
- ETag mismatch thường là 412: đọc lại và đánh giá lại nghiệp vụ; không retry mù bản dữ liệu cũ.
- Transactional batch là ACID trong cùng container và cùng full logical partition key. Bulk/Promise.all không tạo transaction.
- Distributed operations cần idempotency, outbox, saga/compensation và reconciliation; không giả định Cosmos transaction bao trùm Temporal, Redis, mail hoặc SharePoint.
- Unique keys có phạm vi logical partition; create với deterministic identity có thể hỗ trợ chống trùng khi thiết kế đúng scope.

## 7. Event-driven và vòng đời

- Change feed hỗ trợ projection, cache invalidation, tích hợp và xử lý bất đồng bộ.
- Latest-version mode phản ánh create/update mới nhất, không đảm bảo mọi intermediate version và không phát hard delete.
- All-versions-and-deletes mode cần continuous backup và khả năng hỗ trợ tương ứng; retention/SDK/language/Functions model phải kiểm tra trước khi chọn.
- Consumer cần idempotency, checkpoint/lease, theo dõi lag và xử lý poison records; không giả định global ordering/exactly-once side effects.
- TTL dùng cho dữ liệu có hạn sử dụng; dựa trên last-modified time, không thay thế business due date, audit hoặc backup. Soft-delete/tombstone cần retention đủ để consumer xử lý.

## 8. Vận hành và bảo mật

- 400: request/query sai; 401/403: authentication/authorization/network; 404: item hoặc routing sai; 409: identity/unique conflict; 412: concurrency condition; 429: throttling; 408/503: timeout/availability cần xem diagnostics.
- Tôn trọng retry-after; retry có giới hạn, backoff/jitter; timeout không chứng minh write chưa commit. Giới hạn concurrency và làm operation retry-safe.
- Dùng lại CosmosClient theo process, cấu hình vùng và timeout theo workload; tránh tạo client mỗi request.
- Theo dõi RU, normalized RU theo partition, 429 và latency, storage/index size, failures, change-feed lag và ngân sách.
- Entra ID/Managed Identity, data-plane RBAC, least privilege, private endpoints/firewall, quản lý secrets và encryption.
- Multi-region: single/multi-write, failover, conflict resolution, RPO/RTO, zone redundancy và chi phí. Replication không phải backup.
- Periodic/continuous backup, point-in-time restore và diễn tập restore cần được thiết kế độc lập với failover.
- Emulator không thay thế kiểm chứng cloud về identity, replication, limits và performance. Test logic cho races, retries, pagination, idempotency, partial failure và schema migration.

## 9. Chủ đề chuyên sâu

- Stored procedures/triggers/UDF và giới hạn transaction/thời gian/partition.
- Multi-tenant isolation theo account/database/container/partition; noisy-neighbor và tenant lớn.
- Zero-downtime migrations: backfill, change capture, verification, cutover và rollback; version hóa schema.
- Outbox, CQRS/materialized views, event sourcing và reconciliation; change feed mặc định không tự là immutable audit log.
- Analytical integration/ETL: tách dashboard nặng khỏi OLTP khi phù hợp; xác minh sản phẩm và availability hiện hành.
- Vector, full-text và hybrid search: embedding version/dimension, similarity metric, index, filtering, RU, recall và trạng thái hỗ trợ.
- Capacity planning, load/chaos testing và failure budgets.

## 10. Thứ tự học đề xuất

1. JSON/resource model → CRUD → id + partition key.
2. Data modeling → logical/physical partitions → RU.
3. SQL/indexes → pagination → diagnostics.
4. Consistency → ETag → transactions → idempotency.
5. Change feed → TTL → observability/security/backup.
6. Multi-region → migrations → outbox/CQRS → search/analytics.

## Nguồn chính thức

- [Overview](https://learn.microsoft.com/en-us/azure/cosmos-db/overview)
- [Partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning-overview)
- [Request Units](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units)
- [Consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)
- [Transactional batch](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)
- [Optimistic concurrency](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/database-transactions-optimistic-concurrency)
- [Indexing policy](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/how-to-manage-indexing-policy)
- [Query metrics](https://learn.microsoft.com/en-us/azure/cosmos-db/sql-api-sql-query-metrics)
- [Partial document update](https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update)
- [Change feed modes](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/change-feed-modes)
- [Reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db)
