# Phân tích và thiết kế: chuỗi ngày doanh thu tăng liên tiếp

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `longest_growth_streak(revenues)` | List | best_len, best_start, couple | 0, None, 0 |
| `streak_message(revenues)` | List | f"Chuỗi tăng dài nhất: {length} ngày, từ ngày {start} đến ngày {end}." | f"Chưa có dữ liệu doanh thu.", f"Chưa có hai ngày liên tiếp nào doanh thu tăng." |

## 2. Các biến cần giữ và thời điểm cập nhật chuỗi dài nhất

**Các biến cần giữ:**

- `cur_len`: độ dài của chuỗi tăng hiện tại.
- `cur_start`: ngày bắt đầu của chuỗi tăng hiện tại.
- `best_len`: độ dài của chuỗi có số ngày tăng dài nhất đã gặp.
- `best_start`: ngày bắt đầu của chuỗi dài nhất đó.
- `couple`: số cặp ngày liền nhau đã được so sánh.

**Thời điểm cập nhật chuỗi dài nhất:**

Việc kiểm tra `cur_len > best_len` nằm trong vòng `for`, nên được kiểm tra ở mọi ngày.

**Vì sao xử lý được bẫy 3:** vì chuỗi có thể kiểm tra một lần duy nhất tới cuối mảng luôn mà không so sánh với best_len từ đó sẽ không lấy ra được chuỗi dài nhất

**Vì sao dùng `>` mà không dùng `>=` (bẫy 2):** Với [5, 7, 9, 3, 4, 6], có hai chuỗi dài 3 ngày bằng nhau.

- Nếu dùng `>=`: chuỗi thứ hai ghi đè, kết quả sai (ngày 4 đến 6).
- Nếu dùng `>`: chuỗi thứ hai không ghi đè, kết quả đúng (ngày 1 đến 3, chuỗi sớm hơn).

## 3. Bảng chạy tay trên ví dụ ở mục 1

| Ngày | Doanh thu | Tăng so với hôm trước? | cur_len | cur_start | best_len | best_start | couple |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | 12 | - | 1 | 1 | 1 | 1 | 0 |
| 2 | 15 | Có | 2 | 1 | 2 | 1 | 1 |
| 3 | 15 | Không | 1 | 3 | 2 | 1 | 2 |
| 4 | 18 | Có | 2 | 3 | 2 | 1 | 3 |
| 5 | 21 | Có | 3 | 3 | 3 | 3 | 4 |
| 6 | 25 | Có | 4 | 3 | 4 | 3 | 5 |
| 7 | 20 | Không | 1 | 7 | 4 | 3 | 6 |
| 8 | 22 | Có | 2 | 7 | 4 | 3 | 7 |
| 9 | 30 | Có | 3 | 7 | 4 | 3 | 8 |

## 4. Mã giả

Thuật toán tìm chuỗi ngày doanh thu tăng liên tiếp dài nhất (duyệt một lượt):

```text
FUNCTION longest_growth_streak(revenues):
    IF revenues rỗng:
        RETURN (0, None, 0)

    cur_len = 1
    cur_start = 1
    best_len = 1
    best_start = 1
    couple = 0

    FOR i FROM 1 TO len(revenues) - 1:
        couple = couple + 1

        IF revenues[i] > revenues[i-1]:
            cur_len = cur_len + 1
        ELSE:
            cur_len = 1
            cur_start = i + 1

        IF cur_len > best_len:
            best_len = cur_len
            best_start = cur_start

    RETURN (best_len, best_start, couple)
```

## 5. Độ phức tạp

| Cách làm | Thời gian | Bộ nhớ phụ | Số bước với 1.000 ngày tăng đều |
|---|---|---|---|
| Xét mọi ngày bắt đầu | O(n²) | O(1) | 499.500 (xấp xỉ) |
| Duyệt một lượt | O(n) | O(1) | 999 |

Giải thích:

- Xét mọi ngày bắt đầu: lần lượt chọn từng ngày làm điểm bắt đầu rồi kiểm tra các ngày tiếp theo để tìm chuỗi tăng dài nhất.
- Duyệt một lượt: chỉ cần duyệt danh sách một lần, so sánh hai ngày liên tiếp.
- O(1) bộ nhớ phụ: chỉ sử dụng một số biến để lưu kết quả, không tạo thêm danh sách phụ.

Lưu ý: số bước 499.500 là số phép so sánh nếu xét mọi cặp ngày trong trường hợp tăng đều, còn thuật toán duyệt một lượt cần đúng 999 phép so sánh.

## 6. Thêm chuỗi ngày giảm liên tiếp dài nhất

Bổ sung hai hàm tương tự thuật toán tăng doanh thu.

Hàm tìm chuỗi giảm dài nhất:

```python
def longest_decrease_streak(revenues):
    if not revenues:
        return (0, None, 0)
    cur_len = 1
    cur_start = 1
    best_len = 1
    best_start = 1
    couple = 0
    for i in range(1, len(revenues)):
        couple += 1
        if revenues[i] < revenues[i-1]:
            cur_len += 1
        else:
            cur_len = 1
            cur_start = i + 1
        if cur_len > best_len:
            best_len = cur_len
            best_start = cur_start
    return (best_len, best_start, couple)
```

Hàm tạo thông báo cho người bán:

```python
def decrease_streak_message(revenues):
    length, start, _ = longest_decrease_streak(revenues)
    if length == 0:
        return "Chưa có dữ liệu doanh thu."
    if length == 1:
        return "Chưa có hai ngày liên tiếp nào doanh thu giảm."
    end = start + length - 1
    return f"Chuỗi giảm dài nhất: {length} ngày, từ ngày {start} đến ngày {end}."
```

Kiểm tra với dữ liệu ban đầu:

```python
revenues = [12, 15, 15, 18, 21, 25, 20, 22, 30]
print(longest_decrease_streak(revenues))
print(decrease_streak_message(revenues))
```

Kết quả:

```text
(2, 6, 8)
Chuỗi giảm dài nhất: 2 ngày, từ ngày 6 đến ngày 7.
```

Độ phức tạp của thuật toán giảm:

- Thời gian: O(n).
- Bộ nhớ phụ: O(1).
- Số lần so sánh với 1.000 ngày: 999.
