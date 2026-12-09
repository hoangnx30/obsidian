---
type: workflow
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Bài lab và capstone cửa hàng online

## Chuẩn bị

Dùng môi trường thử/emulator phù hợp hệ điều hành và SDK. Tạo dữ liệu giả; không dùng credentials hoặc document production. Emulator dùng để học thao tác/logic, không chứng minh độ trễ, identity, multi-region hoặc giới hạn cloud. Các lab sau là đề bài chưa thực thi; chọn ngân sách riêng nếu dùng Azure.

## Lab 1 — Resource model và CRUD

Tạo database shop và container orders key /customerId. Sinh khách C-01/C-02, mỗi người vài đơn. Đọc đúng/sai key; create trùng; PATCH một field; replace payload thiếu field. **Đạt:** giải thích được mọi kết quả, không chỉ có screenshot.

## Lab 2 — Query và RU

Thêm đơn nhiều khách, so sánh point read, query theo khách và query theo status. Phân trang và cộng RU mọi page. **Đạt:** báo cáo cùng dataset/query/options, không khẳng định con số phổ quát từ một lần chạy.

## Lab 3 — Index

Chọn query filter/sort thật; đo baseline, thêm index phù hợp, đo lại và xem write cost. **Đạt:** có nhận xét cả lợi ích và trade-off; nếu không tốt hơn thì ghi lại.

## Lab 4 — Lost update và ETag

Hai client đọc cùng item. A sửa địa chỉ, B sửa status. Chạy replace không điều kiện rồi có If-Match. **Đạt:** tái hiện lost update lần đầu, conflict lần sau; B đọc/đánh giá lại thay vì ép overwrite.

## Lab 5 — Transaction

Container orderData key /orderId có header và event. Batch cập nhật header/tạo event; cố tình làm một operation lỗi. **Đạt:** xác minh rollback cả nhóm; so sánh với hai writes độc lập.

## Lab 6 — Tồn kho và retry

Một sản phẩm còn một đơn vị, hai yêu cầu khác nhau tranh mua. Sau đó cùng một request được gửi lại. **Đạt:** chỉ một reservation thành công và retry cùng identity không trừ thêm; hai điều kiện này phải được kiểm tra riêng.

## Lab 7 — Change feed và TTL

Dựng projection, xử lý lại item, ngắt consumer rồi bật lại. Thử soft delete và TTL trên dữ liệu giả. **Đạt:** projection hội tụ đúng, giải thích semantics mode/retention thực dùng.

## Lab 8 — Vận hành và phục hồi

Viết runbook cho 429/timeout/412, ma trận quyền và kế hoạch restore. Cloud restore chỉ làm khi có môi trường/budget phù hợp. **Đạt:** phân biệt suy luận trên giấy với tính năng đã kiểm tra thật.

## Capstone

Thiết kế API xem đơn, lịch sử khách, giữ hàng và hủy đơn; consumer dựng read model. Giao nộp resource tree, schema, lý do chọn key, invariant, conflict policy, idempotency policy, số đo RU và runbook.

| Tiêu chí | Tự kiểm tra |
|---|---|
| Data model | Có access patterns và bounded arrays? |
| Routing | Point read biết full key? |
| Concurrency | Lost update và last-item race đã kiểm tra? |
| Retry | Timeout sau commit có duplicate không? |
| Query | Đo toàn bộ pages, cả write trade-off? |
| Operations | Có negative permission test, metrics và restore plan? |

## Mẫu nhật ký lab

Ngày · SDK/API/version · môi trường · dataset · giả thuyết · thao tác · kết quả · RU/latency · failure case · bài học · câu hỏi còn mở. Chỉ tick hoàn thành sau khi có bằng chứng thực hành.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Learning path](https://learn.microsoft.com/en-us/training/paths/design-develop-azure-cosmos-db-database-solutions/)
