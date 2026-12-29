# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Dãy dữ liệu: `counts = [40, 55, 70, 120, 90, 60, 30, 85]` (`n = 8`).
Trước vòng lặp (khởi tạo): `counts[:3] = [40, 55, 70]`, `total = 165` (`TB = 55.0`) — khớp cửa sổ đầu tiên.

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---|---|---|
| 3 | 120 | 285 (TB 95.0) | 245 (TB 81.7, cửa sổ `[55, 70, 120]`) |
| 4 | 90 | 375 (TB 125.0) | 280 (TB 93.3, cửa sổ `[70, 120, 90]`) |
| 5 | 60 | 435 (TB 145.0) | 270 (TB 90.0, cửa sổ `[120, 90, 60]`) |
| 6 | 30 | 465 (TB 155.0) | 180 (TB 60.0, cửa sổ `[90, 60, 30]`) |
| 7 | 85 | 550 (TB 183.3) | 175 (TB 58.3, cửa sổ `[60, 30, 85]`) |

## 2. Lỗi làm tổng chỉ tăng

- **Dòng gây lỗi:** `total += counts[i]` trong vòng lặp `for` của hàm `window_sums`.
- **Bước giải thuật bị vi phạm:** **Bước B3** (khi cửa sổ trượt sang phải 1 vị trí, ngoài việc cộng giờ mới `counts[i]`, bắt buộc phải **trừ giờ vừa ra khỏi cửa sổ** `counts[i - k]`). Vì không trừ nên `total` biến thành tổng cộng dồn (vì lượt tìm kiếm không âm nên `total` chỉ tăng).
- **Giờ đáng lẽ phải được trừ ở vòng `i = 3`:** `counts[3 - 3] = counts[0] = 40` (giờ đầu tiên trong dãy).

## 3. Vì sao k = 8 vẫn đúng

- Với `k = 8` và `len(counts) = 8`, `range(8, 8)` rỗng nên **vòng lặp chạy 0 lần**.
- Chương trình không bao giờ chạm tới dòng lỗi `total += counts[i]`, mà trả thẳng `[sum(counts[:8])] = [550]`, cho trung bình `550 / 8 = 68.75` (hiển thị `68.8`).
- **Bài học chọn dữ liệu thử:** nếu chỉ kiểm thử trường hợp biên `k == n` (khi vòng lặp không chạy), các lỗi bên trong vòng lặp và các biên khác sẽ bị bỏ lọt hoàn toàn. Bộ test cần bao phủ trường hợp thường (`1 <= k < n`, như `k = 1`, `k = 3`), trường hợp biên (`k = n`, `k = n + 1`, dãy rỗng), dữ liệu sai (`k <= 0`) và đối chiếu với cách tính lại `sum(counts[i:i + k])`.

## 4. k lớn hơn số giờ

- **Mã hiện tại với `k = 9`:** không kiểm tra `k > len(counts)`. Biểu thức `counts[:9]` lấy toàn bộ 8 phần tử (`sum = 550`), `range(9, 8)` rỗng nên `window_sums` trả về `[550]`. Sau đó `moving_average` chia cho `9` được `550 / 9 = 61.1111...`, hiển thị thành `TB 9 giờ: 61.1`.
- **Theo đặc tả phải trả về:** `[]` (để `moving_average` trả `[]` và `average_line` in `TB 9 giờ: (không đủ dữ liệu)`).
- **Vì sao `[]` hợp lý hơn báo lỗi:** `k = 9` vẫn là kích thước cửa sổ hợp lệ (số nguyên dương), chỉ là dữ liệu hiện có chưa đủ dài để tạo được bất kỳ cửa sổ nào (`n - k + 1 <= 0`, số cửa sổ bằng 0). Trả `[]` giúp giao diện hiển thị trạng thái không đủ dữ liệu êm đẹp thay vì dừng chương trình bằng ngoại lệ.

## 5. k = 0

- **Nơi phát sinh `ZeroDivisionError`:** trong hàm **`moving_average`**, tại dòng `return [total / k for total in window_sums(counts, k)]`. Trước đó trong mã cũ, `window_sums(counts, 0)` không báo lỗi mà cắt `counts[:0]` (`total = 0`, `result = [0]`), lặp `i` từ `0` đến `7` và trả về `[0, 40, 95, 165, 285, 375, 435, 465, 550]`; sang `moving_average`, phép chia `0 / 0` gây `ZeroDivisionError: division by zero`.
- **Vì sao nên báo `ValueError` ngay trong `window_sums`:**
  - `window_sums` là hàm lõi kiểm soát điều kiện đầu vào (bước B1) và cũng có thể được gọi trực tiếp không qua `moving_average` (như trong bài test `test_k_khong_hop_le`).
  - Với `k` âm (ví dụ `k = -3`), mã cũ còn không gây `ZeroDivisionError` mà âm thầm cắt lát từ cuối mảng và trả về các giá trị trung bình âm sai nghiệp vụ.
  - Báo `ValueError("k phải lớn hơn 0")` sớm giúp thông báo lỗi rõ nghĩa, thống nhất và chặn tính toán vô nghĩa ngay từ đầu.

## 6. Chạy tay sau khi sửa (k = 3)

| Cửa sổ | Chỉ số (`h`) | Phần tử | Phép tính `total` | Tổng | Trung bình (1 chữ số thập phân) |
|---|---|---|---|---:|---:|
| 1 (khởi tạo) | `0, 1, 2` | `[40, 55, 70]` | `40 + 55 + 70` | 165 | 55.0 |
| 2 (`i = 3`) | `1, 2, 3` | `[55, 70, 120]` | `165 + 120 - 40` | 245 | 81.7 |
| 3 (`i = 4`) | `2, 3, 4` | `[70, 120, 90]` | `245 + 90 - 55` | 280 | 93.3 |
| 4 (`i = 5`) | `3, 4, 5` | `[120, 90, 60]` | `270` (`280 + 60 - 70`) | 270 | 90.0 |
| 5 (`i = 6`) | `4, 5, 6` | `[90, 60, 30]` | `270 + 30 - 120` | 180 | 60.0 |
| 6 (`i = 7`) | `5, 6, 7` | `[60, 30, 85]` | `180 + 85 - 90` | 175 | 58.3 |

- Sáu tổng cửa sổ: `[165, 245, 280, 270, 180, 175]`.
- Trung bình cao nhất: **`93.3`** (`280 / 3 = 93.3333...`), tại ba giờ liên tiếp **`counts[2:5] = [70, 120, 90]`** (chỉ số `2, 3, 4`, tức giờ thứ `3, 4, 5`).

## 7. Số phép tính và độ phức tạp

Với `n = 200.000` và `k = 50.000`, số cửa sổ là `n - k + 1 = 150.001`:

- **Cách tính lại từ đầu (`sum(counts[i:i + k])` mỗi cửa sổ):**
  - Mỗi cửa sổ cần `k - 1 = 49.999` phép cộng (hoặc `k = 50.000` nếu tính khởi tạo từ `0`).
  - Tổng: `150.001 × 49.999 = 7.499.899.999` phép cộng (xấp xỉ **7,5 tỷ** phép cộng; nếu tính `k` là `7.500.050.000`).
  - Độ phức tạp thời gian: $O((n - k + 1) \cdot k)$ (xấu nhất $O(n^2)$ khi $k \approx n / 2$).
- **Kỹ thuật cửa sổ trượt:**
  - Cửa sổ đầu tiên cần `k - 1 = 49.999` phép cộng.
  - `n - k = 150.000` bước trượt sau đó, mỗi bước gồm **1 phép cộng và 1 phép trừ**.
  - Tổng: `49.999 + 150.000 = 199.999` phép cộng (~`200.000` phép cộng) và `150.000` phép trừ — tổng cộng **`349.999`** phép cộng/trừ (giảm hơn **21.000 lần** so với cách tính lại từ đầu).
  - Độ phức tạp thời gian: **$O(n)$**. Bộ nhớ phụ: $O(1)$ ngoài danh sách kết quả (hoặc $O(n - k + 1)$ nếu tính cả danh sách kết quả).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 1` | `window_sums`: `[40, 55, 70, 120, 90, 60, 30, 85]`; `average_line`: `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` | Khớp: `[40, 55, 70, 120, 90, 60, 30, 85]` và `TB 1 giờ: 40.0 55.0 70.0 120.0 90.0 60.0 30.0 85.0` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = n` (`k = 8`) | `window_sums`: `[550]`; `average_line`: `TB 8 giờ: 68.8` | Khớp: `[550]` và `TB 8 giờ: 68.8` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = n + 1` (`k = 9`) | `window_sums`: `[]`; `average_line`: `TB 9 giờ: (không đủ dữ liệu)` | Khớp: `[]` và `TB 9 giờ: (không đủ dữ liệu)` |
| `counts = []` (dãy rỗng), `k = 1` (và `k = 3`) | `window_sums`: `[]`; `average_line`: `TB 1 giờ: (không đủ dữ liệu)` / `TB 3 giờ: (không đủ dữ liệu)` | Khớp: `[]` và `(không đủ dữ liệu)` |
| `counts = [40, 55, 70, 120, 90, 60, 30, 85]`, `k = 0` | Báo `ValueError("k phải lớn hơn 0")`; CLI in `Lỗi: k phải lớn hơn 0` | Khớp: báo `ValueError("k phải lớn hơn 0")`; CLI in `Lỗi: k phải lớn hơn 0` |