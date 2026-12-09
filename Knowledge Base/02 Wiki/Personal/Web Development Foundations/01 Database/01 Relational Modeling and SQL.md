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

# Mô hình dữ liệu quan hệ và SQL cho web

## Mục tiêu và điều kiện đầu vào

Biết viết code cơ bản. Sau bài này, bạn có thể biến yêu cầu nghiệp vụ thành bảng có ràng buộc, truy vấn dữ liệu bằng SQL và giải thích vì sao dữ liệu vẫn đúng khi có nhiều đường ghi khác nhau.

## Từ nghiệp vụ đến mô hình

Ví dụ học xuyên suốt: người dùng đặt mua sản phẩm. Một đơn có nhiều dòng hàng; mỗi dòng ghi số lượng và **giá tại thời điểm mua**. Giá hiện tại trong bảng sản phẩm có thể thay đổi, còn lịch sử đơn hàng cần giữ nguyên.

- **Entity:** thứ có danh tính và vòng đời, như user, order, product.
- **Primary key:** nhận diện duy nhất một bản ghi.
- **Foreign key:** liên kết tới bản ghi ở bảng khác.
- **Constraint:** điều kiện database thực thi, kể cả khi ứng dụng quên kiểm tra.
- **Cardinality:** một–một, một–nhiều, nhiều–nhiều; quan hệ nhiều–nhiều thường cần bảng nối.

[Constraints của PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html) là điểm đọc để phân biệt `NOT NULL`, `UNIQUE`, `CHECK`, khóa chính và khóa ngoại. Một `CHECK` theo từng hàng không thay thế được mọi quy tắc liên quan nhiều hàng.

## Schema mẫu dùng trong các bài lab

Chạy trong database học tập riêng. Đây là schema tối giản, chưa bao gồm session, thanh toán hay idempotency.

```sql
CREATE TABLE users (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email text NOT NULL UNIQUE
);
CREATE TABLE products (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  name text NOT NULL,
  price_cents bigint NOT NULL CHECK (price_cents >= 0),
  stock integer NOT NULL CHECK (stock >= 0)
);
CREATE TABLE orders (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  user_id bigint NOT NULL REFERENCES users(id),
  status text NOT NULL CHECK (status IN ('pending','paid','cancelled')),
  created_at timestamptz NOT NULL DEFAULT now()
);
CREATE TABLE order_items (
  order_id bigint NOT NULL REFERENCES orders(id),
  product_id bigint NOT NULL REFERENCES products(id),
  quantity integer NOT NULL CHECK (quantity > 0),
  unit_price_cents bigint NOT NULL CHECK (unit_price_cents >= 0),
  PRIMARY KEY (order_id, product_id)
);
```

Quy ước lab: giá dùng đơn vị tiền nhỏ nhất, một loại tiền duy nhất; hệ thống đa tiền tệ cần lưu currency và quy tắc làm tròn. `timestamptz` phù hợp biểu diễn thời điểm; múi giờ hiển thị là quyết định riêng của ứng dụng.

## SQL cần thành thạo

```sql
SELECT o.id, o.status,
       SUM(i.quantity * i.unit_price_cents) AS total_cents
FROM orders o
JOIN order_items i ON i.order_id = o.id
WHERE o.user_id = 1
GROUP BY o.id, o.status
ORDER BY o.id DESC;
```

Tự giải thích thứ tự logic: lấy dữ liệu và JOIN → lọc WHERE → nhóm → HAVING nếu có → chiếu cột → sắp xếp → giới hạn. Đây là cách hiểu kết quả, không phải thứ tự thực thi vật lý của optimizer.

Học thêm `LEFT JOIN`, `EXISTS`, aggregate, CTE và window function qua [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html). Với `NULL`, dùng `IS NULL`; điều kiện `WHERE` chỉ giữ những hàng mà biểu thức là true.

## Chuẩn hóa và đánh đổi

Tách thông tin user khỏi order để tránh sửa email ở nhiều hàng. Tuy nhiên, snapshot địa chỉ giao hàng và giá mua trong order có thể là yêu cầu lịch sử hợp lệ. Hỏi “đây là dữ liệu hiện tại hay sự thật tại thời điểm giao dịch?” trước khi loại bỏ trường bị cho là trùng.

## Lab và dấu hiệu hoàn thành

1. Seed ít nhất hai user, ba product, ba order; một user chưa có order.
2. Viết truy vấn liệt kê mọi user kèm số đơn, kể cả số 0. Kiểm tra khác biệt giữa `COUNT(*)` và `COUNT(o.id)` sau LEFT JOIN.
3. Viết tổng doanh thu theo ngày cho đơn paid; giải thích ngày đang tính theo múi giờ nào.
4. Thử chèn quantity âm, email trùng, user_id không tồn tại; ghi tên lỗi constraint.
5. Đổi giá sản phẩm và chứng minh tổng đơn cũ giữ nguyên.

**Đạt:** vẽ được quan hệ bảng, giải thích mỗi constraint và viết truy vấn không cần kéo toàn bộ dữ liệu về ứng dụng để cộng.

## Câu hỏi mở

Một sản phẩm xuất hiện hai lần trong đơn với hai cấu hình khác nhau thì primary key của order_items nên đổi thế nào? Khi xóa user, nên xóa đơn, ẩn danh hay giữ lại theo chính sách dữ liệu?


## Evidence và đọc tiếp

- [PostgreSQL Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html) — ràng buộc dữ liệu. Truy cập 2026-12-07.
- [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html) — SQL và mô hình quan hệ. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
