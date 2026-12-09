---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Multi-region, backup và phục hồi

## Khái niệm

Replication, zone redundancy, failover và backup xử lý những lớp rủi ro khác nhau. Continuous/periodic backup có khả năng khôi phục riêng; multi-region writes còn cần conflict policy. RPO là mất dữ liệu chấp nhận được; RTO là thời gian khôi phục mục tiêu. [Reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db)

## Ba sự cố tự dựng

| Sự cố | Câu hỏi cần giải quyết |
|---|---|
| Mất region | App đi vùng nào, identity/network/client đã chuẩn bị chưa? |
| Script xóa nhầm đơn | Khôi phục về thời điểm nào, lấy lại dữ liệu đúng scope ra sao? |
| Projection sai sau deploy | Rebuild từ nguồn nào, tránh phát lại side effect thế nào? |

Sao chép nhiều vùng có thể sao chép cả thao tác xóa sai. Backup không tự làm API hoạt động ở region khác. Restore thành công về mặt dịch vụ chưa chứng minh ứng dụng đã trỏ đúng dữ liệu và quyền.

## Bản kế hoạch phục hồi

Ghi: owner sự cố, điều kiện kích hoạt, mốc dữ liệu cần phục hồi, nơi restore, cách đối soát writes phát sinh trong sự cố, cách đổi cấu hình ứng dụng, kiểm tra invariant và tiêu chí quay lại. Đừng viết runbook chỉ có một lệnh restore.

## Khi dùng multi-write?

Chỉ cân nhắc sau khi có nhu cầu ghi ở nhiều vùng và thiết kế giải quyết tranh chấp phù hợp. Với tồn kho cần invariant chặt, không suy ra ETag ở một vùng là khóa toàn cầu. Topology và consistency phải cùng được đánh giá.

## Bài tập

Diễn tập trên database thử: xóa một phần dữ liệu, khôi phục, đối chiếu count và identity nghiệp vụ. Đo thời gian thật rồi so với RTO tự đặt; ghi rõ điều chưa mô phỏng được như region outage.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Reliability](https://learn.microsoft.com/en-us/azure/reliability/reliability-cosmos-db)
