# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `sort_rooms(rooms)` | `rooms`: `list[tuple[str, int]]` (danh sách `(mã phòng, giá)`). | `list` mới đã xếp tăng dần theo `(giá, mã phòng)` thông qua khóa `by_price`. | List rỗng `[]` trả `[]`; không làm thay đổi thứ tự list `rooms` gốc. |
| `find_pair(sorted_rooms, budget)` | `sorted_rooms`: `list` phòng đã xếp; `budget`: `int`. | `((lo, hi), steps)` với `lo < hi` và `sorted_rooms[lo][1] + sorted_rooms[hi][1] == budget`. | List rỗng, có 1 phòng, hoặc không ghép được: trả `(None, steps)` (luôn đảm bảo `lo < hi` để không ghép 1 phòng với chính nó). |
| `pair_rooms(rooms, budget)` | `rooms`: `list` phòng; `budget`: `int`. | `"Ngân sách <budget>: <mã_a> (<giá_a>) + <mã_b> (<giá_b>), <steps> bước"`. | `"Ngân sách <budget>: không ghép được, <steps> bước"`. |
| `pair_many(rooms, budgets)` | `rooms`: `list` phòng; `budgets`: `list[int]`. | `list[str]` chứa dòng kết quả tương ứng từng ngân sách; chỉ gọi `sort_rooms` **đúng 1 lần**. | `budgets = []` trả `[]`; `rooms` ít hơn 2 phòng thì mọi dòng đều báo `"không ghép được, 0 bước"`. |

## 2. Giải thuật `find_pair` và lưu đồ

- **Ý tưởng:** Dùng hai con trỏ `lo = 0` (giá rẻ nhất) và `hi = len(sorted_rooms) - 1` (giá đắt nhất) tiến dần vào giữa:
  - Nếu `tổng == budget`: tìm thấy cặp phòng, trả `((lo, hi), steps)`.
  - Nếu `tổng < budget`: cần tăng tổng $\rightarrow$ dịch `lo += 1`.
  - Nếu `tổng > budget`: cần giảm tổng $\rightarrow$ dịch `hi -= 1`.
  - Nếu vòng lặp kết thúc khi `lo >= hi`: không có cặp hợp lệ, trả `(None, steps)`.

```text
[Bắt đầu: lo = 0, hi = len(sorted_rooms) - 1, steps = 0]
                          |
                          v
                   <lo < hi ?> --Sai--> [Trả (None, steps)]
                          | Đúng
                          v
  [steps += 1; total = sorted_rooms[lo][1] + sorted_rooms[hi][1]]
                          |
            +-------------+-------------+
            |             |             |
     <total == budget> <total < budget> <total > budget>
            |             |             |
            v             v             v
   [Trả ((lo,hi),steps)] [lo += 1]   [hi -= 1]
                          |             |
                          +------+------+
                                 |
                                 v
                       (Quay lại <lo < hi ?>)
```

## 3. Chạy tay ngân sách `1310`

Danh sách sau khi gọi `sort_rooms(rooms)`:

```text
Chỉ số:  0          1          2          3          4          5          6
Phòng:  P102(450)  P305(520)  P204(610)  P101(700)  P407(780)  P306(890)  P203(950)
```

| Bước | `lo` | `hi` | Tổng | So với ngân sách (`1310`) | Dịch |
|---|---|---|---|---|---|
| 1 | `0` (`450`) | `6` (`950`) | `1400` | `1400 > 1310` | `hi -= 1` (`hi = 5`) |
| 2 | `0` (`450`) | `5` (`890`) | `1340` | `1340 > 1310` | `hi -= 1` (`hi = 4`) |
| 3 | `0` (`450`) | `4` (`780`) | `1230` | `1230 < 1310` | `lo += 1` (`lo = 1`) |
| 4 | `1` (`520`) | `4` (`780`) | `1300` | `1300 < 1310` | `lo += 1` (`lo = 2`) |
| 5 | `2` (`610`) | `4` (`780`) | `1390` | `1390 > 1310` | `hi -= 1` (`hi = 3`) |
| 6 | `2` (`610`) | `3` (`700`) | `1310` | `1310 == 1310` | Dừng, trả `((2, 3), 6)` (`P204 + P101`) |

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

- **Vì sao loại được một đầu mà không bỏ sót đáp án?**
  Danh sách đã xếp tăng dần theo giá:
  - Khi `price[lo] + price[hi] > budget`: vì `price[lo]` là nhỏ nhất trong đoạn còn lại `[lo..hi]`, nên mọi cặp ghép giữa `hi` với bất kỳ phòng `k` nào trong `[lo..hi-1]` đều có tổng `>= price[lo] + price[hi] > budget`. Do đó **loại bỏ `hi`** (`hi -= 1`) là an toàn tuyệt đối.
  - Khi `price[lo] + price[hi] < budget`: vì `price[hi]` là lớn nhất trong đoạn còn lại `[lo..hi]`, nên mọi cặp ghép giữa `lo` với bất kỳ phòng `k` nào trong `[lo+1..hi]` đều có tổng `<= price[lo] + price[hi] < budget`. Do đó **loại bỏ `lo`** (`lo += 1`) là an toàn tuyệt đối.
- **Ví dụ list chưa xếp cho kết quả sai:**
  Nếu không xếp, dùng trực tiếp `rooms = [("P101", 700), ("P102", 450), ("P203", 950), ("P204", 610), ("P305", 520), ("P306", 890), ("P407", 780)]` với `budget = 1310`:
  - Bước 1: `lo = 0 (700), hi = 6 (780)` $\rightarrow$ tổng `1480 > 1310` $\rightarrow$ giảm `hi = 5`.
  - Hai con trỏ không còn đảm bảo `hi` là lớn nhất hay `lo` là nhỏ nhất, nên dễ loại nhầm phòng nằm trong cặp đáp án (`P204` và `P101`) và trả về `không ghép được` dù cặp `610 + 700 = 1310` có tồn tại.

## 5. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `pair_rooms(rooms, 1310)` | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"` | `"Ngân sách 1310: P204 (610) + P101 (700), 6 bước"` |
| `pair_rooms(rooms, 1400)` | `"Ngân sách 1400: P102 (450) + P203 (950), 1 bước"` | `"Ngân sách 1400: P102 (450) + P203 (950), 1 bước"` |
| `pair_rooms(rooms, 1040)` | `"Ngân sách 1040: không ghép được, 6 bước"` | `"Ngân sách 1040: không ghép được, 6 bước"` |
| `pair_rooms([("P501", 700), ("P502", 700)], 1400)` | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"` |
| `pair_rooms([("P501", 700)], 1400)` | `"Ngân sách 1400: không ghép được, 0 bước"` | `"Ngân sách 1400: không ghép được, 0 bước"` |

## 6. Độ phức tạp

Với $n$ là số phòng và $q$ là số ngân sách trong `budgets`:
- **`sort_rooms`:** **$O(n \log n)$** thời gian (Timsort của Python), **$O(n)$** bộ nhớ phụ do tạo list mới.
- **`find_pair`:** **$O(n)$** thời gian (tối đa $n - 1$ bước vì mỗi bước `lo` tăng 1 hoặc `hi` giảm 1), **$O(1)$** bộ nhớ phụ.
- **`pair_rooms`:** **$O(n \log n)$** thời gian, **$O(n)$** bộ nhớ phụ.
- **`pair_many`:** **$O(n \log n + q \cdot n)$** thời gian (nhờ chỉ xếp `sort_rooms` đúng 1 lần thay vì lặp $q$ lần gây tốn $O(q \cdot n \log n)$), **$O(n + q)$** bộ nhớ phụ.