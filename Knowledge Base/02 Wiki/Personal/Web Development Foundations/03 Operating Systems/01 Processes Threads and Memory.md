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

# Process thread và bộ nhớ cho web developer

## Vì sao web dev cần hệ điều hành

Ứng dụng web chạy trong process, dùng CPU, RAM, socket và file. Khi server treo hoặc hết bộ nhớ, framework chỉ là một phần của câu chuyện. Cần hiểu ranh giới tài nguyên trước khi tăng số replica.

## Process và thread

Process có không gian địa chỉ và tài nguyên được hệ điều hành quản lý. Các thread trong cùng process chia sẻ nhiều vùng bộ nhớ nhưng có stack và luồng thực thi riêng. Scheduler quyết định luồng nào được dùng CPU; chuyển ngữ cảnh cũng có chi phí.

**Concurrency** là tổ chức nhiều công việc đang tiến triển; **parallelism** là thực thi đồng thời thật sự trên nhiều tài nguyên xử lý. Một server có thể xử lý nhiều kết nối bằng event loop mà không chạy JavaScript của mọi request song song.

Đọc phần virtualization và concurrency của [Operating Systems Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/). Đây là nền tảng để hiểu process, scheduler và chia sẻ bộ nhớ; không cần bắt đầu bằng viết kernel.

## Bộ nhớ cần phân biệt

- **Stack:** các frame lời gọi và dữ liệu phục vụ thực thi; đệ quy sâu có thể vượt giới hạn.
- **Heap:** vùng cấp phát động; object còn được tham chiếu có thể chưa được thu hồi.
- **Virtual memory:** mỗi process nhìn thấy không gian địa chỉ được ánh xạ; không đồng nghĩa mọi địa chỉ đã có RAM vật lý.
- **RSS:** một chỉ số về bộ nhớ đang resident của process; không đồng nhất với lượng object sống trong heap runtime.
- **GC:** thu hồi object không còn reachable theo cơ chế runtime; không giải quyết việc ứng dụng giữ tham chiếu không cần thiết.

Các mục này là mô hình để đọc số liệu, không phải công thức cộng bộ nhớ áp dụng giống nhau cho mọi OS/runtime.

## Tình huống leak trong web

Ví dụ thiết kế một map toàn cục chứa response theo user ID nhưng không có giới hạn hay eviction. Request đã xong nhưng map vẫn giữ object. GC không thể biết bạn không còn cần dữ liệu đó.

Tương tự, listener không được tháo, timer tồn tại mãi, hoặc buffer file lớn giữ lâu có thể khiến bộ nhớ tăng. “Có GC” không có nghĩa “không có memory leak”. Trước khi kết luận leak, phân biệt tải tăng, cache đang warm và bộ nhớ không được trả ngay về OS.

## Lab quan sát

1. Chạy app lab; ghi PID, số process, CPU và bộ nhớ bằng Activity Monitor hoặc công cụ phù hợp hệ điều hành.
2. Thêm endpoint cố ý giữ dữ liệu giả trong collection có giới hạn để quan sát tăng bộ nhớ; cung cấp cách xóa collection sau thí nghiệm.
3. Chạy cùng lượng request nhiều vòng. Ghi bộ nhớ trước, sau và sau giai đoạn nghỉ; chỉ quan sát tăng một lần chưa đủ kết luận leak.
4. Lấy heap snapshot bằng công cụ runtime của bạn; tìm đường tham chiếu giữ object.
5. Chạy hai process app. Thay đổi biến global ở một process; chứng minh process kia không tự nhận giá trị mới.

**Đạt:** giải thích được vì sao session trong RAM mất khi restart và khác nhau giữa các replica. Biết lấy số liệu trước khi đề xuất “tăng RAM”.

## Học sâu và câu hỏi mở

Học thêm page fault, swap, memory mapping khi có tình huống cần. Nếu tổng RAM container vượt giới hạn nhưng JS heap chưa đầy, tài nguyên nào ngoài heap có thể đang tăng?


## Evidence và đọc tiếp

- [OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/) — virtualization concurrency và persistence. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
