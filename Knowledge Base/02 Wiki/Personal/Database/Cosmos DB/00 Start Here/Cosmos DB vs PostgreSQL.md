---
type: concept
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Cosmos DB for NoSQL và PostgreSQL — So sánh theo nhu cầu

## Phạm vi so sánh

Cosmos DB for NoSQL là dịch vụ phân tán được Azure quản lý; PostgreSQL là database engine có thể tự vận hành hoặc dùng dịch vụ managed. So sánh managed Cosmos với một PostgreSQL tự cài thiếu HA sẽ không công bằng. Các bảng sau là phân tích kiến trúc, không phải benchmark về tốc độ hay giá.

## 1. Mô hình dữ liệu và query

| Tiêu chí | Cosmos DB for NoSQL | PostgreSQL |
|---|---|---|
| Đơn vị dữ liệu | Item JSON trong container | Row trong table; hỗ trợ JSON/JSONB |
| Tổ chức dữ liệu | Thường thiết kế theo aggregate và đường truy cập | Thường mô hình quan hệ; có thể kết hợp document |
| Quan hệ | Ứng dụng quản lý references/denormalization theo thiết kế | Foreign key, joins và constraints trong database |
| Query | SQL cho dữ liệu JSON, routing theo partition cần được tính đến | SQL quan hệ, joins, aggregation; tối ưu bằng planner và index |
| Schema thay đổi | Item có thể khác cấu trúc nhưng vẫn cần validation | Migration cho cột/ràng buộc; JSONB cho thuộc tính linh hoạt |

PostgreSQL hỗ trợ JSONB và indexing JSONB; lưu JSON không phải lý do đủ để chọn Cosmos. Các khái niệm relational tables, constraints và JSONB được mô tả tại [PostgreSQL concepts](https://www.postgresql.org/docs/current/tutorial-concepts.html), [Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html), [JSON types](https://www.postgresql.org/docs/current/datatype-json.html).

### Ví dụ tự dựng

Đơn hàng có header, lines, khách và thanh toán. PostgreSQL có thể tách tables và JOIN khi đọc. Cosmos có thể nhúng lines và snapshot tên/giá vào document đơn để đọc theo orderId/key. Nếu cần báo cáo mới theo nhiều chiều, phương án document có thể đòi hỏi query fan-out hoặc read model bổ sung. Phương án relational cũng cần index/query tốt; JOIN không có nghĩa miễn chi phí.

## 2. Partition và scale

Cosmos partition key tham gia routing, phân phối tải và phạm vi transaction. PostgreSQL declarative partitioning chia table thành các phần, hỗ trợ pruning/retention; bản thân thao tác PARTITION BY không tự phân phối write qua nhiều máy chủ. [Cosmos partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning), [PostgreSQL partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)

Ví dụ cửa hàng:

- Cosmos orders key customerId: lịch sử của khách có locality; một khách cực lớn cần xem hot key.
- PostgreSQL orders partition theo tháng: thuận tiện loại dữ liệu cũ và query theo ngày; vẫn phải xử lý sizing, indexes và write capacity của deployment.
- Read replica giúp một số đường đọc; không suy ra mọi write đã scale ngang.
- PostgreSQL có thể mở rộng bằng topology, extension hoặc distributed service phù hợp, nhưng phải đánh giá riêng transaction và vận hành của lựa chọn đó.

## 3. Transaction và tính đúng

PostgreSQL cho phép transaction nhiều rows/tables trong cùng database. Cosmos NoSQL transactional batch có scope cùng container/full logical partition key. Cosmos có ACID trong scope đó; nói NoSQL không có transaction là sai. [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html), [Cosmos transactions](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)

Ví dụ tự dựng: chuyển điểm từ ví A sang B và thêm ledger. Nếu các rows nằm trong một PostgreSQL database, có thể đặt trong một transaction với constraints/locking/isolation phù hợp. Nếu Cosmos đặt A/B ở hai partition keys, không dùng một transactional batch thông thường cho toàn bộ nhóm. Cần cân nhắc đổi mô hình hoặc quy trình phân tán và reconciliation; đó là chi phí thiết kế có thật.

## 4. Concurrency: _etag và MVCC không tương đương

- Cosmos _etag/If-Match phát hiện item thay đổi kể từ lúc đọc.
- PostgreSQL MVCC quy định phiên bản row nhìn thấy theo snapshot. Dùng conditional UPDATE, locks hoặc isolation phù hợp để bảo vệ nghiệp vụ.
- Trong PostgreSQL, có thể tự dùng cột version làm optimistic concurrency: `UPDATE ... WHERE id = ... AND version = ...`, rồi kiểm tra số row bị ảnh hưởng.
- Isolation level của transaction và consistency giữa replicas/vùng là hai câu hỏi khác nhau.

Cả hai đều có thể bị business race nếu code đọc rồi ghi một giá trị cũ mà không có cơ chế đúng. [Cosmos OCC](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency), [PostgreSQL isolation](https://www.postgresql.org/docs/current/transaction-iso.html)

## 5. Database index

| Điểm so sánh | Cosmos | PostgreSQL |
|---|---|---|
| Cấu hình | Indexing policy theo paths của container | CREATE INDEX trên table/expression phù hợp |
| Bắt đầu | Default tự index properties theo policy | Index do constraints và người thiết kế tạo; không tự index mọi cột |
| Ví dụ | Range, composite, spatial; index chuyên biệt theo tính năng | B-tree, GIN, GiST, BRIN, Hash và loại khác |
| Tối ưu cần xem | RU/query/index metrics cùng partition routing | EXPLAIN/ANALYZE, buffers, selectivity, workload |
| Giá phải trả | Storage, write RU, chuyển đổi index | Storage, write/maintenance và ảnh hưởng vận hành |

Danh sách loại index không phải ánh xạ một-một về cấu trúc nội bộ. Composite Cosmos không đơn giản là bản sao multi-column B-tree PostgreSQL. [Cosmos indexing](https://learn.microsoft.com/en-us/azure/cosmos-db/index-overview), [PostgreSQL index types](https://www.postgresql.org/docs/current/indexes-types.html)

## 6. Vận hành và chi phí: cách đánh giá

Với cùng workload, đo read/write throughput, p95/p99 latency, dữ liệu tăng, retry, index storage và recovery. Cosmos cần xem RU, hot partitions, regions và backup. PostgreSQL cần xem compute, I/O, connections, indexes, maintenance và replica/HA theo deployment.

Không kết luận Cosmos luôn đắt hay PostgreSQL luôn rẻ. Ví dụ đơn giản một vùng có thể hợp PostgreSQL managed; ứng dụng phân phối nhiều vùng cần tính cả nhân lực xây/vận hành topology tương đương. Đây là giả thuyết để đo, không phải báo giá.

## 7. Quy tắc tự kiểm tra

1. Cần JOIN liên tục hay phần lớn đọc một aggregate?
2. Invariant cần atomic giữa những entity nào?
3. Có key tự nhiên và biết key lúc đọc không?
4. Quy mô, độ lệch tải và regions thực sự ra sao?
5. Team chấp nhận denormalization/consumer/reconciliation tới mức nào?
6. Cấu hình so sánh có tương đương HA và backup không?

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/Cosmos DB Learning Index|Mục lục học Cosmos DB]]
- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Choosing Cosmos DB or PostgreSQL|Khi nên và không nên dùng]]
- [[PostgreSQL MVCC and Transaction Isolation]]
- [[02 Wiki/Personal/Database/04 Scaling/Partitioning in PostgreSQL|Partitioning PostgreSQL]]
- [[02 Wiki/Personal/Database/Cosmos DB/03 SDK and Queries/Cosmos DB Indexing and Query Tuning|Index Cosmos chuyên sâu]]

## Evidence và giới hạn

Nguồn chính thức Microsoft Learn và PostgreSQL documentation được liên kết ngay tại phần tương ứng, truy cập 2026-12-07. Ví dụ, phân tích lựa chọn và bảng trade-off là tổng hợp của tác giả. Không có benchmark hoặc thao tác database được thực hiện. PostgreSQL core/managed/distributed variants cần đánh giá theo đúng sản phẩm, không suy rộng mọi bảo đảm.
