---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Diagnostics, 429 và xử lý sự cố có bằng chứng

## Những tín hiệu cần biết

429 báo rate limiting; cần phân biệt thiếu capacity chung, hot partition, burst và loại lỗi cụ thể. SDK có thể retry nội bộ nên metrics Azure có 429 trong khi request cuối ứng dụng vẫn thành công. Quan sát cả latency. [429 troubleshooting](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-request-rate-too-large)

## Runbook tự dựng

1. Xác định use case chậm và khung thời gian; lấy request/activity correlation.
2. Ghi tổng RU, retry count, latency, payload và query parameters không nhạy cảm.
3. Kiểm tra phân bố normalized RU/partition; đừng chỉ nhìn average.
4. So sánh với deployment, thay query hoặc batch job mới.
5. Chọn một thay đổi có giả thuyết: index, concurrency, key, capacity hoặc cache.
6. Đo lại với workload tương đương, xác nhận cả correctness.

## Bảng phân loại

| Dấu hiệu | Hướng kiểm tra |
|---|---|
| 404 | Đúng container, id và key chưa? |
| 409 | Trùng identity hay ràng buộc? |
| 412 | Bản đọc đã stale hoặc condition sai? |
| 429 | Capacity/partition/burst/retry? |
| Timeout | Write đã commit chưa; có idempotency không? |

## Ưu tiên vận hành

Giới hạn concurrency ở import/export; không tăng Promise.all vô hạn. Respect retry-after và deadline tổng. Theo dõi RU mỗi use case, p95/p99, throttling từng partition, storage và lag consumer. Diagnostics/log không nên ghi toàn document có dữ liệu khách.

## Bài tập

Tạo workload thử có một khách nhận phần lớn request rồi so với phân bố đều. Chỉ chạy trong môi trường lab có ngân sách do bạn chọn. Kết luận bằng metrics, không bằng cảm giác query nhanh.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [429 troubleshooting](https://learn.microsoft.com/en-us/azure/cosmos-db/troubleshoot-request-rate-too-large)
- [Query metrics](https://learn.microsoft.com/en-us/azure/cosmos-db/sql-api-sql-query-metrics)
