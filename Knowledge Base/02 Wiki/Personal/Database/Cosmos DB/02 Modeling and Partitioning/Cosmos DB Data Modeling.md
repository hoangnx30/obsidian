---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Thiết kế document theo access patterns

## Cách bắt đầu

Liệt kê command và query trước: xem đơn theo ID, lịch sử của khách, tìm sản phẩm, giữ hàng, hủy đơn. Với mỗi request, ghi key biết trước, dữ liệu cần trả, tần suất và thay đổi cần nguyên tử. Đây là cách tiếp cận dựa trên workload. [Modeling example](https://learn.microsoft.com/en-us/azure/cosmos-db/model-partition-example)

## Embed hay reference? Ví dụ tự dựng

Đơn hàng nên giữ snapshot tên hàng và giá lúc mua thay vì đọc giá hiện tại để dựng hóa đơn cũ. Một danh sách line items có giới hạn có thể nhúng cùng header. Event log tăng nhiều năm nên cân nhắc item riêng. Đó là hai quyết định dựa trên vòng đời và kích thước khác nhau.

| Cách làm | Lợi ích trong ví dụ | Cần đánh đổi |
|---|---|---|
| Embed lines | Đọc đơn một lần, sửa nội dung cùng item | Item lớn, nhiều người sửa chung |
| Reference events | Event tăng độc lập | Đọc nhiều item, cần routing |
| Snapshot tên/giá | Giữ đúng lịch sử đơn | Không tự phản ánh catalog mới |
| Projection lịch sử khách | Read path tối ưu riêng | Có độ trễ và công việc đồng bộ |

## Quy ước schema

Định nghĩa required fields, null/missing, currency/unit, thời gian UTC và `schemaVersion`. Không dùng `_ts` làm ngày tạo nghiệp vụ bất biến. Đừng cho array tăng vô hạn chỉ vì schema cho phép.

## Khi nào tách item/container?

Cân nhắc khi dữ liệu tăng độc lập, retention khác hoặc load cần cô lập. Cùng customerId ở hai container không tạo transaction chung. Cân nhắc transaction boundary ngay khi tách dữ liệu, thay vì sửa bằng retry sau này.

## Bài tập

Thiết kế hai phương án cho header/lines/events. Với mỗi phương án, giải thích màn hình nào cần bao nhiêu lượt đọc và thao tác nào có thể atomic. Không cần tự đặt con số RU trước khi đo.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Model and partition example](https://learn.microsoft.com/en-us/azure/cosmos-db/model-partition-example)
