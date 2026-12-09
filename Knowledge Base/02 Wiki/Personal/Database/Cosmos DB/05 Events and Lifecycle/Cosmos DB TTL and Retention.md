---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# TTL, soft delete và lưu giữ dữ liệu

## TTL hoạt động ra sao?

TTL theo giây tính từ lần sửa cuối. Cấu hình container bật cơ chế, item có thể override. Container TTL -1 cho phép dùng TTL từng item mà không tự hết hạn các item khác. Item hết hạn bị loại khỏi kết quả query; xóa vật lý là background và có thể trễ. [TTL](https://learn.microsoft.com/en-us/azure/cosmos-db/time-to-live)

## Ví dụ tự dựng: giỏ hàng

Một cart có `ttl: 86400`. Nếu khách sửa giỏ sau 10 giờ, mốc hết hạn lại tính từ lần sửa đó. Nếu nghiệp vụ yêu cầu hết hạn đúng 24 giờ kể từ khi tạo bất kể sửa, cần lưu và kiểm tra `expiresAt` theo chính sách riêng; không chỉ đặt TTL rồi giả định.

## Ba loại vòng đời

| Dữ liệu | Mục đích giữ | Câu hỏi thiết kế |
|---|---|---|
| Cart tạm | Khôi phục thao tác gần đây | Có cần giữ sau hết hạn? |
| Dedupe record | Ngăn retry chạy thêm | Cửa sổ retry tối đa bao lâu? |
| Hóa đơn | Lịch sử nghiệp vụ | Retention theo chính sách nào? |

Soft delete ghi dấu đã xóa để consumer và nghiệp vụ nhận ra. Nếu sau đó TTL xóa tombstone quá sớm khi consumer đang dừng, projection có thể không biết cần xóa. Hãy thiết kế cùng bài change feed.

## Khi nên dùng

Dữ liệu tạm có thời hạn rõ, cache hoặc intermediate state đủ điều kiện xóa. Không dùng thay backup, audit policy hay quyền xóa nghiệp vụ. Với cart, API vẫn cần kiểm tra hết hạn khi phục vụ hành động quan trọng.

## Bài tập

Thử container tắt TTL, bật -1, bật TTL dương. Mỗi lần quan sát item không có ttl, ttl dương và -1. Lưu kết quả và giải thích tác động của việc cập nhật item giữa chừng.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Time to live](https://learn.microsoft.com/en-us/azure/cosmos-db/time-to-live)
