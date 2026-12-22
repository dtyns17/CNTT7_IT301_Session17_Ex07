# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Ký hiệu mỗi chuyến bằng `mã/giá`:

- FT101/250, FT108/290, FT102/310, FT103/250, FT110/275, FT105/290.

Cây chia theo thứ tự ban đầu:

```text
[101/250, 108/290, 102/310, 103/250, 110/275, 105/290]
                         /                                  \\
[101/250, 108/290, 102/310]                         [103/250, 110/275, 105/290]
          /              \\                                  /              \\
     [101/250]       [108/290, 102/310]                    [103/250]      [110/275, 105/290]
                           |                                                |
                    [108/290, 102/310]                               [110/275, 105/290]
                           |                                                |
          [101/250, 108/290, 102/310]                 [103/250, 110/275, 105/290]
                                  \\                  /
                         [103/250, 101/250, 110/275, 105/290, 108/290, 102/310]
```

Các lần trộn của mã hiện tại (đang dùng `<`):

1. `[108/290]` và `[102/310]` → `[108/290, 102/310]`.
2. `[101/250]` và `[108/290, 102/310]` → `[101/250, 108/290, 102/310]`.
3. `[110/275]` và `[105/290]` → `[110/275, 105/290]`.
4. `[103/250]` và `[110/275, 105/290]` → `[103/250, 110/275, 105/290]`.
5. Trộn hai nửa `[101/250, 108/290, 102/310]` và `[103/250, 110/275, 105/290]`:
   - So sánh 250 `<` 250 là sai, nên nhánh `else` lấy FT103 bên phải trước.
   - Tiếp theo 250 `<` 275 là đúng, lấy FT101.
   - 290 `<` 275 sai, lấy FT110.
   - 290 `<` 290 sai, lấy FT105 trước FT108.
   - Sau đó lấy FT108 rồi FT102.
   - Kết quả: `[103/250, 101/250, 110/275, 105/290, 108/290, 102/310]`.

## 2. Lần trộn đưa FT103 lên trước FT101

FT103 bị đưa lên trước FT101 ở **lần trộn cuối cùng** giữa hai nửa danh sách. Phép so sánh quyết định là:

```python
key(FT101) < key(FT103)  # 250 < 250 -> False
```

Do điều kiện sai, chương trình chạy `else` và lấy phần tử bên phải là FT103 trước.

## 3. Tính ổn định và dấu so sánh

Một thuật toán sắp xếp ổn định là thuật toán giữ nguyên thứ tự tương đối ban đầu của các phần tử có khóa sắp xếp bằng nhau.

Trong bài này, dữ liệu ban đầu đã theo giờ tăng dần. Vì vậy, nếu hai chuyến cùng giá thì chuyến xuất hiện trước trong dữ liệu (giờ khởi hành sớm hơn) phải tiếp tục đứng trước.

Tại vòng trộn, khi khóa hai phần tử bằng nhau phải lấy phần tử bên trái trước. Sửa điều kiện từ `<` thành `<=`:

```python
if key(left[i]) <= key(right[j]):
```

Nhờ vậy, phần tử bên trái được chọn khi hai giá bằng nhau, bảo toàn thứ tự ban đầu qua từng lần trộn.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Nếu mọi chuyến có giá khác nhau thì không có trường hợp hai khóa bằng nhau. Khi đó, phép so sánh `<` luôn xác định đúng phần tử có giá thấp hơn; nhánh xử lý trường hợp bằng nhau không xảy ra. Vì vậy, lỗi mất ổn định chỉ bộc lộ khi có ít nhất hai chuyến cùng giá.

## 5. Lát cắt với k âm và cách sửa

Với danh sách đã xếp của ví dụ:

```text
[FT103, FT101, FT110, FT105, FT108, FT102]
```

- `ranked[-1]` là phần tử cuối.
- `ranked[:-1]` là tất cả phần tử trừ phần tử cuối, nên `k = -1` trả về 5 mã.
- `ranked[:0]` là list rỗng.

Cần kiểm tra `k` ở đầu hàm `cheapest`, trước khi sắp xếp và cắt list:

```python
if k <= 0:
    return []
```

## 6. Dùng sorted thay thế

Có. `sorted(trips, key=lambda t: t[1])` giữ tính ổn định: Python bảo toàn thứ tự tương đối của các phần tử có cùng khóa. Vì `trips` ban đầu đã theo giờ tăng dần, các chuyến cùng giá vẫn theo giờ sớm trước. `sorted()` cũng trả về list mới, không sửa list đầu vào.

## 7. Độ phức tạp và ý tưởng khi k nhỏ

- `merge_sort_by` thực hiện thời gian `O(n log n)`.
- Danh sách kết quả và các list trộn cần bộ nhớ phụ `O(n)`; ngăn xếp đệ quy `O(log n)`. Vì vậy, bộ nhớ phụ tổng thể là `O(n)`.
- `cheapest` hiện sắp xếp toàn bộ n chuyến rồi lấy k phần tử đầu, nên thời gian vẫn là `O(n log n)`.
- Nếu k rất nhỏ so với n, có thể dùng một cấu trúc heap giới hạn chỉ giữ k chuyến tốt nhất trong lúc duyệt dữ liệu. Ý tưởng này có thể giảm thời gian xuống khoảng `O(n log k)` và bộ nhớ giữ kết quả xuống `O(k)`; cần dùng thêm thứ tự ban đầu làm tiêu chí phụ để giữ quy tắc cùng giá thì chuyến sớm trước.

## 8. Bộ dữ liệu thử

Các ca thử bổ sung (ngoài 5 test có sẵn):

| Dữ liệu đầu vào | k | Kết quả mong đợi | Kết quả thực tế |
|---|---:|---|---|
| Sáu chuyến mẫu | 0 | `[]` | `[]` |
| Sáu chuyến mẫu | 10 | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` |
| `[]` | 3 | `[]` | `[]` |
| `[('05:30', 250, 'A'), ('06:30', 250, 'B'), ('07:00', 250, 'C')]` | 3 | `['A', 'B', 'C']` | `['A', 'B', 'C']` |

Kết quả chạy thực tế sau khi sửa:

```text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến
```

Các bộ dữ liệu bổ sung được chạy trực tiếp bằng Python; cả bốn kết quả thực tế đều trùng với kết quả mong đợi.
