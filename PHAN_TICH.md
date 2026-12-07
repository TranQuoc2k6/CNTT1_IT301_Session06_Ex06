# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu: `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`, `_size = 3`, `_capacity = 4`, chèn `"Chợ Lớn"` vào `index = 1`:

| Vòng (`j`) | Lệnh gán | `_data` sau vòng |
|---|---|---|
| `j = 1` | `_data[2] = _data[1]` | `['Đón khách', 'Bến Thành', 'Bến Thành', None]` |
| `j = 2` | `_data[3] = _data[2]` | `['Đón khách', 'Bến Thành', 'Bến Thành', 'Bến Thành']` |

Sau vòng lặp: gán `_data[1] = 'Chợ Lớn'` -> `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Bến Thành']`.

- **Vòng làm mất `"Sân bay"`:** Vòng đầu tiên (`j = 1`) vì ghi đè `"Bến Thành"` lên ô `2` đang chứa `"Sân bay"` trước khi kịp dịch `"Sân bay"` sang ô `3`.

## 2. Vòng dịch đúng chiều; chạy tay lại

```python
for j in range(self._size, index, -1):
    self._data[j] = self._data[j - 1]
    self.moves += 1
```

Chạy tay lại với `_data = ['Đón khách', 'Bến Thành', 'Sân bay', None]`, `_size = 3`, `index = 1`:
- `j = 3`: `_data[3] = _data[2]` -> `['Đón khách', 'Bến Thành', 'Sân bay', 'Sân bay']` (`moves = 1`)
- `j = 2`: `_data[2] = _data[1]` -> `['Đón khách', 'Bến Thành', 'Bến Thành', 'Sân bay']` (`moves = 2`)
- Gán `_data[1] = 'Chợ Lớn'`, `_size = 4` -> `['Đón khách', 'Chợ Lớn', 'Bến Thành', 'Sân bay']`.
- Tổng số lần dịch: **2 lần**.

## 3. Vì sao lần chèn thứ hai báo `IndexError`

- Sau lần chèn thứ nhất, `_size = 4` và `_capacity = 4` (mảng động đã đầy).
- Khi chèn `"Quận 3"`, mã cũ không kiểm tra `self._size == self._capacity` để gọi `self._resize(2 * self._capacity)` trước khi dịch. Khi vòng lặp truy cập `self._data[4]` (vượt quá chỉ số hợp lệ `0..3` của `_data` có độ dài 4), Python báo `IndexError: list assignment index out of range`.

## 4. Chỉ số âm

- Mã hiện tại không xử lý `index < 0`, nên `index = -1` giữ nguyên là `-1` và `range(-1, self._size)` chạy từ `-1` (ghi vào `_data[0] = _data[-1]`), hoàn toàn sai vị trí.
- Theo đặc tả `list.insert`:
  - Nếu `index < 0`, cộng `self._size`: `index = -1` với `_size = 4` thành `-1 + 4 = 3` (chèn ngay trước phần tử cuối ở ô `3`).
  - Nếu sau khi cộng vẫn `< 0` (ví dụ `index = -99` -> `-99 + 4 = -95 < 0`), gán `index = 0` (chèn vào đầu lộ trình).

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình `6` điểm (`len = 6`):

| Chèn vào | Số tham chiếu dịch (`n - index`) |
|---|---|
| `0` | `6` |
| `2` | `4` |
| `len` (`6`) | `0` |

- **Big-O của `insert`:**
  - Trường hợp tốt nhất: **`O(1)`** (chèn vào cuối `index >= len`, không phải dịch phần tử nào và mảng còn chỗ).
  - Trường hợp xấu nhất: **`O(n)`** (chèn vào đầu `index = 0` phải dịch toàn bộ `n` phần tử, hoặc mảng đầy phải `_resize` sao chép `n` phần tử).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng `[]`, `insert(0, "A")` | `['A']` | `['A']` |
| Chèn khi đầy `['A', 'B']` (`cap=2`), `insert(0, "X")`, `insert(0, "Y")` | `['Y', 'X', 'A', 'B']`, `len = 4` | `['Y', 'X', 'A', 'B']`, `len = 4` |
| Chỉ số âm `['A', 'B', 'C']`, `insert(-1, "X")`, `insert(-99, "Y")` | `['Y', 'A', 'B', 'X', 'C']` | `['Y', 'A', 'B', 'X', 'C']` |
| Chỉ số vượt `['A', 'B', 'C']`, `insert(99, "Z")` | `['A', 'B', 'C', 'Z']` | `['A', 'B', 'C', 'Z']` |
