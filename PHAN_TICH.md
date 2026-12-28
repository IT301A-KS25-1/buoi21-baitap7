# Phân tích lỗi: tra mọi đơn của một khách

## 1. Chạy tay insert_position(keys, "KH03"), mã hiện tại

Danh sách:

```python
keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]
```

Mã cần tìm: `KH03`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 7 | Bằng target nên return 3 |

Kết quả hiện tại: `3`.

Kết quả đúng: `1`.

## 2. Lỗi làm thiếu đơn

Dòng gây lỗi:

```python
if keys[mid] == target:
    return mid
```

Khi gặp mã bằng target, chương trình trả về ngay mà không tìm tiếp bên trái.

Lỗi trái với bước B3 của giải thuật. Khi `keys[mid] >= target`, phải cập nhật `ket_qua = mid` và tiếp tục tìm bên trái bằng `hi = mid - 1`.

Khách KH01 vẫn đúng vì chỉ có một đơn, vị trí tìm thấy cũng chính là vị trí đầu tiên của khách đó.

## 3. Chạy tay orders_of(orders, "KH07"), mã hiện tại

Danh sách:

```python
keys = ["KH01", "KH03", "KH03", "KH03", "KH05", "KH07", "KH07"]
```

Hàm `insert_position()` trả về `i = 5`.

| Vòng | i | keys[i] | Quyết định |
|---|---:|---|---|
| 1 | 5 | KH07 | Lấy GH10160, tăng i = 6 |
| 2 | 6 | KH07 | Lấy GH10194, tăng i = 7 |
| 3 | 7 | Không đọc được | Phát sinh IndexError |

Lần đọc gây lỗi là `keys[i]` khi `i = 7`, vì list chỉ có các chỉ số từ 0 đến 6.

## 4. Lỗi IndexError và điều kiện while đúng

Điều kiện cũ:

```python
while keys[i] == customer:
```

Điều kiện đúng:

```python
while i < len(keys) and keys[i] == customer:
```

Lỗi xảy ra vì khách KH07 nằm ở cuối list. Sau khi lấy hết đơn, `i` tăng lên 7 và vượt quá chỉ số cuối cùng.

Thứ tự hai vế quan trọng vì Python kiểm tra từ trái sang phải:

- `i < len(keys)`: kiểm tra chỉ số còn hợp lệ.
- `keys[i] == customer`: chỉ đọc phần tử khi chỉ số hợp lệ.

Nếu vế đầu sai, Python không kiểm tra vế sau nhờ cơ chế đánh giá ngắn mạch của `and`.

## 5. Chạy tay bản đã sửa

Tìm `insert_position(keys, "KH03")`.

Khởi tạo: `lo = 0`, `hi = 6`, `ket_qua = 7`.

| Vòng | lo | hi | mid | keys[mid] | ket_qua | Quyết định |
|---|---:|---:|---:|---|---:|---|
| 1 | 0 | 6 | 3 | KH03 | 3 | Bằng target, lưu 3 và tìm bên trái, hi = 2 |
| 2 | 0 | 2 | 1 | KH03 | 1 | Bằng target, lưu 1 và tìm bên trái, hi = 0 |
| 3 | 0 | 0 | 0 | KH01 | 1 | Nhỏ hơn target, lo = 1 |

Vòng lặp dừng vì `lo = 1`, `hi = 0`, tức `lo > hi`.

Kết quả trả về: `1`, đúng là vị trí đầu tiên của KH03.

## 6. Số bước của orders_of

Gọi:

- n là tổng số đơn hàng.
- k là số đơn của khách cần tìm.

Độ phức tạp:

- Tạo list `keys`: O(n).
- Tìm vị trí đầu tiên bằng tìm kiếm nhị phân: O(log n).
- Lấy k đơn của khách: O(k).

Tổng thời gian:

`O(n + log n + k) = O(n + k)`.

Bộ nhớ phụ: O(n) do tạo list `keys` và list `result`.

Nếu đã có sẵn list `keys`, thời gian tìm và lấy đơn là `O(log n + k)`.

So với duyệt toàn bộ list O(n), cách tìm nhị phân có lợi khi đã có sẵn keys và khách chỉ có ít đơn.

## 7. Đếm số đơn bằng hai lần tìm nhị phân

Sử dụng hai lần tìm kiếm nhị phân:

- Lần 1: Tìm vị trí đầu tiên có mã khách `>= customer`, gọi là `left`.
- Lần 2: Tìm vị trí đầu tiên có mã khách `> customer`, gọi là `right`.

Công thức:

`Số đơn = right - left`.

Cách này không cần duyệt từng đơn để đếm.

Độ phức tạp thời gian: `O(log n)` nếu đã có sẵn list keys.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `orders = []`, tìm KH03 | `[]` | `[]` |
| KH01 nhỏ hơn mọi mã trong list KH03 | `[]` | `[]` |
| KH99 lớn hơn mọi mã trong list KH01, KH03 | `[]` | `[]` |
| KH03 có 3 đơn ở giữa list | `['GH10047', 'GH10052', 'GH10088']` | `['GH10047', 'GH10052', 'GH10088']` |
| KH07 có 2 đơn ở cuối list | `['GH10160', 'GH10194']` | `['GH10160', 'GH10194']` |

### Dữ liệu kiểm thử cụ thể

**Bộ 1: List rỗng**

```python
orders_of([], "KH03")
```

Kết quả: `[]`.

**Bộ 2: Khách nhỏ hơn mọi mã**

```python
orders_of([
    ("KH03", "GH10047"),
    ("KH03", "GH10052")
], "KH01")
```

Kết quả: `[]`.

**Bộ 3: Khách lớn hơn mọi mã**

```python
orders_of([
    ("KH01", "GH10021"),
    ("KH03", "GH10047")
], "KH99")
```

Kết quả: `[]`.

**Bộ 4: Khách có nhiều đơn ở giữa**

```python
orders_of([
    ("KH01", "GH10021"),
    ("KH03", "GH10047"),
    ("KH03", "GH10052"),
    ("KH03", "GH10088"),
    ("KH05", "GH10113")
], "KH03")
```

Kết quả:

```python
["GH10047", "GH10052", "GH10088"]
```

**Bộ 5: Khách có nhiều đơn ở cuối**

```python
orders_of([
    ("KH01", "GH10021"),
    ("KH03", "GH10047"),
    ("KH05", "GH10113"),
    ("KH07", "GH10160"),
    ("KH07", "GH10194")
], "KH07")
```

Kết quả:

```python
["GH10160", "GH10194"]
```

