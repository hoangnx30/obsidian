---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - operating-systems
---

# File socket container và giới hạn tài nguyên

## File và socket đều có vòng đời

File descriptor là một handle do OS quản lý để process làm việc với file, socket và một số tài nguyên khác. Mở mà không đóng, tạo connection không giới hạn hoặc giữ response body chưa đọc có thể làm cạn tài nguyên.

Trong phần persistence của [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/), tập trung đọc file, directory và cơ chế lưu trữ. Với web, mục tiêu gần là hiểu vì sao ghi local disk, flush và crash có hệ quả khác nhau; đào sâu filesystem sau khi đã quan sát được app.

## Connection pool và giới hạn tổng

Bài tập tính: app có 4 replica, mỗi replica cho phép pool 20 connection; DB có giới hạn 100, các công cụ vận hành và worker dùng thêm 30. Khả năng yêu cầu là 110, đã vượt giới hạn dù từng replica trông hợp lý.

Không tăng pool chỉ vì request chờ lâu. Nhiều query đồng thời hơn có thể làm DB chậm hơn. Đo active connection, thời gian chờ pool, query duration và timeout, rồi mới điều chỉnh.

## Container cô lập cái gì

[Docker Container Basics](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) mô tả container như một process được cô lập cùng những tài nguyên cần để chạy. Linux container chia sẻ kernel của môi trường Linux host; trên macOS/Windows, môi trường đó có thể nằm trong máy ảo.

Image là khuôn để tạo container; writable layer là trạng thái của container; volume có vòng đời riêng. File upload lưu trong container có thể mất khi thay container. Với nhiều replica, file local ở replica A cũng không tự xuất hiện ở B.

## Shutdown có trật tự

Một quy trình lab để thiết kế:

1. Nhận tín hiệu dừng.
2. Ngừng nhận request/job mới; phối hợp với cơ chế routing/readiness của nền tảng.
3. Cho công việc đang chạy hoàn tất trong thời gian giới hạn.
4. Đóng connection, flush thông tin cần thiết.
5. Nếu hết hạn, kết thúc theo chính sách và bảo đảm job chưa hoàn tất có đường phục hồi.

Đây là thiết kế bài tập; cách tín hiệu và probe hoạt động phải kiểm tra theo runtime và nền tảng triển khai thực tế.

## Lab

- Theo dõi số connection khi tăng concurrency; kiểm tra có trở về mức bình thường sau tải không.
- Chạy app với giới hạn RAM nhỏ trong môi trường lab. Phân biệt lỗi cấp phát của runtime với process bị nền tảng kết thúc do vượt giới hạn.
- Ghi file vào writable layer, tạo container thay thế và đối chiếu với dữ liệu trên volume.
- Tạo request xử lý chậm rồi dừng app có kiểm soát; ghi request được hoàn tất hay bị ngắt.
- Tạo hai replica và chứng minh không dùng file local làm kho chung cho upload.

**Đạt:** ghi rõ ngân sách CPU, RAM, pool, timeout và storage của một deployment. Không cần học Kubernetes trước khi giải thích được các mục này.

## Câu hỏi mở

Nếu worker chết sau khi hoàn thành công việc nhưng trước acknowledge, job có chạy lại không? Phần queue ở chặng phân tán sẽ nối vòng đời process với tính đúng nghiệp vụ.


## Evidence và đọc tiếp

- [OSTEP Persistence](https://pages.cs.wisc.edu/~remzi/OSTEP/) — file và persistence. Truy cập 2026-12-07.
- [Docker Container Basics](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) — process isolation và container. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
