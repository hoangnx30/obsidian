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

# Hành trình request DNS TCP TLS và HTTP

## Mô hình cần vẽ được

```text
Browser → DNS resolver → CDN hoặc reverse proxy → Web server
                                                → Application → Database
```

Đây là mô hình lab, không phải mọi lần truy cập đều đi đủ từng bước mới. DNS có cache; kết nối có thể được tái sử dụng. DNS tìm thông tin để định tuyến tới địa chỉ, không quyết định người dùng có quyền đọc đơn hàng.

## Các lớp giải quyết vấn đề khác nhau

- **IP và routing:** đưa packet qua các mạng; địa chỉ IP khác tên miền.
- **Port:** phân biệt các điểm giao tiếp trên host, chẳng hạn server lab lắng nghe cổng 3000.
- **TCP:** luồng byte có thứ tự và cơ chế truyền lại; ứng dụng vẫn phải xác định ranh giới message.
- **UDP:** datagram; ứng dụng hoặc giao thức phía trên quyết định thêm bảo đảm gì.
- **TLS:** bảo vệ đường truyền và xác thực server qua chứng chỉ, khi cấu hình và kiểm tra đúng.
- **HTTP:** ngữ nghĩa request/response. HTTP/1.1 và HTTP/2 thường đi trên TCP; HTTP/3 dùng QUIC trên UDP.

[MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) giúp nối các thành phần này với browser, proxy và server.

## Đọc một request

```http
GET /orders/42 HTTP/1.1
Host: localhost:3000
Accept: application/json
```

Cần giải thích method, path, header và body; phân biệt route không tồn tại với resource không tồn tại. Ví dụ status: 200 thành công, 201 tạo mới, 400 đầu vào không hợp lệ, 401 thiếu/sai xác thực, 403 không được phép, 404 không tìm thấy, 409 xung đột, 429 giới hạn tốc độ, 500 lỗi server, 502/504 lỗi qua gateway. Chi tiết contract vẫn phải được định nghĩa cho API của bạn.

TCP ACK không chứng minh transaction nghiệp vụ đã commit. Tương tự, request timeout không chứng minh server chưa tạo đơn. Điểm này sẽ xuất hiện lại ở idempotency.

## Độ trễ khác băng thông

Một response nhỏ vẫn có thể chậm do DNS, handshake, nhiều lượt gọi nối tiếp hoặc server chờ DB. Tăng băng thông không loại bỏ thời gian chờ từng lượt. Với endpoint danh sách đơn, thử ghi riêng thời gian lấy connection, chạy SQL và serialize response thay vì gán hết cho “mạng chậm”.

## Lab và công cụ

Với ứng dụng lab ở localhost, dùng:

```sh
curl -v http://localhost:3000/health
curl -sS -o /dev/null -w 'first_byte=%{time_starttransfer} total=%{time_total}\n' http://localhost:3000/health
```

1. Mở DevTools → Network; ghi method, status, request headers và response headers.
2. Mở một URL HTTPS công khai bạn tin cậy; xem Timing và chứng chỉ. Không bỏ kiểm tra TLS chỉ để làm hết lỗi.
3. Tắt server local rồi gọi lại. Phân biệt lỗi kết nối với HTTP 500: không có response HTTP thì không có status của ứng dụng.
4. Thêm độ trễ có kiểm soát ở endpoint lab và quan sát TTFB; nó bao gồm nhiều loại chờ, không chỉ thời gian CPU server.
5. Vẽ lại hành trình request của chính ứng dụng đang làm.

**Đạt:** khoanh vùng lỗi theo DNS → kết nối → TLS → HTTP → ứng dụng → DB bằng dữ liệu quan sát.

## Câu hỏi mở

Browser và curl có thể nhận kết quả khác nhau vì cookie, proxy, cache hoặc chính sách origin nào? Một request chậm có chắc là database chậm không?


## Evidence và đọc tiếp

- [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) — cấu trúc hệ thống HTTP và các lớp liên quan. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
