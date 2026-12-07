# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

Với list `["A", "B", "C", "D", "E", "F"]` (n=6, chỉ số 0..5):

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) | B,C,D,E,F dồn trái (5 phần tử) | 5 | n - 0 = 6 (SAI) |
| pop(5) | Không có phần tử sau F | 0 | n - 5 = 1 (SAI) |
| insert(0, x) | A,B,C,D,E,F dồn phải (6 phần tử) | 6 | n - 0 - 1 = 5 (SAI) |
| insert(6, x) | Thêm cuối, không dịch | 0 | n - 6 - 1 = -1 (SAI) |

**Công thức đúng:**
- `pop(i)`: dịch `n - i - 1` tham chiếu (các phần tử sau i dồn trái)
- `insert(i, x)`: dịch `n - i` tham chiếu (i phần tử đầu giữ nguyên)

## 2. pop(-1)

**Mã hiện tại:** `return n - i` với i = -1 → `6 - (-1) = 7` (SAI, ra 7)

**Sửa:** Phải chuyển chỉ số âm thành chỉ số dương trước: `i = i + n` nếu `i < 0`
- -1 → -1 + 6 = 5 (phần tử cuối)
- Công thức: `n - i - 1` = `6 - 5 - 1 = 0` ✓

## 3. insert(99, x)

**Mã hiện tại:** `if i > n: i = n` → i = 6, rồi `return n - i - 1` = `6 - 6 - 1 = -1` (SAI)

**Sửa:** Kẹp chỉ số **trước** khi áp công thức, và công thức đúng là `n - i` (không trừ 1)
- 99 > 6 → kẹp i = 6
- `n - i` = `6 - 6 = 0` ✓

## 4. queue_cost: vì sao gấp đôi; công thức đóng

**Mã hiện tại:** `return k * shift_cost("pop", n, 0)` = `k * n`

Đây là sai vì nó giả định mỗi lần pop(0) đều dịch `n` tham chiếu. Thực tế:
- Lần 1 (t=0): hàng n phần tử → dịch `n - 1`
- Lần 2 (t=1): hàng n-1 phần tử → dịch `n - 2`
- ...
- Lần k (t=k-1): hàng n-k+1 phần tử → dịch `n - k`

Tổng = `(n-1) + (n-2) + ... + (n-k)` = `k*n - k(k+1)/2`

**Khi k = n:** Tổng = `n(n-1)/2` = `19999900000` cho n=200000

**Mã hiện tại:** `n * n` = `40000000000` → gấp đôi kết quả đúng

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()

| Cách | Big-O | Giải thích |
|---|---|---|
| Phục vụ bằng `pop(0)` lặp n lần | O(n²) | Tổng dịch = n(n-1)/2 ~ 20 tỷ thao tác |
| Đảo hàng (`reverse()`) rồi phục vụ bằng `pop()` lặp n lần | O(n) | `reverse()` O(n), n lần `pop()` O(1) mỗi lần, tổng O(n) |

**So sánh:** Cách 2 nhanh hơn gấp ~100.000 lần ở quy mô 200.000.

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| List rỗng n=0, shift_cost("pop", 0, 0) | ValueError | ValueError |
| List n=6, shift_cost("pop", 6, -6) | 5 (phần tử đầu) | 5 |
| shift_cost("insert", 6, -99) | 6 (chèn đầu, dịch hết 6 phần tử) | 6 |
| queue_cost(5, 9) (k > n) | 4+3+2+1+0 = 10 (chỉ phục vụ 5 người) | 10 |
| queue_cost(0, 3) (hàng rỗng) | 0 | 0 |