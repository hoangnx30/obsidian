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

# HTTP cache reverse proxy và timeout

## Cache có nhiều lớp

Browser cache, CDN cache, application cache và database buffer cache giải quyết các bài toán khác nhau. Dữ liệu đã bị cache ở một lớp có thể khiến bạn tưởng backend chưa được cập nhật dù database đã đúng.

Theo [MDN HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching): `no-store` yêu cầu không lưu; `no-cache` cho phép lưu nhưng cần xác thực lại trước khi tái sử dụng; `private` giới hạn shared cache; `max-age` mô tả thời gian còn tươi. ETag kết hợp `If-None-Match` có thể dẫn tới response 304 khi nội dung chưa đổi.

## Thiết kế cache theo loại dữ liệu

Ví dụ tự thiết kế cho cửa hàng lab:

| Dữ liệu | Chính sách khởi đầu để thử nghiệm | Điều cần kiểm chứng |
|---|---|---|
| JS/CSS tên chứa content hash | Cache lâu, đổi nội dung thì đổi URL | HTML mới trỏ đúng asset mới |
| Danh sách sản phẩm công khai | TTL ngắn hoặc revalidation | Độ trễ cập nhật có chấp nhận được không |
| Chi tiết đơn hàng cá nhân | Bắt đầu với private/no-store theo nhu cầu | Không lọt dữ liệu qua shared cache |
| Tồn kho khi xác nhận mua | Kiểm tra lại ở server và DB | Cache không phải căn cứ cuối để trừ stock |

Đây là quyết định lab, không phải bộ header dùng nguyên xi cho mọi sản phẩm. Cache key cần phản ánh những đầu vào làm thay đổi nội dung. Khi response phụ thuộc user, việc chỉ dùng URL làm key có thể làm lộ dữ liệu.

## Reverse proxy

Reverse proxy nhận request rồi chuyển tới upstream. Nó có thể kết thúc TLS, cân bằng tải, giới hạn kích thước request và đặt timeout. Vì vậy 502/504 có thể được proxy tạo ra trước khi ứng dụng trả lời.

Chỉ tin forwarded headers từ proxy đáng tin được cấu hình; nếu tin mọi `X-Forwarded-For`, client có thể giả địa chỉ dùng cho audit/rate limit. Đây là ranh giới tin cậy, cần kiểm tra tài liệu framework khi triển khai.

## Timeout là ngân sách

Giả sử lab đặt ngân sách endpoint 3 giây: DB chờ connection tối đa 200ms, query dự kiến dưới 500ms, một upstream có deadline 1 giây, phần còn lại cho xử lý và truyền kết quả. Đây là ví dụ để tập chia ngân sách, không phải giá trị chuẩn.

[AWS về timeout và retry](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) giải thích vì sao chờ vô hạn giữ tài nguyên, còn retry có thể làm tăng tải. Cần biết timeout áp dụng cho connect, read hay toàn bộ operation. Client hủy chờ không bảo đảm công việc phía server đã dừng.

## Lab

1. Tạo endpoint sản phẩm trả ETag. Gửi request lần hai với If-None-Match; ghi status và body.
2. Đổi dữ liệu; chứng minh ETag hoặc chiến lược invalidation phản ánh phiên bản mới.
3. Dùng hai user gọi cùng URL đơn hàng; kiểm tra cache không trả nội dung của nhau.
4. Đặt upstream lab chậm hơn timeout; ghi log ở client, proxy và app để biết tầng phát lỗi.
5. Viết bảng timeout của mọi bước trên một endpoint thật.

**Đạt:** phân biệt response stale, app lỗi và gateway timeout; biết thay đổi cache ở tầng nào.

## Câu hỏi mở

Nếu request tạo đơn timeout ở proxy sau khi DB commit, retry sẽ tạo bao nhiêu đơn? Chưa giải quyết được câu này thì không bật retry tự động cho thao tác ghi.


## Evidence và đọc tiếp

- [MDN HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) — cache directives và revalidation. Truy cập 2026-12-07.
- [AWS Timeouts Retries and Backoff](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) — timeout và khuếch đại tải do retry. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
