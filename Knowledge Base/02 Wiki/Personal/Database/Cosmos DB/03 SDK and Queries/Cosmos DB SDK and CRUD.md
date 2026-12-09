---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# SDK, point read, create, replace, upsert và PATCH

## Mục tiêu

Chọn đúng operation và hiểu payload nào được ghi. Dùng lại một CosmosClient trong process; cấu hình identity qua môi trường thay vì nhúng secrets. Code dưới giả sử đã có container `orders` và key `/customerId`.

```js
// Tìm đúng địa chỉ item.
const ref = orders.item('O-101', 'C-01')
const { resource: current, requestCharge } = await ref.read()

// Tạo mới: nếu identity đã tồn tại, xử lý conflict theo nghiệp vụ.
await orders.items.create({
  id: 'O-102', customerId: 'C-01', status: 'Pending'
})
```

## Chọn operation

| Operation | Ý định | Ví dụ tự dựng |
|---|---|---|
| Create | Chỉ tạo mới | Tạo đơn với mã ổn định |
| Read | Lấy một item theo địa chỉ | Xem chi tiết đơn |
| Replace | Thay toàn bộ nội dung | Ghi schema đầy đủ đã kiểm soát |
| Upsert | Tạo hoặc thay nếu có | Làm mới projection chấp nhận replace |
| PATCH | Đổi các path chỉ định | Sửa ghi chú hoặc địa chỉ |
| Delete | Xóa item ở đúng key | Xóa draft đủ điều kiện |

Upsert không có nghĩa tự merge các field. Replace có thể bỏ các field bạn không gửi. PATCH giảm payload nhưng cần hiểu parent path, array index và concurrency. Các phương thức cụ thể được mô tả trong [Item API](https://learn.microsoft.com/en-us/javascript/api/@azure/cosmos/item?view=azure-node-latest).

## Thực hành

Tạo đơn với key đúng; cố tình đọc key sai; quan sát 404. Đổi một field bằng PATCH, rồi thử replace payload thiếu field trên dữ liệu thử. Viết nhận xét xem field nào còn lại. Đừng làm thí nghiệm này trên document thật.

## Điều kiện qua bài

Giải thích được tại sao query WHERE id không phải point read, tại sao replace có thể gây mất field, và tại sao timeout phải xác minh write trước khi tạo lại đơn.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Item API](https://learn.microsoft.com/en-us/javascript/api/@azure/cosmos/item?view=azure-node-latest)
- [Partial update](https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update)
