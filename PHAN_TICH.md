# Phân tích và thiết kế: kỳ nghỉ k đêm rẻ nhất

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `window_totals` | `nightly: list[int]`, `k: int` | `list[int]` dài `n - k + 1`, phần tử thứ `d` là tổng giá kỳ nghỉ nhận ngày `d` | • **Bẫy 2** (`k > n` hoặc `nightly == []`): `[]`.<br>• **Bẫy 3** (`k <= 0`): ném `ValueError("số đêm phải lớn hơn 0")`.<br>• **Bẫy 4**: `k = 1` trả bản sao bảng giá; `k = n` trả list 1 phần tử `[sum(nightly)]`. |
| `cheapest_stay` | `nightly: list[int]`, `k: int` | `tuple[int, int]` dạng `(ngày_nhận_phòng, tổng_giá)` rẻ nhất | • **Bẫy 1** (bằng giá): giữ ngày nhận phòng sớm nhất.<br>• **Bẫy 2** (`k > n` hoặc `nightly == []`): `None`.<br>• **Bẫy 3** (`k <= 0`): ném `ValueError("số đêm phải lớn hơn 0")`. |
| `stays_within` | `nightly: list[int]`, `k: int`, `budget: int` | `list[int]` ngày nhận phòng tăng dần có tổng `<= budget` | • **Bẫy 2**: `[]`.<br>• **Bẫy 3**: ném `ValueError("số đêm phải lớn hơn 0")`.<br>• Không kỳ nào vừa ngân sách: `[]`. |
| `stay_report` | `nightly: list[int]`, `k: int`, `budget: int` | `list[str]` gồm 2 dòng: dòng kỳ nghỉ rẻ nhất và dòng các ngày vừa ngân sách | • **Bẫy 2**: list 1 dòng `["{k} đêm: bảng giá chỉ có {len(nightly)} đêm"]`.<br>• **Bẫy 3**: ném `ValueError("số đêm phải lớn hơn 0")`.<br>• Không ngày vừa ngân sách: dòng 2 là `"Vừa ngân sách {budget}: nhận ngày không có ngày nào"`. |

## 2. Quy trình bốn bước

1. **Lời giải tính lại từ đầu (vét cạn):** với mỗi ngày nhận phòng `d` từ `0` đến `n - k`, gọi `sum(nightly[d : d + k])` để cộng lại toàn bộ `k` đêm.
2. **Phần việc lặp thừa:** hai kỳ nghỉ liền nhau (nhận ngày `d` và nhận ngày `d + 1`) dùng chung tới `k - 1` đêm ở giữa (`nightly[d + 1]` đến `nightly[d + k - 1]`). Cách vét cạn cộng lặp lại toàn bộ phần giao nhau này ở mỗi bước.
3. **Kỹ thuật bỏ phần lặp:** dùng **cửa sổ trượt kích thước cố định `k`** (Lesson 04): chỉ tính tổng cửa sổ đầu một lần, mỗi lần dời sang phải 1 ngày chỉ cộng thêm đêm mới `nightly[i]` và trừ đi đêm cũ `nightly[i - k]`.
4. **Cách đối chiếu:** so sánh kết quả của `window_totals`, `cheapest_stay`, `stays_within` với lời giải tính lại `[sum(a[i:i+k]) for i in range(len(a) - k + 1)]` trên nhiều bộ dữ liệu ngẫu nhiên (kể cả rỗng, bằng giá, `k = 1`, `k = n`, `k > n`).

## 3. Giải thuật `window_totals` và lưu đồ

### Giải thuật từng bước
- **B1:** Kiểm tra `if k <= 0`: báo `ValueError("số đêm phải lớn hơn 0")`.
- **B2:** Đặt `total_nights = len(nightly)`. Nếu `k > total_nights` thì trả `[]`.
- **B3:** Khởi tạo tổng cửa sổ đầu `current_total = sum(nightly[:k])` và `totals = [current_total]`.
- **B4:** Duyệt `i` từ `k` đến `total_nights - 1`:
  - Cập nhật `current_total = current_total + nightly[i] - nightly[i - k]`.
  - Thêm `current_total` vào `totals`.
- **B5:** Trả về `totals`.

### Lưu đồ
```text
[Bắt đầu]
   |
   v
<k <= 0?> --(Đúng)--> [Ném ValueError("số đêm phải lớn hơn 0")] --> [Kết thúc]
   |
 (Sai)
   v
<k > len(nightly)?> --(Đúng)--> [Trả []] --> [Kết thúc]
   |
 (Sai)
   v
[current_total = sum(nightly[:k]); totals = [current_total]; i = k]
   |
   v
<i < len(nightly)?> --(Sai)--> [Trả totals] --> [Kết thúc]
   |
 (Đúng)
   v
[current_total = current_total + nightly[i] - nightly[i - k]]
[totals.append(current_total); i = i + 1]
   |
   +--> (Quay lại kiểm tra i < len(nightly))