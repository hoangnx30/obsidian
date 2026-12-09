---
type: personal-topic
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/personal
  - web-foundations
  - distributed-systems
---

# Consistency replication cache và điều phối

## Một lần ghi nhiều nơi đọc

Ví dụ tự thiết kế: API ghi order vào primary nhưng trang lịch sử đọc replica chậm hơn 300ms. User vừa tạo đơn xong thấy danh sách chưa có đơn. Đây có thể là replication lag, không phải mất dữ liệu.

Học cơ chế replication tại [[Knowledge Base/02 Wiki/Personal/Database/04 Scaling/Replication in PostgreSQL]] và sharding tại [[Knowledge Base/02 Wiki/Personal/Database Sharding with PostgreSQL]]. Replication là sao chép dữ liệu; sharding là phân chia dữ liệu. Hai việc có thể cùng tồn tại.

## Những bảo đảm cần phân biệt

- **Eventual consistency:** nếu không còn cập nhật mới và hệ thống tiếp tục truyền thay đổi, các bản sao hội tụ; không tự hứa một độ trễ tối đa.
- **Read-your-writes:** client đọc thấy thay đổi mình vừa ghi theo phạm vi đã định.
- **Linearizability:** thao tác có vẻ xảy ra tại một điểm giữa lúc gọi và lúc trả, tôn trọng thứ tự thời gian thực.
- **Serializable:** giao dịch có kết quả tương đương một thứ tự chạy tuần tự; không đồng nghĩa tự động có mọi bảo đảm thời gian thực.

Đừng dùng từ “strong consistency” mà không mô tả chính xác những hành vi được bảo đảm. Trong lab, viết lịch đọc/ghi và kết quả được phép trước khi chọn công nghệ.

## CAP cần hiểu đúng ngữ cảnh

Khi có network partition, không thể đồng thời giữ linearizable consistency và availability theo các định nghĩa của CAP cho mọi request. Đây không phải menu “chọn bất kỳ hai trong ba” cho toàn bộ đời sống hệ thống. Chính sách có thể khác nhau theo thao tác: đọc danh mục chấp nhận cũ, xác nhận stock cần điều phối chặt hơn.

## Cache và nguồn sự thật

Với cache-aside: đọc cache, miss thì đọc DB và nạp cache. Sau ghi, xóa hoặc cập nhật cache theo thiết kế. Một reader đang chạy có thể nạp giá trị cũ trở lại sau invalidation; TTL chỉ giới hạn theo chính sách và không tạo tính nhất quán mạnh.

Bài tập: vẽ lịch writer và reader để tạo race stale cache. Chọn xử lý bằng version, điều phối hoặc chấp nhận staleness có giới hạn nghiệp vụ; không mặc định “xóa cache sau ghi là đủ”.

## Consensus và lease

[Raft](https://raft.github.io/) cung cấp mô hình consensus cho replicated log, bao gồm leader election và sao chép log. Với web dev, cần hiểu tại sao điều phối cần quorum và tại sao không có quorum có thể ngừng nhận một số thao tác; chưa cần tự viết Raft.

Một distributed lock hết lease không thể khiến worker cũ ngừng chạy tức thì. Khi tài nguyên cần chống ghi từ owner đã cũ, học fencing token và điều kiện phía tài nguyên được bảo vệ; chỉ tăng TTL không chứng minh tính đúng.

## Lab

1. Giả lập read model chậm để tái hiện “tạo xong chưa thấy”; chọn giải pháp read-after-write cụ thể.
2. Vẽ lịch stale cache và viết test kiểm tra độ cũ được chấp nhận.
3. Cho worker A giữ lease rồi tạm dừng lâu; B lấy lease mới; cho A chạy lại. Ghi nơi từ chối write của A.
4. Viết bảng theo thao tác: cho phép stale không, invariant nào phải giữ, khi mất kết nối sẽ từ chối hay tiếp tục.

**Đạt:** giải thích lựa chọn bằng semantics người dùng và failure mode, không bằng khẩu hiệu “dùng Redis/Kafka là scale”.

## Câu hỏi mở

Dự án thật cần replica, cache hay sharding chưa? Số liệu nào chứng minh một DB cùng module rõ ràng không còn đáp ứng?


## Evidence và đọc tiếp

- [Gilbert and Lynch — Brewer Conjecture](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer6.pdf) — CAP trong mô hình network partition. Truy cập 2026-12-07.
- [Herlihy and Wing — Linearizability](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf) — định nghĩa linearizability. Truy cập 2026-12-07.
- [Raft Consensus Algorithm](https://raft.github.io/) — consensus và replicated log. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
