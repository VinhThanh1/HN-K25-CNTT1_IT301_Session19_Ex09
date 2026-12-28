# Phân tích và thiết kế: tra cứu hàng loạt mã vận đơn

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `is_strictly_sorted` | `codes`: list các chuỗi mã vận đơn | `True` nếu mọi cặp liền kề thỏa `codes[i - 1] < codes[i]` | List rỗng hoặc có 1 mã trả `True`; list giảm thứ tự hoặc có phần tử trùng trả `False` |
| `find_code` | `codes`: list chuỗi đã tăng ngặt; `code`: chuỗi cần tìm | Tuple `(vị_trí, số_bước)` nếu tìm thấy; `(None, số_bước)` nếu không có | List rỗng trả `(None, 0)`; list một mã tìm thấy trả `(0, 1)`; mã nhỏ hơn/lớn hơn toàn bộ list trả `None` cùng số lần đã xét `codes[mid]` |
| `lookup_report` | `codes`: list mã; `queries`: list chuỗi mã cần tra | List chuỗi báo cáo cho từng truy vấn không rỗng, sau cùng là dòng tổng | List mã không tăng ngặt hoặc có mã trùng trả duy nhất thông báo lỗi; truy vấn rỗng sau chuẩn hóa in `(trống): bỏ qua` và không tính lượt; `codes=[]` thì truy vấn hợp lệ đều không có với 0 bước; `queries=[]` chỉ có dòng tổng 0 lượt |

`normalize(code)` là hàm có sẵn: xóa khoảng trắng ở hai đầu và chuyển mã thành chữ hoa. Vì vậy `" gh10021 "` được tra và in thành `GH10021`.

## 2. Giải thuật find_code và lưu đồ

**Các bước tìm kiếm nhị phân:**

- B1: Gán `left = 0`, `right = len(codes) - 1`, `steps = 0`.
- B2: Nếu `left > right`, kết thúc và trả `(None, steps)`.
- B3: Tính `mid = (left + right) // 2`.
- B4: Tăng `steps` lên 1 vì vừa xét `codes[mid]`.
- B5: Nếu `codes[mid] == code`, trả `(mid, steps)`.
- B6: Nếu `codes[mid] < code`, bỏ nửa trái và gán `left = mid + 1`.
- B7: Ngược lại, bỏ nửa phải và gán `right = mid - 1`; quay lại B2.

**Lưu đồ:**

```mermaid
flowchart TD
    A([Bắt đầu]) --> B["left = 0; right = n - 1; steps = 0"]
    B --> C{"left <= right?"}
    C -- Không --> D["Trả (None, steps)"]
    C -- Có --> E["mid = (left + right) // 2"]
    E --> F["steps = steps + 1; xét codes[mid]"]
    F --> G{"codes[mid] == code?"}
    G -- Có --> H["Trả (mid, steps)"]
    G -- Không --> I{"codes[mid] < code?"}
    I -- Có --> J["left = mid + 1"]
    I -- Không --> K["right = mid - 1"]
    J --> C
    K --> C
    D --> L([Kết thúc])
    H --> L
```

Số bước chỉ tăng khi thực sự xét `codes[mid]`. Không tính các phép so sánh `left <= right` hoặc phép tính `mid`.

## 3. Chạy tay tra GH10230

List ban đầu:

`["GH10021", "GH10047", "GH10052", "GH10088", "GH10113", "GH10160", "GH10194", "GH10230"]`

| Lần | `left` | `right` | `mid` | `codes[mid]` | So sánh và cập nhật |
|---:|---:|---:|---:|---|---|
| 1 | 0 | 7 | 3 | `GH10088` | Nhỏ hơn `GH10230`, đặt `left = 4` |
| 2 | 4 | 7 | 5 | `GH10160` | Nhỏ hơn `GH10230`, đặt `left = 6` |
| 3 | 6 | 7 | 6 | `GH10194` | Nhỏ hơn `GH10230`, đặt `left = 7` |
| 4 | 7 | 7 | 7 | `GH10230` | Bằng mã cần tìm, dừng |

Kết quả: `(7, 4)` — tìm thấy tại vị trí 7 sau 4 lần xét `codes[mid]`.

## 4. Kiểm tra thứ tự một lần hay từng lượt

Gọi `n` là số mã trong danh sách và `q` là số truy vấn không rỗng.

- **Kiểm tra một lần khi nạp:** `is_strictly_sorted` duyệt tối đa `n - 1` cặp liền kề, chi phí `O(n)`. Sau đó mỗi truy vấn tìm nhị phân `O(log n)`. Tổng chi phí `O(n + q log n)`.
- **Kiểm tra lại ở mỗi lượt tra:** mỗi lần kiểm tra thứ tự tốn `O(n)`, lặp `q` lần tốn `O(qn)`, chưa kể tìm kiếm. Tổng `O(qn + q log n)`, xấp xỉ `O(qn)`.

Với `n = 100.000`, `q = 10.000`, kiểm tra một lần chỉ cần khoảng 100.000 bước kiểm tra liền kề. Kiểm tra lại từng lượt có thể cần gần 1.000.000.000 bước kiểm tra. Vì danh sách không thay đổi trong suốt một đợt tra cứu, kiểm tra một lần trước khi xử lý truy vấn vừa an toàn vừa tiết kiệm.

## 5. Bộ dữ liệu thử

Các kết quả mong đợi dưới đây được tính theo quy tắc: mã được chuẩn hóa trước khi tra; mỗi lần xét `codes[mid]` tính 1 bước; mã rỗng không tính lượt; mã không có trong list có số bước tuần tự bằng `len(codes)`.

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `codes=CODES`, `queries=["GH10088", " gh10021 ", "GH10230", "GH10100", "  "]` | `GH10088` vị trí 3/1 bước; `GH10021` vị trí 0/3 bước; `GH10230` vị trí 7/4 bước; `GH10100` không có/3 bước; dòng trống bỏ qua; tổng 4 lượt, 11 bước nhị phân, 21 bước tuần tự | Khớp hoàn toàn |
| `codes=["GH10047", "GH10021"]`, `queries=["GH10021"]` | `["Danh sách mã chưa xếp tăng dần hoặc có mã trùng"]` | Khớp hoàn toàn |
| `codes=["GH10021", "GH10021"]`, `queries=["GH10021"]` | `["Danh sách mã chưa xếp tăng dần hoặc có mã trùng"]` | Khớp hoàn toàn |
| `codes=[]`, `queries=["GH10021"]` | `["GH10021: không có, 0 bước", "Tổng: 1 lượt, 0 bước nhị phân, 0 bước tuần tự"]` | Khớp hoàn toàn |
| `codes=CODES`, `queries=[]` | `["Tổng: 0 lượt, 0 bước nhị phân, 0 bước tuần tự"]` | Khớp hoàn toàn |
| `codes=["GH10021"]`, `queries=["GH10021", "GH10000", "GH99999"]` | Tìm thấy mã đầu `(0, 1)`; hai mã ngoài biên đều không có và mỗi lượt tốn 1 bước; tổng 3 lượt, 3 bước nhị phân, 3 bước tuần tự | Khớp hoàn toàn |
| `codes=CODES`, `queries=["GH10021", "GH10230"]` | Hai mã ở hai đầu lần lượt có kết quả `(0, 3)` và `(7, 4)`; tổng 2 lượt, 7 bước nhị phân, 9 bước tuần tự | Khớp hoàn toàn |

**Kết quả kiểm thử tự động:** `pytest -q` — 5 test đạt, bao gồm kiểm thử dữ liệu lớn 100.000 mã và 10.000 lượt tra.

## 6. Độ phức tạp

Gọi `n` là số mã trong `codes`, `q` là số truy vấn không rỗng:

| Hàm | Thời gian | Giải thích |
|---|---|---|
| `is_strictly_sorted` | `O(n)` | Duyệt tối đa `n - 1` cặp liền kề |
| `find_code` | `O(log n)` | Mỗi bước loại bỏ khoảng một nửa phạm vi tìm kiếm |
| `lookup_report` | `O(n + q log n)` | Kiểm tra thứ tự một lần, sau đó tìm nhị phân cho từng truy vấn |

`lookup_report` cần `O(q)` bộ nhớ cho list báo cáo (không tính dữ liệu đầu vào). `find_code` dùng `O(1)` bộ nhớ phụ.

**Ước lượng với `n = 100.000`, `q = 10.000`:**

- Tìm nhị phân: tối đa khoảng `ceil(log2(100.000 + 1)) = 17` lần xét mỗi lượt; tối đa khoảng `170.000` bước cho 10.000 lượt.
- Tìm tuần tự: trung bình khoảng `n / 2 = 50.000` bước cho một lượt tìm thành công phân bố đều; 10.000 lượt tương đương khoảng `500.000.000` bước. Trường hợp không tìm thấy có thể phải xét đủ 100.000 mã mỗi lượt.

Như vậy, tìm kiếm nhị phân giảm số lần xét phần tử rất lớn so với tìm tuần tự. Việc kiểm tra thứ tự tăng ngặt trước khi tra cứu là điều kiện bắt buộc để kết quả tìm nhị phân đáng tin cậy.
