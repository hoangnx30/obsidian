---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Identity, quyền dữ liệu và network

## Những lớp cần tách

Authentication xác định ai gọi; authorization xác định được làm gì; networking xác định đường kết nối. Cosmos có các lựa chọn Entra identity/RBAC và giới hạn mạng. Quyền quản lý resource không mặc nhiên là quyền đọc mọi document. [Security](https://learn.microsoft.com/en-us/azure/cosmos-db/security)

## Thiết kế cửa hàng: đề xuất tự dựng

Backend dùng managed identity để đọc/ghi đúng scope. Frontend gọi API của ứng dụng; API kiểm tra khách chỉ được xem đơn của mình. Không đưa account key vào JavaScript chạy trong browser. Dù key là customerId, partition không tự thực thi ownership.

Tách identity cho read-only reporting, job import và API giao dịch nếu cần giảm blast radius. Test cả request được phép và bị cấm. Khi thu hồi quyền, xác minh từ đúng process/token đang dùng, không chỉ nhìn cài đặt portal.

## Private endpoint và secrets

Private endpoint giảm đường tiếp cận từ Internet nhưng cần đúng DNS/routing; không thay kiểm tra quyền. Nếu còn dùng key, bảo vệ storage secrets, rotation và logs. Connection string không được nằm trong notebook, file bài tập hoặc commit.

## Bài tập

Viết ma trận actor → thao tác → resource. Tạo negative scenarios: khách C-01 gửi customerId C-02; job đọc cố ghi; identity môi trường dev chạm prod. Ghi expected deny trước khi chạy. Kiểm thử authorization không cần dùng dữ liệu thật.

## Điều kiện qua bài

Giải thích vì sao cùng private network vẫn cần identity, vì sao partition không phải security boundary ứng dụng, và vì sao quyền deployment khác quyền data plane.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Secure Cosmos account](https://learn.microsoft.com/en-us/azure/cosmos-db/security)
