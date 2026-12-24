# Phân tích lỗi: hai nút sắp xếp chuyến

## 1. by_price hiện tại: khóa và kết quả

Trong mã hiện tại (`trips.sort(key=lambda t: t[2])`), hàm chỉ dùng khóa đơn `t[2]` (giá nghìn đồng):

| Chuyến | Khóa (`t[2]`) | Vị trí trong kết quả (`by_price` cũ) |
|---|---|---|
| `FT105` (`13:00`, `290`, `4.6`) | `290` | `4` (sau `FT110`, trước `FT108`) |
| `FT103` (`09:15`, `250`, `4.6`) | `250` | **`1`** (đầu tiên) |
| `FT102` (`07:00`, `310`, `4.8`) | `310` | `6` (cuối cùng) |
| `FT108` (`06:30`, `290`, `4.9`) | `290` | `5` (sau `FT105`) |
| `FT101` (`05:30`, `250`, `4.8`) | `250` | **`2`** (sau `FT103`) |
| `FT110` (`10:00`, `275`, `4.6`) | `275` | `3` |

- **Kết quả cũ:** `FT103, FT101, FT110, FT105, FT108, FT102`.
- **Vì sao `FT103` đứng trước `FT101`:** Cả hai chuyến cùng có khóa `250`. Vì thuật toán Timsort trong `list.sort()` có **tính ổn định (stable)**, các phần tử có khóa bằng nhau sẽ giữ nguyên thứ tự xuất hiện trong list đầu vào. List `trips` lưu theo **thứ tự mở bán** (`FT103` mở bán ở chỉ số `1`, trước `FT101` ở chỉ số `4`), nên `FT103` (`09:15`) đứng trước `FT101` (`05:30`), làm sai quy định giờ sớm trước. (Tương tự `FT105` `13:00` cũng đứng trước `FT108` `06:30` ở nhóm `290`).

## 2. Lỗi làm mất thứ tự mở bán

- **Dòng gây mất thứ tự mở bán:** `trips.sort(key=lambda t: t[2])` (dòng 3 trong `by_price`).
- Phương thức `list.sort(...)` **sắp xếp tại chỗ (in-place)** trực tiếp trên list `trips` của người gọi thay vì tạo bản sao mới. Sau đó `return trips` vẫn trả về chính đối tượng `trips` đã bị sắp xếp lại, nên dòng `print("Giá thấp đến cao:", codes(by_price(trips)))` vẫn in ra kết quả, nhưng ngay sau đó `trips` gốc đã bị biến đổi vĩnh viễn, khiến dòng cuối `print("Thứ tự mở bán:", codes(trips))` in ra thứ tự theo giá thay vì thứ tự mở bán ban đầu.

## 3. Nếu viết return trips.sort(...)

- Phương thức `list.sort(...)` luôn trả về **`None`** (quy ước của Python cho các hàm biến đổi tại chỗ).
- Nếu sửa thành `return trips.sort(key=...)`, thì `by_price(trips)` trả về **`None`**. Khi truyền `None` vào `codes(trips)` (`", ".join(t[0] for t in trips)`), dòng in đầu tiên sẽ lập tức báo lỗi **`TypeError: 'NoneType' object is not iterable`**.

## 4. by_rating hiện tại: khóa và kết quả

Trong mã hiện tại (`sorted(trips, key=lambda t: (t[3], t[2]), reverse=True)`), khóa của 6 chuyến là `(điểm đánh giá, giá)`:

| Chuyến | Khóa `(t[3], t[2])` | Vị trí sau `reverse=True` |
|---|---|---|
| `FT108` | `(4.9, 290)` | `1` (`FT108`) |
| `FT102` | `(4.8, 310)` | `2` (`FT102` — sai trong nhóm `4.8`!) |
| `FT101` | `(4.8, 250)` | `3` (`FT101` — sai trong nhóm `4.8`!) |
| `FT105` | `(4.6, 290)` | `4` (`FT105` — sai trong nhóm `4.6`!) |
| `FT110` | `(4.6, 275)` | `5` (`FT110` — sai trong nhóm `4.6`!) |
| `FT103` | `(4.6, 250)` | `6` (`FT103` — sai trong nhóm `4.6`!) |

- **Kết quả cũ:** `FT108, FT102, FT101, FT105, FT110, FT103`.
- **Các nhóm bằng điểm bị sai:** `reverse=True` đảo chiều **cả hai phần tử trong tuple** nên vừa xếp điểm giảm dần vừa xếp **giá giảm dần** theo:
  - Nhóm `4.8`: `FT102` (`310`) đứng trước `FT101` (`250`) (đúng phải là `FT101, FT102`).
  - Nhóm `4.6`: `FT105` (`290`) → `FT110` (`275`) → `FT103` (`250`) (đúng phải là `FT103, FT110, FT105`).

## 5. Khóa đúng cho hai hàm

- **`by_price(trips)`:**
  ```python
  return sorted(trips, key=lambda t: (t[2], t[1]))
  ```
  *(Khóa `(t[2], t[1])`: xếp `t[2]` giá tăng dần trước; bằng giá thì xếp `t[1]` giờ khởi hành `"HH:MM"` tăng dần).*
- **`by_rating(trips)`:**
  ```python
  return sorted(trips, key=lambda t: (-t[3], t[2]))
  ```
  - **Vì sao `by_rating` không cần `reverse=True`:** Vì điểm đánh giá `t[3]` là cột số muốn **giảm dần**, ta chỉ cần **đổi dấu `-t[3]`** (ví dụ `4.9 -> -4.9 < -4.8 < -4.6`), còn giá `t[2]` giữ nguyên dấu dương để **tăng dần**. Khi đó cả hai tiêu chí đều có thể sắp xếp theo chiều tăng mặc định của `sorted()` mà không dùng `reverse=True`.

## 6. by_rating bằng hai lượt

Có thể tận dụng **tính ổn định của `sorted`** để viết `by_rating` bằng hai lượt (tiêu chí phụ trước, tiêu chí chính sau):
```python
def by_rating_two_pass(trips):
    # Lượt 1: xếp theo tiêu chí phụ (giá tăng dần)
    step1 = sorted(trips, key=lambda t: t[2])
    # Lượt 2: xếp theo tiêu chí chính (điểm giảm dần); các chuyến cùng điểm giữ nguyên thứ tự giá tăng dần từ lượt 1
    return sorted(step1, key=lambda t: t[3], reverse=True)
```
- Khi tự chạy kiểm tra trên 6 chuyến mẫu: `by_rating_two_pass(trips)` cho ra `FT108, FT101, FT102, FT103, FT110, FT105` — **giống hệt** kết quả dùng khóa tuple `(-t[3], t[2])`. *(Tuy nhiên cách 1 lượt với khóa tuple gọn hơn và chỉ duyệt/sắp xếp 1 lần).*

## 7. Độ phức tạp

Với `n` chuyến trong `trips`, hàm `sorted()` của Python (Timsort):
- **Độ phức tạp thời gian:**
  - Trường hợp xấu nhất / trung bình: **`O(n log n)`**.
  - Trường hợp tốt nhất (dữ liệu đã gần xếp sẵn): **`O(n)`**.
- **Độ phức tạp bộ nhớ phụ:** **`O(n)`** (tạo list kết quả mới độ dài `n` và bộ nhớ tạm cho Timsort).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng `[]` | `by_price([]) == []`, `by_rating([]) == []` | `[]`, `[]` (Đạt) |
| Một chuyến `[("FT105", "13:00", 290, 4.6)]` | Giữ nguyên `[("FT105", "13:00", 290, 4.6)]` ở cả hai hàm | Khớp 100% (Đạt) |
| Ba chuyến cùng giá khác giờ: `[("A","10:00",250,4.5), ("B","05:30",250,4.5), ("C","08:15",250,4.5)]` | `by_price` trả `["B", "C", "A"]` (theo giờ `05:30 < 08:15 < 10:00`) | `["B", "C", "A"]` (Đạt) |
| Ba chuyến cùng điểm khác giá: `[("A","10:00",310,4.8), ("B","05:30",250,4.8), ("C","08:15",280,4.8)]` | `by_rating` trả `["B", "C", "A"]` (theo giá `250 < 280 < 310`) | `["B", "C", "A"]` (Đạt) |
