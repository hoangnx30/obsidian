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

# Threat modeling secret upload và SSRF

## Lập bản đồ ranh giới tin cậy

Vẽ dữ liệu đi từ browser vào API, DB, object storage, email provider và log. Với mỗi đường, hỏi: đầu vào do ai kiểm soát, tài sản nào bị ảnh hưởng, ai có thẩm quyền quyết định và lỗi có thể làm lộ gì?

Ví dụ tự thiết kế cho upload hóa đơn:

| Tài sản | Tình huống xấu | Cơ chế cần thiết kế và kiểm thử |
|---|---|---|
| File riêng tư | A đoán URL để đọc file B | Kiểm tra quyền khi cấp quyền đọc |
| Server | File quá lớn làm cạn RAM/disk | Giới hạn kích thước, thời gian và tài nguyên |
| Browser | File có nội dung chủ động được phục vụ cùng origin | Quy định loại file, cách tải xuống và origin phục vụ |
| API key | Lọt vào bundle frontend hoặc log | Tách secret khỏi client và lọc log |

Threat model không chỉ là danh sách lỗ hổng: nó nối rủi ro cụ thể với quyết định và bài kiểm tra.

## Secret có vòng đời

Secret cần nơi lưu phù hợp, quyền truy cập tối thiểu, cách xoay vòng và thu hồi khi lộ. Biến môi trường là một cách đưa cấu hình vào process, không tự bảo đảm mọi secret đều được bảo vệ.

Bài tập: lập danh mục secret của app lab, ai đọc được, dùng ở đâu, log nào có thể chứa và thay đổi bằng cách nào. Dùng giá trị giả khi kiểm tra bundle/log. Nếu secret thật đã bị công bố, xóa khỏi file hiện tại không đủ: cần thu hồi/đổi secret và xử lý các bản sao liên quan theo quy trình của hệ thống.

## Upload là dữ liệu không tin cậy

Không lấy filename hoặc Content-Type do client cung cấp làm bằng chứng duy nhất. Thiết kế allowlist định dạng, giới hạn kích thước, tên lưu do server tạo, quyền đọc/ghi riêng và xử lý nội dung theo rủi ro thực tế. Không ghép path do client gửi vào đường dẫn filesystem để đọc/ghi tùy ý.

Nếu có xử lý ảnh/tài liệu, cần giới hạn cả công việc sau giải nén/parse; một file nhỏ ở đầu vào vẫn có thể tạo lượng tài nguyên lớn khi xử lý. Khi triển khai, chọn thư viện và policy cụ thể rồi kiểm thử trên môi trường riêng.

## SSRF

Tính năng “nhập URL để server tải ảnh” có thể khiến server truy cập địa chỉ mà attacker không truy cập trực tiếp được. [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) là tài liệu đọc về allowlist, kiểm tra địa chỉ và kiểm soát đường ra mạng.

Chỉ kiểm tra chuỗi URL ban đầu có thể bỏ sót redirect hoặc thay đổi phân giải DNS. Nếu nghiệp vụ chỉ cần vài nguồn, thiết kế allowlist hẹp và kiểm soát egress; giới hạn scheme, redirect, kích thước và timeout. Không thử gọi metadata hay mạng nội bộ thật để học: dùng hai server local giả lập một đích được phép và một đích bị cấm.

## Lab và tiêu chí

1. Vẽ data-flow diagram, đánh dấu trust boundary.
2. Chọn năm rủi ro và viết test/biện pháp giảm thiểu tương ứng.
3. Upload file quá giới hạn, tên bất thường và nội dung không khớp định dạng; kiểm tra tài nguyên được dọn.
4. Tìm secret giả trong client bundle/log; sửa nơi đưa sai dữ liệu.
5. Với URL fetch lab, kiểm tra cả direct URL và redirect tới đích không được phép.

**Đạt:** giải thích được tại sao mỗi biện pháp tồn tại và chứng minh nó chặn tình huống đã mô hình hóa.

## Câu hỏi mở

Một signed URL còn hạn có thể bị chia sẻ ngoài ý muốn không? Bạn chọn thời hạn, phạm vi quyền và chính sách audit thế nào cho dữ liệu thật?


## Evidence và đọc tiếp

- [OWASP File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) — giới hạn và kiểm tra file upload. Truy cập 2026-12-07.
- [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) — vòng đời secret. Truy cập 2026-12-07.
- [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) — URL fetch và kiểm soát network destination. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
