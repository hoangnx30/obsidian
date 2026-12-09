---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Consistency và session token

## Năm lựa chọn

Strong, Bounded Staleness, Session, Consistent Prefix và Eventual cung cấp các mức bảo đảm khác nhau về thứ tự/độ mới dữ liệu đọc. Chọn theo semantics, latency, availability và topology; không chỉ gắn nhãn mạnh là tốt nhất. [Consistency levels](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)

## Ví dụ tự dựng

Khách sửa địa chỉ nhận hàng rồi bấm tải lại. Nếu đọc ở request tiếp theo chưa phản ánh write vừa xong, người dùng có thể tưởng thao tác thất bại. Ngược lại, bộ đếm lượt xem sản phẩm có thể chấp nhận trễ. Hai use case không nhất thiết cần cùng freshness.

### Session không đồng nghĩa session đăng nhập

Session token là cơ chế của Cosmos để mang tiến độ dữ liệu đã quan sát; không phải cookie auth. Khi request đi qua nhiều server/client, cần hiểu token propagation. SDK quản lý token trong client có ích, nhưng không có nghĩa mọi client của mọi Functions instance tự chia sẻ trạng thái.

## Quyết định trong cửa hàng

- Cập nhật hồ sơ rồi đọc lại: đặt yêu cầu read-your-writes.
- Dashboard thống kê: định nghĩa độ trễ chấp nhận được.
- Tồn kho: atomic/conditional mutation và idempotency vẫn cần, dù đọc Strong.

## Sai lầm phổ biến

Strong không biến chuỗi đọc, tính toán, ghi thành một transaction. A có thể đọc, B ghi xong, rồi A ghi từ bản cũ. Xem bài partition và ETag cho cách bảo vệ.

## Bài tập

Vẽ đường write API A và read API B dùng hai Cosmos clients. Chỉ ra chỗ cần duy trì session horizon và chỗ kiểm tra quyền. Nếu emulator không mô phỏng topology thật, ghi rõ giới hạn thay vì dùng kết quả làm chứng nhận multi-region.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Consistency](https://learn.microsoft.com/en-us/azure/cosmos-db/consistency-levels)
