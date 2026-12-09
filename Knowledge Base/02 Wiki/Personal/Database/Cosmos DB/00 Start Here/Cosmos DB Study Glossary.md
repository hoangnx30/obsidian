---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Thuật ngữ dùng trong guideline

Đây là bảng nhắc nhanh; đọc bài chuyên đề để hiểu đầy đủ phạm vi bảo đảm.

| Thuật ngữ | Cách nhớ |
|---|---|
| Account / database / container / item | Các cấp tài nguyên, từ cấu hình chung đến document |
| Partition key path / value | Field được cấu hình / giá trị trên item |
| Logical / physical partition | Nhóm cùng full key / hạ tầng do dịch vụ quản lý |
| Point read | Đọc một item bằng id và full key |
| Fan-out | Query cần làm việc trên nhiều partitions |
| RU / RU/s | Chi phí tài nguyên một operation / throughput |
| Hot partition | Tải tập trung vào một phần dữ liệu |
| _etag / If-Match | Token phiên bản / precondition khớp phiên bản |
| OCC | Optimistic concurrency control, phát hiện thay đổi cạnh tranh |
| Lost update | Bản sửa mới bị ghi đè bởi thao tác dựa trên bản cũ |
| Atomicity | Nhóm thay đổi cùng thành công hoặc không áp dụng |
| Idempotency | Gửi lại cùng ý định không tạo thêm tác động ngoài ý muốn |
| Session token | Mang tiến độ dữ liệu của session, khác cookie đăng nhập |
| Continuation token | Cursor để tiếp tục query/feed theo API tương ứng |
| Projection / read model | Dữ liệu dựng để tối ưu đọc |
| Outbox | Bản ghi việc cần phát đi được commit cùng dữ liệu trong scope phù hợp |
| TTL | Hết hạn tự động theo cấu hình, khác business deadline |
| RPO / RTO | Mức mất dữ liệu / thời gian phục hồi mục tiêu |
| Recall | Mức độ tìm được kết quả liên quan, cần định nghĩa bộ đánh giá |

## Cặp câu hỏi nên luyện

- Đọc mới nhất và ghi an toàn có phải cùng vấn đề không?
- Transaction và chống xử lý lặp có giống nhau không?
- Region replica và backup khôi phục xóa nhầm khác nhau thế nào?
- Id là duy nhất trong scope nào?

Trả lời bằng ví dụ đơn hàng, không chỉ đọc lại định nghĩa. Các ví dụ và cách diễn đạt trong bảng là tóm lược học tập.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Documentation home](https://learn.microsoft.com/en-us/azure/cosmos-db/)
