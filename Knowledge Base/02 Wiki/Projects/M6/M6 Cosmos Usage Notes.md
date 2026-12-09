---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/project
  - database/cosmos-db
---

# M6 Cosmos Usage Notes

Ghi nhận source inspection ngày 2026-12-06, tách từ bản đồ kiến thức đã chuyển sang Personal. Không khẳng định cấu hình Azure production.

- m6-functions/package.json khai báo @azure/cosmos ^4.5.1; đây là range dependency, không khẳng định phiên bản đang chạy.
- m6-functions/src/utils/cosmos.js tạo client ở module scope; chọn connection string hoặc DefaultAzureCredential.
- getRecords dùng parameterized query rồi fetchAll; cần đánh giá riêng các caller có dữ liệu tăng lớn. Đây là điểm review, chưa kết luận lỗi production.
- patchRecords nhận partitionKey và tùy chọn ifMatch; upsertRecords dùng nhiều operation độc lập, không phải transaction.
- getPartitionKeyFromDefinition xử lý một path, fallback id khi không có đúng một path; hierarchical keys cần rà soát helper trước khi áp dụng.
- monitoringReferenceGuard.js kiểm tra core/ref-doc dùng /projectNumber, non-expiring storage, single-writer và Session-or-stronger; đây là precondition trong code, chưa xác nhận cấu hình Azure thực tế.
- Wiki hiện có ghi nhận PATCH theo array index và parent-path constraints.
- Không thay đổi application code, không truy cập dữ liệu production, không có PR mới.

## Liên quan

- [[M6 Architecture Overview]]
- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học cá nhân]]

## Evidence

Nguồn cục bộ: `m6-functions/package.json`, `m6-functions/src/utils/cosmos.js`, `m6-functions/src/utils/monitoringReferenceGuard.js`. Chủ sở hữu: M6 workspace. Đã đọc ngày 2026-12-06; không chạy thao tác Cosmos. Không có PR mới.
