---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - networking
---

# Origin cookie và CORS trong browser

## Origin và site

Origin được xác định bởi scheme, host và port. `http://localhost:3000` khác origin với `http://localhost:4000`. Site là khái niệm khác, dùng trong SameSite cookie; hai subdomain có thể cùng site nhưng khác origin. Xem [Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy).

Browser áp dụng các quy tắc bảo vệ việc script đọc dữ liệu ở origin khác. Một số request vẫn có thể được gửi dù script không đọc được response. Vì thế không thể dùng CORS như cơ chế chống mọi yêu cầu trái phép.

## CORS là quyền đọc response trong browser

CORS cho server khai báo origin nào được phép truy cập response qua script. Request có thể cần preflight OPTIONS trước khi gửi request thực. [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) mô tả preflight, credential và các header.

Ví dụ lab frontend cổng 3000 gọi API cổng 4000 với cookie:

```http
Access-Control-Allow-Origin: http://localhost:3000
Access-Control-Allow-Credentials: true
Vary: Origin
```

Nếu có preflight, server còn cần cho phép method/header thích hợp. Frontend dùng `credentials: 'include'` khi cần gửi cookie cross-origin. Cookie vẫn phải vượt các điều kiện Domain, Path, Secure, SameSite và chính sách của browser. `Allow-Origin: *` không dùng được cho response chia sẻ có credentials. Không phản chiếu mọi Origin gửi lên mà không kiểm tra allowlist.

## Cookie không tự là authentication

Cookie là cơ chế browser lưu và gửi giá trị theo phạm vi. Server thường dùng session ID để tra cứu session. Các thuộc tính cần đọc tại [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html):

- `HttpOnly`: ngăn JavaScript đọc cookie bằng API thông thường; XSS vẫn có thể thực hiện hành động trong phiên.
- `Secure`: giới hạn gửi qua kết nối an toàn theo quy tắc browser.
- `SameSite`: kiểm soát một số ngữ cảnh gửi cookie giữa các site; không đồng nghĩa cùng origin.
- Domain và Path: giới hạn phạm vi gửi, không thay thế kiểm tra quyền phía server.

Tìm hiểu session sâu hơn ở chặng bảo mật. Việc chọn cookie hay bearer token phải tính cả cách lưu, thu hồi và kiểu client.

## Debug theo câu hỏi

1. Request thực đã được gửi chưa, hay OPTIONS thất bại?
2. Cookie có được lưu không? DevTools ghi lý do từ chối gì?
3. Cookie có được gửi không? URL hiện tại có khớp phạm vi không?
4. Server có trả đúng allow-origin và credential không?
5. Response bị browser chặn đọc hay server trả 401/403 thật?

## Lab

Chạy hai server local trên hai port khác nhau, chỉ dùng user và dữ liệu giả.

- Gọi API không có CORS header; so sánh browser với curl.
- Cấu hình allowlist chỉ frontend lab; kiểm tra request từ origin khác.
- Thêm custom header để quan sát preflight.
- Bật/tắt credentials và ghi cookie trong request.
- Thử gọi API trực tiếp bằng curl: server vẫn phải kiểm tra session và quyền dù curl không bị browser CORS chặn.

**Đạt:** giải thích được tại sao “curl chạy mà browser lỗi” và sửa cấu hình đúng thay vì tắt bảo vệ browser.

## Câu hỏi mở

Nếu attacker không cần đọc response mà chỉ muốn đổi email của nạn nhân, CORS có đủ không? Đọc bài CSRF trong chặng bảo mật để trả lời.


## Evidence và đọc tiếp

- [MDN Same-origin Policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) — phân biệt origin và giới hạn browser. Truy cập 2026-12-07.
- [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) — preflight và credentials. Truy cập 2026-12-07.
- [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) — thuộc tính cookie. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
