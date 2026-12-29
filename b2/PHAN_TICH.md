# Phân tích lỗi: bộ đối chiếu của tính năng ghép hai dịch vụ

## 1. brute với bộ 2

Bộ 2:

```python
prices = [480]
budget = 960
```

Hàm `brute` hiện tại trả về `(0, 0)` vì vòng lặp `j` bắt đầu từ `i`.

Chạy tay:

- `i = 0`, `j = 0`.
- Kiểm tra `480 + 480 = 960`.
- Trả về `(0, 0)`.

Kết quả sai vì chỉ có một dịch vụ, không thể ghép với chính nó.

Dòng sai:

```python
for j in range(i, len(prices)):
```

Sửa thành:

```python
for j in range(i + 1, len(prices)):
```

Bản đối chiếu sai nguy hiểm vì có thể đánh giá nhầm hàm đúng thành sai, khiến nhóm loại bỏ nhầm thuật toán tốt.

## 2. Bộ 5: hai cặp đúng

```python
prices = [400, 100, 500, 200]
budget = 600
```

- `brute` trả về `(0, 3)` vì 400 + 200 = 600.
- `find_hash` trả về `(1, 2)` vì 100 + 500 = 600.

Cả hai đều đúng vì sử dụng hai vị trí khác nhau và tổng bằng 600.

Dòng gây lỗi trong `is_valid`:

```python
return result == brute(prices, budget)
```

Dòng này so sánh hai kết quả bằng nhau, trong khi bài toán có thể có nhiều cặp đúng. Cần kiểm tra tính hợp lệ của kết quả thay vì so sánh trực tiếp.

## 3. Ba điều kiện của một cặp hợp lệ

| Điều kiện | Kết quả sai bị loại (ví dụ) |
|---|---|
| `i >= 0` | `(-1, 1)` vì vị trí âm. |
| `i < j < len(prices)` | `(1, 0)` vì ngược thứ tự; `(0, 0)` vì ghép một giá với chính nó. |
| `prices[i] + prices[j] == budget` | `[100, 200]`, voucher 500, cặp `(0, 1)` vì tổng không đúng. |

## 4. Trường hợp không có cặp

`is_valid` vẫn phải gọi `brute` để biết có tồn tại cặp đúng hay không.

Nếu `brute` trả `None` thì kết quả hợp lệ duy nhất cũng phải là `None`.

Nếu hàm cần kiểm tra trả `(0, 1)` cho danh sách rỗng thì bị loại ở nhánh kiểm tra `expected is None`, vì kết quả không phải `None`.

## 5. adjacent_only sau khi sửa

`adjacent_only` chỉ sai ở bộ 6 vì nó chỉ kiểm tra hai phần tử đứng cạnh nhau.

- Bộ 4: Có cặp 480 + 250 = 730 đứng cạnh nhau.
- Bộ 5: Có cặp 100 + 500 = 600 đứng cạnh nhau.
- Bộ 6: Có cặp 100 + 400 = 500 nhưng không đứng cạnh nhau.

Nếu bỏ bộ 6, bộ đối chiếu sẽ báo `adjacent_only` đạt mọi bộ và không phát hiện được lỗi của thuật toán.

## 6. Hai bộ dữ liệu bổ sung

**Bắt lỗi trả vị trí ngược:**

```python
([100, 200], 300)
```

Kết quả đúng là `(0, 1)`. Nếu trả `(1, 0)` thì sai thứ tự vị trí.

**Bắt lỗi ghép một giá với chính nó:**

```python
([250], 500)
```

Kết quả đúng là `None` vì chỉ có một dịch vụ.

## 7. Chi phí của bộ đối chiếu

Với `m` bộ dữ liệu, mỗi bộ có tối đa `n` giá:

- `brute` có độ phức tạp O(n²).
- `is_valid` có độ phức tạp O(n²).
- `cross_check` có độ phức tạp O(m × n²), chưa tính thời gian chạy của hàm được kiểm tra.

Chỉ nên dùng dữ liệu nhỏ vì vét cạn phải kiểm tra nhiều cặp. Dữ liệu càng lớn thì thời gian chạy càng tăng.

## 8. Kết quả cross_check sau khi sửa

| Hàm | Các bộ sai |
|---|---|
| `find_hash` | Không có, đạt mọi bộ. |
| `adjacent_only` | Bộ 6. |
| `always_none` | Bộ 3, 4, 5, 6. |