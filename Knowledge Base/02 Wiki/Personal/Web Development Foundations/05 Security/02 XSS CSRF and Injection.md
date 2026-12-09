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

# XSS CSRF và SQL injection

## Ba ranh giới cần bảo vệ

1. Dữ liệu người dùng đi vào HTML/JavaScript.
2. Browser tự gửi thông tin xác thực cùng request.
3. Dữ liệu đi vào câu lệnh database.

Input validation giúp kiểm tra hình dạng nghiệp vụ, nhưng không thay thế cơ chế bảo vệ tại nơi dữ liệu được sử dụng.

## XSS

XSS xảy ra khi dữ liệu không đáng tin được thực thi như nội dung có quyền của ứng dụng. [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) phân biệt encoding theo ngữ cảnh, safe sinks và sanitization cho HTML cần cho phép.

Trong lab comment, ưu tiên render text bằng cơ chế escape của framework hoặc `textContent`; không dùng `innerHTML` với dữ liệu thô. Nếu nghiệp vụ cần rich text, dùng sanitizer được duy trì với cấu hình phù hợp. CSP là một lớp bổ sung; HttpOnly không khiến XSS vô hại vì script vẫn có thể gửi request trong phiên.

**Bài tập tự thiết kế:** comment chứa thẻ và ký tự đặc biệt phải hiển thị như văn bản nếu đó là contract. Test cả nội dung đọc lại từ DB, không chỉ lúc vừa nhập.

## CSRF

Nếu browser tự gửi cookie xác thực, một site khác có thể tìm cách kích hoạt thao tác thay user. [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) trình bày token, kiểm tra origin và các biện pháp phòng vệ khác.

Với lab session cookie, dùng bảo vệ CSRF sẵn có của framework khi phù hợp; đặt SameSite đúng nhu cầu và kiểm tra Origin/Referer theo policy. Không dùng GET để đổi trạng thái. CORS không đủ thay thế CSRF vì request có thể được gửi dù response không đọc được.

**Bài tập tự thiết kế:** trang local origin B gửi form tới endpoint đổi email ở origin A. Ghi rõ cookie thực tế có được gửi không; rồi kiểm tra request thiếu/sai CSRF token bị từ chối khi đã xác thực. Không suy ra an toàn chỉ vì một cấu hình browser không gửi cookie trong một lần thử.

## SQL injection

[OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) ưu tiên prepared statement/parameterized query. Dữ liệu phải được bind như giá trị:

```sql
SELECT id, status FROM orders WHERE user_id = $1 AND id = $2;
```

Không nối chuỗi input thành SQL. Với tên cột hoặc chiều sắp xếp, parameter cho value không thay thế identifier; ánh xạ từ allowlist những lựa chọn hợp lệ. ORM vẫn có thể tạo lỗ hổng nếu dùng raw SQL sai.

## Lab tổng hợp

- Một input có dấu nháy phải được lưu/tìm như dữ liệu thông thường.
- Trường sort chỉ nhận các giá trị đã định; giá trị ngoài danh sách bị từ chối hoặc dùng mặc định rõ ràng.
- Nội dung comment không tạo node thực thi ngoài contract.
- Request đổi trạng thái từ origin không tin cậy bị chặn bởi cơ chế CSRF phù hợp.
- Test lại sau khi chuyển từ template escape sang rich text renderer.

**Đạt:** giải thích cơ chế phòng vệ theo từng sink; không dùng một hàm “sanitize mọi thứ” làm câu trả lời chung.

## Câu hỏi mở

Input đi vào URL, thuộc tính HTML hay đoạn JavaScript inline cần bảo vệ khác nhau thế nào? Nếu lưu token vào nơi JavaScript đọc được, XSS thay đổi rủi ro ra sao?


## Evidence và đọc tiếp

- [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) — encoding và safe sinks. Truy cập 2026-12-07.
- [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) — CSRF token và browser credential. Truy cập 2026-12-07.
- [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) — parameterized query và allowlist. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
