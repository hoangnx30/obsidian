---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Change feed và consumer có thể chạy lại

## Cốt lõi

Latest-version mode phản ánh create/update mới nhất, không phát hard delete và không giữ mọi phiên bản trung gian. All-versions-and-deletes có điều kiện continuous backup và giới hạn retention/hỗ trợ tương ứng. Không thiết kế dựa trên tên mode rồi bỏ qua SDK/language compatibility. [Change feed modes](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes)

## Ví dụ tự dựng

Khách xem trang lịch sử từ projection `customerOrders`, trong khi `orderData` là nguồn nghiệp vụ. Consumer đọc thay đổi và cập nhật projection. Trang lịch sử có thể trễ so với write; UI cần semantics rõ, chẳng hạn phản hồi xác nhận từ command rồi cập nhật danh sách.

## Consumer cần thiết kế

1. Chọn identity event/item và cách nhận ra phiên bản đã xử lý.
2. Chỉ checkpoint khi đã hoàn thành phần việc cần thiết.
3. Cho phép xử lý lại mà không tăng tổng tiền lần nữa.
4. Lưu/điều tra poison records và quan sát lag.
5. Xử lý delete theo mode thật hoặc soft-delete/tombstone có retention đủ.

Ví dụ nguy hiểm: mỗi lần đọc item Paid thì cộng total vào doanh thu. Nếu đọc lại, doanh thu bị nhân đôi. Có thể thiết kế projection theo order identity và cập nhật có kiểm soát; cộng delta cần quản lý version và deduplication chặt hơn.

## Ưu và nhược điểm

Tách write path khỏi xử lý phụ, dễ dựng read model. Đổi lại, cần chấp nhận eventual update, vận hành consumer và kế hoạch rebuild. Change feed mặc định không tự thay audit log bất biến.

## Bài tập

Xử lý một đơn hai lần, ngắt consumer, sửa đơn rồi khởi động lại. Đầu ra phải hội tụ đúng. Sau đó hard-delete một item để quan sát hành vi mode đã chọn; không giả định mọi mode đều phát delete.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Change feed modes](https://learn.microsoft.com/en-us/azure/cosmos-db/change-feed-modes)
