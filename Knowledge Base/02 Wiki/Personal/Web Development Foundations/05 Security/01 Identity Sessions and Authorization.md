---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - security
---

# Xác thực session và phân quyền tài nguyên

## Ba câu hỏi độc lập

- **Authentication:** request đại diện cho ai?
- **Authorization:** người đó được làm gì với tài nguyên cụ thể này?
- **Audit:** lưu bằng chứng phù hợp về hành động đã xảy ra.

Login thành công không cho phép xem mọi đơn hàng. UUID khó đoán cũng không thay thế phân quyền.

## Thiết kế ownership

Ví dụ lab: user thường chỉ đọc/hủy đơn của mình; nhân viên hỗ trợ có quyền đọc theo phạm vi được cấp; chỉ một nghiệp vụ riêng được đánh dấu paid.

```text
loadOrderForActor(orderId, actor)
  → xác thực actor
  → tìm order trong phạm vi actor được phép truy cập
  → kiểm tra hành động trên trạng thái hiện tại
  → thực hiện hoặc từ chối
```

[OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) nhấn mạnh quyền tối thiểu, mặc định từ chối và kiểm tra quyền trên mỗi request. Kiểm tra cần áp dụng cho cả list, detail, export, file download và background action, không chỉ nút bấm ở frontend.

## Password và session

[OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) hướng dẫn dùng hàm băm mật khẩu chuyên dụng với salt và chi phí thích hợp; không lưu plaintext, mã hóa có thể đảo ngược hay dùng SHA-256 đơn thuần làm giải pháp lưu password. Chọn cấu hình theo thư viện và hướng dẫn còn hiệu lực khi triển khai; không tự thiết kế thuật toán.

Với session lab: ID ngẫu nhiên đủ mạnh, cookie được cấu hình phù hợp, server giữ trạng thái phiên; đổi ID sau login hoặc thay đổi mức đặc quyền; có hết hạn và thu hồi. Đọc [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html).

JWT ký hợp lệ không đồng nghĩa payload còn phản ánh quyền hiện tại. Cần thiết kế expiry, issuer/audience validation, quản lý khóa và chính sách thu hồi. Không chọn JWT chỉ vì muốn “stateless” mà chưa tính logout hoặc hạ quyền.

## Bảng quyền làm bài tập

| Actor | Đọc đơn của mình | Đọc đơn người khác | Hủy pending của mình | Đánh dấu paid |
|---|---|---|---|---|
| Chưa login | Không | Không | Không | Không |
| User | Có | Không | Có | Không |
| Support lab | Theo phạm vi được cấp | Theo phạm vi được cấp | Theo policy riêng | Không |
| Luồng xác nhận thanh toán | Theo nhu cầu tối thiểu | Theo nhu cầu tối thiểu | Không | Theo contract xác nhận |

Đây là policy mẫu để người học triển khai; cần sửa theo nghiệp vụ thật. Quyền của service cũng cần giới hạn, không mặc định có mọi quyền vì không phải người dùng.

## Lab

1. Tạo user A và B, mỗi người có đơn riêng. Đăng nhập A rồi thay order ID thành của B bằng HTTP client.
2. Kiểm tra cả GET, PATCH/POST, export và download attachment nếu có.
3. Gửi `user_id` và `role: admin` giả trong body; server phải lấy identity có thẩm quyền từ cơ chế xác thực.
4. Logout rồi thử dùng lại session cũ theo chính sách thu hồi đã định.
5. Thay đổi quyền trong lúc session còn hiệu lực; ghi thời điểm thay đổi có hiệu lực.

**Đạt:** có negative test cho truy cập chéo user và chéo tenant nếu sản phẩm có tenant. Không thể vượt quyền bằng gọi API trực tiếp.

## Câu hỏi mở

Nếu request đủ quyền lúc bắt đầu nhưng quyền bị thu hồi trước commit, mức bảo đảm nghiệp vụ cần là gì? Mã 403 hay 404 có phù hợp để hạn chế tiết lộ sự tồn tại của tài nguyên?


## Evidence và đọc tiếp

- [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) — kiểm tra quyền và least privilege. Truy cập 2026-12-07.
- [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) — lưu password an toàn. Truy cập 2026-12-07.
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — vòng đời và thu hồi session. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
