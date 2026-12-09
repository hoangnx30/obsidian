---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# SQL query, partition routing và phân trang

## Ví dụ

```sql
SELECT c.id, c.status, c.totalMinor
FROM c
WHERE c.customerId = @customerId
ORDER BY c.createdAt DESC
```

Dùng parameter cho input thay vì nối chuỗi. Query theo equality partition key giúp routing hẹp; query thiếu key có thể fan-out. Fan-out vẫn dùng index được, nhưng phải làm việc trên nhiều physical partitions. [Query routing](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-query-container)

## Những điều cần phân biệt

- `null` khác property không tồn tại: xác định nghiệp vụ rồi dùng IS_NULL/IS_DEFINED.
- Projection lấy field cần dùng; không bảo đảm một tỷ lệ giảm RU cố định.
- ORDER BY cần index phù hợp. Nhiều field sort cần xem composite index.
- JOIN trong Cosmos NoSQL không thay thế relational join tùy ý giữa hai container.
- Continuation token phục vụ đi tiếp query; không tự parse token.

## Thiết kế API danh sách đơn: đề xuất tự dựng

Nhận `customerId`, giới hạn page size và cursor. Giữ cùng filter/sort cho cùng quá trình phân trang. Trả `items` cùng `nextCursor`; không dựa chỉ vào số item để kết luận hết trang. Ràng buộc customer từ authorization, không tin customerId client gửi.

`fetchAll` thuận tiện cho tập nhỏ hữu hạn. Danh sách nhiều năm cần xử lý từng trang, tránh giữ mọi document trong memory. OFFSET lớn có thể đọc/bỏ qua nhiều dữ liệu; so sánh bằng RU thật.

## Bài tập

Sinh đơn có thời gian và trạng thái khác nhau. Viết ba query: lịch sử khách, đơn Paid của khách, tất cả Pending. Đo tổng RU trên mọi page, không chỉ page đầu. Cho một item thay đổi trong lúc phân trang và giải thích vì sao danh sách nhiều request không mặc định là snapshot bất biến.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Query a container](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-query-container)
- [Query metrics](https://learn.microsoft.com/en-us/azure/cosmos-db/sql-api-sql-query-metrics)
