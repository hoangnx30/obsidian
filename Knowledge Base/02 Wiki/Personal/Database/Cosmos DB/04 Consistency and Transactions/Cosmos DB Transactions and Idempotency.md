---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Transaction, bulk, idempotency và outbox

## Phân biệt

Transactional batch nguyên tử trong cùng container và full partition key. Bulk tối ưu xử lý nhiều operation; Promise.all chạy đồng thời. Hai cách sau không tự cung cấp rollback toàn nhóm. [Transactional batch](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)

## Ví dụ tự dựng: ghi thanh toán đã xác nhận

Thiết kế container key `/orderId`, chứa header và outbox event. Trong một batch, chuyển header Paid và tạo event `payment-confirmed:<paymentId>`. Tất cả item có cùng orderId. Đây là thiết kế mẫu; phải kiểm tra điều kiện trạng thái và stable event identity.

Consumer gửi email từ event. Nếu consumer chạy lại, nó phải deduplicate; Cosmos batch không transaction cùng nhà cung cấp email. Không gọi email trước rồi cho rằng rollback Cosmos sẽ thu hồi được email.

## Idempotency khác ETag

ETag: dữ liệu còn phiên bản mình dựa vào không? Idempotency: cùng yêu cầu được gửi lại có bị thực hiện thêm không?

Ví dụ request `reserve:P-01:checkout-123` phải giữ identity ổn định. Nếu response timeout, client hỏi kết quả của cùng key, không tạo key mới. Chính sách retention cần dài hơn cửa sổ retry dự kiến; xóa dedupe record quá sớm có thể làm request cũ chạy lại.

## Khi cần saga/compensation

Giữ hàng và nhận thanh toán có thể thuộc hai hệ thống khác nhau. Vẽ từng bước cùng tác động, điều kiện retry và bước bù: không thanh toán được thì giải phóng reservation; thanh toán đã xảy ra nhưng ghi đơn lỗi thì đối soát trước khi thu tiền lại.

## Bài tập

Mô phỏng timeout sau commit, crash trước gửi email, crash sau gửi email nhưng trước checkpoint. Mỗi trường hợp phải giải thích dữ liệu nào chứng minh đã làm, operation nào an toàn để gọi lại. Không chỉ trả lời thêm retry.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Transactional batch](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)
