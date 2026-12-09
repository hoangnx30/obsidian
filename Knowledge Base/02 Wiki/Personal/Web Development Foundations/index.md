---
type: index
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - web-foundations
---

# Lộ trình nền tảng thực dụng cho web developer

Bộ tài liệu tự học bằng tiếng Việt cho dev web, đi theo thứ tự bạn chọn: **Database → Mạng → Hệ điều hành → Thiết kế phần mềm và kiểm thử → Bảo mật → Hệ thống phân tán**. Mục tiêu là hiểu cơ chế, tìm lỗi bằng bằng chứng và giữ tính đúng khi ứng dụng có người dùng thật.

## Điều kiện bắt đầu

Biết lập trình cơ bản, HTTP endpoint đơn giản và Git. Dùng ngôn ngữ/framework đang làm để thực hành; ví dụ SQL dùng PostgreSQL, ví dụ event loop có phần riêng cho Node.js. Các khái niệm chung không buộc bạn đổi stack.

Nếu đang thuần frontend, làm backend tối giản đủ thực hành, rồi ưu tiên nối kiến thức về network, quyền, dữ liệu và lỗi trở lại giao diện hiện tại.

## Thứ tự và điều kiện qua chặng

| Chặng | Mục lục | Bằng chứng cần có |
|---|---|---|
| 1 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/index\|Database]] | Không bán vượt tồn kho khi hai request mua món cuối; chứng minh rollback đúng; có bằng chứng restore sang DB mới. |
| 2 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/index\|Mạng cho ứng dụng web]] | Khoanh vùng được lỗi DNS/kết nối/TLS/HTTP/app; giải thích khác biệt curl và browser; không cache lẫn đơn của hai user. |
| 3 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/index\|Hệ điều hành cho web developer]] | Phân biệt event loop bị chặn với chờ I/O; đo RAM/CPU/pool; giải thích tại sao state trong RAM và file local không tự chia sẻ giữa replica. |
| 4 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/index\|Thiết kế phần mềm và kiểm thử]] | Có contract đủ rõ, test invariant và sai quyền; debug bằng request ID; mô tả được rollout/rollback khi schema thay đổi. |
| 5 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/index\|Bảo mật web]] | User A không đọc/sửa được dữ liệu của B; dữ liệu thô không thành code; thao tác ghi có cơ chế chống CSRF phù hợp; secret không vào client/log. |
| 6 | [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/index\|Hệ thống phân tán thực dụng]] | Cắt response sau commit không tạo đơn trùng; crash publisher/consumer không nhân đôi tác dụng DB; nêu rõ giới hạn với tác dụng bên ngoài như email. |

## Cấu trúc thư mục

```text
Web Development Foundations/
  index.md
  Study Tracker.md
  Capstone Order Application.md
  01 Database/
    index.md
    01 Relational Modeling and SQL.md
    02 Indexes and Query Plans.md
    03 Transactions and Recovery.md
  02 Networking/
    index.md
    01 Request Journey and Transport.md
    02 Browser Origins Cookies and CORS.md
    03 Caching Proxies and Timeouts.md
  03 Operating Systems/
    index.md
    01 Processes Threads and Memory.md
    02 Event Loops IO and Synchronization.md
    03 Files Containers and Resource Limits.md
  04 Software Design and Testing/
    index.md
    01 Domain Modules and Contracts.md
    02 Testing Strategy and Failure Cases.md
    03 Debugging Observability and Delivery.md
  05 Security/
    index.md
    01 Identity Sessions and Authorization.md
    02 XSS CSRF and Injection.md
    03 Threat Modeling Secrets and Uploads.md
  06 Distributed Systems/
    index.md
    01 Partial Failures Retries and Idempotency.md
    02 Queues Outbox and Consumers.md
    03 Consistency Replication and Coordination.md
```

## Cách học để tự kiểm chứng

Một vòng học gồm: **đọc → tự giải thích → thí nghiệm → ghi kết quả → áp dụng**. Mỗi phiên chọn một cơ chế hoặc failure case. Không cần học xong tất cả mới làm sản phẩm.

Dùng ba mức tiến độ:

- **Hiểu:** giải thích cơ chế và một trường hợp phản ví dụ.
- **Làm được:** tự hoàn thành lab và tái hiện kết quả.
- **Áp dụng được:** dùng cơ chế để sửa lỗi hoặc đưa ra quyết định trong ứng dụng của mình.

[[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Mở bảng theo dõi]] và [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Capstone Order Application|mở dự án xuyên suốt]]. Không ấn định lịch học cứng khi chưa biết thời gian rảnh; qua chặng dựa trên bằng chứng thay vì số ngày đã đọc.

## Dùng AI khi học

Trước khi chạy code, tự dự đoán kết quả và failure mode. Có thể nhờ AI giải thích, tạo dữ liệu giả hoặc review lập luận. Sau đó đọc diff và kiểm tra bằng DB/network/log thật trong lab. Nếu chưa biết tại sao ví dụ đúng, chưa đánh dấu đã hiểu chỉ vì chạy được code AI viết.

## Phạm vi và lưu ý

- Đây là nền tảng cho web, không thay thế toàn bộ chương trình khoa học máy tính.
- Bảo mật và kiểm thử phải áp dụng từ lúc viết tính năng; vị trí trong lộ trình chỉ quyết định thứ tự học sâu.
- Mọi lab bắt đầu với dữ liệu giả, môi trường riêng. Các snippet là ví dụ học tập, không phải cấu hình production hoàn chỉnh.
- Bộ tài liệu mô tả lab để bạn thực hiện; kết quả thực đo chỉ điền vào tracker sau khi bạn chạy.
- Nguồn `/current/` và hướng dẫn framework có thể thay đổi. Khi triển khai, đối chiếu đúng phiên bản đang dùng.

## Kho kiến thức đã có

- [[Knowledge Base/02 Wiki/Personal/Database/index|Database chuyên sâu]]: index access methods, MVCC, locks, replication, sharding.
- [[Knowledge Base/02 Wiki/Personal/Algorithms/index|Cấu trúc dữ liệu và giải thuật]]: học song song khi cần đọc độ phức tạp và cấu trúc lưu trữ.

## Evidence và câu hỏi mở

Yêu cầu trực tiếp của người dùng ngày 2026-12-07: tạo tài liệu chi tiết theo sáu chặng, chia folder và file để tự học. Thứ tự, ví dụ và tiêu chí là tổng hợp sư phạm cho nhu cầu này. Nguồn kỹ thuật: [[Knowledge Base/01 Sources/summaries/Web Development Foundations Sources|Danh mục nguồn]].

Chưa có thông tin về stack và mức hiện tại, nên lộ trình không khóa vào một framework. Khi học, bổ sung ghi chú về cách cơ chế hoạt động trong stack thật của bạn.
