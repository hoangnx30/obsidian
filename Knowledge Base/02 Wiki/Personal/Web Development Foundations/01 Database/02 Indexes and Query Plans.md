---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - database
---

# Index và đọc query plan trong ứng dụng web

## Bài toán thực tế

Trang lịch sử đơn hàng chậm khi dữ liệu tăng. Trước khi thêm cache, cần biết chậm do truy vấn, chờ connection hay gọi database quá nhiều lần.

Index là cấu trúc truy cập bổ sung. Nó có thể giảm số hàng hoặc trang dữ liệu cần đọc, nhưng tiêu tốn bộ nhớ lưu trữ và chi phí cập nhật. Các cơ chế và loại index đã có ở [[Knowledge Base/02 Wiki/Personal/Database Indexes — How They Work and When to Use Them]]. Bài này tập trung quy trình áp dụng cho web.

## Bắt đầu từ mẫu truy vấn

```sql
SELECT id, created_at, status
FROM orders
WHERE user_id = 1
ORDER BY created_at DESC, id DESC
LIMIT 20;

CREATE INDEX orders_user_created_id_idx
ON orders (user_id, created_at DESC, id DESC);
```

Với truy vấn trên, đặt user_id trước để tìm vùng dữ liệu của một user; hai cột sau hỗ trợ thứ tự hiển thị ổn định. Đừng suy ra rằng index này tối ưu mọi truy vấn theo created_at mà không có điều kiện user_id.

## Đọc kế hoạch thay vì đoán

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, status
FROM orders
WHERE user_id = 1
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Theo [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html), `ANALYZE` thực sự chạy câu lệnh. Học trên SELECT trước. Quan sát estimated rows so với actual rows, loops, số buffer và thời gian; cost trong plan không phải mili giây.

Quy trình học: ghi baseline → thêm index → chạy lại trên cùng tập dữ liệu → giải thích thay đổi. Sequential scan có thể hợp lý với bảng nhỏ hoặc truy vấn cần phần lớn bảng. Chạy vài lần để nhận biết ảnh hưởng cache, không chọn riêng lần nhanh nhất.

## Ba vấn đề web thường gặp

**N+1:** một truy vấn lấy 20 order, sau đó 20 truy vấn lấy items. Index có thể làm từng truy vấn nhanh hơn nhưng không bỏ được 20 lần đi mạng. Dùng JOIN hoặc batch load, rồi đo cả số truy vấn lẫn thời gian endpoint.

**OFFSET lớn:** để bỏ qua nhiều hàng, database vẫn phải thực hiện công việc tìm/bỏ hàng phù hợp. Thử keyset pagination:

```sql
SELECT id, created_at, status
FROM orders
WHERE user_id = 1
  AND (created_at, id) < ('2026-12-01T00:00:00Z', 500)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Cursor gồm cả timestamp và id để xử lý các hàng trùng thời điểm. Trong sản phẩm thật, cursor cần kiểm tra đầu vào và gắn đúng filter. Keyset không tự cung cấp khả năng nhảy tới trang bất kỳ.

**Lấy dư dữ liệu:** `SELECT *`, tải mọi dòng để đếm ở frontend, hoặc tải cả nội dung lớn dù chỉ cần tiêu đề.

## Lab có số liệu

1. Sinh khoảng 100.000 order trong database lab; ghi cách phân bố user_id và timestamp.
2. Ghi plan trước/sau index, số hàng trả về và thời gian endpoint.
3. So sánh OFFSET 0 với OFFSET lớn, rồi keyset cho cùng vị trí dữ liệu.
4. Tạo trang chi tiết nhiều order; đếm số query trước/sau batch load.
5. Thử thêm một index khác rồi đo thời gian insert theo lô để thấy chi phí ghi.

**Đạt:** đưa ra một thay đổi kèm bằng chứng và đánh đổi. Không dùng “có index chắc chắn nhanh” làm kết luận.

## Học tiếp và câu hỏi mở

Đọc [[Knowledge Base/02 Wiki/Personal/Database/02 Index Access Methods/index|Các kiểu index]]. Khi filter thay đổi theo status và user_id, bạn có cần index khác không? Một index ít dùng có đang làm mỗi lần ghi tốn thêm chi phí?


## Evidence và đọc tiếp

- [PostgreSQL Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) — đọc plan và ý nghĩa ANALYZE. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
