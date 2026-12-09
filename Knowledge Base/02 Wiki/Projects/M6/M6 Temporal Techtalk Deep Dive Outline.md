# Temporal in M6: Hard-Earned Lessons from Long-Lived Workflows

Status: Draft for speaker review, 2026-10-08. Proposed duration: 30 minutes + 5 minutes Q&A. This is an outline, not a finished slide deck.

## 1. Góc kể chuyện đề xuất

**Title:** Temporal in M6: Hard-Earned Lessons from Long-Lived Workflows

**Tên tiếng Việt:** Những bài học khi xây dựng và thay đổi workflow sống lâu với Temporal trong M6.

**Thông điệp:** Temporal giúp phục hồi quá trình thực thi; đội phát triển vẫn phải thiết kế ranh giới dữ liệu, xử lý retry và duy trì khả năng replay khi thay đổi nghiệp vụ.

Mạch kể: một thao tác nghiệp vụ đi từ UI vào workflow, ghi dữ liệu và side effects, chờ người dùng, rồi gặp bản deploy mới. Từ đó nối ba bài toán: retry sau partial write, phản hồi cho người dùng, và tương thích với history cũ. AEFS replay là case trọng tâm, dành nhiều thời gian nhất.

Không trình bày toàn bộ M6. Dùng AEFS (báo cáo tài chính đã kiểm toán của đơn vị) để kể vòng đời upload/review; dùng UCSR (Use of Country Systems Reporting) làm ví dụ riêng cho partial write. Nói rõ đây là hai workflow khác nhau, không ghép chúng thành một incident.

## 2. Đối chiếu talk trước

### Speaker feedback: tránh thu gọn thành một mẹo patched()

Feedback 2026-10-08: nếu chỉ kể thêm `patched()` rồi workflow retry và chạy tiếp, nội dung có thể quá ngắn và đơn giản. Đồng ý: bản sửa ít dòng không tự tạo thành một case study 30 phút.

Độ sâu nên đến từ quyết định và bằng chứng: nhận diện Workflow Task failure versus execution failure; đối chiếu history và command; chọn deploy tương thích hay reset/restart; kiểm tra business state đã thay đổi tới đâu; xác minh recovery và tách repair dữ liệu khỏi patch code. Chưa có đủ timeline/impact thực tế để tự dựng câu chuyện incident hoàn chỉnh.

Hai scope để speaker cân nhắc:

- **15-20 phút, một case:** `Deploying Changes to Long-Running Temporal Workflows`. Tập trung AEFS diagnosis, replay demo, patch và verification. Đây là duration proposal, không thay thế outline hiện tại khi chưa chốt scope.
- **30 phút, nhiều failure boundaries:** giữ ba case UCSR partial write, Submit Update và AEFS replay. Mỗi case có trách nhiệm khác nhau; không mô tả patched như lời giải chung cho retry hoặc business consistency.

Trước khi mở rộng nội dung, bổ sung triệu chứng, diễn biến điều tra và outcome mà speaker trực tiếp xác nhận. Nếu chỉ có code diff và nguyên lý SDK, trình bày như technical walkthrough thay vì incident retrospective.

Đã đọc text và xem ảnh của cả 45 trang trong `CodeLink - Build Invincible Apps with Durable Execution - TypeScript.pdf`.

| Trang PDF | Nội dung đã có | Cách kế thừa trong talk M6 |
| --- | --- | --- |
| 3-14 | Distributed failures, durable execution, benefits | Nhắc lại tối đa 1 phút, chuyển ngay sang bài toán M6 |
| 15-25 | Components, deterministic workflow, idempotent activity, replay | Dùng làm kiến thức nền; đi sâu bằng failure timeline |
| 26-39 | Hello World qua hai API, activity/workflow/worker/client code | Thay bằng task upload/review, Cosmos và HTTP Update |
| 40-41 | Demo history, dừng worker/service, sửa bug khi app đang chạy | Đi sâu vào thay đổi command sequence và lỗi AEFS |
| 42-45 | Deploy, hosting, getting started | Thay bằng replay compatibility, rollout và verification |

Talk trước đã nêu determinism và idempotency ở trang 18. Điểm mới của talk này là biến hai nguyên tắc đó thành quyết định triển khai và bài học cụ thể. Không cần nhận xét rằng talk trước thiếu hoặc sai; nó đã làm phần nhập môn.

## 3. Sườn 14 slide theo format yêu cầu

### The Context & Problem: slides 1-3, 5 phút

**Slide 1 - Opening: Một thay đổi nhỏ có thể làm workflow cũ ngừng tiến triển**

- Mở bằng case AEFS: thêm bước lưu submission date; workflow mới có thể hoạt động, nhưng history cũ không khớp command mới.
- Gợi mở: workflow sống qua nhiều lần deploy thì backward compatibility nằm ở đâu?
- Hình: hai dòng activity sequence trước/sau. Chưa giải thích `patched()` ở đây.
- Không gán số lượng user bị ảnh hưởng hay downtime nếu chưa có dữ liệu.

**Slide 2 - M6: business process kéo dài hơn một HTTP request**

- Upload tài liệu, review, return/resubmit, follow-up, due dates và thông báo qua nhiều hệ thống.
- Người dùng quay lại sau nhiều ngày; workflow phải giữ được tiến trình qua restart và deploy.
- Constraints thấy từ repo: Angular + Azure Functions, Cosmos task/instance, worker Temporal, doc-gen, mail và SignalR. Có scheduled jobs bên Functions.
- Hình: một lifecycle upload -> review -> return/resubmit -> complete. Chỉ dùng một số nhánh thật sự liên quan.

**Slide 3 - Ba câu hỏi kỹ thuật**

1. Retry khi đã ghi một phần dữ liệu: làm tiếp hay tạo lại?
2. User bấm Submit: khi nào API có thể nói thao tác đã hoàn tất?
3. Deploy mới: workflow đang chạy có replay được history cũ?

Mỗi câu hỏi dẫn vào một case, không biến slide thành danh sách tính năng SDK.

### Exploration & Reasoning: slides 4-5, 4 phút

**Slide 4 - Vì sao durable orchestration phù hợp bài toán này?**

| Hướng | Lợi ích | Trách nhiệm còn lại |
| --- | --- | --- |
| DB state machine + scheduled jobs | Hợp với stack hiện có, truy vấn business state thuận tiện | Tự xây cơ chế phục hồi bước đang dở và điều phối retry |
| Queue + consumers | Xử lý nền, scale theo công việc | Tự quản lý correlation, thứ tự và tiến trình nhiều bước |
| Temporal | Có history, durable waits và retry orchestration | Idempotency side effects, replay compatibility, vận hành worker |

Đây là so sánh để giải thích kiến trúc hiện tại, **chưa phải bằng chứng đội M6 từng đánh giá các lựa chọn này**. Speaker cần bổ sung lý do chọn thật, POC hoặc constraint từ platform team nếu có. Không kết luận queue/cron không dùng được; M6 vẫn có scheduled jobs.

**Slide 5 - Hai loại state, hai trách nhiệm**

- Temporal history lưu tiến trình thực thi, message và kết quả activity đã hoàn tất.
- Cosmos lưu business instance/task, definition và dữ liệu phục vụ UI/reporting.
- Workflow điều phối; activity/service thực hiện I/O và áp dụng transition theo definition.
- Một activity có thể chạm nhiều record hoặc hệ thống. Temporal không biến các thao tác đó thành transaction chung.
- Theory recap: completed activity results được dùng lại khi replay; activity chưa được ghi nhận hoàn tất có thể retry.

Hình đề xuất:

```mermaid
flowchart LR
    UI[Angular] --> API[Azure Functions V2]
    API --> TS[Temporal Service]
    TS <--> WF[Worker workflow code]
    WF --> ACT[Activities and WorkflowService]
    ACT <--> DB[(Cosmos business state and definitions)]
    ACT --> EXT[Documents and mail]
    ACT --> RT[SignalR]
    RT --> UI
    API --> DB
```

Đây là sơ đồ logic. Worker poll task queue; không hàm ý Temporal Service gọi trực tiếp vào worker qua inbound HTTP. API đọc Cosmos để validate và trả task mới nhất.

### The Solution: slides 6-11, 15 phút

**Slide 6 - Case 1: Retry sau khi ghi instance, nhưng chưa tạo được task**

- Evidence: UCSR Monitoring có test cố ý làm lần ghi task đầu tiên thất bại, sau khi instance đã được lưu.
- Nếu lần retry chỉ kiểm tra `instance exists -> return`, workflow có thể vẫn thiếu task cần thiết.
- Hình: `write instance OK -> write task FAIL -> retry -> instance exists`. Khoanh failure boundary.
- Câu cần nói: idempotency phải xét trạng thái hoàn tất của operation, không chỉ sự tồn tại của một record.

**Slide 7 - Reconcile phần còn thiếu bằng identity ổn định**

- Nhánh UCSR Monitoring dùng `reconcileExistingWorkflowStart`: đọc task hiện tại, resolve initial tasks với stable IDs, tạo phần thiếu, đồng bộ currentTasks và notification records.
- Có guard không dựng lại initial stage khi instance đã advance hoặc complete.
- Test retry hai lần kiểm tra một instance, một task, một notification và mail được gọi một lần trong scenario đó.
- Trade-off: code reconciliation phức tạp hơn một `exists` guard, nhưng diễn đạt được partial completion.
- Giới hạn: nhánh reconciliation này hiện dành riêng cho UCSR Monitoring. Không nói cả M6 đã có cùng mức đảm bảo.
- Giới hạn mail: kiểm tra notification intent giúp giảm gửi trùng, nhưng không chứng minh exactly-once delivery qua Graph. Crash sau persistence và trước mail vẫn là một failure window cần đánh giá.

Code nên trích: `startWorkflow` và `reconcileExistingWorkflowStart`, chỉ 10-15 dòng đã rút gọn, ghi rõ simplified. Hình trước/sau retry dễ hiểu hơn dump implementation.

**Slide 8 - Case 2: Đưa durable workflow vào thao tác Submit**

- Signal phù hợp gửi message không cần business result ngay; Update phù hợp request cần chờ handler trả kết quả.
- M6 V2 dùng `taskReplyUpdate` khi `wait=true`; không chờ workflow kéo dài đến khi toàn bộ business process kết thúc.
- Handler chạy `onTaskReply` -> `applyTaskResponse` -> cập nhật lastInstance. Hook `afterTaskReply` hỗ trợ side effects sau persistence mà caller không chờ toàn bộ hook.
- API đọc lại task trong Cosmos để trả business payload cho UI.
- API wait timeout mặc định 35 giây trả 202 với metadata. HTTP hết thời gian chờ không đồng nghĩa operation thất bại hoặc bị hủy; response 202 không phải bằng chứng thao tác business đã hoàn tất.
- Advice: thiết kế trạng thái pending/reconciliation; không tự gửi lại action ngay chỉ vì chưa nhận được kết quả. Main Update path hiện không truyền explicit business `updateId`, nên không hứa request retry đã được dedupe end-to-end.

Hình: `UI -> API -> Update handler -> activity -> Cosmos -> API response`. Thêm nhánh timeout 202 và đọc trạng thái sau đó. Phân biệt return task state với mail/doc đã hoàn thành.

**Slide 9 - Workflow complete nhưng Update handler chưa trả xong**

- `lastInstance.completed` có thể làm main workflow thoát khỏi `condition()` trong khi handler hoàn tất action cuối vẫn đang unwind.
- Code M6 chờ `condition(allHandlersFinished)` trước khi workflow return, để handler có cơ hội hoàn tất và caller nhận kết quả.
- Đây là race condition được giải thích trong code hiện tại, chưa có incident timeline độc lập được xác minh cho outline này.
- Test integration trong repo cover complete qua Update và Signal, nhưng suite chạy có điều kiện `RUN_TEMPORAL_TESTS=1`; không nói luôn chạy mặc định trong CI.

```ts
// Simplified from definition-driven.ts
await condition(() => Boolean(lastInstance?.completed))
await Promise.all(pendingPromises)
await condition(allHandlersFinished)
return lastInstance
```

Giữ slide này khoảng 1 phút. Khi rút xuống 20 phút, gộp vào slide 8.

**Slide 10 - Case 3, trọng tâm: AEFS và lỗi TMPRL1100**

- Nhánh cũ `documents-upload + complete` bỏ qua workflow-specific handler, tiếp tục tới `getFmTeamMemberIdByProjectNumber`.
- Nhánh mới thêm handler lưu actualSubmissionDate và tính due date, nên schedule `upsertAefsMonitoring` trước actor lookup.
- History cũ đang mong actor lookup; code mới đưa ra monitoring upsert. Đây là thay đổi command sequence, dù không dùng random/network trực tiếp trong workflow.
- Bài học: deterministic trong từng bản code chưa đủ; bản mới phải replay-compatible với history bản cũ.

```text
Recorded old history: ... -> getFmTeamMemberIdByProjectNumber
New code command:     ... -> upsertAefsMonitoring -> actor lookup
                            ^ mismatch at replay
```

Hình: hai sequence và vị trí mismatch; nếu có screenshot lỗi thật, dùng screenshot đã được speaker xác nhận. Đây là điểm nên dành 3 phút để audience hiểu.

**Slide 11 - Patch đúng decision point; sửa history compatibility và business data riêng**

Code thực tế rút gọn từ `aefs.ts`:

```ts
if (stage === ApfsStage.DOCUMENTS_UPLOAD && action === TaskAction.COMPLETE) {
  return patched('aefs-documents-upload-complete-handler-v1')
    ? onTaskReplyForCompleteDocumentsUpload
    : undefined
}
```

- Khi replay đoạn history cũ đã đi qua điểm thay đổi mà không có marker, giữ sequence cũ.
- Execution mới, hoặc execution cũ lần đầu tới điểm này dưới code mới, có thể ghi marker và dùng nhánh mới. Không phân loại chỉ bằng ngày start.
- Patch tương thích không làm activity đã hoàn tất chạy lại và không tự backfill submission date lịch sử.
- `WorkflowTaskFailed` do mismatch không tự đồng nghĩa Workflow Execution đã Failed/closed. Với execution còn Running, worker tương thích có thể xử lý retry và tiếp tục; cần kiểm tra trạng thái thực tế.
- Reset/terminate không phải thao tác deploy thông thường. Kiểm tra Temporal history và Cosmos task trước khi retry action hoặc chọn recovery.
- Patch retirement phải xét các history còn cần hỗ trợ, bao gồm retention/replay và rollout worker; không xóa marker ngay khi thấy deployment ổn.
- Evidence hiện có: unit test marker-absent path. Wiki ghi nhận 19 tests và build passed trong lần sửa trước; **không có actual production-history replay được xác nhận**. Comment `replay-tested` trong code không đủ để chứng minh đã replay history thật.

Demo đề xuất: chạy workflow mẫu cũ với mock activities, xuất history, replay bằng code không patch để thấy mismatch, rồi replay code có patch. Đây là demo cần xây sau khi chốt outline; chưa được thực hiện trong lần phân tích này. Không dùng live business workflow để tạo lỗi.

### Pros, Cons & Outcomes: slides 12-13, 4 phút

**Slide 12 - Những gì có thể khẳng định và những gì cần đo thêm**

| Case | Evidence có sẵn | Không nên tuyên bố khi chưa xác nhận |
| --- | --- | --- |
| UCSR partial start | Code reconcile + injected-failure test | Mọi workflow/side effect đều exactly-once |
| Submit Update | V2 API, hook separation, timeout 202, handler drain | Mọi Submit nhanh hơn X% hoặc timeout không bao giờ gây ambiguity |
| AEFS replay | Mismatch được ghi trong wiki, patch + regression test | Tất cả execution bị ảnh hưởng đã phục hồi, production history replay đã pass |

Điểm được: biểu diễn tiến trình chờ người dùng trong workflow; tập trung orchestration; có history để tìm chỗ lệch; tái sử dụng engine definition-driven cho nhiều nghiệp vụ.

Điểm khó: hai lớp state phải đối chiếu; partial writes/side effects phải có policy retry; code sống cùng history lâu dài; thêm vận hành worker, timeouts và testing. Không có benchmark/incident counts để đưa số ROI hoặc performance gain.

**Slide 13 - Quy trình review/deploy rút ra từ các case**

1. Phân loại thay đổi: activity implementation, workflow command sequence hay definition/business data.
2. Với command change, xét history cũ và đặt patch đúng điểm quyết định.
3. Test failure boundaries và nhánh marker có/không; replay representative histories thật trước rollout.
4. Verify business outcome cùng execution progress: task đúng, không nhân đôi, Update hoàn tất và history tiến triển.
5. Sửa dữ liệu lịch sử bằng repair/backfill có identity ổn định; quản lý patch lifecycle riêng.

Phân biệt recommendation với capability đã có: bước replay histories thật là quy trình đề xuất, không khẳng định M6 CI hiện đã tự làm.

### Key Takeaways: slide 14, 2 phút

**Slide 14 - Năm điều đồng đội có thể áp dụng**

1. Đặt I/O trong activities; để workflow điều phối.
2. Retry-safe operation cần chịu được partial completion, ngoài việc chống duplicate.
3. Định nghĩa rõ Submit đã hoàn tất phần nào và timeout có nghĩa gì.
4. Review workflow change cùng histories cần hỗ trợ.
5. Dùng business invariants và replay tests để kiểm chứng; số retry/signal không tự chứng minh bug.

Câu chốt đề xuất: "Điều khó nhất với workflow sống lâu là giữ cho tiến trình cũ vẫn đúng khi hệ thống tiếp tục thay đổi."

## 4. Appendix tùy thời lượng

### Timer spam, idempotency và cost boundary

Case FA setup trong wiki ghi nhận execution Completed với 1,141 history events và không có pending activity. Đây là một snapshot đã được ghi nhận trước đó, không phải số đo mới trong lần phân tích này.

Repeated `processOverdueTaskSpawn` signals không tự chứng minh task bị tạo trùng. Worker có guard stage hiện hữu, trả `already-processed`; Functions có preflight UTC-day window trước khi gửi Signal/Update. Bài học: worker guard bảo vệ correctness, producer preflight giảm công việc/history không cần thiết. Có thể đưa vào main talk nếu muốn thiên về vận hành thay cho case UI.

Trade-off phải nói: lọc một ngày cần có policy bù khi scheduler bỏ lỡ ngày đó. Chưa xác nhận catch-up guarantee, nên không coi preflight này là lời giải hoàn chỉnh cho missed schedules. Chưa có số đo cost reduction sau thay đổi.

### Child workflow ownership

FM Team Nomination khởi tạo các workflow con, kiểm tra active instance, dùng `ParentClosePolicy.ABANDON`. Dùng làm câu hỏi Q&A về business lifecycle: parent kết thúc không nhất thiết kết thúc tiến trình con. Không cần thêm main section cho slide này.

### Definition-driven engine

Workflow definitions trong Cosmos mô tả stage/action/notify; worker gọi service để áp dụng. Lợi ích là tránh copy toàn bộ orchestration cho từng flow. Trade-off là phải quản lý cả code version và definition semantics; live definition được đọc qua activity có thể đổi kết quả lần gọi tương lai. `patched()` bảo vệ command-history compatibility, không tự version business rules trong database.

## 5. Speaker review: các thông tin cần bổ sung

- Thời lượng slot thật và audience: 20, 30 hay 45 phút; bao nhiêu người đã dự talk trước?
- Ai chọn Temporal ban đầu, đã cân nhắc gì và constraint từ platform team là gì?
- Với AEFS: triệu chứng người dùng, môi trường, timeline, phạm vi ảnh hưởng, dấu hiệu xác nhận phục hồi sau deploy. Tránh tự gọi đây là production incident khi chưa xác nhận.
- Với UCSR reconciliation: đây là bug đã gặp trên môi trường nào hay hardening từ test? Bổ sung nguồn nếu dùng như incident story.
- Chọn một demo chính: AEFS replay đề xuất mạnh nhất; cần exported history hoặc workflow mẫu tái hiện đúng pattern.
- Bằng chứng outcome có thể chia sẻ: ảnh history, lỗi trước/sau, task invariant, số requests/timeouts hoặc chi phí đo được. Nếu chưa có, dùng correctness evidence và nêu giới hạn.

Mặc định chọn slot 30 phút. Nếu 20 phút: gộp slides 2-3, 4-5 và 8-9; giữ AEFS làm case chính. Nếu 45 phút: thêm replay demo, timer case và discussion về definition versioning.

## 6. Evidence map và nguồn

Repo paths dưới đây tính từ workspace root `/Users/hoangnguyen/work/adb/itd-sovops/m6-project`:

| Ý trong talk | Nguồn |
| --- | --- |
| Deterministic orchestration, hooks, Update/Signal, handler drain | `sovops-m6-default/src/workflows/definition-driven.ts` |
| HTTP wait timeout, 202, Cosmos readback, post-completion workflow | `m6-functions/src/functions/workflow/updateTaskResponseV2.js` |
| UCSR partial start reconciliation | `sovops-m6-default/src/services/workflow-service.ts`, `startWorkflow` / `reconcileExistingWorkflowStart` |
| Injected task-write failure and repeated retry invariants | `sovops-m6-default/src/__tests__/services/workflow-service.test.ts`, test `repairs a partially persisted initial task exactly once on activity retry` |
| AEFS compatibility patch | `sovops-m6-default/src/workflows/aefs.ts`, `getOnTaskReplyHandler` |
| Marker-absent regression test | `sovops-m6-default/src/__tests__/workflows/aefs.unit.test.ts` |
| Integration test conditional execution | `sovops-m6-default/src/__tests__/workflows/definition-driven.test.ts` |
| Producer preflight before Temporal messaging | `m6-functions/src/services/workflow/overdueTaskSpawnService.js` |
| Worker overdue no-op | `sovops-m6-default/src/services/workflow-service.ts`, `processInstanceTaskSpawn` |
| Child ownership | `sovops-m6-default/src/workflows/fm-team-nomination.ts` |

Existing Obsidian context:

- [[M6 Techtalk Ideas]]
- [[M6 Project Workflows]]
- [[M6 AEFS Documents Upload Temporal Replay Patch]]
- [[M6 Temporal Running Workflow Code Changes]]
- [[M6 FA Setup Overdue Spawn Timeline Diagnosis]]

Official references checked on 2026-10-08:

- [TypeScript versioning and patching](https://docs.temporal.io/develop/typescript/workflows/versioning)
- [TypeScript message passing and handler completion](https://docs.temporal.io/develop/typescript/workflows/message-passing)
- [Idempotency and durable execution](https://temporal.io/blog/idempotency-and-durable-execution)

Analysis was read-only for application code and the source PDF. No build, workflow execution, production probe or tests were run for this outline. Historical validation results are attributed to existing wiki notes, not presented as freshly reproduced results.
