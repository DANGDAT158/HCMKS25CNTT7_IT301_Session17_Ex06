# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

Danh sách ban đầu:

`[259, 99, 149, 389, 129, 99, 459, 75, 199]`

| **Lượt** | **min_index** | **List sau lượt** |
|---|---:|---|
| Ban đầu | – | `[259, 99, 149, 389, 129, 99, 459, 75, 199]` |
| Lượt 1 (i = 0) | 7 | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| Lượt 2 (i = 1) | 1 | `[75, 99, 149, 389, 129, 99, 459, 259, 199]` |
| Lượt 3 (i = 2) | 5 | `[75, 99, 99, 389, 129, 149, 459, 259, 199]` |

Sau 3 lượt, ba phần tử đầu tiên là `[75, 99, 99]`, chính là ba giá nhỏ nhất theo thứ tự tăng dần. Tuy nhiên, danh sách ban đầu đã bị thay đổi thứ tự nên trang shop không còn hiển thị sản phẩm theo thứ tự đăng bán.

## 2. Lỗi đổi list gốc

Dòng code gây lỗi:

```python
prices[i], prices[min_index] = prices[min_index], prices[i]
```

Đây là câu lệnh hoán đổi hai phần tử trực tiếp trong danh sách `prices`. Vì vậy, sau khi Selection Sort chạy, danh sách gốc bị thay đổi.

Cách sửa: tạo bản sao bằng `result = prices.copy()`, sau đó thực hiện Selection Sort trên `result` thay vì `prices`. Như vậy, thuật toán vẫn hoạt động nhưng không làm thay đổi danh sách ban đầu.

## 3. Lỗi với k âm

Khi `k = -2`, câu lệnh `for i in range(k)` chạy **0 lượt**, vì `range(-2)` không tạo ra phần tử nào.

Tuy nhiên, `prices[:k]` với `k = -2` lấy danh sách từ đầu đến trước hai phần tử cuối. Ví dụ:

```python
prices = [75, 99, 99, 389, 129, 149, 459, 259, 199]
print(prices[:-2])
```

Kết quả:

```python
[75, 99, 99, 389, 129, 149, 459]
```

Vì vậy, dải Giá tốt vẫn hiển thị 7 món dù cấu hình đang bị tắt.

Với `k = 0`, vòng lặp cũng chạy 0 lượt và `prices[:0]` trả về `[]`, nên tình cờ đúng yêu cầu.

Cách sửa: kiểm tra `k <= 0` ngay đầu hàm và trả về `[]`.

## 4. Lỗi khi k lớn hơn số món

Danh sách có 4 phần tử `[120, 80, 95, 60]`, nhưng cấu hình `k = 10`. Vòng lặp `range(10)` cố chạy 10 lượt trong khi danh sách chỉ có 4 phần tử.

- Lượt 1: `i = 0`, chạy bình thường.
- Lượt 2: `i = 1`, chạy bình thường.
- Lượt 3: `i = 2`, chạy bình thường.
- Lượt 4: `i = 3`, chạy bình thường.
- Lượt 5: `i = 4`, xảy ra lỗi.

Lỗi xảy ra tại dòng:

```python
prices[i], prices[min_index] = prices[min_index], prices[i]
```

Vì danh sách chỉ có index từ 0 đến 3, không tồn tại index 4 nên Python báo `IndexError: list index out of range`.

Cách sửa:

```python
limit = min(k, len(result))
```

Giới hạn số lượt chạy không vượt quá số phần tử thực tế trong danh sách.

## 5. Số phép so sánh của k lượt

Với danh sách có `n` phần tử và chạy `k` lượt Selection Sort, số phép so sánh là:

`C(n, k) = (n - 1) + (n - 2) + ... + (n - k)`

Công thức rút gọn:

`C(n, k) = kn - k(k + 1)/2`

Áp dụng với `n = 2.000` và `k = 5`:

`C(2000, 5) = 5 × 2000 - (5 × 6)/2 = 10.000 - 15 = 9.985`

Vậy chỉ cần **9.985 phép so sánh**.

Nếu sắp xếp toàn bộ danh sách bằng Selection Sort:

`C(2000, 2000) = 2000 × 1999 / 2 = 1.999.000`

| Phương pháp | Số phép so sánh |
|---|---:|
| Chạy 5 lượt | 9.985 |
| Sắp xếp toàn bộ | 1.999.000 |

Chạy 5 lượt tiết kiệm rất nhiều phép so sánh khi chỉ cần lấy một số ít giá thấp nhất.

## 6. Khi nào chạy k lượt

Nên chạy `k` lượt Selection Sort khi:
- Danh sách có nhiều phần tử.
- Chỉ cần lấy một số lượng nhỏ phần tử nhỏ nhất.
- `k` nhỏ hơn rất nhiều so với `n`.
- Không cần sắp xếp toàn bộ danh sách.

Ví dụ: Shop có 2.000 sản phẩm nhưng chỉ cần hiển thị 5 sản phẩm rẻ nhất.

Hai cách có số phép so sánh bằng nhau khi `k = n`, vì lúc này chạy `k` lượt cũng chính là chạy toàn bộ Selection Sort. Nếu dùng một thuật toán sắp xếp khác để xếp toàn bộ thì số phép so sánh có thể khác.

## 7. Bộ nhớ phụ

Hàm sử dụng `result = prices.copy()` để tạo bản sao danh sách ban đầu.

- Sao chép danh sách cần `O(n)` bộ nhớ.
- Selection Sort trên danh sách mới chỉ cần `O(1)` bộ nhớ phụ.
- Danh sách kết quả có tối đa `k` phần tử.

**Tổng bộ nhớ phụ: `O(n)`.**

Có thể giữ nguyên list gốc mà không cần sao chép toàn bộ bằng cách lưu vị trí các phần tử đã chọn vào một danh sách phụ. Mỗi lượt tìm phần tử nhỏ nhất chưa được chọn mà không hoán đổi trên list gốc. Cách này có thể sử dụng `O(k)` bộ nhớ phụ.

## 8. Bộ dữ liệu thử

| **Dữ liệu** | **Kết quả mong đợi** | **Kết quả sau khi sửa** |
|---|---|---|
| `cheapest_k([], 3)` | `[]` | `[]` |
| `cheapest_k([10, 5, 8], 0)` | `[]` | `[]` |
| `cheapest_k([10, 5, 8], -2)` | `[]` | `[]` |
| `cheapest_k([120, 80, 95, 60], 10)` | `[60, 80, 95, 120]` | `[60, 80, 95, 120]` |
| `cheapest_k([5, 3, 3, 1, 5], 3)` | `[1, 3, 3]` | `[1, 3, 3]` |

### Kiểm tra bằng 5 test

1. `test_ba_gia_thap_nhat`: kiểm tra lấy 3 giá thấp nhất.
2. `test_khong_sua_list_goc`: kiểm tra không thay đổi danh sách ban đầu.
3. `test_k_khong_duong`: kiểm tra trường hợp `k = 0` và `k` âm.
4. `test_k_lon_hon_so_mon`: kiểm tra `k` lớn hơn số phần tử và danh sách rỗng.
5. `test_ngau_nhien`: kiểm tra 300 bộ dữ liệu ngẫu nhiên, đối chiếu kết quả với `sorted()`.

Chạy kiểm thử bằng lệnh:

```bash
python gia_tot.py
pytest -q
```

Kết quả cần đạt: `5 passed`.

*Lưu ý: Đây là kết quả mong đợi theo logic code đã sửa; cần chạy thực tế trong môi trường của bạn để xác nhận.*

## Kết luận

Sau khi sửa, hàm `cheapest_k` sử dụng Selection Sort và chỉ chạy tối đa `k` lượt; không thay đổi danh sách giá ban đầu; trả về danh sách rỗng khi `k <= 0`; không lỗi khi `k` lớn hơn số phần tử; và trả về các giá nhỏ nhất theo thứ tự tăng dần. Giải pháp không sử dụng `sort()` hoặc `sorted()` trong hàm cần cài đặt.
