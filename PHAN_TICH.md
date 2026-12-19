# Phân tích lỗi: gom chuyến theo quận

## 1. Chạy tay kịch bản (mã hiện tại)

Khởi tạo mã cũ: `groups = dict.fromkeys(["Ba Đình", "Cầu Giấy", "Hai Bà Trưng"], [])` -> cả 3 khóa cùng trỏ tới **một list duy nhất** `L0 = []`.

| Chuyến | `groups` sau chuyến |
|---|---|
| `("CX101", "Ba Đình")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` cùng là `['CX101']` |
| `("CX102", "Cầu Giấy")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` cùng là `['CX101', 'CX102']` |
| `("CX103", "Ba Đình")` | `Ba Đình`, `Cầu Giấy`, `Hai Bà Trưng` cùng là `['CX101', 'CX102', 'CX103']` |
| `("CX104", "Long Biên")` | 3 quận trên là `['CX101', 'CX102', 'CX103']`; `Khác` -> `['CX104']` |
| `("CX105", "Cầu Giấy")` | 3 quận trên là `['CX101', 'CX102', 'CX103', 'CX105']`; `Khác` -> `['CX104']` |
| `("CX106", "Ba Đình")` | 3 quận trên là `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `Khác` -> `['CX104']` |
| `("CX107", "Gia Lâm")` | 3 quận trên là `['CX101', 'CX102', 'CX103', 'CX105', 'CX106']`; `Khác` -> `['CX107']` (ghi đè mất `'CX104'`) |

- **Số đối tượng list khác nhau trong `groups` cuối cùng:** chỉ có **2 đối tượng list khác nhau** (3 quận được theo dõi trỏ chung 1 list `L0`, còn `"Khác"` trỏ tới 1 list riêng).
- **Kiểm chứng bằng `id(...)`:** trên mã cũ, `id(groups["Ba Đình"]) == id(groups["Cầu Giấy"]) == id(groups["Hai Bà Trưng"])` cho `True`, và `len({id(v) for v in groups.values()}) == 2` (sau khi sửa phải là `4`, mỗi khóa một `id` khác nhau).

## 2. Vì sao các quận dùng chung list

- Trong `dict.fromkeys(districts, [])`, biểu thức `[]` chỉ được **đánh giá đúng một lần** trước khi gọi `fromkeys`, tạo ra duy nhất **một** đối tượng list rỗng trong bộ nhớ rồi gán cùng tham chiếu đó cho mọi khóa trong `districts`. Vì `list` là kiểu khả biến (mutable), gọi `.append(code)` trên một quận sẽ sửa luôn list mà mọi quận khác đang trỏ vào.
- **Cách khởi tạo đúng để mỗi quận có list riêng:**
  ```python
  groups = {district: [] for district in districts}
  ```

## 3. Lỗi của khóa "Khác"

- Dòng gây lỗi là dòng 13: `groups["Khác"] = [code]`. Mỗi khi gặp một chuyến ngoài danh sách quận theo dõi, lệnh gán này **tạo list mới chứa mỗi `code` rồi ghi đè** lên giá trị cũ của `groups["Khác"]`, nên sau cùng `"Khác"` chỉ còn chuyến cuối cùng (`'CX107'`).
- **Cách sửa:**
  - Dùng `setdefault`: `groups.setdefault("Khác", []).append(code)`
  - Hoặc dùng `if`:
    ```python
    if "Khác" not in groups:
        groups["Khác"] = []
    groups["Khác"].append(code)
    ```
- **So sánh độ phức tạp:** Cả hai cách đều có độ phức tạp trung bình **`O(1)`** cho mỗi chuyến (tra cứu khóa trong bảng băm + `append` vào cuối list).

## 4. max(groups, key=len) so sánh gì

- Khi duyệt `groups` (một `dict`), `max(groups, key=len)` duyệt qua các **khóa (tên quận là chuỗi `str`)** và gọi `len(district)` — tức so sánh **độ dài tên quận (số ký tự)** chứ không phải số chuyến `len(groups[district])`!
- Trong kịch bản: `len("Ba Đình") = 7`, `len("Cầu Giấy") = 8`, `len("Hai Bà Trưng") = 12`, `len("Khác") = 4`. Vì `"Hai Bà Trưng"` dài nhất (12 ký tự) nên bị chọn nhầm dù thực tế có `0` chuyến!
- **Viết lại `busiest` bằng một vòng lặp:**
  ```python
  def busiest(groups):
      if not groups:
          return None
      best_district = None
      best_count = -1
      for district, codes in groups.items():
          if len(codes) > best_count:
              best_count = len(codes)
              best_district = district
      return best_district
  ```

## 5. Quy tắc khi bằng nhau

- Nếu đổi điều kiện từ `>` sang `>=`, mỗi khi gặp quận phía sau có cùng số chuyến với `best_count`, `best_district` sẽ bị ghi đè, nên hàm sẽ chọn **quận đứng sau cùng** thay vì quận đứng trước.
- **Vì sao đặc tả cần quy tắc rõ ràng khi bằng nhau:** để hành vi chương trình **xác định (deterministic)**, nhất quán giữa các cách cài đặt và kiểm thử được tự động (trưởng ca luôn biết trước quận nào được ưu tiên điều xe khi số chuyến bằng nhau).

## 6. Độ phức tạp

Với `n` chuyến (`len(trips)`) và `k` quận theo dõi (`len(districts)`):
- **`group_by_district` sau khi sửa:** khởi tạo `dict` tốn `O(k)`; duyệt `n` chuyến, mỗi chuyến tra cứu `district in groups` (`O(1)` trung bình) và `.append(code)` (`O(1)` khấu hao) -> tổng thời gian trung bình **`O(n + k)`**, bộ nhớ phụ **`O(n + k)`**.
- **`busiest(groups)`:** duyệt tối đa `k + 1` khóa -> **`O(k)`** thời gian, **`O(1)`** bộ nhớ phụ.
- **Vì sao kiểm tra `district in groups` mà không kiểm tra `district in districts`:**
  - `district in groups` là tra cứu trên `dict` (bảng băm) tốn **`O(1)` trung bình**.
  - `district in districts` là tìm tuần tự trên `list` tốn **`O(k)`** cho mỗi chuyến -> tổng thời gian thành **`O(n · k)`**, chậm đi nhiều lần khi `k` và `n` lớn.

## 7. Thứ tự khóa

- Từ Python 3.7 trở đi, `dict` giữ nguyên **thứ tự chèn khóa**.
- Trong `group_by_district`, ta chèn trước toàn bộ các quận của `districts` theo đúng thứ tự truyền vào; khóa `"Khác"` chỉ được chèn sau đó (khi xuất hiện chuyến đầu tiên ngoài `districts`). Do đó thứ tự khóa luôn là `[các quận theo thứ tự của districts]` rồi tới `"Khác"` (nếu có) mà **không cần sắp xếp**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Không có chuyến: `trips=[]`, `districts=["Ba Đình", "Cầu Giấy"]` | `{"Ba Đình": [], "Cầu Giấy": []}`; `busiest` -> `"Ba Đình"` | `{"Ba Đình": [], "Cầu Giấy": []}`; `"Ba Đình"` |
| Mọi chuyến ngoài danh sách: `[("CX1", "Long Biên"), ("CX2", "Gia Lâm")]`, `["Ba Đình"]` | `{"Ba Đình": [], "Khác": ["CX1", "CX2"]}`; `busiest` -> `"Khác"` | `{"Ba Đình": [], "Khác": ["CX1", "CX2"]}`; `"Khác"` |
| Danh sách quận rỗng: `[("CX1", "Ba Đình")]`, `[]` và `busiest({})` | `{"Khác": ["CX1"]}`; `busiest({})` -> `None` | `{"Khác": ["CX1"]}`; `None` |
| Hai quận bằng số chuyến: `{"Tây Hồ": ["A"], "Hoàn Kiếm": ["B"], "Bắc Từ Liêm": []}` | `busiest` -> `"Tây Hồ"` (đứng trước) | `"Tây Hồ"` |
| Quận tên dài nhất nhưng ít chuyến nhất: `{"Ba Đình": ["A", "B"], "Hai Bà Trưng": ["C"]}` | `busiest` -> `"Ba Đình"` (2 chuyến > 1 chuyến) | `"Ba Đình"` |
