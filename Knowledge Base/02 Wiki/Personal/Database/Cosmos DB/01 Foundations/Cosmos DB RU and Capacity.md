---
type: concept
status: active
created: 2026-12-06
updated: 2026-12-06
tags:
  - knowledge-base/personal
  - database/cosmos-db
---

# RU, throughput và cách suy nghĩ về chi phí

## Khái niệm

RU đo tài nguyên cho một operation; RU/s đo throughput. Kích thước item, index, query shape và consistency ảnh hưởng chi phí. Provisioned manual cấp capacity chủ động; autoscale điều chỉnh trong phạm vi; serverless có cách thanh toán và giới hạn riêng. [Request Units](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units)

## Bài toán tự dựng

Giả sử đo được point read của workload là 1 RU và một query là 15 RU. Nếu mỗi giây có 200 lần đọc và 20 query, nhu cầu tính nhẩm là `200 × 1 + 20 × 15 = 500 RU/s`.

Đây không phải cấu hình cấp sẵn được đề xuất: còn burst, writes, retries, lệch partition và độ trễ. Tăng số document không nhất thiết tăng chi phí point read của item cùng kích thước; query rộng mới cần xem dữ liệu/index thực tế.

## Quy trình đo

1. Chọn use case: xem đơn, xem lịch sử, cập nhật đơn.
2. Ghi requestCharge, latency, item size và số request cho mỗi use case.
3. Chạy lúc ít tải và lúc burst; ghi cả retry và lỗi.
4. Ước lượng tổng workload, cộng dự phòng có giải thích.
5. Theo dõi storage/index, regions và backup ngoài throughput.

## Khi chọn gì?

Manual thuận tiện với tải ổn định và dự báo tốt. Autoscale đáng cân nhắc với tải biến thiên nhưng vẫn cần max phù hợp. Serverless đáng đánh giá cho tải không liên tục sau khi kiểm tra constraints. Database shared throughput tăng chia sẻ tài nguyên; dedicated container tăng cô lập tải. So sánh bằng workload và biểu giá hiện hành, không chọn theo tên sản phẩm.

## Bài tập

Lập bảng 5 thao tác cửa hàng, đo RU rồi tính tải giờ cao điểm. Nêu vì sao tổng RU còn dư vẫn có thể 429: xem bài partition và hot key.

## Liên quan

- [[02 Wiki/Personal/Database/Cosmos DB/index|Cosmos DB — Lộ trình học]]
- [[02 Wiki/Personal/Database/Cosmos DB/08 Labs/Cosmos DB Practice Workbook|Bài tập và tiêu chí hoàn thành]]

## Evidence và phạm vi

Đối chiếu ngày 2026-12-06. Nguồn: Microsoft Learn. Ví dụ cửa hàng online và bài tập là tự dựng; code minh họa chưa được chạy với database thật. Không có benchmark hay tài nguyên Azure được tạo trong lần biên soạn này. Tính năng/giới hạn mới cần kiểm tra lại theo API, SDK và cấu hình đang dùng.

- [Request Units](https://learn.microsoft.com/en-us/azure/cosmos-db/request-units)
- [Autoscale FAQ](https://learn.microsoft.com/en-us/azure/cosmos-db/autoscale-faq)
