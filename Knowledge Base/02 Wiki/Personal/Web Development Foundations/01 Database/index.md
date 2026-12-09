---
type: index
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - database
---

# Database

## Vị trí trong lộ trình

[[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Database → Mạng → Hệ điều hành → Thiết kế và kiểm thử → Bảo mật → Phân tán]]

**Đầu vào:** Biết viết code cơ bản; có PostgreSQL và client SQL trong môi trường học tập riêng.

## Thứ tự đọc

| Bài | Nội dung | Trạng thái tài liệu |
|---|---|---|
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/01 Relational Modeling and SQL\|Mô hình quan hệ và SQL]] | Schema, constraint, JOIN, aggregate, NULL và snapshot dữ liệu lịch sử. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/02 Indexes and Query Plans\|Index và query plan]] | Đọc EXPLAIN, thiết kế index theo query, N+1 và pagination. | active |
| [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/03 Transactions and Recovery\|Transaction và phục hồi]] | Race condition, isolation, invariant, WAL, backup và restore. | active |

Mỗi bài có phần giải thích, ví dụ, lab, tiêu chí hoàn thành và câu hỏi mở. Status `active` nói tài liệu dùng được; không có nghĩa bạn đã hoàn thành bài học.

## Cách học chặng này

1. Đọc một bài và tự vẽ lại cơ chế không nhìn tài liệu.
2. Làm lab bằng dữ liệu giả trong môi trường riêng; lưu lệnh, kết quả và điều còn chưa hiểu.
3. Trả lời câu hỏi mở bằng lập luận hoặc một thí nghiệm nhỏ.
4. Kiểm tra điều kiện qua chặng dưới đây; quay lại bài tương ứng khi chưa đủ bằng chứng.

**Điều kiện qua chặng:** Không bán vượt tồn kho khi hai request mua món cuối; chứng minh rollback đúng; có bằng chứng restore sang DB mới.

## Phần đào sâu sau khi đạt nền

Window functions, khóa ngoại và tác động khi xóa; MVCC/vacuum; migration trên bảng lớn; các loại index trong khu Database hiện có.

Các mục đào sâu là hướng mở rộng, không phải bài bắt buộc hoàn thành trước khi sang chặng tiếp theo. Với các chủ đề như auth, input và test, áp dụng ngay từ đầu khi xây ứng dụng; thứ tự chặng là thứ tự đào sâu.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Database/index|Kho bài Database chuyên sâu]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|Dự án thực hành xuyên suốt]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Theo dõi tiến độ và bằng chứng]]

## Evidence

Nội dung và thứ tự học được biên soạn theo yêu cầu người dùng ngày 2026-12-07. Nguồn kỹ thuật và ngày truy cập nằm trong từng bài; danh mục tập trung tại [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|Nguồn của lộ trình]].

## Câu hỏi cần giải quyết

Bạn có thể tái hiện một failure case ở chặng này và giải thích bằng cơ chế vừa học không? Nếu chưa, ghi phần vướng vào tracker thay vì đánh dấu đã hiểu.
