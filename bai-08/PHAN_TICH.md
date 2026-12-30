# Phân tích lỗi: doanh thu theo khoảng ngày

## 1. Mảng cộng dồn và phép trừ hiện tại (ngày 3 đến 5)

Với `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`, mảng cộng dồn `prefix` có độ dài 11 là:

`[0, 42, 80, 131, 191, 266, 346, 393, 432, 487, 550]`

Với truy vấn **ngày 3 đến 5** (`first_day = 3, last_day = 5`), mã hiện tại tính:

`prefix[5] - prefix[3] = 266 - 131 = 135`

Phép trừ này tương ứng với đoạn `revenue[3:5]`, tức thực chất chỉ cộng **ngày 4 và ngày 5** (`60 + 75 = 135`), bị thiếu doanh thu của **ngày 3** (`51`).

## 2. Đổi ngày sang vị trí

Vì trên lịch ngày đếm từ 1 và tính cả hai đầu, còn `revenue` đánh chỉ số từ 0 nên ngày `d` nằm ở vị trí `d - 1`.

| Trên lịch | Đoạn revenue[lo:hi] | Phép trừ |
|---|---|---|
| ngày 3 đến 5 | `revenue[2:5]` (`lo = 2, hi = 5`) | `prefix[5] - prefix[2]` |
| ngày first_day đến last_day | `revenue[first_day - 1 : last_day]` | `prefix[last_day] - prefix[first_day - 1]` |

## 3. Khoảng một ngày

- Mọi khoảng một ngày có `first_day == last_day` (gọi là `d`). Mã hiện tại thực hiện `prefix[d] - prefix[d]`, kết quả luôn bằng `0`.
- Sau khi sửa, `period_total(prefix, 1, 1)` trừ hai phần tử `prefix[1] - prefix[0] = 42 - 0 = 42`.

## 4. Không truy cập ngoài mảng

Mảng `prefix` có độ dài `n + 1`, các chỉ số hợp lệ từ `0` đến `n`. Khi `1 <= first_day <= last_day <= n`:
- `0 <= first_day - 1 <= n - 1` → luôn nằm trong mảng.
- `1 <= last_day <= n` → luôn nằm trong mảng.

Do đó công thức `prefix[last_day] - prefix[first_day - 1]` không bao giờ truy cập ngoài mảng. Khi `first_day = 1`, phần tử bị trừ được dùng là **`prefix[0]`** (có giá trị `0`).

## 5. Vì sao chậm

- **Dòng gây chậm:** `prefix = build_prefix(revenue)` đặt **bên trong** vòng lặp `for first_day, last_day in queries:` của hàm `answer_all`.
- Với `20.000` ngày và `20.000` câu hỏi:
  - **Mã hiện tại:** dựng lại `prefix` 20.000 lần, tốn khoảng `20.000 × 20.000 = 400.000.000` (400 triệu) phép cộng.
  - **Sau khi sửa:** đưa `prefix = build_prefix(revenue)` ra ngoài vòng lặp để dựng đúng 1 lần, chỉ còn `20.000` phép cộng (cùng `20.000` phép trừ khi trả lời câu hỏi).

## 6. Khi dữ liệu thay đổi

Nếu doanh thu của một ngày bị sửa sau khi đã dựng mảng `prefix`, các phần tử trong `prefix` không tự cập nhật. Mọi câu hỏi có khoảng ngày chứa ngày bị sửa (`first_day <= ngày_sửa <= last_day`) đều trả về **kết quả cũ (sai)**. Khi đó cần dựng lại `prefix` trước khi truy vấn.

## 7. Độ phức tạp trước và sau khi sửa

Gọi `n` là số ngày (`len(revenue)`) và `q` là số câu hỏi (`len(queries)`):
- **Trước khi sửa:** `O(q × n)` (mỗi câu hỏi dựng lại mảng mất `O(n)`).
- **Sau khi sửa:** `O(n + q)` (dựng mảng 1 lần mất `O(n)`, trả lời `q` câu hỏi mỗi câu mất `O(1)`).

## 8. Bộ dữ liệu thử

Chạy trên `revenue = [42, 38, 51, 60, 75, 80, 47, 39, 55, 63]`:

| Câu hỏi | Kết quả mong đợi (cộng tay) | Kết quả sau khi sửa |
|---|---|---|
| Một ngày đầu: `[(1, 1)]` | `["Ngày 1 đến 1: 42 triệu đồng"]` | `["Ngày 1 đến 1: 42 triệu đồng"]` |
| Một ngày cuối: `[(10, 10)]` | `["Ngày 10 đến 10: 63 triệu đồng"]` | `["Ngày 10 đến 10: 63 triệu đồng"]` |
| Cả kỳ: `[(1, 10)]` | `["Ngày 1 đến 10: 550 triệu đồng"]` | `["Ngày 1 đến 10: 550 triệu đồng"]` |
| Hai ngày liền nhau: `[(3, 4)]` | `["Ngày 3 đến 4: 111 triệu đồng"]` (`51 + 60`) | `["Ngày 3 đến 4: 111 triệu đồng"]` |
| Danh sách câu hỏi rỗng: `[]` | `[]` | `[]` |
