---
type: concept
status: active
created: 2026-11-23
updated: 2026-11-23
tags:
  - knowledge-base/concept
  - data-analysis
  - data-wrangling
  - coursera
---

# Data Wrangling — Tiếng Việt

## Tổng quan

Data wrangling là quá trình biến dữ liệu thô thành dữ liệu nhất quán, đáng tin cậy, có thể so sánh và sẵn sàng cho phân tích hoặc machine learning.

Quy trình thường gặp:

1. Kiểm tra dữ liệu và hiểu ý nghĩa của từng cột.
2. Chuẩn hóa định dạng, đơn vị, kiểu dữ liệu và giá trị thiếu.
3. Biến đổi các đặc trưng dạng số và dạng phân loại.
4. Kiểm tra lại kết quả trước khi xây dựng mô hình.

## Tóm tắt bài học

- Định dạng nhất quán giúp dữ liệu từ nhiều nguồn có thể so sánh.
- Có thể đổi đơn vị bằng Python, ví dụ từ city miles per gallon sang liters per 100 kilometers.
- Kiểu dữ liệu đúng là điều kiện cần cho thống kê và biến đổi chính xác.
- Chuẩn hóa làm giảm khác biệt về thang đo giữa các biến.
- Binning chia giá trị số thành các khoảng để dễ diễn giải và trực quan hóa.
- One-hot encoding chuyển biến phân loại thành các cột chỉ báo dạng số.

## 1. Định dạng, đơn vị và kiểu dữ liệu

Một con số không có đơn vị rõ ràng chưa sẵn sàng để phân tích. Ngày tháng, boolean, category và chuỗi số cũng nên được lưu bằng kiểu dữ liệu phù hợp.

```python
import pandas as pd

df["price"] = pd.to_numeric(df["price"], errors="coerce")
df["date"] = pd.to_datetime(df["date"], errors="coerce")
df["is_active"] = df["is_active"].astype("boolean")
df["fuel_type"] = df["fuel_type"].astype("category")
```

Lưu ý trước khi sử dụng dữ liệu đã chuyển đổi:

- Xác nhận đơn vị nguồn và chiều chuyển đổi.
- Kiểm tra các giá trị đã trở thành missing sau khi chuyển đổi.
- Giữ lại cột gốc nếu cần truy vết hoặc kiểm toán.

Ví dụ chuyển đổi:

```python
# mpg -> L/100 km, xấp xỉ
df["city_L_per_100km"] = 235.215 / df["city_mpg"]
```

## 2. Feature Scaling / Co giãn đặc trưng

Feature scaling thay đổi khoảng giá trị hoặc phân phối của các biến số để biến có đơn vị lớn không lấn át biến có đơn vị nhỏ.

Kỹ thuật này đặc biệt hữu ích cho các phương pháp dựa trên khoảng cách hoặc gradient như k-nearest neighbors, k-means, SVM, neural networks và hồi quy có regularization. Nó thường ít quan trọng hơn với decision tree và random forest.

### Scaling đơn giản

$$
x' = \frac{x}{x_{max}}
$$

Dùng khi muốn biểu diễn một feature theo tỷ lệ so với giá trị lớn nhất. Cách này không đảm bảo giá trị nhỏ nhất bằng 0 và nhạy với outlier ở phía cực đại.

```python
df["length_scaled"] = df["length"] / df["length"].max()
```

### Chuẩn hóa Min-Max

$$
x' = \frac{x - x_{min}}{x_{max} - x_{min}}
$$

Kết quả thường nằm trong khoảng `[0, 1]`. Dùng khi cần một khoảng giới hạn, ví dụ đầu vào cho neural network hoặc khi muốn so sánh feature dễ diễn giải.

```python
from sklearn.preprocessing import MinMaxScaler

scaler = MinMaxScaler()
df[["length", "width"]] = scaler.fit_transform(df[["length", "width"]])
```

Lưu ý trước khi dùng Min-Max:

- Bị ảnh hưởng mạnh bởi outlier.
- Giá trị mới có thể nằm ngoài khoảng của dữ liệu train.
- Phải chia train/test trước khi fit scaler; fit trên toàn bộ dữ liệu sẽ gây data leakage.

### Chuẩn hóa Z-Score

$$
z = \frac{x - \mu}{\sigma}
$$

Feature sau chuyển đổi có trung bình xấp xỉ `0` và độ lệch chuẩn `1`. Dùng khi cần các feature có cùng tâm và độ phân tán, đặc biệt với mô hình nhạy với phương sai hoặc khoảng cách.

```python
from sklearn.preprocessing import StandardScaler

scaler = StandardScaler()
df[["length", "width"]] = scaler.fit_transform(df[["length", "width"]])
```

Lưu ý trước khi dùng Z-Score:

- Z-Score không tự động loại ảnh hưởng của outlier; outlier vẫn ảnh hưởng đến mean và standard deviation.
- Nếu phân phối lệch mạnh, cân nhắc dùng `log1p` hoặc một robust scaler.
- Lưu mean và standard deviation đã fit để dùng lại cho validation, test và production.

### Chọn phương pháp scaling

| Tình huống | Phương pháp gợi ý |
|---|---|
| Cần khoảng giới hạn và ít outlier ảnh hưởng mạnh | Min-Max |
| Cần mean bằng 0 và standard deviation bằng 1 | Z-Score |
| Muốn biểu diễn tỷ lệ đơn giản so với giá trị lớn nhất | Scaling đơn giản |
| Có nhiều outlier hoặc phân phối lệch mạnh | Kiểm tra outlier; cân nhắc RobustScaler hoặc phép biến đổi |
| Dùng tree-based model | Có thể không cần scaling |

## 3. Binning / Chia khoảng

Binning biến một feature số liên tục thành các khoảng như `low`, `medium` và `high`. Nó giúp dễ đọc, hỗ trợ tổng hợp theo nhóm và làm histogram dễ diễn giải hơn.

```python
import numpy as np

bins = np.linspace(df["price"].min(), df["price"].max(), 4)
labels = ["low", "medium", "high"]
df["price_band"] = pd.cut(
    df["price"], bins=bins, labels=labels, include_lowest=True
)
```

Lưu ý trước khi dùng binning:

- Chọn ranh giới theo ý nghĩa nghiệp vụ hoặc phân phối dữ liệu.
- Kiểm tra số lượng quan sát trong mỗi khoảng.
- Quá nhiều khoảng tạo nhiễu; quá ít khoảng che giấu biến thiên hữu ích.
- Giữ cột số ban đầu vì binning làm mất độ chính xác.

## 4. One-Hot Encoding / Mã hóa one-hot

One-hot encoding biểu diễn mỗi category bằng một cột nhị phân riêng.

```python
encoded = pd.get_dummies(df["fuel_type"], prefix="fuel", dtype=int)
df = pd.concat([df, encoded], axis=1)
```

Với các category `gas`, `diesel` và `electric`, kết quả có thể gồm `fuel_gas`, `fuel_diesel` và `fuel_electric`.

Lưu ý trước khi dùng one-hot encoding:

- Xác định category từ dữ liệu train và căn chỉnh cột khi dự đoán.
- Cần chính sách cho category mới, thường dùng `handle_unknown="ignore"` trong scikit-learn.
- Cột có quá nhiều category có thể tạo rất nhiều feature và tốn bộ nhớ.
- Với hồi quy tuyến tính có intercept, có thể bỏ một dummy để tránh đa cộng tuyến hoàn hảo.

## Checklist thực hành

- [ ] Xác nhận đơn vị, ý nghĩa và các giá trị hợp lệ.
- [ ] Kiểm tra missing và giá trị chuyển đổi lỗi.
- [ ] Dùng kiểu số, ngày, boolean và category phù hợp.
- [ ] Chia train/test trước khi fit scaler hoặc encoder.
- [ ] Giữ cột gốc khi phép biến đổi làm mất thông tin.
- [ ] Kiểm tra phân phối trước và sau chuẩn hóa hoặc binning.
- [ ] Xác nhận dữ liệu sau biến đổi vẫn phù hợp với giả định của mô hình.

## Nguồn

- Tóm tắt do người dùng cung cấp từ phần Data Wrangling của khóa Coursera Data Analyst, ngày 2026-11-23.
- Ghi chú hiện có trong vault: [[IBM Generative AI/7. Data Analysis with Python/Data Wrangling]].

## Liên quan

- [[index]]
- [[Data Wrangling — English]]
