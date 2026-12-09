---
type: project
status: draft
created: 2026-12-03
updated: 2026-12-03
project_status: specification
tags:
  - knowledge-base/project
  - mcp
  - knowledge-management
---

# Đặc tả MVP Knowledge Base qua MCP

Ứng dụng quản lý một knowledge base tập trung gồm Markdown và metadata, để agents trên nhiều máy cùng tìm, đọc và cập nhật qua MCP. Người dùng cá nhân quản lý các vùng personal và project. Agent chịu trách nhiệm tổng hợp kiến thức và tuân thủ guide; app quản lý lưu trữ, metadata, graph và kiểm tra phiên bản khi ghi.

## 1. Mục tiêu và phạm vi đã thống nhất

### Trong MVP

- Một server giữ nguồn dữ liệu chung; các máy khách không cần đồng bộ thư mục Markdown.
- Tạo knowledge space loại `personal` hoặc `project`, với tags, pages và guide riêng.
- Khởi tạo cấu trúc nguồn, wiki, guide, index và log theo tinh thần LLM Wiki.
- Trả danh mục tags của space cho agent lựa chọn; truy vấn graph để lấy pages liên quan.
- Có tìm kiếm nội dung khi tags không đủ hoặc agent chưa biết chọn tags nào.
- Đọc page và nguồn; tạo nguồn Markdown; tạo và cập nhật wiki pages qua MCP.
- Quản lý quan hệ tag–tag, page–tag và links giữa pages.
- Giữ nội dung Markdown, metadata, search index và graph đồng bộ qua app.
- Ghi có kiểm tra phiên bản; conflict trả page mới nhất để agent tự merge.
- Agent cung cấp nội dung log; app lưu log theo thứ tự và gắn thông tin thao tác.

### Ngoài MVP

- Xác thực, phân quyền nhiều người, backup và lịch sử phục hồi toàn bộ page.
- Chế độ offline, đồng bộ bản sao giữa các máy, nhiều server cùng ghi.
- Lock dài hạn, lease, heartbeat hay theo dõi tiến trình agent.
- Giao dịch cập nhật nhiều pages và chống lặp thao tác sau timeout.
- Embeddings, vector database, LLM nội bộ, tự động merge bằng app.
- Xóa/gộp tags, xóa/chuyển space của pages, liên kết xuyên space.
- Import toàn bộ vault hiện tại, file watcher và hỗ trợ sửa trực tiếp trên server.
- PDF, ảnh và các nguồn nhị phân; giao diện graph tương tác phức tạp.

MVP là ứng dụng Go self-host, phục vụ nhiều máy khi server đang chạy và có đường kết nối tới server. Một executable Go phục vụ dashboard web, API và MCP trên cùng một cổng. Người dùng chỉ cần chạy executable và mở trình duyệt; không cần chạy frontend server hoặc Node.js riêng.

## 2. Các quyết định kỹ thuật

### Tech stack đã chốt

| Phần | Lựa chọn | Vai trò |
|---|---|---|
| Backend | Go | Một ứng dụng server phục vụ toàn bộ nghiệp vụ. |
| MCP | SDK Go chính thức của Model Context Protocol | Cung cấp tools cho agents qua Streamable HTTP. |
| Database | SQLite | Lưu spaces, catalog tags, metadata truy vấn và quan hệ. |
| Tìm kiếm | SQLite FTS5 | Full-text search trên title, summary và body. |
| Nội dung | Markdown trên filesystem của server | Lưu page body và frontmatter. |
| Dashboard | React + TypeScript, build bằng Vite | Quản lý spaces, tags, tìm và đọc pages, xem log. |
| Đóng gói | Go embed | Nhúng frontend đã build vào executable Go. |
| Cổng | Một HTTP listener | Dashboard, API và MCP dùng chung host/port, khác routes. |

Backend dùng Go thay cho các phương án Node.js/TypeScript hoặc Rust đã cân nhắc. TypeScript chỉ dùng cho frontend. Không dùng Drizzle ORM trong backend Go; database được truy cập bằng thư viện Go và SQL migrations.

### Quy tắc nghiệp vụ và đồng bộ

Các quy tắc sau tiếp tục định nghĩa hợp đồng MVP:

1. App là nơi ghi chính. Agents dùng MCP; không sửa files bên dưới app trực tiếp khi server đang chạy.
2. Mỗi tool làm việc trong space phải nhận `space_id` tường minh. Không có biến “space hiện tại” dùng chung giữa các clients.
3. SQLite lưu chính spaces, catalog tags, aliases và quan hệ tag–tag. Markdown lưu chính nội dung và metadata từng page; SQLite giữ metadata tương ứng để truy vấn. Full-text index, page–tag, page links và cạnh citations được xây từ pages; graph tổng hợp chúng với quan hệ tag–tag trong database.
4. Version là chuỗi opaque do server phát sinh, thay đổi sau mỗi lần ghi thành công, kể cả chỉ sửa metadata. Client chỉ so sánh bằng nhau, không suy diễn thứ tự.
5. Tags được mở rộng tối đa một bước trong MVP. Graph và bộ lọc đều giới hạn trong một space.
6. Không tự gọi LLM trong app. Agent bên ngoài chọn tags, tổng hợp, merge và viết nội dung log.

## 3. Kiến trúc và trách nhiệm

```text
Agents nhiều máy ── /mcp ──────┐
                              ├── Một Go server, một cổng
Trình duyệt ── / và /api/* ───┘       └── Lớp nghiệp vụ dùng chung
                                         ├── SQLite: spaces, tags, metadata, graph, FTS5
                                         └── Filesystem: Markdown, guide, index, log
```

| Thành phần | Trách nhiệm |
|---|---|
| Người dùng | Tạo project, cung cấp nguồn, định hướng và sửa guide khi cần. |
| Agent | Đọc guide; tìm page trước khi tạo; chọn tags; đọc nguồn; tổng hợp; cập nhật pages liên quan; xử lý conflict; ghi nhận mâu thuẫn; cung cấp log. |
| App | Quản lý IDs, space, files và metadata; xác thực cấu trúc đầu vào; kiểm tra version; tìm kiếm và graph; ghi log; trả kết quả rõ ràng. |

App không bảo đảm agent đã cập nhật 100% kiến thức liên quan, kiểm chứng mọi kết luận hay tuân thủ đầy đủ guide. App chỉ kiểm tra các điều kiện cấu trúc có thể xác định bằng code.

### Routes và triển khai một cổng

Ví dụ khi server chạy ở cổng 8080:

- `http://server:8080/`: dashboard và frontend assets đã nhúng.
- `http://server:8080/api/*`: API phục vụ dashboard.
- `http://server:8080/mcp`: endpoint Streamable HTTP cho agents.

MCP handlers và HTTP API gọi cùng một lớp nghiệp vụ; không viết hai luồng lưu trữ riêng. Các nhóm routes được tách ngay từ đầu để sau này có thể chuyển sang hai listeners với bind address/port riêng, không phải đổi logic dữ liệu. MVP vẫn chỉ chạy một listener; chưa triển khai chế độ hai cổng.

Frontend dev server có thể chạy riêng trong lúc phát triển. Bản build để self-host luôn được phục vụ trực tiếp từ Go và không phụ thuộc vào Vite hoặc Node.js khi chạy.

## 4. Cấu trúc lưu trữ

Ví dụ bố cục dữ liệu do app khởi tạo; đây là cấu trúc sản phẩm tương lai, không phải yêu cầu đổi cấu trúc vault đang chứa đặc tả này.

```text
data/
  knowledge.db                 # SQLite: spaces, tags, metadata, quan hệ, FTS5
  spaces/
    <space_id>/
      system/
        guide.md               # Page loại guide, có ID và version
        index.md               # App sinh từ metadata pages
        log.md                 # Append-only, app ghi theo yêu cầu agent
      sources/
        <source_id>.md         # Nguồn được lưu bất biến sau khi tạo
      wiki/
        <page_id>.md            # Wiki page có frontmatter
```

Tên file dùng ID ổn định, tên hiển thị nằm trong metadata. Đổi title không đổi ID và không làm hỏng liên kết theo ID. Agent không truyền đường dẫn file tùy ý; app quyết định vị trí theo space, loại và ID.

App quản lý metadata tập trung trong SQLite. Sau lần ghi page thành công, frontmatter và bản metadata trong database phải phản ánh cùng một version.

| Dữ liệu | Nơi lưu chính | Khả năng xây lại |
|---|---|---|
| Space, cấu hình và ID guide | SQLite | Không suy ra đầy đủ từ các Markdown pages. |
| Catalog tags, mô tả, aliases, quan hệ tag–tag | SQLite | Không suy ra đầy đủ từ tags gắn trên pages. |
| Body và metadata page, gồm tags/source_ids/version | Markdown | App đọc lại để phục hồi bản metadata truy vấn trong SQLite. |
| Full-text index, page–tag, page links, citations | SQLite, dẫn xuất từ pages | Xây lại từ Markdown trong các spaces đã đăng ký. |
| Guide | Markdown page loại guide | Được đọc/index như page có version. |

Không lưu thêm `catalog.json` hoặc `tags.json`. Dữ liệu đầy đủ của ứng dụng gồm cả database SQLite và thư mục Markdown; chỉ giữ Markdown không đủ để tái tạo toàn bộ catalog. Rebuild dữ liệu dẫn xuất không đồng nghĩa tái tạo database rỗng hoặc khôi phục toàn bộ ứng dụng.

Graph là các bảng quan hệ trong SQLite, không dùng graph database riêng. Full-text search dùng FTS5 trên cùng database. SQLite nằm trên ổ đĩa của máy chạy server; clients chỉ kết nối qua HTTP/MCP, không cùng mở database từ thư mục mạng.

`index.md` là danh mục đọc cho người và agent, không phải cơ sở dữ liệu đầu vào thứ hai. `log.md` không phải bản sao nội dung pages và không cung cấp khả năng rollback.

## 5. Cấu trúc dữ liệu

Tên trường API dùng `snake_case`; ngày giờ do server cấp theo ISO 8601 UTC. IDs là chuỗi opaque do server tạo, không đổi sau khi tạo. Các ID ngắn trong ví dụ chỉ để dễ đọc.

### 5.1 Space

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `id` | string | ID ổn định. |
| `kind` | `personal` hoặc `project` | Loại vùng kiến thức. |
| `name` | string | Tên hiển thị, không rỗng. |
| `description` | string | Mô tả phạm vi, mặc định rỗng. |
| `guide_page_id` | string | ID page guide được tạo khi khởi tạo. |
| `version` | string | Version metadata của space. |
| `created_at`, `updated_at` | string | Thời gian do server cấp. |

MVP cho phép một personal space và nhiều project spaces. Mỗi project có tên duy nhất trong catalog, so sánh sau khi trim và chuẩn hóa hoa/thường. Không có tìm kiếm ngầm sang personal hoặc project khác.

### 5.2 Tag

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `id`, `space_id` | string | Danh tính và space sở hữu. |
| `name` | string | Tên chính, ví dụ `agent-memory`. |
| `description` | string | Giải thích để agent lựa chọn đúng. |
| `aliases` | string[] | Các tên tương đương, mặc định `[]`. |
| `related_tag_ids` | string[] | Những tags liên quan do agent/người dùng khai báo. |
| `version` | string | Kiểm tra conflict khi sửa tag. |
| `created_at`, `updated_at` | string | Thời gian server. |

Tên và aliases không được trùng tên/alias của tag khác trong cùng space sau khi trim, chuẩn hóa Unicode NFC và so sánh không phân biệt hoa/thường. Không tự bỏ dấu hoặc dịch tên. Hai space được phép có tag cùng tên.

Quan hệ được lưu theo tag khai báo; khi khám phá hoặc tìm kiếm, `related` được duyệt cả hai chiều. Xóa một quan hệ chỉ có hiệu lực hoàn toàn nếu không còn khai báo từ chiều ngược lại. Không cho tự liên kết hoặc liên kết sang space khác. MVP không suy luận quan hệ tag–tag từ việc cùng xuất hiện trên page.

### 5.3 Page

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `id`, `space_id` | string | ID ổn định và space sở hữu. |
| `kind` | enum | `note`, `concept`, `entity`, `decision`, `synthesis`, `source`, `guide`. |
| `title` | string | Tên hiển thị. |
| `summary` | string | Mô tả ngắn để trả trong kết quả tìm kiếm. |
| `status` | enum | `draft`, `active`, `needs_review`, `superseded`. |
| `tags` | string[] | IDs tags của cùng space, mặc định `[]`. |
| `source_ids` | string[] | IDs pages loại `source` được dùng làm bằng chứng. |
| `source_url` | string hoặc null | URL gốc, chỉ dùng cho page nguồn. |
| `body` | string | Markdown không bao gồm frontmatter. |
| `version` | string | Version chung của nội dung và metadata. |
| `created_at`, `updated_at` | string | Thời gian server. |

`id`, `space_id`, `kind`, version và timestamps do app quản lý. MVP không đổi `kind` sau khi tạo. `title`, `summary`, `status`, `tags`, `source_ids` và `body` được cập nhật với pages có thể sửa.

Source là page đặc biệt: tạo một lần, sau đó không sửa qua `update_page`, kể cả metadata. Nguồn thay đổi được lưu thành source mới; agent cập nhật wiki và ghi giải thích. `body` nguồn giữ nguyên nội dung Markdown client gửi; app bổ sung frontmatter của hệ thống. MVP không tải URL hay crawl web: agent cung cấp nội dung đã thu thập cùng URL nếu có.

Guide có cùng cơ chế version như page, nhưng không tham gia tìm kiếm kiến thức mặc định. Index và log là tài liệu do app quản lý, không được sửa bằng `update_page`.

Ví dụ file wiki page:

```yaml
---
id: pg_storage
space_id: sp_kb
kind: decision
title: Lựa chọn lưu trữ cho MVP
summary: Quyết định lưu Markdown và metadata tập trung trên server.
status: active
tags:
  - tag_storage
source_ids:
  - src_discussion
source_url: null
version: rev_a7
created_at: 2026-12-03T02:00:00Z
updated_at: 2026-12-03T02:30:00Z
---
```

Phần sau frontmatter là Markdown, có thể dẫn tới page khác bằng `[[pg_sqlite|SQLite]]`. ID trong wikilink là đích liên kết, nhãn là để đọc. Metadata API được gửi riêng với body để tránh hai giá trị frontmatter khác nhau trong cùng request.

### 5.4 Liên kết và graph

| Cạnh | Nguồn | Hướng |
|---|---|---|
| Page → Tag | Mảng `tags` trong metadata page | Truy vấn được cả hai chiều. |
| Tag ↔ Tag | `related_tag_ids` của catalog | Duyệt hai chiều, cạnh trùng được gộp khi trả. |
| Page → Page | Wikilinks được parse từ Markdown body | Có outgoing links và backlinks. |
| Page → Source | Mảng `source_ids` | Dùng cho evidence và tra page chịu ảnh hưởng. |

Node gồm pages và tags; source/guide là các loại page. App không tự tạo một quan hệ ngữ nghĩa mạnh như “ủng hộ” hoặc “phản bác” chỉ từ một wikilink.

Wikilink chưa có đích được giữ trong body và trả dưới `unresolved_links`. Không tạo node giả hoặc tự tạo page. Metadata tham chiếu tag/source không tồn tại hoặc khác space là lỗi validation và không được ghi.

### 5.5 LogEntry

| Trường | Kiểu | Ý nghĩa |
|---|---|---|
| `id`, `space_id` | string | ID bản ghi và space. |
| `occurred_at` | string | Server cấp. |
| `action` | enum | `ingest`, `query`, `update`, `lint`, `structure`. |
| `summary` | string | Agent viết, mô tả đã làm hoặc phát hiện. |
| `actor_label` | string | Nhãn client/agent tự khai báo, chỉ dùng truy vết. |
| `page_ids`, `tag_ids` | string[] | Đối tượng liên quan. |
| `result_versions` | object | ID → version cho những bản ghi app vừa cập nhật. |

Nhãn actor không phải danh tính đã xác thực. Agent chịu trách nhiệm về ý nghĩa summary. App tự thêm thời gian, IDs và versions thực tế của thao tác ghi; summary phải mô tả thao tác vừa thực hiện, không tuyên bố các bước khác đã hoàn tất.

## 6. Hợp đồng MCP ở mức nghiệp vụ

Đây là đặc tả payload của các tools do ứng dụng cung cấp, không thay thế giao thức MCP. Transport và SDK sẽ chọn khi triển khai theo tài liệu chính thức tương ứng.

### 6.1 Quy ước chung

- Mọi tool trừ `list_spaces` và `create_space` đều nhận `space_id`.
- Đọc/ghi object luôn kiểm tra object thuộc space đã truyền.
- Mọi thao tác ghi nhận `actor_label` và `log_summary` không rỗng. `append_log` nhận `summary` thay cho `log_summary`.
- `expected_version` bắt buộc khi sửa object đã tồn tại; không có chế độ force overwrite. App serialize các thao tác ghi trong một space bằng vùng ghi ngắn, bao gồm việc cập nhật catalog, index và log dùng chung.
- Các mảng metadata được thay thế toàn bộ khi được truyền. Bỏ trường nghĩa là giữ nguyên; `[]` nghĩa là xóa các giá trị trong mảng. `null` chỉ hợp lệ với trường nullable.
- Body gửi lên là toàn bộ body mới, không phải patch theo dòng.
- Kết quả đọc toàn bộ page không bị cắt âm thầm. Nếu vượt giới hạn cấu hình, trả `RESULT_TOO_LARGE`; chưa hỗ trợ ghi từ một bản đọc bị cắt.
- Mọi kết quả có `ok`; lỗi có `code`, `message`, `details` và `write_state` (`not_applied` hoặc `unknown`). Client rẽ nhánh bằng code, không parse message.
- `write_state: unknown` nghĩa là không được tự gửi lại lệnh ghi; cần đọc trạng thái mới nhất và log trước.

### 6.2 Danh sách tools

Các kiểu trong bảng là payload nghiệp vụ. `Page` là toàn bộ body và metadata; `PageSummary` gồm ID, space, kind, title, summary, status, tags, version và updated_at, không có body.

| Tool | Input ngoài các trường ghi chung | Output thành công |
|---|---|---|
| `list_spaces` | Không có. | `{ spaces: Space[] }` |
| `create_space` | `kind`, `name`, `description?`, `guide_body?` | `{ space: Space, guide: Page, log_entry_id }` |
| `get_space` | `space_id` | `{ space: Space, index_markdown: string, index_status }` |
| `list_tags` | `space_id` | `{ tags: Tag[] }`, toàn bộ catalog trong space. |
| `create_tag` | `space_id`, `name`, `description?`, `aliases?`, `related_tag_ids?` | `{ tag: Tag, log_entry_id }` |
| `update_tag` | `space_id`, `tag_id`, `expected_version`, ít nhất một trường mutable của Tag | `{ tag: Tag, log_entry_id }` |
| `search_pages` | Theo mục 7. | `{ items: SearchHit[], total, next_offset, applied_filters }` |
| `get_page` | `space_id`, `page_id` | `{ page: Page, outgoing_page_ids, backlink_page_ids, citing_page_ids, unresolved_links }` |
| `get_graph` | `space_id`, `seed_page_ids?`, `seed_tag_ids?`, `depth?`, `max_nodes?` | `{ nodes, edges, truncated }` |
| `create_page` | `space_id`, `kind`, `title`, `summary?`, `status?`, `tags?`, `source_ids?`, `source_url?`, `body` | `{ page: Page, warnings, log_entry_id }` |
| `update_page` | `space_id`, `page_id`, `expected_version`, `changes` | `{ page: Page, warnings, log_entry_id }` |
| `append_log` | `space_id`, `action`, `summary`, `actor_label`, `page_ids?`, `tag_ids?` | `{ entry: LogEntry }` |
| `read_log` | `space_id`, `offset?`, `limit?` | `{ entries: LogEntry[], total, next_offset }` |

Mọi output thành công ở bảng đều nằm dưới `{ "ok": true, "data": ... }`.

`create_page` cho phép các kind trừ `guide`; app tạo guide khi tạo space. `source_url` chỉ được truyền cho kind `source`. `changes` của `update_page` chỉ nhận các trường mutable ở mục 5.3; không được rỗng. App từ chối sửa source bằng `IMMUTABLE_SOURCE`.

Các trường tùy chọn mặc định: description/summary là `""`; aliases và các mảng là `[]`; status là `active`; source_url là null. Guide mặc định dùng mẫu quy trình LLM Wiki và có thể được thay bằng guide_body khi tạo space.

MVP trả toàn bộ spaces/tags trong một lần. Nếu vượt giới hạn payload cấu hình, trả lỗi rõ ràng thay vì âm thầm cắt; tối ưu discovery khi kho lớn nằm ngoài MVP.

`read_log`: mới nhất trước, `offset=0`, `limit=20`, tối đa 100. `search_pages`: cùng mặc định phân trang. `next_offset=null` khi hết; phân trang không giữ snapshot giữa nhiều requests.

`get_graph`: depth mặc định 1, chỉ nhận 0–2; max_nodes mặc định 100, tối đa 500. Không có seeds nghĩa là bắt đầu từ toàn space, vẫn áp dụng max_nodes. Node `{ id, node_type: page|tag, label, page_kind? }`; edge `{ source_id, target_id, kind: tagged_with|related|links_to|cites }`. Kết quả bị giới hạn phải báo `truncated=true`.

### 6.3 Các mã lỗi

| Code | Khi nào | Cách xử lý |
|---|---|---|
| `SPACE_NOT_FOUND`, `PAGE_NOT_FOUND`, `TAG_NOT_FOUND` | ID không có trong space yêu cầu. | Kiểm tra space và tìm lại ID. |
| `VALIDATION_ERROR` | Sai kiểu, trường cấm, tham chiếu không hợp lệ. | Sửa request; `details.fields` chỉ rõ lỗi. |
| `ALREADY_EXISTS` | Personal đã tồn tại, trùng tên project hoặc tên/alias tag. | Đọc object hiện có và tái sử dụng. |
| `VERSION_CONFLICT` | Version không còn khớp. | Đọc current trong lỗi, merge, gửi lại với version mới. |
| `IMMUTABLE_SOURCE` | Sửa source đã tạo. | Tạo source mới và cập nhật wiki. |
| `RESULT_TOO_LARGE` | Không trả được toàn bộ kết quả theo giới hạn cấu hình. | Thu hẹp truy vấn nếu có thể; không suy đoán phần bị thiếu. |
| `INDEX_NOT_READY` | Index chưa sẵn sàng hoặc đang cần rebuild. | Chờ app hoàn tất; không trả kết quả tìm kiếm cũ như thể là mới. |
| `WRITE_FAILED` | Ghi file, catalog, index hoặc log thất bại. | Dựa vào write_state; nếu unknown thì đọc lại trước khi quyết định tiếp. |

Lỗi version luôn là `not_applied` với object hiện tại đầy đủ trong `details.current`. Nếu object quá lớn để trả, dùng `current_version` và `fetch_with: get_page` thay thế, không cắt body; agent giữ nguyên quy trình đọc lại trước khi merge.

## 7. Tìm kiếm bằng tags và nội dung

### Input của search_pages

```json
{
  "space_id": "sp_kb",
  "query": "lưu trữ metadata",
  "tag_ids": ["tag_storage"],
  "tag_match": "any",
  "related_tag_depth": 1,
  "kinds": ["concept", "decision"],
  "statuses": ["active", "needs_review"],
  "offset": 0,
  "limit": 20
}
```

- `query` mặc định rỗng; `tag_ids=[]`; `tag_match=any`; `related_tag_depth=0` và chỉ nhận 0 hoặc 1.
- `kinds` mặc định gồm các kind kiến thức và source, không gồm guide. `statuses` mặc định là draft, active và needs_review; superseded chỉ xuất hiện khi yêu cầu.
- Query rỗng và không có tags nghĩa là duyệt pages theo các bộ lọc còn lại.
- Query có nội dung: tìm trong title, summary và body. MVP chuẩn hóa Unicode NFC, không phân biệt hoa/thường, tách từ theo khoảng trắng/dấu câu và yêu cầu khớp ít nhất một từ. Không có semantic search hoặc tự dịch từ khóa.
- Có cả query và tags nghĩa là giao của hai điều kiện. Kết quả rỗng không tự bỏ bộ lọc; agent có thể gọi lại không có tags để tìm rộng hơn.

### Mở rộng graph tags

Với mỗi tag được chọn `t`, tạo tập `G(t)` gồm chính nó; nếu depth=1 thì thêm các tags có cạnh related tới hoặc từ `t`.

- `any`: page có ít nhất một tag thuộc hợp của các tập G(t).
- `all`: với mỗi tag được chọn, page phải có ít nhất một tag thuộc G(t).
- Nếu không có tag được chọn, bỏ qua điều kiện tags.

Không tự mở rộng qua page links trong search_pages ở MVP. Agent dùng get_graph hoặc links của get_page khi muốn lần sang page khác.

### Xếp hạng và kết quả

Xếp theo số tags gốc khớp giảm dần; sau đó số từ query khớp trong title, summary, body theo thứ tự ưu tiên; cuối cùng updated_at giảm dần và ID tăng dần để ổn định. Không coi tags mở rộng ngang mức tags gốc. Khi không có query/tags, chỉ dùng updated_at và ID.

Mỗi SearchHit gồm:

```json
{
  "page": {
    "id": "pg_storage",
    "space_id": "sp_kb",
    "kind": "decision",
    "title": "Lựa chọn lưu trữ cho MVP",
    "summary": "Quyết định lưu Markdown và metadata tập trung trên server.",
    "status": "active",
    "tags": ["tag_storage"],
    "version": "rev_a7",
    "updated_at": "2026-12-03T02:30:00Z"
  },
  "snippet": "…nội dung gần vị trí khớp…",
  "match_reasons": {
    "direct_tag_ids": ["tag_storage"],
    "related_tag_ids": [],
    "matched_fields": ["title", "body"]
  }
}
```

Snippet tối đa 500 ký tự; nếu không có query thì dùng đoạn đầu body. Snippet không thay cho đọc page trước khi sửa hoặc dùng làm nguồn chi tiết. Alias giúp agent nhận diện tag qua catalog; app nhận tag_ids đã chọn, không tự gọi LLM để chọn tag.

## 8. Các luồng nghiệp vụ

### 8.1 Tạo space và bắt đầu một phiên agent

1. Người dùng hoặc agent gọi create_space với loại, tên và guide tùy chọn.
2. App tạo ID, thư mục, catalog tags rỗng, guide có version, index và log.
3. Sau khi khởi tạo thành công, space mới xuất hiện trong list_spaces.
4. Agent trên bất kỳ máy nào gọi list_spaces, chọn space đúng nhiệm vụ.
5. Agent gọi get_space, rồi get_page với guide_page_id để đọc guide và ghi nhận version guide.
6. Agent gọi list_tags, nhận toàn bộ catalog của riêng space đó.

Tạo trùng personal hoặc project cùng tên trả ALREADY_EXISTS với existing_space_id. Space khởi tạo thất bại không được quảng bá là sẵn sàng.

### 8.2 Đọc và trả lời câu hỏi

1. Agent đọc guide và catalog tags theo luồng 8.1.
2. Chọn tags theo câu hỏi, gọi search_pages; có thể thêm query.
3. Nếu kết quả không đủ, agent tìm bằng nội dung mà không lọc tags, hoặc tăng related_tag_depth từ 0 lên 1.
4. Gọi get_page cho các page cần đọc. Theo source_ids, backlinks hoặc get_graph để đọc thêm khi có ích.
5. Agent tổng hợp câu trả lời và dẫn nguồn bằng space_id/page_id, title; với bằng chứng web giữ URL nguồn.
6. Agent gọi append_log(action=query), ghi tóm tắt câu hỏi, kết quả chính và các pages đã dùng.
7. Chỉ lưu câu trả lời thành page nếu phù hợp guide hoặc người dùng yêu cầu; không mặc định lưu mọi câu trả lời.

Đọc/tìm kiếm không tự tạo log riêng cho từng tool call. Agent ghi một entry có ý nghĩa sau một lượt query; app không thể biết toàn bộ câu trả lời chỉ từ các lần đọc.

### 8.3 Ingest một nguồn Markdown

1. Agent xác định space, đọc guide, tìm nguồn/page tương tự trước khi tạo.
2. Gọi create_page(kind=source) với Markdown nguồn, title và URL nếu có. App lưu source bất biến và ghi log thao tác.
3. Agent đọc và tổng hợp nguồn; tái sử dụng tags hoặc tạo tags còn thiếu.
4. Tìm và đọc pages liên quan, giữ bản gốc và version của từng page định sửa.
5. Cập nhật từng page qua update_page hoặc tạo page mới qua create_page. Mỗi page ghi source_ids tương ứng và log_summary cụ thể.
6. App cập nhật index và graph sau mỗi lần ghi thành công.
7. Agent append_log(action=ingest) để tóm tắt toàn đợt, liệt kê những page đã cập nhật và những bước còn dang dở nếu có.

Không có giao dịch cho toàn bộ ingest. Nếu một page conflict hoặc ghi thất bại, các pages đã ghi thành công vẫn được giữ. Agent tiếp tục xử lý phần còn lại, không mô tả cả đợt đã hoàn tất khi còn bước lỗi.

### 8.4 Cập nhật một page

Request ví dụ:

```json
{
  "space_id": "sp_kb",
  "page_id": "pg_storage",
  "expected_version": "rev_a7",
  "changes": {
    "summary": "Quyết định dùng Markdown làm lưu trữ nội dung, app quản lý metadata.",
    "tags": ["tag_storage", "tag_mcp"],
    "source_ids": ["src_discussion"],
    "body": "# Lựa chọn lưu trữ cho MVP\n\nNội dung đã cập nhật…"
  },
  "actor_label": "agent-laptop",
  "log_summary": "Cập nhật quyết định lưu trữ và bổ sung tag MCP theo thảo luận."
}
```

App thực hiện:

1. Kiểm tra cấu trúc request, object thuộc space, loại page và các tham chiếu.
2. Trong vùng ghi ngắn của space trên server, đọc version hiện tại và so sánh expected_version.
3. Nếu khác: trả conflict, không sửa nội dung, metadata hay log thành công.
4. Nếu khớp: áp dụng changes lên bản hiện tại; giữ nguyên các trường bị bỏ qua; cấp version mới.
5. Serialize frontmatter/body và thay file bằng thao tác atomic replace. App cập nhật kho metadata, full-text index, cạnh graph và index.md tương ứng.
6. Append log với summary từ agent, IDs và version thực tế. Trả Page mới cùng log_entry_id khi các bước đều hoàn tất.

Vùng ghi chỉ kéo dài trong xử lý tool, không giữ qua thời gian agent suy nghĩ. Kiểm tra version và ghi page phải nằm trong cùng vùng ghi; không được “kiểm tra trước rồi ghi sau” giữa hai request cạnh tranh. Các lần đọc metadata/graph trong lúc ghi phải thấy snapshot đã hoàn tất hoặc chờ vùng ghi kết thúc, không trộn trạng thái giữa hai versions.

MVP bảo đảm nhất quán khi tool trả thành công, không cam kết giao dịch chống crash cho toàn bộ file–index–log. Nếu lỗi sau khi có thể đã ghi, trả WRITE_FAILED/write_state=unknown; đánh dấu index chưa sẵn sàng nếu cần, không trả thành công giả. Khi khởi động lại, app rebuild dữ liệu dẫn xuất trước khi phục vụ search/graph; metadata của page được đọc từ file đã lưu.

Nếu file đã đổi nhưng log chưa ghi được, agent kiểm tra bằng get_page/read_log và bổ sung log bằng append_log. Đây là xử lý lỗi một thao tác, không phải cơ chế rollback hay backup.

### 8.5 Conflict và merge

```text
Agent A đọc rev_a7 ── chuẩn bị bản sửa
Agent B đọc rev_a7 ── ghi thành công → rev_b2
Agent A ghi với expected_version=rev_a7
                     ↓
App trả VERSION_CONFLICT + Page rev_b2
                     ↓
Agent A merge bản gốc, bản đề xuất, bản hiện tại
                     ↓
Agent A gửi lại với expected_version=rev_b2
```

Ví dụ lỗi:

```json
{
  "ok": false,
  "error": {
    "code": "VERSION_CONFLICT",
    "message": "Page đã thay đổi từ lần đọc trước.",
    "write_state": "not_applied",
    "details": {
      "expected_version": "rev_a7",
      "current": {
        "id": "pg_storage",
        "space_id": "sp_kb",
        "kind": "decision",
        "title": "Lựa chọn lưu trữ cho MVP",
        "summary": "Nội dung mới nhất do agent B cập nhật.",
        "status": "active",
        "tags": ["tag_storage"],
        "source_ids": ["src_discussion"],
        "source_url": null,
        "body": "# Lựa chọn lưu trữ cho MVP\n\nBản hiện tại…",
        "version": "rev_b2",
        "created_at": "2026-12-03T02:00:00Z",
        "updated_at": "2026-12-03T02:35:00Z"
      }
    }
  }
}
```

Agent giữ ba bản: page gốc đã đọc, bản muốn ghi và current từ app. Agent merge nội dung lẫn metadata; không chỉ đổi expected_version rồi gửi lại nguyên bản cũ. Cũng không tự union tags/source_ids nếu một bên chủ động xóa chúng.

Merge rõ ràng thì thử lại với version mới. Mâu thuẫn về kết luận cần xem nguồn và guide; nếu chưa đủ căn cứ thì giữ mâu thuẫn tường minh hoặc hỏi người dùng. Sau tối đa 3 lần ghi bị conflict trong cùng một lượt sửa, agent dừng retry, báo phần chưa lưu. App không lưu bản gốc thay agent và không cần kho lịch sử để thực hiện luồng này.

### 8.6 Quản lý tags và graph

1. Agent gọi list_tags, ưu tiên tái sử dụng tag/alias hiện có.
2. Thiếu tag thì create_tag với mô tả phạm vi và related_tag_ids nếu biết.
3. Sửa mô tả/aliases/quan hệ bằng update_tag kèm expected_version.
4. Khi thay tags trên page, update_page cập nhật cạnh page–tag tương ứng.
5. Khi thay body hoặc source_ids, app cập nhật links, backlinks và cạnh cites. Bỏ link phải làm cạnh cũ biến mất sau lần ghi thành công.
6. Đổi tên tag giữ nguyên ID và liên kết pages; app cập nhật nhãn hiển thị trong catalog/graph.

### 8.7 Lint và bảo trì theo guide

Agent dùng search_pages, get_page và get_graph để rà nội dung lỗi thời, mâu thuẫn, pages thiếu liên kết và nguồn. App cung cấp dữ liệu; việc kết luận kiến thức nào cần sửa vẫn thuộc agent.

Agent cập nhật từng page bằng cơ chế version và append_log(action=lint) để tóm tắt. Không cần một LLM nền hay cơ chế tự cập nhật theo lịch trong MVP.

## 9. Guide mặc định và log

Guide khởi tạo gồm các quy tắc có thể điều chỉnh theo space:

- Đọc guide trước khi làm việc; tìm trong space trước khi tạo page/tag.
- Nguồn đã lưu là bất biến; cập nhật wiki và ghi source_ids khi có thông tin mới.
- Ưu tiên mở rộng page có sẵn; tạo page mới khi nội dung có giá trị tái sử dụng.
- Ghi mâu thuẫn hoặc giới hạn của bằng chứng thay vì tự làm phẳng các nguồn trái nhau.
- Duy trì tags, links, evidence và các pages liên quan theo đánh giá của agent.
- Đọc toàn bộ page trước khi sửa; giữ bản gốc để merge; xử lý conflict như mục 8.5.
- Cung cấp log_summary cho từng lệnh ghi; append_log cho query, tổng kết ingest và lint.
- Không nhận là đã lưu nếu chưa có kết quả thành công; khi timeout, đọc lại trước khi thử ghi tiếp.

App sinh index.md nên agent không phải sửa index bằng tay. Các nguyên tắc trên là hướng dẫn hành vi của agent, không phải cam kết app cưỡng chế mọi bước.

Log Markdown có dạng:

```markdown
## [2026-12-03T02:35:00Z] update | Lựa chọn lưu trữ cho MVP

- Entry: log_123
- Actor: agent-laptop
- Page: pg_storage
- Version: rev_b2
- Summary: Cập nhật quyết định lưu trữ và bổ sung tag MCP theo thảo luận.
```

App serialize các lần append để hai clients không ghi đè log của nhau. Query/lint/ingest tổng kết và các entry thao tác có vai trò khác nhau; một tổng kết ingest có thể đi kèm nhiều entry cập nhật page. Không tự ghi đè hoặc sửa các entry cũ qua MCP.

## 10. Tiêu chí nghiệm thu

| Nhóm | Điều kiện đạt |
|---|---|
| Nhiều máy | Agent A tạo page qua MCP; agent B ở máy khác đọc được cùng ID, version, body và metadata từ cùng server. |
| Khởi tạo | Space mới có guide, catalog tags rỗng, index và log; không cần chuẩn bị thư mục bằng tay. |
| Scope | Search/list_tags/get_graph của project A không trả dữ liệu project B hoặc personal; gọi ID khác space trả not found. |
| Tags | Hai space có tag cùng tên được; trong một space không tạo được tên/alias gây nhập nhằng. |
| Graph tags | Chọn tag t với depth=1 tìm được page có tag liên quan; kết quả chỉ rõ khớp trực tiếp hay qua quan hệ. |
| Tìm nội dung | Không chọn tags vẫn tìm được page bằng từ trong title/body; kết hợp query và tags tuân thủ phép giao. |
| Đọc | Agent nhận toàn bộ page, version, nguồn và links; không ghi được từ kết quả bị cắt âm thầm. |
| Ghi | Tool thành công thì file, metadata, search, graph, index và log phản ánh thay đổi mới. |
| Cạnh cũ | Xóa một tag/link khỏi page làm quan hệ cũ biến mất khỏi kết quả sau khi ghi thành công. |
| Conflict | Hai update dùng cùng version: đúng một update thành công; update còn lại nhận current mới nhất và không ghi đè. |
| Merge | Agent giữ bản gốc, merge và gửi lại với version mới; server chấp nhận nếu version vẫn khớp. |
| Metadata | Chỉ sửa tags/summary vẫn đổi version và có thể gây conflict như sửa body. |
| Nguồn | Source tạo được, đọc được, không sửa được; nguồn mới có ID khác. |
| Log | Lệnh ghi có entry đúng object/version; append đồng thời không làm mất entry; query có thể được agent ghi tổng kết. |
| Lỗi giữa chừng | Không báo thành công khi index/log chưa cập nhật; trả trạng thái ghi unknown khi không thể chắc chưa ghi. |
| Khởi động lại | Với SQLite catalog còn nguyên, app xây lại FTS5 và các quan hệ dẫn xuất từ Markdown, giữ IDs/versions đã lưu và quan hệ tag–tag trong database. |
| Đóng gói | Chạy một executable Go có dashboard nhúng sẵn, không cần Node.js hoặc frontend server lúc sử dụng. |
| Một cổng | Dashboard, API và MCP hoạt động trên cùng listener; các nhóm routes được tách rõ. |

## 11. Ghi chú cho giai đoạn triển khai

### Go server và frontend nhúng

Thư mục dự án được người dùng yêu cầu nằm trong `/Users/hoangnguyen/personal/dosmt`. Thư mục ứng dụng riêng được chọn là `/Users/hoangnguyen/personal/dosmt/knowledge-base-mcp`, tránh thay đổi các dự án khác trong thư mục cha.

Bố cục triển khai mục tiêu:

```text
main.go                    # Flags, mở storage, khởi động và dừng server
internal/
  kb/                      # Model, spaces/tags/pages, versions, search, graph, log
  server/                  # HTTP API, MCP handlers, routes và middleware
web/
  src/                     # Dashboard React + TypeScript
  dist/                    # Frontend đã build, được Go embed vào executable
docs/
  mvp-spec.md               # Đặc tả MVP theo các quyết định hiện tại
  architecture.md           # Ranh giới dữ liệu và đóng gói
```

Các tests Go đặt cạnh package bằng tên `*_test.go`; dùng thư mục tạm cho SQLite và Markdown. Một executable chứa cả server và frontend assets. Database và files là dữ liệu runtime ở ngoài executable, có vị trí cấu hình được.

Lựa chọn thư viện triển khai: Go `net/http` cho listener/routes, `database/sql` với SQLite driver hỗ trợ FTS5, SDK `github.com/modelcontextprotocol/go-sdk` cho MCP và thư viện YAML cho frontmatter. Các dependency và phiên bản chính xác được pin trong `go.mod`/`go.sum`; chúng là chi tiết triển khai của stack đã chốt.

### Build và chạy

Hợp đồng lệnh mục tiêu cho repo ứng dụng, cần được hiện thực và kiểm tra cùng mã nguồn:

```sh
# Build frontend một lần trước khi đóng gói executable
npm --prefix web ci
npm --prefix web run build

# Kiểm tra Go và build ứng dụng có frontend nhúng
go test ./...
go test -race ./...
go vet ./...
go build -o bin/knowledge-base-mcp .

# Người dùng chỉ chạy executable; không cần Node.js lúc này
./bin/knowledge-base-mcp -addr 127.0.0.1:8080 -data ./data
```

Cổng/bind address và đường dẫn dữ liệu có thể cấu hình. Cách truy cập từ máy khác phụ thuộc địa chỉ bind và kết nối mạng của nơi self-host; việc chọn máy chủ cụ thể chưa được chốt.

### Quy ước mã và cập nhật

Tách input mutable khỏi output do server quản lý, dùng Go structs và schema validation tại biên MCP, không rải kiểm tra version riêng ở từng transport handler. HTTP API và MCP gọi cùng các thao tác nghiệp vụ.

```text
update_page(space_id, page_id, expected_version, changes):
    validate_input(changes)
    with_short_write_guard(space_id):
        current = load_page(space_id, page_id)
        if current.version != expected_version:
            return version_conflict(current)
        next = apply_allowed_changes(current, changes)
        return persist_and_update_indexes_and_log(next)
```

Transaction SQLite bao phủ được các thay đổi trong database, không bao phủ việc ghi Markdown trên filesystem. Giữ quy tắc thành công/lỗi và xử lý trạng thái ghi không chắc chắn ở mục 8.4; không coi việc dùng SQLite là bảo đảm giao dịch xuyên file–database.

### Chiến lược kiểm thử

- Contract tests: schema đầu vào/đầu ra, defaults, lỗi, scope và full/partial update semantics.
- Integration tests trên thư mục tạm: vòng đời space/tag/page, bất biến source, đồng bộ file/index/graph/log, rebuild.
- Concurrency tests với hai clients thật tới cùng service: compare-and-write không có race, append log không mất dữ liệu.
- Fault injection tại bước ghi file/index/log: không trả thành công giả và client nhận đúng write_state.
- Smoke test qua MCP từ hai máy: tạo → tìm → đọc → cập nhật → conflict → merge → đọc lại.

Không đặt mục tiêu coverage tùy ý. Các invariant trong tiêu chí nghiệm thu phải có bằng chứng kiểm thử, đặc biệt kiểm tra version và đồng bộ metadata.

### Ranh giới triển khai

- Luôn giữ scope tường minh, version do server cấp và log phản ánh trạng thái thực tế.
- Luôn giữ agent chịu trách nhiệm nội dung; không thêm LLM nội bộ chỉ để chọn tags hoặc merge.
- Triển khai đúng Go + SQLite/FTS5 + dashboard React/TypeScript nhúng, một cổng; chỉ nơi self-host cụ thể và cách kết nối mạng còn mở.
- Không tự mở rộng MVP sang auth, backup, multi-page transaction, import vault hoặc offline sync.
- Không coi việc chưa có xác thực là lý do thay đổi hợp đồng space hoặc actor_label thành hệ thống quyền ngầm.

## 12. Các lựa chọn còn mở

1. Server chạy trên máy đang giữ knowledge base hay một máy luôn bật; cách các máy khác kết nối.
2. Bố cục chi tiết dashboard và các thao tác quản trị trong UI; stack frontend và cách nhúng vào Go đã chốt.
3. SQLite driver, chi tiết migrations, thư viện parse Markdown/YAML và phiên bản dependency được chọn khi triển khai.
4. Giới hạn cấu hình thực tế cho dung lượng page và payload; cần đủ lớn cho nguồn Markdown sử dụng thực tế.
5. Cách nhập kho hiện tại sau MVP; không tự đổi metadata hay cấu trúc vault hiện có theo schema mới.

Các lựa chọn mở không thay đổi ba luồng chính: đọc theo space, tìm bằng tags/nội dung và cập nhật có kiểm tra version.

## Evidence

- Yêu cầu và quyết định của người dùng trong cuộc trao đổi ngày 2026-12-02 đến 2026-12-03: ứng dụng cá nhân, một nguồn tập trung cho nhiều máy, metadata do app quản lý, truy cập qua MCP; hoãn xác thực/backup; dùng optimistic concurrency và agent tự merge. Đây là nguồn first-party cho phạm vi MVP. Các quyết định tiếp theo cùng cuộc trao đổi chốt SQLite thay catalog JSON, backend Go, dashboard React/TypeScript và một executable phục vụ web/API/MCP trên một cổng; SDK MCP dùng Streamable HTTP.
- [Andrej Karpathy — LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f), truy cập 2026-12-03: định hướng nguồn bất biến, wiki Markdown được agent duy trì, guide, index và log. Schema dữ liệu và hợp đồng tools ở đây là thiết kế cho ứng dụng này.

## Related

- [[Knowledge Base/02 Wiki/Projects/index|Projects Wiki]]
- [[Knowledge Base/02 Wiki/Shared/Concepts/LLM Wiki Pattern|LLM Wiki Pattern]]
- [[Knowledge Base/00 System/AGENTS|Agent Operating Guide]]
