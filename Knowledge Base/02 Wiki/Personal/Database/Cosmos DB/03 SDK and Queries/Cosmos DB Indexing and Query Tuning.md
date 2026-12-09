---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Index và quy trình tối ưu query

## Nền tảng

Indexing policy cấu hình theo container. Default policy index các property theo quy tắc của dịch vụ; có thể chỉnh included/excluded paths. Composite index phục vụ ORDER BY nhiều properties và một số tổ hợp filter/sort. Index làm phát sinh storage và chi phí khi write. [Indexing policy](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-indexing-policy)

## Thí nghiệm tự dựng

Màn hình kho lọc khách và trạng thái, sort theo ngày. Đừng thêm index chỉ vì thấy ba field. Ghi query chính xác, xem policy đang có, lấy metrics và kiểm tra tài liệu composite phù hợp. Đổi một yếu tố rồi đo lại.

| Bước | Cần ghi lại |
|---|---|
| Baseline | Query, parameters, số item, key, page size |
| Đo | Tổng RU mọi page, latency p50/p95, request count |
| Chẩn đoán | Retrieved vs output count, diagnostics, partition scope |
| Sửa | Index hoặc query hoặc read model |
| Xác minh | So sánh cùng workload và chi phí writes |

## Khi nào nên loại path khỏi index?

Ví dụ một payload ghi chú lớn không được query/sort có thể là ứng viên. Tuy nhiên, cần kiểm tra mọi caller trước: một màn hình ít dùng vẫn có thể phụ thuộc field đó. Không loại hàng loạt để tối ưu write rồi bỏ qua query bị ảnh hưởng.

## Các kết luận cần tránh

Query trả một dòng không chứng minh nó rẻ. Index hit tốt không loại bỏ chi phí routing/network. Page đầu nhanh không chứng minh toàn bộ export nhanh. PATCH cũng không cam kết write RU thấp hơn replace.

## Bài tập

Chọn một query, lưu baseline và một thay đổi index. Viết kết luận tối đa năm dòng gồm lợi ích, chi phí tăng, workload đã đo và điểm chưa kiểm tra. Nếu không cải thiện, giữ kết quả thất bại làm bằng chứng học tập.

## Index khác partition key như thế nào?

Partition key giúp xác định nhóm dữ liệu và route request; index giúp tìm/sort dữ liệu theo property trong phạm vi xử lý query. Thêm index cho status không đồng nghĩa query status đã được phân phối lại theo status. Query thiếu partition key vẫn có thể fan-out dù dùng index.

Ví dụ: orders key customerId. Tìm đơn của C-01 status Paid vừa có routing theo khách, vừa cần query/index phù hợp. Tìm mọi đơn Paid của tất cả khách có routing khác; chỉ thêm index không tự làm nó thành point read.

## Ví dụ composite index

Query tự dựng:

```sql
SELECT c.id, c.createdAt
FROM c
ORDER BY c.customerId ASC, c.createdAt DESC
```

Phần cấu hình composite tương ứng trong indexing policy:

```json
{
  "compositeIndexes": [
    [
      { "path": "/customerId", "order": "ascending" },
      { "path": "/createdAt", "order": "descending" }
    ]
  ]
}
```

Đây là fragment policy để giải thích, không phải cấu hình đầy đủ đã được triển khai. Quyết định thêm index phải xét query thực, path/type và chi phí writes. [Manage indexing policy](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-indexing-policy)

## So với PostgreSQL

PostgreSQL dùng CREATE INDEX và hỗ trợ B-tree, GIN, GiST, BRIN cùng các loại khác; không tự index mọi cột. Cosmos cấu hình path/index qua policy và thường có automatic indexing mặc định. Cả hai đánh đổi đọc với write/storage; cách đo và loại index không ánh xạ một-một.

Đọc [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|bảng so sánh đầy đủ]]. Khi học, phân biệt **learning index** (mục lục tài liệu) và **database index** (cấu trúc hỗ trợ query).

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Indexing policy](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-manage-indexing-policy)
- [Query metrics](https://learn.microsoft.com/en-us/azure/cosmos-db/sql-api-sql-query-metrics)

Bổ sung ngày 2026-12-07: [Cosmos index overview](https://learn.microsoft.com/en-us/azure/cosmos-db/index-overview), [PostgreSQL index types](https://www.postgresql.org/docs/current/indexes-types.html). Ví dụ chưa thực thi.
