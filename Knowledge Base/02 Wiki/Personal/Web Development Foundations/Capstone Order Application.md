---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - web-foundations
---

# Dự án thực hành ứng dụng quản lý đơn hàng

## Mục tiêu

Xây một ứng dụng nhỏ bằng stack đang dùng: đăng nhập, danh mục sản phẩm, đặt hàng, lịch sử đơn của mình, hủy đơn pending và thông báo nền. Dùng sản phẩm này để kiểm chứng cả sáu chặng. Chưa cần payment provider thật, microservices hay Kubernetes.

## Phạm vi nghiệp vụ mẫu

- User chỉ truy cập đơn của mình; support có policy riêng nếu được thêm.
- Client gửi product_id và quantity; server quyết định giá và identity.
- Stock không âm; tạo order và items cùng transaction với trừ stock.
- Giá trong order_items là snapshot lúc mua.
- Chỉ pending được hủy; hoàn stock đúng một lần theo contract.
- Thông báo xử lý nền phải có đường phục hồi khi worker chết.
- Không dùng dữ liệu thật, không gửi email thật; dùng sink giả.

Schema khởi đầu nằm trong [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/01 Relational Modeling and SQL|Bài mô hình dữ liệu]]. Các phần idempotency, outbox và session cần bổ sung migration khi đến chặng tương ứng.

## Chặng 1 Database

**Làm:** schema, seed, SQL tổng tiền, pagination, transaction trừ stock và tạo order; thử restore.

**Nộp cho chính mình:** sơ đồ bảng; lệnh seed; query plan trước/sau index; kết quả hai session cùng mua stock cuối; kiểm tra restore sang DB khác.

**Qua chặng:** không có stock âm hoặc order dở dang sau rollback.

## Chặng 2 Mạng

**Làm:** UI gọi API; quan sát Network; cấu hình origin/cookie đúng mô hình; thử ETag cho danh mục công khai; đặt timeout có ngân sách.

**Bằng chứng:** một request thành công, một lỗi ứng dụng và một lỗi kết nối; ghi rõ response có tồn tại không và tầng nào tạo lỗi.

**Qua chặng:** giải thích được browser/curl khác nhau; response cá nhân không lọt qua shared cache.

## Chặng 3 Hệ điều hành

**Làm:** quan sát process, CPU, RAM và connection; thử CPU-bound so với I/O-bound; graceful shutdown; giới hạn concurrency worker.

**Bằng chứng:** biểu đồ hoặc bảng số đo trước/sau thí nghiệm; tổng pool theo số replica; hành vi request/job khi process dừng.

**Qua chặng:** chỉ ra được bottleneck là CPU, chờ I/O hay giới hạn tài nguyên trong thí nghiệm.

## Chặng 4 Thiết kế và kiểm thử

**Làm:** state machine; contract input/output/error; module nghiệp vụ; unit và integration test; một E2E luồng chính; log có correlation ID.

**Bằng chứng:** test lỗi trước sửa và qua sau sửa; bảng rủi ro/test; runbook một lỗi chậm.

**Qua chặng:** refactor module nội bộ không làm thay đổi contract; invariant có test ở đúng lớp.

## Chặng 5 Bảo mật

**Làm:** session, ownership check, bảo vệ CSRF phù hợp, output encoding, parameterized SQL, kiểm soát upload nếu có.

**Bằng chứng:** ma trận actor/resource/action; truy cập chéo user bị từ chối; secret giả không có trong bundle; negative tests cho các điểm nhập dữ liệu.

**Qua chặng:** gọi API trực tiếp không vượt quyền; không chỉ dựa vào ẩn nút frontend.

## Chặng 6 Hệ thống phân tán

**Làm:** receipt idempotency cùng DB, outbox, worker và consumer dedupe; retry có giới hạn; dead-letter/replay.

**Bằng chứng:** bảng dưới đây kèm test hoặc log cho từng ca. Với email giả, nói rõ cơ chế dedupe của sink; không suy ra provider thật có cùng bảo đảm.

| Điểm lỗi thử nghiệm | Kết quả phải kiểm tra |
|---|---|
| Hai request cùng key | Một kết quả nghiệp vụ, không trừ stock hai lần |
| Commit xong nhưng response mất | Gửi lại cùng key lấy kết quả cũ |
| Rollback trước commit | Không có order/outbox dở dang |
| Publisher chết sau publish | Có thể giao trùng; consumer giữ invariant |
| Consumer chết sau DB commit trước ack | Tác dụng DB không nhân đôi |
| Message luôn lỗi | Retry hữu hạn, có nơi điều tra và replay |
| Replica/read model chậm | UI và contract thể hiện đúng độ trễ chấp nhận |

## Sản phẩm cuối để tự review

- [ ] Có hướng dẫn chạy, phiên bản, seed/reset dữ liệu lab.
- [ ] Có sơ đồ request và ranh giới tin cậy.
- [ ] Có schema, migration và quy trình restore.
- [ ] Có contract, bảng trạng thái, ma trận quyền.
- [ ] Có bằng chứng test thường, concurrent và crash.
- [ ] Có số đo latency, errors, pool/queue và runbook.
- [ ] Có quyết định ghi rõ giới hạn: điều gì chưa được bảo đảm và vì sao.

Không cần thêm tính năng để chứng minh học sâu. Một app nhỏ giữ đúng dữ liệu qua lỗi có giá trị hơn một app nhiều màn hình chỉ chạy happy path.

## Evidence và liên quan

Thiết kế capstone do tài liệu này đề xuất để thực hành yêu cầu học tập ngày 2026-12-07. Chưa phải ứng dụng đã được triển khai hoặc bộ lab đã chạy. Cơ chế kỹ thuật được giải thích và dẫn nguồn ở từng bài.

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Tracker]]

## Câu hỏi mở

Bạn có thể thay order bằng một nghiệp vụ thật của mình như booking, đăng ký khóa học hoặc duyệt yêu cầu không? Giữ nguyên cách xác định invariant, failure case và bằng chứng, rồi điều chỉnh schema/policy theo miền đó.
