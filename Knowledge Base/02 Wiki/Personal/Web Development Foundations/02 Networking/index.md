---
type: index
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - networking
---

# Mạng cho ứng dụng web

## Vị trí trong lộ trình

[[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Database → Mạng → Hệ điều hành → Thiết kế và kiểm thử → Bảo mật → Phân tán]]

**Đầu vào:** Biết gọi một endpoint HTTP và mở DevTools; đã hiểu app truy cập database.

## Thứ tự đọc

| Bài | Nội dung | Trạng thái tài liệu |
|---|---|---|
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/01 Request Journey and Transport\|Hành trình request]] | DNS, IP, port, TCP/UDP, TLS, HTTP và timing. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/02 Browser Origins Cookies and CORS\|Browser origin và cookie]] | Same-origin policy, site, CORS, preflight, credentials. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/03 Caching Proxies and Timeouts\|Cache proxy và timeout]] | Cache-Control, ETag, proxy, ngân sách timeout và lỗi gateway. | active |

Mỗi bài có phần giải thích, ví dụ, lab, tiêu chí hoàn thành và câu hỏi mở. Status `active` nói tài liệu dùng được; không có nghĩa bạn đã hoàn thành bài học.

## Cách học chặng này

1. Đọc một bài và tự vẽ lại cơ chế không nhìn tài liệu.
2. Làm lab bằng dữ liệu giả trong môi trường riêng; lưu lệnh, kết quả và điều còn chưa hiểu.
3. Trả lời câu hỏi mở bằng lập luận hoặc một thí nghiệm nhỏ.
4. Kiểm tra điều kiện qua chặng dưới đây; quay lại bài tương ứng khi chưa đủ bằng chứng.

**Điều kiện qua chặng:** Khoanh vùng được lỗi DNS/kết nối/TLS/HTTP/app; giải thích khác biệt curl và browser; không cache lẫn đơn của hai user.

## Phần đào sâu sau khi đạt nền

DNS records A/AAAA/CNAME và TTL; IP private/public, subnet và NAT ở mức đọc deployment; HTTP/2 multiplexing, HTTP/3; streaming, SSE và WebSocket khi cần.

Các mục đào sâu là hướng mở rộng, không phải bài bắt buộc hoàn thành trước khi sang chặng tiếp theo. Với các chủ đề như auth, input và test, áp dụng ngay từ đầu khi xây ứng dụng; thứ tự chặng là thứ tự đào sâu.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/02 XSS CSRF and Injection|Nối CORS với CSRF]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|Dự án thực hành xuyên suốt]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Theo dõi tiến độ và bằng chứng]]

## Evidence

Nội dung và thứ tự học được biên soạn theo yêu cầu người dùng ngày 2026-12-07. Nguồn kỹ thuật và ngày truy cập nằm trong từng bài; danh mục tập trung tại [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|Nguồn của lộ trình]].

## Câu hỏi cần giải quyết

Bạn có thể tái hiện một failure case ở chặng này và giải thích bằng cơ chế vừa học không? Nếu chưa, ghi phần vướng vào tracker thay vì đánh dấu đã hiểu.
