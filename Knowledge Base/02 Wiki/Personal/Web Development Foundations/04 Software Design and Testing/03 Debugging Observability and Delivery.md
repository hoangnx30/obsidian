---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - software-design-and-testing
---

# Debug observability và phát hành an toàn

## Debug theo giả thuyết

Một quy trình thực hành:

1. Ghi hành vi mong muốn và hành vi quan sát được.
2. Thu nhỏ điều kiện tái hiện: user, dữ liệu, phiên bản, thời điểm, concurrency.
3. Lần theo browser → gateway → app → DB bằng correlation ID.
4. Đưa ra giả thuyết có thể bác bỏ.
5. Đo hoặc thay đổi một biến để kiểm tra giả thuyết.
6. Sửa nguyên nhân và thêm bằng chứng ngăn lỗi quay lại.

Ví dụ giả thuyết tốt: “endpoint chậm vì chờ pool, query thực thi nhanh”. Bằng chứng cần là hai khoảng thời gian riêng, không phải thêm index theo cảm giác.

## Log metrics trace

- **Log:** sự kiện có ngữ cảnh; dùng cấu trúc nhất quán như request_id, route, outcome, duration.
- **Metric:** số đo tổng hợp theo thời gian, dùng phát hiện xu hướng và cảnh báo.
- **Trace:** cây/span thể hiện đường đi và thời gian giữa các thành phần.

[Google SRE Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) giới thiệu bốn tín hiệu: latency, traffic, errors, saturation. Với app lab, chọn p50/p95/p99 latency, error rate, số request, pool wait và queue age. Đừng chỉ nhìn average vì một nhóm user có thể rất chậm.

Không đưa token, password hoặc toàn bộ dữ liệu nhạy cảm vào log. Tránh dùng user_id hay order_id làm label metric không giới hạn; các ID phù hợp hơn cho log/trace có kiểm soát.

## Reliability cần gắn trải nghiệm

Ví dụ mục tiêu lab: “99% request xem đơn hoàn thành dưới 500ms trong điều kiện tải đã ghi”. Đây là mục tiêu do người học đặt, không phải chuẩn chung. Phân biệt lỗi nội bộ với lỗi người dùng thật sự thấy, và ghi rõ cửa sổ đo.

## Phát hành thay đổi có database

Bài tập thay đổi schema theo hướng tương thích:

1. Thêm cột mới theo cách phiên bản cũ vẫn chạy.
2. Deploy code đọc/ghi có kiểm soát trong giai đoạn chuyển tiếp.
3. Backfill dữ liệu theo lô và kiểm tra kết quả.
4. Chuyển sang cột mới.
5. Chỉ xóa cấu trúc cũ khi không còn phiên bản phụ thuộc.

Rollback code không tự đảo ngược dữ liệu đã chuyển đổi. Kế hoạch phải nói rõ phục hồi bằng rollback, roll forward hay restore cho từng loại lỗi. Trước migration trên bảng lớn cần đánh giá lock và thời gian thực hiện theo DB đang dùng.

## Lab

- Cố ý làm query chậm trong DB lab; tìm request gây ảnh hưởng từ browser đến DB bằng ID.
- Tạo dashboard tối giản gồm latency, errors, traffic, saturation.
- Viết runbook: triệu chứng, cách xác nhận, hành động giảm ảnh hưởng, cách biết đã hồi phục.
- Thực hiện migration thêm trường trong dữ liệu giả; chạy cả phiên bản app cũ và mới.
- Viết điều kiện dừng rollout, ví dụ error rate tăng vượt ngưỡng đã đặt trong lab.

**Đạt:** một người khác dùng log và runbook có thể khoanh vùng lỗi mà không phải hỏi tác giả code.

## Câu hỏi mở

Endpoint trả 200 nhưng nội dung sai quyền có được tính là thành công? Chỉ số vận hành cần bổ sung bằng test và kiểm tra nghiệp vụ như thế nào?


## Evidence và đọc tiếp

- [Google SRE Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) — golden signals và cách quan sát hệ thống. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
