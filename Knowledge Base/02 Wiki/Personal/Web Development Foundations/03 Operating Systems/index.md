---
type: index
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - operating-systems
---

# Hệ điều hành cho web developer

## Vị trí trong lộ trình

[[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Database → Mạng → Hệ điều hành → Thiết kế và kiểm thử → Bảo mật → Phân tán]]

**Đầu vào:** Đã biết HTTP request và database connection; chọn runtime backend đang sử dụng.

## Thứ tự đọc

| Bài | Nội dung | Trạng thái tài liệu |
|---|---|---|
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/01 Processes Threads and Memory\|Process thread và memory]] | Scheduler, địa chỉ bộ nhớ, heap/stack, GC và leak. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/02 Event Loops IO and Synchronization\|Event loop và concurrency]] | I/O-bound, CPU-bound, race, semaphore và backpressure. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/03 Files Containers and Resource Limits\|Tài nguyên và container]] | File/socket, pool, volume, RAM/CPU limit và shutdown. | active |

Mỗi bài có phần giải thích, ví dụ, lab, tiêu chí hoàn thành và câu hỏi mở. Status `active` nói tài liệu dùng được; không có nghĩa bạn đã hoàn thành bài học.

## Cách học chặng này

1. Đọc một bài và tự vẽ lại cơ chế không nhìn tài liệu.
2. Làm lab bằng dữ liệu giả trong môi trường riêng; lưu lệnh, kết quả và điều còn chưa hiểu.
3. Trả lời câu hỏi mở bằng lập luận hoặc một thí nghiệm nhỏ.
4. Kiểm tra điều kiện qua chặng dưới đây; quay lại bài tương ứng khi chưa đủ bằng chứng.

**Điều kiện qua chặng:** Phân biệt event loop bị chặn với chờ I/O; đo RAM/CPU/pool; giải thích tại sao state trong RAM và file local không tự chia sẻ giữa replica.

## Phần đào sâu sau khi đạt nền

Virtual memory, page fault, swap, cache locality; system call; thread memory model và atomics; filesystem/fsync theo nhu cầu runtime và vận hành.

Các mục đào sâu là hướng mở rộng, không phải bài bắt buộc hoàn thành trước khi sang chặng tiếp theo. Với các chủ đề như auth, input và test, áp dụng ngay từ đầu khi xây ứng dụng; thứ tự chặng là thứ tự đào sâu.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/02 Queues Outbox and Consumers|Nối vòng đời process với message ack]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|Dự án thực hành xuyên suốt]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Theo dõi tiến độ và bằng chứng]]

## Evidence

Nội dung và thứ tự học được biên soạn theo yêu cầu người dùng ngày 2026-12-07. Nguồn kỹ thuật và ngày truy cập nằm trong từng bài; danh mục tập trung tại [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|Nguồn của lộ trình]].

## Câu hỏi cần giải quyết

Bạn có thể tái hiện một failure case ở chặng này và giải thích bằng cơ chế vừa học không? Nếu chưa, ghi phần vướng vào tracker thay vì đánh dấu đã hiểu.
