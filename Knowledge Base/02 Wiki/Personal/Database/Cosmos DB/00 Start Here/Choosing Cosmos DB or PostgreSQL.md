---
type: concept
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Khi nào nên dùng Cosmos DB, khi nào nên dùng PostgreSQL?

## Điểm xuất phát

Chọn từ access patterns, invariant, quy mô và yêu cầu vận hành. Hướng dẫn dưới là khuyến nghị thiết kế của tác giả, không là giới hạn tuyệt đối của sản phẩm. Không cần chuyển database đang hoạt động tốt chỉ vì một bảng so sánh.

## 1. Nên cân nhắc Cosmos DB khi

- Phần lớn request biết id + full partition key hoặc đọc theo một nhóm tự nhiên.
- Dữ liệu phù hợp document/aggregate; các thay đổi cần atomic có thể nằm trong scope hợp lý.
- Có nhu cầu rõ về phân phối dữ liệu/đọc ở nhiều vùng và đội muốn sử dụng dịch vụ managed tương ứng.
- Quy mô/tải yêu cầu mở rộng phân tán, đã có key phân bố hợp lý và có thể đo cost.
- Team chấp nhận snapshot, denormalization, read model và thiết kế retry/idempotency khi cần.

Ví dụ tự dựng: app nhiều khu vực lưu hồ sơ thiết bị và sự kiện theo device/bucket, chủ yếu đọc theo thiết bị và khoảng thời gian xác định. Cosmos là ứng viên sau khi kiểm tra hot device, retention, query và RU. Không mặc định mọi IoT workload đều phù hợp: truy vấn analytics rộng có thể cần hệ riêng.

## 2. Không nên ưu tiên Cosmos khi

- Nghiệp vụ cốt lõi liên tục cần transaction nguyên tử giữa nhiều entity không thể đặt chung full key/container hợp lý.
- Query ad hoc/JOIN giữa nhiều tập dữ liệu là công việc chính, access patterns thay đổi khó dự đoán.
- Không tìm được key tránh dữ liệu/tải tập trung hoặc mỗi use case quan trọng yêu cầu fan-out lớn.
- Team cần foreign key/ràng buộc quan hệ và muốn database thực thi phần lớn integrity đó.
- Bài toán một vùng/quy mô vừa đã được giải tốt bằng PostgreSQL mà chưa có lợi ích bù cho complexity chuyển đổi.

Ví dụ tự dựng: kế toán gồm chứng từ, nhiều dòng ledger, tài khoản và đối soát; nếu yêu cầu atomic rộng và báo cáo SQL linh hoạt, hãy đánh giá PostgreSQL trước. Đây là lựa chọn dựa vào thiết kế invariant, không phải tuyên bố Cosmos không lưu được dữ liệu tài chính.

## 3. Nên cân nhắc PostgreSQL khi

- Quan hệ giữa dữ liệu và constraints là trung tâm.
- Cần transaction qua nhiều rows/tables trong cùng database.
- Cần SQL linh hoạt để điều tra và báo cáo nghiệp vụ, cùng query/index tuning.
- Cần kết hợp relational columns với thuộc tính JSONB linh hoạt.
- Có thể đáp ứng scale/HA bằng cấu hình PostgreSQL hoặc managed service được lựa chọn.

Ví dụ tự dựng: hệ quản lý đăng ký khóa học, học viên, lớp, chỗ còn lại và thanh toán. PostgreSQL là điểm khởi đầu dễ đánh giá nhờ transaction/constraints; vẫn phải thiết kế cạnh tranh đăng ký chỗ cuối, không chỉ bật transaction rồi coi như an toàn.

## 4. Không nên chọn PostgreSQL chỉ theo thói quen khi

- Có yêu cầu ghi/đọc phân phối toàn cầu mà topology dự kiến chưa đáp ứng latency/availability.
- Một node đã chạm giới hạn phù hợp của workload và mọi phương án mở rộng cần được đánh giá lại.
- Workload point access rất lớn, độc lập theo key, trong khi tính linh hoạt relational ít giá trị với sản phẩm.
- Team chưa có kế hoạch connection management, query tuning, maintenance, backup và failover, và cũng chưa chọn managed service chịu trách nhiệm các phần tương ứng.

Các dấu hiệu trên yêu cầu so sánh giải pháp, không chứng minh PostgreSQL không thể đáp ứng. Managed PostgreSQL giảm một phần vận hành nhưng ứng dụng vẫn cần schema, indexes và query đúng.

## 5. Ma trận quyết định bằng tình huống

| Tình huống giả định | Ưu tiên đánh giá | Cần chứng minh |
|---|---|---|
| ERP, nhiều quan hệ, transaction rộng | PostgreSQL | Isolation/constraints, query và capacity |
| Lịch sử thiết bị phân phối theo key, nhiều vùng | Cosmos | Key/bucket, RU và truy vấn thời gian |
| CRUD SaaS nhỏ, một vùng | PostgreSQL thường là baseline hợp lý | Nhu cầu thực tế, cost/HA |
| Hồ sơ document và point reads ở quy mô lớn | Cosmos hoặc PostgreSQL JSONB | So sánh đúng workload/topology |
| Dashboard quét toàn bộ lịch sử lớn | Đánh giá analytics pipeline/store | Freshness và chi phí quét; không ép OLTP gánh mọi việc |
| Chỉ cần lưu JSON | Chưa đủ thông tin để chọn | Quan hệ, query, atomicity, scale |

## 6. Có nên dùng cả hai?

Chỉ khi có hai workload đủ khác nhau và lợi ích đáng chi phí đồng bộ. Ví dụ PostgreSQL làm nguồn đơn/ledger, một store/read model riêng phục vụ truy cập khác. Chỉ định source of truth, độ trễ, delete propagation, rebuild và recovery. Hai database làm tăng khả năng lệch trạng thái; không tự tạo transaction chung.

## 7. Quy trình lựa chọn có thể review

1. Liệt kê 5–10 command/query quan trọng và tần suất dự kiến.
2. Viết invariant bằng câu cụ thể: một đơn được thu tiền tối đa một lần, tồn kho không âm.
3. Phác thảo cả schema relational và document; đánh dấu transaction boundary.
4. Ghi dự báo dung lượng, skew, regions, latency, RPO/RTO.
5. Chạy proof of concept giống nhau về dữ liệu, query và yêu cầu HA.
6. Đo cost/latency và thử concurrency, timeout, retry, failover/restore phù hợp môi trường.
7. Ghi quyết định cùng lý do, hạn chế và điều kiện xem xét lại.

Không chấm điểm máy móc rồi cộng tổng. Một invariant bắt buộc có thể loại một phương án dù nhiều tiêu chí khác thuận lợi.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB vs PostgreSQL|So sánh chi tiết Cosmos DB và PostgreSQL]]
- [[02 Wiki/Personal/Database/Cosmos DB/Cosmos DB Learning Index|Mục lục học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Lab để kiểm chứng lựa chọn]]

## Evidence và giới hạn

Khuyến nghị được tổng hợp từ khả năng/scope của sản phẩm; truy cập nguồn ngày 2026-12-07. Ví dụ do tác giả dựng, chưa benchmark, không phải tư vấn giá hay chứng nhận triển khai.

- [Cosmos DB overview — Microsoft](https://learn.microsoft.com/en-us/azure/cosmos-db/overview)
- [Cosmos partitioning — Microsoft](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)
- [Cosmos transaction scope — Microsoft](https://learn.microsoft.com/en-us/azure/cosmos-db/database-transactions-optimistic-concurrency)
- [PostgreSQL transactions — PostgreSQL Global Development Group](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)
- [PostgreSQL JSON types](https://www.postgresql.org/docs/current/datatype-json.html)
