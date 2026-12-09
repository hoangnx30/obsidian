---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# Cosmos DB — Partition và _etag giải thích bằng ví dụ

Ngày cập nhật: 2026-12-06. Phạm vi: Azure Cosmos DB for NoSQL. Ví dụ cửa hàng online do tác giả dựng để giải thích; không mô tả dữ liệu hay thiết kế M6. Code mang tính minh họa, chưa chạy với Cosmos thật.

Liên kết: [[02 Wiki/Personal/Database/Cosmos DB/index|Lộ trình học]] · [[02 Wiki/Personal/Database/Cosmos DB/00 Start Here/Cosmos DB Knowledge Map|Bản đồ kiến thức]]

## 1. Hai câu hỏi khác nhau

| Cơ chế | Câu hỏi nó trả lời | Ví dụ |
|---|---|---|
| Partition key | Dữ liệu thuộc nhóm nào để định tuyến và tổ chức xử lý? | Đơn O-101 thuộc khách C-01 |
| id | Document nào trong nhóm đó? | O-101 |
| _etag | Document còn đúng phiên bản mình đã đọc không? | Đọc E1 nhưng server đã thành E2 |

Ví dụ ví von: partition key giống ngăn hồ sơ, id giống mã hồ sơ, _etag giống tem phiên bản. Đây chỉ là hình dung: logical partition không tương đương một máy chủ riêng.

**Cách phối hợp:** biết địa chỉ document nhờ partition key + id; gửi kèm phiên bản đã đọc để server chỉ chấp nhận sửa khi dữ liệu chưa đổi.

## 2. Partition là gì và để làm gì?

Một container có thể chứa nhiều dữ liệu hơn một đơn vị lưu trữ có thể phục vụ. Partitioning giúp phân phối dung lượng và tải xử lý. Với partition key một cấp, các item cùng giá trị key tạo thành một logical partition; Cosmos ánh xạ chúng lên physical partition do dịch vụ quản lý. Một physical partition có thể chứa nhiều logical partition. [Nguồn: Partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)

### Ví dụ ban đầu: container orders

Cửa hàng có chức năng chính là xem lịch sử mua hàng của một khách. Ta thử chọn partition key path `/customerId`.

```json
[
  { "id": "O-101", "customerId": "C-01", "status": "Pending", "total": 500000 },
  { "id": "O-102", "customerId": "C-01", "status": "Paid", "total": 300000 },
  { "id": "O-103", "customerId": "C-02", "status": "Pending", "total": 800000 }
]
```

Sự phân nhóm có thể hình dung:

```text
Container orders, partition key path = /customerId
  Logical partition C-01: O-101, O-102
  Logical partition C-02: O-103

Physical partition P1: có thể chứa cả C-01 và C-02 khi dữ liệu còn nhỏ
```

- **Path:** `/customerId`, cấu hình của container.
- **Value:** `C-01`, lấy từ document cụ thể.
- **Logical partition:** nhóm có key bằng `C-01`.
- Thêm khách C-03 không yêu cầu ứng dụng tự tạo partition thủ công.

### Partition không tự mang lại những gì?

Trong ví dụ, C-01 và C-02 nằm ở các logical partition khác nhau nhưng có thể dùng chung physical resources. Vì vậy, không nên coi cách chia này là cam kết mỗi khách có CPU riêng. Phân nhóm dữ liệu cũng không thay thế authorization: API vẫn phải kiểm tra người gọi có quyền đọc khách đó không.

## 3. Địa chỉ document và point read

Trong một container, dùng đầy đủ partition key và id để xác định item. [Nguồn: Partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)

Ví dụ JavaScript, giả sử đã có biến `orders` trỏ đến container:

```js
const { resource: order } = await orders.item('O-101', 'C-01').read()
```

Đọc O-101 với C-02 là tìm một địa chỉ khác. Có thể nhận 404 dù O-101 tồn tại dưới C-01. Khi debug, hãy kiểm tra đủ account/database/container/id/key trước khi kết luận mất dữ liệu.

Ví dụ khác: hai cửa hàng có thể đều đánh số đơn `O-001`. Nếu key là `/shopId`, cặp `(S-01, O-001)` khác `(S-02, O-001)`. Nếu muốn mã đơn duy nhất toàn hệ thống, ứng dụng cần quy ước và cơ chế phù hợp; không mặc định id tự bảo đảm phạm vi đó.

## 4. Partition ảnh hưởng truy vấn thế nào?

Truy vấn lịch sử của C-01 có equality filter trên key nên có thể được định tuyến hẹp. Truy vấn tất cả đơn Pending không có key thường phải fan-out qua các physical partitions. Fan-out vẫn có thể dùng index; nó không đồng nghĩa luôn full scan mọi document. [Nguồn: Query a container](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-query-container)

```sql
-- Phù hợp key /customerId
SELECT c.id, c.status, c.total
FROM c
WHERE c.customerId = @customerId

-- Khác access pattern chính: tất cả khách hàng
SELECT c.id, c.customerId
FROM c
WHERE c.status = 'Pending'
```

Với cửa hàng giả định:

- Khách xem lịch sử mua hàng liên tục: `/customerId` có vẻ hợp lý.
- Nhân viên kho thường xem mọi đơn Pending: cần đánh giá query/index và có thể một read model riêng.
- Nếu hai màn hình đều rất lớn và thường xuyên, một key có thể không tối ưu cả hai.

Không chọn key chỉ vì field thường xuất hiện trên màn hình. Hãy liệt kê các request, tần suất, số item trả về và mục tiêu latency trước. Đây là cách thiết kế dựa trên access patterns. [Nguồn: Modeling example](https://learn.microsoft.com/en-us/azure/cosmos-db/model-partition-example)

## 5. Cách chọn partition key: ưu, nhược điểm và khi dùng

Bảng dưới là phân tích cho cửa hàng giả định, không phải kết quả benchmark.

| Key đề xuất | Ưu điểm | Nhược điểm | Khi nên cân nhắc |
|---|---|---|---|
| `/customerId` | Gom lịch sử của một khách | Khách rất lớn có thể chiếm nhiều tải/dung lượng | Đọc theo khách là đường chính |
| `/orderId` | Gom các document thuộc một đơn | Lịch sử của khách trải qua nhiều key | Mỗi đơn là aggregate độc lập |
| `/id` | Thuận tiện point read nếu biết id | Các document liên quan không mặc nhiên chung partition | Item độc lập, phần lớn truy cập theo id |
| `/status` | Gom theo trạng thái | Ít giá trị, tải lệch, trạng thái thay đổi | Thường là ứng viên yếu cho đơn hàng |
| `/createdDate` theo ngày | Gom dữ liệu theo ngày | Ngày hiện tại có thể nhận gần hết write | Chỉ dùng sau khi đo và xử lý tải tập trung |

Với orders, cần phân biệt `/orderId` và `/id`: nếu mỗi đơn chỉ là một item và `id = orderId`, hai cách có thể phân bố tương tự. Nếu đơn gồm header, line và event thành nhiều item, dùng cùng `orderId` có thể gom chúng; mỗi item vẫn có id riêng.

### Checklist chọn key

1. Có biết key khi cần point read không?
2. Có nhiều giá trị thực tế, hay chỉ vài giá trị?
3. Tải có phân bố đều hay một khách tạo phần lớn request?
4. Một giá trị có tăng mãi theo thời gian không?
5. Key có thay đổi theo nghiệp vụ không?
6. Các document phải transaction cùng nhau có chung full key không?
7. Những query quan trọng nào sẽ fan-out?

## 6. Hot partition và vì sao tăng RU chưa chắc hết chậm

Ví dụ giả định: container provisioned 20.000 RU/s được chia đều cho bốn physical partitions, mỗi partition khoảng 5.000 RU/s. Các request của khách VIP C-99 chủ yếu đi vào P1 và cần 8.000 RU/s; P2–P4 rất ít tải. P1 có thể bị throttling dù tổng request toàn container thấp hơn 20.000 RU/s.

Con số trên chỉ giải thích tình huống chia throughput đều; phải xem metrics và cấu hình thật trước khi áp dụng. Nó cho thấy cần đo độ lệch theo partition thay vì chỉ nhìn tổng RU.

Giới hạn thông thường cần phân biệt: full logical partition 20 GB; physical partition 50 GB và tối đa 10.000 RU/s. Một logical partition nằm trên một physical partition nên cũng chịu giới hạn throughput tương ứng. Throughput thực dùng còn phụ thuộc capacity được cấp. [Nguồn: Partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)

Trong ví dụ, có thể đánh giá:

- Giảm request lặp hoặc cache dữ liệu đọc phù hợp.
- Chia dữ liệu của khách lớn theo bucket.
- Tạo read model cho các truy vấn khác.
- Tăng capacity nếu bottleneck thực sự là capacity và còn khả năng mở rộng.

## 7. Synthetic key và hierarchical key

### Synthetic key: ứng dụng ghép thành một giá trị

Ví dụ field `customerMonth = "C-01|2026-12"`, dùng path `/customerMonth`.

Phân tích cho cửa hàng:

- Lịch sử một tháng có địa chỉ rõ ràng.
- Dữ liệu nhiều năm của một khách được chia nhỏ.
- Đọc cả năm phải truy vấn nhiều bucket.
- Nếu một khách tạo tải cực lớn trong tháng hiện tại, chia theo tháng vẫn có thể chưa đủ.
- Ghép nhiều thành phần cần quy ước escape/encoding rõ ràng; tránh hai bộ giá trị tạo cùng chuỗi.

Đây là đề xuất thiết kế minh họa, cần đo workload trước khi dùng.

### Hierarchical key: dịch vụ hiểu nhiều cấp

Ví dụ hierarchy `/customerId`, `/orderId`. Full key là `["C-01", "O-101"]`; prefix khách hàng có thể trải trên nhiều logical partitions. Truy vấn theo prefix được định tuyến tới tập con phù hợp. Cosmos hỗ trợ tối đa ba cấp; full key vẫn xác định ranh giới logical partition. [Nguồn: Hierarchical partition keys](https://learn.microsoft.com/en-us/azure/cosmos-db/hierarchical-partition-keys)

Khi cân nhắc:

- Khách lớn cần vượt phạm vi một logical partition.
- Thường đọc theo khách và đôi khi theo đơn.
- SDK, helper và đường CRUD đều xử lý đầy đủ các thành phần key.

Đánh đổi: code routing phức tạp hơn, transaction chỉ gom được item cùng full key, và level đầu ít giá trị có thể hạn chế phân bố write trong giai đoạn đầu. Hierarchy không tự chữa mọi hot key. [Nguồn: Hierarchical partition keys](https://learn.microsoft.com/en-us/azure/cosmos-db/hierarchical-partition-keys)

## 8. Partition và transaction

Transactional batch có tính nguyên tử trong cùng container và cùng full logical partition key: các operation thành công cùng nhau hoặc rollback. [Nguồn: Transactional batch](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)

Ví dụ thiết kế container `orderData`, key `/orderId`:

```json
[
  { "id": "header", "orderId": "O-101", "status": "Pending" },
  { "id": "event-payment-01", "orderId": "O-101", "type": "PaymentRecorded" }
]
```

Có thể thiết kế một batch vừa cập nhật header vừa tạo event. Hai document cùng `orderId` nhưng nằm ở hai container khác nhau không thuộc batch này. Việc gọi cổng thanh toán cũng không trở thành một phần Cosmos transaction.

Nếu muốn ghi đơn và trừ tồn kho sản phẩm nằm ở container/partition khác, cần quy trình riêng: reservation, idempotency, outbox hoặc bù trừ phù hợp. Không nên chọn key chỉ để ép mọi dữ liệu của cửa hàng vào một partition cho tiện transaction.

## 9. _etag là gì?

`_etag` là token phiên bản do server tạo và thay đổi khi item được cập nhật. Client có thể gửi phiên bản đã đọc qua điều kiện If-Match; phiên bản không còn khớp dẫn tới HTTP 412. [Nguồn: Optimistic concurrency](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/database-transactions-optimistic-concurrency)

```json
{
  "id": "O-101",
  "customerId": "C-01",
  "status": "Pending",
  "shippingAddress": "12 Nguyen Hue",
  "_etag": "E1"
}
```

`E1`, `E2` trong ghi chú là ký hiệu dễ đọc; token thật là chuỗi opaque. Hãy giữ nguyên giá trị nhận được, gồm ký tự quote nếu có. Không parse thành số, không so sánh lớn/nhỏ, không coi nó là timestamp hay lịch sử thay đổi.

**Điểm thực hành:** có `_etag` trong document chưa đủ. Operation cần gửi điều kiện phiên bản; server không tự suy ra bạn đang sửa dựa trên lần đọc cũ nào.

## 10. Ví dụ lost update: hai nhân viên sửa cùng đơn

Ban đầu đơn Pending, địa chỉ cũ, phiên bản E1.

| Thời điểm | Nhân viên A | Nhân viên B | Server |
|---|---|---|---|
| 1 | Đọc E1 | Đọc E1 | Pending, địa chỉ cũ |
| 2 | Sửa địa chỉ | Đang thao tác | Chưa đổi |
| 3 | Replace không điều kiện | | Địa chỉ mới, E2 |
| 4 | | Đổi status thành Packed trên bản E1 | |
| 5 | | Replace toàn bộ bản cũ | Packed, địa chỉ cũ, E3 |

Status thay đổi đúng nhưng địa chỉ mới bị mất. Từng write riêng lẻ đều thành công; lỗi nằm ở giả định bản đọc của B còn mới.

### Có If-Match

A ghi với E1 thành công. B ghi với E1 khi server đang E2 bị từ chối 412. B cần đọc lại, kiểm tra đơn còn được phép đóng gói không, rồi áp dụng đúng thay đổi status lên dữ liệu mới.

Ưu điểm của hành vi từ chối là phát hiện xung đột trước khi âm thầm mất dữ liệu. Nó không tự quyết định bản sửa nào đúng về nghiệp vụ.

## 11. Ví dụ JavaScript: replace có điều kiện

Giả sử `orders` là container key `/customerId`. Ví dụ chỉ cho phép đóng gói đơn đã Paid.

```js
async function packOrder(orders, orderId, customerId) {
  const ref = orders.item(orderId, customerId)
  const { resource: current } = await ref.read()

  if (!current) throw new Error('Không tìm thấy đơn hàng')
  if (current.status !== 'Paid') {
    throw new Error('Chỉ được đóng gói đơn đã thanh toán')
  }

  // Chỉ tạo payload từ các field nghiệp vụ cho ví dụ đơn giản này.
  const next = {
    id: current.id,
    customerId: current.customerId,
    status: 'Packed',
    shippingAddress: current.shippingAddress,
    total: current.total,
  }

  try {
    const { resource } = await ref.replace(next, {
      accessCondition: { type: 'IfMatch', condition: current._etag },
    })
    return resource
  } catch (error) {
    if (Number(error.code ?? error.statusCode) === 412) {
      throw new Error('Đơn đã thay đổi. Hãy tải lại và kiểm tra trước khi đóng gói.')
    }
    throw error
  }
}
```

Đây là ví dụ với schema tối giản đã xác định. Với document thực có nhiều field, replace sẽ loại bỏ field không có trong payload; phải quản lý đầy đủ schema hoặc chọn PATCH phù hợp. Tên options trên theo JavaScript SDK; SDK khác có thể dùng tên khác. [Nguồn: Item API](https://learn.microsoft.com/en-us/javascript/api/@azure/cosmos/item?view=azure-node-latest)

## 12. PATCH có thay thế _etag được không?

PATCH chỉ gửi phần muốn đổi và hỗ trợ điều kiện cập nhật. [Nguồn: Partial document update](https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update)

Phân tích ba tình huống tự dựng:

| Tình huống | PATCH đơn thuần | Cần thêm gì? |
|---|---|---|
| A sửa địa chỉ, B sửa ghi chú độc lập | Giảm nguy cơ replace đè field của nhau | Xác nhận hai field thực sự độc lập |
| A và B cùng sửa địa chỉ | Một bản có thể ghi đè bản kia | ETag hoặc chính sách giải quyết xung đột |
| B đóng gói vì trước đó thấy Paid; A vừa chuyển sang Cancelled | Chỉ PATCH status vẫn có thể sai nghiệp vụ | Điều kiện trạng thái hoặc kiểm tra phiên bản |

ETag kiểm tra cả document. Nếu một background job đổi field không liên quan, ETag cũng thay đổi và người dùng có thể bị conflict. Với nghiệp vụ chỉ phụ thuộc một số điều kiện, có thể cân nhắc conditional PATCH kiểm tra đúng trạng thái liên quan. Việc bỏ kiểm tra toàn document chỉ hợp lý khi đã hiểu và chấp nhận các thay đổi khác.

## 13. Ví dụ tồn kho: _etag phát hiện tranh chấp, business rule ngăn bán âm

Container `inventory`, key `/productId`:

```json
{ "id": "stock", "productId": "P-01", "available": 1, "_etag": "E1" }
```

Hai khách cùng mua sản phẩm cuối:

1. A và B đều đọc available = 1, E1.
2. A kiểm tra còn hàng, ghi available = 0 với E1: thành công.
3. B cũng ghi available = 0 với E1: bị 412.
4. B đọc lại thấy 0: trả hết hàng, không tạo xác nhận mua thành công.

Nếu chỉ retry B bằng ETag mới mà không kiểm tra tồn kho, code vẫn có thể sai. Điều kiện `available >= quantity` mới là business rule; ETag bảo vệ khoảng thời gian từ lúc đọc đến lúc ghi.

Một lựa chọn khác là atomic PATCH decrement có điều kiện tồn kho đủ. Tuy nhiên, decrement nguyên tử không tự bảo đảm retry cùng yêu cầu mua chỉ trừ một lần. Muốn xử lý timeout/gửi lại, cần thêm idempotency key hoặc reservation có identity ổn định.

## 14. Ưu, nhược điểm và khi nào nên dùng _etag

| Khía cạnh | Lợi ích | Đánh đổi |
|---|---|---|
| Độ đúng | Phát hiện sửa/xóa dựa trên bản stale | Client phải xử lý conflict |
| Trải nghiệm | Tránh âm thầm mất bản sửa | Có thể cần tải lại hoặc cho người dùng merge |
| Kiến trúc | Không cần giữ khóa trong lúc người dùng mở form | Cạnh tranh cao dẫn tới nhiều lần thất bại/đọc lại |
| Phạm vi | Bảo vệ đúng item được ghi | Không tự bảo vệ item khác hoặc side effect |

Nên cân nhắc ETag khi:

- Nhiều người có thể sửa cùng document.
- Update được tính từ dữ liệu vừa đọc.
- Chuyển trạng thái phụ thuộc trạng thái/field hiện tại.
- Delete chỉ được phép nếu item chưa thay đổi từ lúc duyệt.
- Tác động của lost update đáng kể hơn chi phí xử lý conflict.

Có thể không cần vòng read + ETag riêng khi:

- Tạo item mới với identity duy nhất và xử lý trùng bằng create.
- Append event mới độc lập, không sửa event cũ.
- Operation nguyên tử có điều kiện nghiệp vụ đủ chặt.
- Ghi đè bản cache/projection mà last-write-wins là hành vi đã chủ động chấp nhận.

Cosmos vẫn tạo `_etag`; lựa chọn ở đây là có dùng nó làm precondition hay không.

## 15. Xử lý 412 và retry an toàn

Quy trình đề xuất cho ví dụ cửa hàng:

```text
Đọc → kiểm tra nghiệp vụ → ghi có điều kiện
                           ├─ thành công → trả kết quả
                           └─ 412 → đọc lại → đánh giá lại ý định
                                              ├─ còn hợp lệ → thử lại có giới hạn
                                              └─ không hợp lệ → báo kết quả mới
```

- **Thao tác của người dùng:** cho biết dữ liệu đã đổi, giữ bản nháp khi phù hợp, yêu cầu kiểm tra lại.
- **Job nền:** có thể đọc/tính lại và retry có giới hạn nếu nghiệp vụ cho phép.
- **Hết hàng hoặc đơn bị hủy:** dừng, không retry để ép thành công.
- **Timeout sau write:** xác minh kết quả bằng identity/idempotency record; không mặc định write chưa xảy ra.

Chỉ gửi mail/xuất hóa đơn sau một write chưa đủ làm luồng retry-safe. Có thể thiết kế outbox event cùng transaction với thay đổi đơn rồi consumer xử lý có deduplication. Đây là đề xuất kiến trúc, không phải khả năng ETag tự cung cấp.

## 16. Phân biệt các bảo đảm dễ nhầm

| Cơ chế | Giải quyết | Không tự giải quyết |
|---|---|---|
| Partition key | Phân nhóm, routing, ranh giới transaction | Quyền truy cập, lost update |
| Consistency | Bảo đảm dữ liệu đọc được | Toàn bộ chuỗi read-modify-write |
| ETag/If-Match | Kiểm tra phiên bản trước ghi | Merge nghiệp vụ, transaction nhiều item |
| Transactional batch | Atomicity của nhiều operation cùng scope | Cổng thanh toán/email bên ngoài |
| Idempotency | Lặp lại cùng ý định không tạo tác động thừa | Tất cả tranh chấp giữa các ý định khác nhau |

Strong consistency vẫn có thể gặp: A đọc → B ghi → A ghi dựa trên bản đã cũ. Với multi-region writes, ETag được kiểm tra theo phiên bản ở vùng nhận write; phải xét thêm conflict resolution, không suy ra một khóa toàn cầu từ ETag. [Nguồn: Optimistic concurrency](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/database-transactions-optimistic-concurrency)

## 17. Quyết định nhanh

- **Cần biết một document ở đâu:** thiết kế id + partition key.
- **Đọc nhiều document theo cùng một đối tượng:** đánh giá key theo đối tượng đó.
- **Một giá trị key quá lớn/nóng:** cân nhắc bucket/hierarchy và tác động tới query/transaction.
- **Sửa dựa trên bản đã đọc:** cân nhắc ETag.
- **Chỉ sửa vài field:** cân nhắc PATCH, vẫn xét precondition.
- **Nhiều document phải cùng thành công:** kiểm tra cùng container/full key để dùng batch.
- **Gọi lại có thể trừ tiền/trừ kho hai lần:** thiết kế idempotency.

## 18. Câu hỏi tự kiểm tra

1. Đơn O-101 có trong C-01, đọc bằng C-02 nhận 404: đã chứng minh đơn bị xóa chưa? **Chưa, đang đọc địa chỉ khác.**
2. Có 100.000 khách thì chắc chắn hết hot partition? **Không, một khách vẫn có thể chiếm phần lớn tải.**
3. PATCH status có chắc an toàn sau khi người khác hủy đơn? **Không, cần kiểm tra điều kiện nghiệp vụ.**
4. 412 có nên retry nguyên payload với ETag mới? **Không mặc định; phải đọc và đánh giá lại.**
5. Hai document cùng customerId nhưng khác container có nằm trong một transactional batch? **Không.**
6. Atomic decrement có ngăn một request retry trừ hai lần? **Không tự động; cần idempotency.**

## Nguồn và phạm vi xác minh

Đã đối chiếu Microsoft Learn ngày 2026-12-06. Các sơ đồ chữ, ví dụ đơn hàng, tồn kho và bảng quyết định là giải thích tự dựng. Không chạy thao tác database, không thay đổi application code, không có PR mới.

- [Partitioning](https://learn.microsoft.com/en-us/azure/cosmos-db/partitioning)
- [Hierarchical keys](https://learn.microsoft.com/en-us/azure/cosmos-db/hierarchical-partition-keys)
- [Modeling by access patterns](https://learn.microsoft.com/en-us/azure/cosmos-db/model-partition-example)
- [Query routing](https://learn.microsoft.com/en-us/azure/cosmos-db/how-to-query-container)
- [Optimistic concurrency](https://learn.microsoft.com/en-us/azure/cosmos-db/nosql/database-transactions-optimistic-concurrency)
- [Transactional batch](https://learn.microsoft.com/en-us/rest/api/cosmos-db/transactional-batch)
- [Partial document update](https://learn.microsoft.com/en-us/azure/cosmos-db/partial-document-update)
- [JavaScript Item API](https://learn.microsoft.com/en-us/javascript/api/@azure/cosmos/item?view=azure-node-latest)
