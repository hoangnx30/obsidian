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

# Event loop I O và đồng bộ hóa

## Hai kiểu công việc

**I/O-bound:** phần lớn thời gian chờ DB, network hoặc disk. **CPU-bound:** phần lớn thời gian tính toán, ví dụ nén lớn, xử lý ảnh, parse dữ liệu khổng lồ. Cách tăng khả năng xử lý hai loại công việc khác nhau.

Với Node.js, [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) giải thích vai trò event loop và worker pool. Một hàm khai báo `async` vẫn có thể chạy tính toán đồng bộ rất lâu trước khi trả quyền điều khiển. Không nên suy mô hình này nguyên xi sang mọi runtime.

```js
// Minh họa: async không biến vòng lặp thành công việc nền.
async function compute() {
  let sum = 0;
  for (let i = 0; i < 50_000_000; i++) sum += i;
  return sum;
}
```

Chỉ chạy ví dụ trên app lab. Đo ảnh hưởng lên endpoint health chạy cùng process. Với CPU nặng, xem xét worker thread, process riêng hoặc background worker; giới hạn số worker theo tài nguyên thực.

## Race condition dù chỉ một thread JavaScript

```text
Request A đọc balance = 100 → await
Request B đọc balance = 100 → await
A ghi balance = 90
B ghi balance = 80
```

Kết quả đúng nếu trừ lần lượt 10 và 20 phải là 70. Race xảy ra do các thao tác logic xen kẽ qua điểm chờ; không cần hai dòng JavaScript thực thi đúng cùng một thời điểm.

Giải pháp phụ thuộc nơi sở hữu dữ liệu: một câu SQL cập nhật nguyên tử, transaction/row lock, optimistic version check hoặc hàng đợi tuần tự theo khóa nghiệp vụ. Mutex trong process không bảo vệ dữ liệu khi có process khác. Bài transaction ở chặng Database là cách kiểm chứng điều này.

## Đồng bộ hóa cần biết

- **Mutex:** chỉ một bên vào vùng tới hạn tại một thời điểm.
- **Semaphore:** giới hạn số công việc đồng thời; hữu ích khi upstream chỉ chịu được N request.
- **Deadlock:** các bên chờ tài nguyên của nhau và không tiến triển.
- **Backpressure:** bên nhận chậm làm bên gửi giảm tốc hoặc dừng nhận thêm, thay vì tăng bộ đệm vô hạn.

Với thread chia sẻ bộ nhớ, học thêm atomic operation và memory model từ tài liệu runtime/ngôn ngữ đang dùng. Bài này tập trung mô hình công việc của web.

## Lab

1. Gửi request CPU-bound ở trên, đồng thời đo health latency.
2. Thay bằng I/O bất đồng bộ có độ trễ tương tự; so sánh kết quả và giải thích.
3. Viết hai thao tác read–await–write trên dữ liệu giả để tái hiện lost update; sửa bằng cơ chế phù hợp nơi lưu dữ liệu.
4. Tạo 100 job, giới hạn 5 job đồng thời; ghi số đang chạy tối đa và tổng thời gian.
5. Hủy một request đang chờ I/O: kiểm tra công việc nào dừng, công việc nào tiếp tục. Không giả định cancellation tự lan tới mọi dependency.

**Đạt:** phân biệt “nhiều request đang chờ” với “CPU bị chặn”, và biết vì sao Promise.all không phải giới hạn concurrency.

## Câu hỏi mở

Khi client gửi nhanh hơn worker xử lý, bạn sẽ chặn, từ chối, xếp hàng có giới hạn hay làm rơi công việc nào? Mỗi lựa chọn ảnh hưởng người dùng ra sao?


## Evidence và đọc tiếp

- [Node.js Event Loop and Worker Pool](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) — blocking CPU và I O trong Node.js. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
