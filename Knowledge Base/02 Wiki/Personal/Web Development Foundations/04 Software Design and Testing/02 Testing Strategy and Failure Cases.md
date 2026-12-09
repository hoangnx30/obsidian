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

# Chiến lược kiểm thử theo hành vi và rủi ro

## Test là bằng chứng cho một phát biểu

“Đặt hàng hoạt động” quá rộng. Phát biểu kiểm chứng được: “với stock = 1 và hai request mua đồng thời, tối đa một request thành công, stock cuối bằng 0”. Bắt đầu từ rủi ro mất tiền, mất dữ liệu, sai quyền và luồng chính.

[Google SRE Testing for Reliability](https://sre.google/sre-book/testing-reliability/) là điểm đọc về nhiều lớp kiểm thử và cách kiểm tra hệ thống dưới lỗi hoặc tải. Không có một tỷ lệ unit/integration/E2E cố định phù hợp mọi ứng dụng.

## Chọn lớp kiểm thử

| Lớp | Ví dụ trong app lab | Có thể bỏ sót |
|---|---|---|
| Unit | paid không được chuyển về pending | SQL sai, cấu hình auth sai |
| Integration | trừ stock và tạo items cùng rollback | browser không gửi cookie |
| Contract | response đúng schema và lỗi đã thỏa thuận | nghiệp vụ đúng schema nhưng sai ý nghĩa |
| E2E | login → mua hàng → xem đơn của mình | lịch chạy đồng thời hiếm gặp |
| Load/fault | pool cạn, upstream chậm, worker chết | các lỗi logic chưa được mô hình hóa |

Mock giúp kiểm soát tình huống, nhưng mock DB thành Map không kiểm chứng được constraint, lock hay isolation. Các rủi ro đó cần database thật trong môi trường kiểm thử riêng.

## Cách viết test có giá trị

1. **Arrange:** seed dữ liệu nhỏ và rõ.
2. **Act:** gọi hành vi qua ranh giới phù hợp.
3. **Assert:** kiểm tra kết quả quan sát được và invariant.

Một test hết hàng nên kiểm tra không có order/items thừa và stock không âm, ngoài status trả về. Tránh chỉ kiểm tra hàm repository được gọi đúng một lần nếu số lần gọi không phải contract quan trọng.

Với bug: tái hiện bằng test nhỏ nhất đủ thể hiện lỗi, xác nhận nó thất bại trước khi sửa, rồi chứng minh vượt qua sau sửa. Khi cần, giữ bằng chứng lỗi ở lớp integration thay vì ép mọi bug thành unit test.

## Các ca bắt buộc thiết kế cho đơn hàng

- Input thiếu, sai kiểu, quantity bằng 0 hoặc quá lớn.
- User chưa login và user đọc đơn của người khác.
- Sản phẩm không tồn tại, hết hàng, giá đã đổi.
- Hai request đồng thời và request trùng.
- DB ghi dở rồi lỗi; network timeout sau commit.
- Email lỗi sau khi đơn đã tạo; worker nhận cùng message lần hai.

## Lab

Tạo một bảng `rủi ro → test → lớp chạy → bằng chứng`. Chọn ít nhất sáu ca trên, bao gồm một ca concurrent và một ca sai quyền.

Test concurrent cần điều khiển lịch chạy bằng barrier hoặc điểm đồng bộ phù hợp; chỉ thêm sleep rồi hy vọng hai request đụng nhau dễ tạo test chập chờn. Dữ liệu test phải được cô lập để chạy lặp lại không phụ thuộc thứ tự.

**Đạt:** cố ý phá một invariant và thấy test phù hợp thất bại. Coverage cao không thay thế việc kiểm tra test có bắt được lỗi quan trọng hay không.

## Câu hỏi mở

Khi refactor cách chia hàm mà hành vi giữ nguyên, bao nhiêu test bị vỡ? Nếu quá nhiều, các test đang bám vào contract hay chi tiết triển khai?


## Evidence và đọc tiếp

- [Google SRE Testing for Reliability](https://sre.google/sre-book/testing-reliability/) — các lớp kiểm thử và reliability. Truy cập 2026-12-07.
- Ví dụ, bài tập và tiêu chí tự đánh giá: biên soạn cho lộ trình học web; không phải trích nguyên văn tài liệu nguồn.

## Liên quan

- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/04 Software Design and Testing/index|Mục lục chặng này]]
- [[Knowledge Base/02 Wiki/Personal/Web Development Foundations/index|Lộ trình tổng thể]]
