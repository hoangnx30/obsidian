---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Cosmos DB là gì và tổ chức tài nguyên thế nào?

## Mục tiêu

Hiểu document database, account/database/container/item và quyết định khi nào nên dùng Cosmos DB for NoSQL.

## Giải thích

Cosmos DB quản lý lưu trữ phân tán để ứng dụng tập trung vào dữ liệu và truy cập. Account chứa database; database chứa container; container chứa item JSON. Mỗi cấp có vai trò riêng, không đồng nhất database với container. Các API tương thích có hành vi và khả năng khác nhau; toàn bộ giáo trình này ưu tiên NoSQL.

## Ví dụ cửa hàng

Một database `shop` có thể có `orders`, `inventory` và `products`. Đây là lựa chọn để học, chưa phải thiết kế tối ưu. Một item orders:

```json
{
  "id": "O-101",
  "customerId": "C-01",
  "status": "Pending",
  "totalMinor": 500000,
  "currency": "VND",
  "schemaVersion": 1
}
```

`totalMinor` dùng đơn vị tiền nhỏ nhất đã thống nhất; không suy ra mọi currency có cùng số chữ số thập phân. Schema linh hoạt không bỏ nhu cầu validate.

## Nên dùng và đánh đổi

Cân nhắc khi ứng dụng có đường đọc/ghi xác định, dữ liệu document và yêu cầu phân phối/mở rộng phù hợp. Nếu nghiệp vụ cần nhiều relational joins và transaction tùy ý giữa các bảng, hãy so sánh database quan hệ trước. Không chọn Cosmos chỉ vì dữ liệu có JSON.

## Thực hành và điều kiện qua bài

Vẽ resource tree cho cửa hàng. Giải thích vì sao container không đơn giản là SQL table. Viết ba access patterns trước khi quyết định ba container có cần tách không.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Overview](https://learn.microsoft.com/en-us/azure/cosmos-db/overview)
- [Learning module](https://learn.microsoft.com/en-us/training/modules/explore-azure-cosmos-db-nosql/)
