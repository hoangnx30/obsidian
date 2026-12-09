---
type: source-summary
status: active
created: 2026-12-07
updated: 2026-12-07
tags:
  - knowledge-base/sources
  - web-foundations
---

# Nguồn và phạm vi lộ trình nền tảng web

## Nhu cầu từ người dùng

[[Knowledge Base/01 Sources/raw/Web Development Foundations Learning Request|Yêu cầu gốc]] xác nhận bối cảnh web và thứ tự sáu chặng. Tài liệu học được viết bằng tiếng Việt, chia folder/file và có bài tập tự kiểm chứng.

## Phân biệt nguồn và lựa chọn biên soạn

- Cơ chế kỹ thuật được dẫn tới tài liệu chính thức, tài liệu của tác giả hoặc paper gốc dưới đây.
- Thứ tự bài nhỏ, ví dụ cửa hàng, schema, ngân sách timeout mẫu và tiêu chí qua chặng là thiết kế sư phạm cho người học; không phải yêu cầu của nhà cung cấp hay benchmark.
- PostgreSQL dùng cho SQL/transaction; Node.js chỉ dùng để minh họa runtime event loop. Không suy rộng chi tiết runtime sang mọi backend.
- Nội dung mới liên kết các bài Database đã có, không thay thế hay di chuyển kho bài cũ.

## Danh mục nguồn kỹ thuật

Ngày truy cập cho các URL dưới đây: **2026-12-07**. Trạng thái processed nghĩa là đã dùng để biên soạn nội dung, không phải đã chạy thử toàn bộ lab. `/current/` và tài liệu sống cần đối chiếu lại theo phiên bản triển khai.

| Nguồn | Tác giả hoặc tổ chức | Ngày xuất bản/cập nhật xác định | Trạng thái |
|---|---|---|---|
| [AWS về timeout và retry](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) | AWS | 2019-12-05 | processed |
| [OWASP Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP File Upload](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP SSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [OWASP Session Management](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html) | OWASP | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) | MDN Web Docs | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [MDN HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching) | MDN Web Docs | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [MDN HTTP Overview](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview) | MDN Web Docs | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Same-origin policy](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy) | MDN Web Docs | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [AWS Transactional Outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) | AWS | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Docker Container Basics](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) | Docker | 2026-10-21 | processed |
| [Google Code Review Guide](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | Google | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Gilbert and Lynch — Brewer Conjecture](https://groups.csail.mit.edu/tds/papers/Gilbert/Brewer6.pdf) | Seth Gilbert và Nancy Lynch | 2002 | processed |
| [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) | Node.js | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Operating Systems Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/) | Remzi và Andrea Arpaci-Dusseau | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Raft](https://raft.github.io/) | Diego Ongaro và John Ousterhout | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Google SRE Monitoring](https://sre.google/sre-book/monitoring-distributed-systems/) | Google | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Google SRE Testing for Reliability](https://sre.google/sre-book/testing-reliability/) | Google | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Herlihy and Wing — Linearizability](https://www.cs.columbia.edu/~wing/publications/HerlihyWing90.pdf) | Maurice Herlihy và Jeannette Wing | 1990 | processed |
| [Backup và restore](https://www.postgresql.org/docs/current/backup.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Constraints của PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [PostgreSQL Tutorial](https://www.postgresql.org/docs/current/tutorial.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [WAL](https://www.postgresql.org/docs/current/wal-intro.html) | PostgreSQL Global Development Group | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |
| [RabbitMQ Confirms and Acknowledgements](https://www.rabbitmq.com/docs/confirms) | RabbitMQ | Không chốt ngày; tài liệu sống hoặc trang tổng hợp | processed |

## Trang sử dụng nguồn

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/01 Relational Modeling and SQL|01 Relational Modeling and SQL]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/02 Indexes and Query Plans|02 Indexes and Query Plans]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/01 Database/03 Transactions and Recovery|03 Transactions and Recovery]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/01 Request Journey and Transport|01 Request Journey and Transport]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/02 Browser Origins Cookies and CORS|02 Browser Origins Cookies and CORS]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/02 Networking/03 Caching Proxies and Timeouts|03 Caching Proxies and Timeouts]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/01 Processes Threads and Memory|01 Processes Threads and Memory]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/02 Event Loops IO and Synchronization|02 Event Loops IO and Synchronization]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/03 Operating Systems/03 Files Containers and Resource Limits|03 Files Containers and Resource Limits]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/01 Domain Modules and Contracts|01 Domain Modules and Contracts]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/02 Testing Strategy and Failure Cases|02 Testing Strategy and Failure Cases]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/03 Debugging Observability and Delivery|03 Debugging Observability and Delivery]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/01 Identity Sessions and Authorization|01 Identity Sessions and Authorization]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/02 XSS CSRF and Injection|02 XSS CSRF and Injection]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/05 Security/03 Threat Modeling Secrets and Uploads|03 Threat Modeling Secrets and Uploads]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/01 Partial Failures Retries and Idempotency|01 Partial Failures Retries and Idempotency]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/02 Queues Outbox and Consumers|02 Queues Outbox and Consumers]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/06 Distributed Systems/03 Consistency Replication and Coordination|03 Consistency Replication and Coordination]]

## Giới hạn và câu hỏi mở

- Chưa có stack hoặc trình độ hiện tại được xác nhận; lộ trình để mở phần thích nghi theo dự án thật.
- Không có kết quả benchmark hoặc lab được gán cho người học. Tracker khởi tạo toàn bộ ở Chưa bắt đầu.
- Không phát hiện xung đột nguồn cần phân xử trong phạm vi biên soạn này. Các bảo đảm phụ thuộc cấu hình được nêu tại bài tương ứng: transaction local không bao trùm email; CORS không thay thế authorization/CSRF; replica không thay thế backup.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình học]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/Study Tracker|Theo dõi tiến độ]]
