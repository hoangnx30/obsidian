# M6 Incident 1540300 BA Clarifications

Status: user approved full Section C replacement on ML re-upload and reopening ML review. Dev PR110653/110744 are completed; companion frontend [PR110791](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6/pullrequest/110791) and backend [PR110792](https://dev.azure.com/asiandevbank/itd-sovops/_git/m6-functions/pullrequest/110792) are active into `prd`, linked to1540300. Frontend full suite/build and backend focused regressions pass; the backend full-suite timeout also reproduces on untouched `prd` and is disclosed in the PR. Full evidence is in [[M6 Incident 1540300 ML Section C Reprocessing]]. No PRD merge, deployment or production cleanup executed. The earlier manual-field preservation proposal is superseded for C.

## Root cause — nội dung có thể gửi BA

Khi người dùng thay Management Letter và gửi xử lý lại, M6 chỉ thêm/cập nhật các dòng mà kết quả mới có, nhưng không loại bỏ những dòng còn lại của kết quả cũ. Vì vậy section C có thể hiển thị lẫn dữ liệu của hai lần xử lý.

Trong incident này, lần xử lý đầu đã tạo 5 dòng. Lần xử lý lại cập nhật dòng 1 bằng nội dung của file ML mới, nhưng 4 dòng còn lại của file cũ vẫn được giữ nguyên. Đây là lỗi cập nhật không đầy đủ tập kết quả tại M6, không phải kết quả mới hoàn toàn không được import.

Hai monitoring ban đầu dùng cùng file ML, đã xác nhận bằng MD5. Điều đó giải thích dữ liệu AI ban đầu giống nhau; không có bằng chứng cho thấy hệ thống tự sao chép chéo kết quả giữa hai IA. Sau khi thay file, lỗi không dọn dòng dư khiến dữ liệu cũ tiếp tục hiển thị.

## Những điểm cần tách biệt

- Root cause của incident đã được xác nhận bằng API và audit production.
- Quy tắc bảo vệ field user đã sửa là yêu cầu nghiệp vụ cần bổ sung; importer section C hiện chưa bảo vệ các field đó khi ID khớp. Không khẳng định sự mất chỉnh sửa đã xảy ra trong incident này.
- `aiGenerated:false` hiện không đủ để kết luận user đã sửa: thao tác Complete Review cũng đặt toàn bộ cờ này về false.
- Xóa nội dung một ô không đồng nghĩa xóa cả dòng. Incident có một ô Observation bị user xóa nội dung, nhưng recommendation/evidence của dòng vẫn còn.
- ID hiện dựa trên vị trí, không phải mã nhận diện nghiệp vụ ổn định của observation. Nếu AI đổi thứ tự, không thể mặc định “dòng 1 cũ = dòng 1 mới” khi cần giữ sửa tay.

## A. Các dạng kết quả AI mới

|#|Tình huống|BA cần xác nhận|
|---|---|---|
|1|Xử lý lần đầu, chưa có dữ liệu C|Tạo toàn bộ dòng mới và trạng thái review ban đầu là gì?|
|2|Kết quả mới giống hoàn toàn kết quả cũ|Giữ nguyên chỉnh sửa/trạng thái review hay vẫn coi là một lần review mới?|
|3|Số dòng không đổi nhưng nội dung AI thay đổi|Field nào được cập nhật, field nào được giữ theo sửa tay? Không dùng số dòng bằng nhau để suy ra cùng observation.|
|4|Kết quả mới có thêm observation|Thêm dòng mới; các dòng/field đã review được giữ trạng thái hay phải review lại?|
|5|Kết quả mới ít observation hơn|Các dòng dư chưa sửa được xóa khỏi danh sách hiện hành hay chuyển thành lịch sử? Dòng dư đã sửa áp dụng quy tắc riêng ở mục B.|
|6|AI xác nhận hợp lệ rằng không còn observation|Section C hiện hành trở thành rỗng hay vẫn giữ các dòng user đã sửa?|
|7|Response thiếu auditObservations, sai cấu trúc hoặc không xác định được kết quả|Không được mặc định là “không có vấn đề”. BA cần chốt giữ dữ liệu hiện tại và báo lỗi/chờ xử lý lại hay cách khác.|
|8|Chỉ một phần kết quả được trả về, hoặc một phần payload không hợp lệ|Có chấp nhận cập nhật một phần không? Phần chưa trả về không thể mặc định là dòng dư cần xóa.|

## B. Chỉnh sửa user và trạng thái review

|#|Tình huống|BA cần xác nhận|
|---|---|---|
|9|Field vẫn nguyên dữ liệu AI, user chưa sửa|Có cập nhật bằng giá trị AI mới, kể cả giá trị mới là rỗng hợp lệ không?|
|10|User chỉ sửa một field trong dòng|Giữ field đó và cập nhật các field AI còn lại, hay khóa cả dòng?|
|11|User chủ động xóa nội dung field thành rỗng|Có coi rỗng là chỉnh sửa cần bảo vệ, không để AI tự điền lại không?|
|12|User chỉ sửa value hoặc justification, hoặc một phần tử trong danh sách FM Risk Domains/Tag|Bảo vệ đúng phần đã sửa, toàn bộ field hay cả nhóm field liên quan?|
|13|AI thay đổi observation nhưng user đã sửa category/risk level/recommendation/evidence của observation cũ|Giữ từng field có thể tạo tổ hợp không còn hợp lý. Có giữ cả observation để review, hay áp dụng quy tắc khác?|
|14|Dòng không còn trong kết quả AI mới nhưng user từng sửa|Giữ lại dòng sửa tay, đưa vào nhóm cần review hay xóa cả dòng? Đây là quyết định chưa được chốt.|
|15|User chủ động xóa cả một observation|Lần xử lý lại có được tái tạo observation đó không? Nếu giữ quyết định loại bỏ thì phải có dấu vết khác với “AI không trả lại”.|
|16|User chỉ Complete/Approve, không sửa nội dung|Thao tác phê duyệt có khóa nội dung khỏi AI không, hay chỉ field thực sự sửa mới được bảo vệ?|
|17|Dữ liệu đã Complete/Approve, sau đó nhận ML mới và có thay đổi nội dung|Có mở lại review/reset approval không? Không nên âm thầm đổi nội dung nhưng vẫn thể hiện đã được phê duyệt cho kết quả cũ.|
|18|Dữ liệu cũ có aiGenerated=false hoặc thiếu cờ, không rõ đã sửa tay hay chỉ Complete|Dùng audit để xác định ownership, giữ an toàn và yêu cầu review, hay có quy tắc chuyển đổi dữ liệu khác? Không thể suy ra chắc chắn chỉ từ cờ hiện tại.|

## C. Nhận diện observation, lần xử lý và phạm vi

|#|Tình huống|BA cần xác nhận|
|---|---|---|
|19|Cùng observation nhưng AI đổi thứ tự hoặc chèn một ý ở đầu danh sách|Chỉnh sửa user phải đi theo observation, không theo số thứ tự. Khi không nhận diện chắc chắn được thì xử lý thế nào?|
|20|Thay bằng ML khác, observation mới hoàn toàn|Không được gắn sửa tay của ý cũ sang ý mới chỉ vì cùng vị trí. Giữ phần sửa tay cũ riêng, đưa đi review hay bỏ theo quyết định thay tài liệu?|
|21|Cả ML cũ và ML mới vẫn nằm trong danh sách tài liệu được gửi|Lần bổ sung là thay thế tài liệu cũ hay tổng hợp nhiều tài liệu? “Additional” không tự đồng nghĩa “replacement”.|
|22|Cùng file ML được upload vào hai monitoring/IA|Mỗi monitoring phải được quản lý độc lập. Có cần cảnh báo trùng file hay vẫn cho phép vì một tài liệu có thể hợp lệ cho nhiều IA?|
|23|Nhận lại kết quả trùng của cùng một lần xử lý|Kết quả và chỉnh sửa user không được nhân đôi hay bị reset chỉ vì retry.|
|24|Kết quả của lần cũ đến sau kết quả lần mới|Lần nào có quyền trở thành kết quả hiện hành? Không nên mặc định lần đến sau luôn đúng.|
|25|User đang chỉnh sửa đúng lúc kết quả AI mới được ghi|Ưu tiên bản sửa mới nhất của user, báo conflict hay khóa chỉnh sửa trong thời gian xử lý?|
|26|Lỗi giữa chừng khi lưu, ghi audit, xóa dòng dư hoặc cập nhật cache|Màn hình nên tiếp tục thể hiện bộ kết quả cũ hoàn chỉnh hay chuyển sang bộ mới khi hoàn tất; không được coi trạng thái trộn là thành công. Đây là tiêu chí nhất quán cho kỹ thuật, không nhất thiết thêm thao tác BA.|

## Historical decisions requested before implementation

1. Chốt “bổ sung” là thay thế toàn bộ hay kết hợp kết quả của các tài liệu được chọn.
2. Chốt đơn vị bảo vệ sửa tay: phần value/justification, field, observation hay cả review.
3. Chốt xử lý dòng dư đã được user sửa/xóa và trường hợp kết quả mới rỗng hợp lệ.
4. Chốt Complete/Approve có khóa dữ liệu hay phải mở review lại khi AI thay đổi.
5. Chốt cách xử lý khi không xác định chắc chắn cùng observation; không tự ghép theo vị trí.
6. Tách chính sách cho các lần xử lý tiếp theo khỏi việc cleanup dữ liệu incident đã được phê duyệt. Cleanup production cần quyết định và phê duyệt riêng.

## Approved direction

1. After successful ML reprocessing, replace all Section C content, including user edits, and require review again.
2. Add an APFS ML upload warning explaining replacement, loss of manual C changes and the need to review new results.
3. Replace the C snapshot safely, not an unprotected delete followed by inserts.
4. Treat valid empty results separately from missing/invalid responses; retain the old snapshot on processing/persistence failure.
5. The user states old results cannot arrive after a newer upload because re-upload is only enabled once the preceding result is available. Do not add new callback-ordering mechanisms.
6. Keep replacement scoped to the same project/monitoring and ML result; preserve other IA data, A/B manual content, original documents and audit history.

This authorizes the permanent behavior change, not ad hoc production cleanup. Existing frontend PR110653 now includes the ML warning/resubmission and deleted-document changes alongside the original subsection audit labels; backend PR110744 contains the full ML Section C replacement/review reopening. Both target `dev`; production cleanup requires separate authorization.

## Full replacement — concerns checked against source

- **Discarded edits are intentional under this proposal.** Re-upload should clearly warn that all previous C content/manual edits will be replaced; old audit history should remain available.
- **Do not delete on upload or processing start.** Only accept a successful, structurally valid result for the intended ML processing run. A valid empty observation list means empty C; missing/invalid result or processing failure must not clear existing data.
- **Do not expose delete-then-insert failure states.** Treat replacement as a consistent snapshot update, with audit/cache consistency, not an unprotected destructive sequence.
- **Scope precisely.** Replace only C records for the same project and monitoring ID. Do not clear the other IA, A/B checklist, original documents or historical audit.
- **Callback-ordering concern excluded by the user.** Existing processing remains sequential under the UI workflow; the user explicitly declines additional freshness/retry mechanisms for this fix. The original 30-second guard remains unchanged.
- **Review reopening approved.** `managementLetterReviewCompleted` considers any completed A/B or C row; therefore replacement also clears ML A/B approval/completion metadata while preserving manually edited checklist content and action plans. This reopens ML review without rewinding unrelated workflow stages.
- **Replace versus supplement must be explicit.** The reset trigger must be the intended ML replacement, not every additional APFS/evidence upload or every callback. Ensure the selected input documents correspond to the intended new ML result.
