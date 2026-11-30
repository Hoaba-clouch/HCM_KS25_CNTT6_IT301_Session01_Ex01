# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Danh sách `today` có `len(orders) = 4`, nên `len(orders) - 1 = 3`.
- Điều kiện `i < len(orders) - 1` (`i < 3`) chỉ cho biến `i` chạy qua các giá trị: `0`, `1`, `2`.
- Đơn ở vị trí cuối cùng (`i = 3`), tức `{"code": "DH1004", "status": "Đang giao"}`, không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

Danh sách `week` có `len(orders) = 3` (`len(orders) - 1 = 2`). Trạng thái ban đầu trước khi vào vòng lặp: `i = 0`, `checked = 0`.

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `orders[0]` (`DH0901`, `Đã giao`) | Không phải `"Đã hủy"`, tăng `checked = 1`; mã khác `DH0903` nên tăng `i = 1`. |
| 2 | 1 | 1 | `orders[1]` (`DH0902`, `Đã hủy`) | Gặp `continue` nên nhảy sang lượt mới, bỏ qua `checked += 1` và `i += 1`. |
| 3 | 1 | 1 | `orders[1]` (`DH0902`, `Đã hủy`) | Vẫn `i = 1 < 2`, tiếp tục gặp `continue`, `i` và `checked` giữ nguyên. |

- Từ **lượt 2** trở đi, giá trị của `i` không còn thay đổi (luôn bằng `1`).
- **Vì sao vòng lặp không dừng:** Vì `i` bị kẹt mãi ở `1` (luôn nhỏ hơn `len(orders) - 1 = 2`), nên điều kiện `while i < len(orders) - 1` luôn đúng ở mọi lượt tiếp theo và vòng lặp chạy vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh `continue` trong nhánh `if orders[i]["status"] == "Đã hủy":` đã làm vòng lặp quay về đầu vòng lặp mà bỏ qua lệnh `i += 1`.
- Cách viết lại thân vòng lặp (kèm sửa điều kiện biên và giá trị trả về khi không thấy) để ở mọi lượt `i` đều tăng khi chưa `return`:

```python
    while i < len(orders):
        checked += 1
        if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
            return i, checked
        i += 1
    return None, checked
```

## 4. Đơn đã hủy có được cộng vào checked không

- **Không.** Trong mã hiện tại, lệnh `checked += 1` nằm sau khối `if orders[i]["status"] == "Đã hủy": continue`. Khi gặp đơn đã hủy, `continue` bỏ qua lệnh `checked += 1`, nên đơn đã hủy không được tính vào `checked`.

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` trên danh sách `week` phải trả về `(None, 3)`.
- Không được trả về vị trí `1` vì theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` được coi như không tồn tại; hàm phải bỏ qua đơn này, tiếp tục duyệt hết phần còn lại của danh sách (xét tổng cộng 3 đơn) và trả về `None` cho vị trí.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Với danh sách có `n` đơn (`n >= 1`; nếu `n = 0` thì hàm trả về `(None, 0)` với 0 đơn đã xét):

- **Trường hợp tốt nhất:** `1` đơn đã xét (`O(1)`), xảy ra khi đơn cần tìm nằm ở vị trí đầu tiên (`i = 0`) và không có trạng thái `"Đã hủy"`.
- **Trường hợp xấu nhất:** `n` đơn đã xét (`O(n)`), xảy ra khi đơn cần tìm nằm ở vị trí cuối cùng (`i = n - 1`), hoặc mã cần tìm không có trong danh sách, hoặc đơn có mã đó mang trạng thái `"Đã hủy"` (khiến hàm vẫn phải duyệt hết cả `n` đơn).

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `find_order(today, "DH1004")` (mã ở cuối) và `find_order(week, "DH0903")` (sau đơn đã hủy) | `(3, 4)` và `(2, 3)` | `(3, 4)` và `(2, 3)` |
| Mã không có | `find_order(today, "DH9999")` và `find_order(week, "DH0902")` (đơn đã hủy) | `(None, 4)` và `(None, 3)` | `(None, 4)` và `(None, 3)` |
| Danh sách rỗng | `find_order([], "DH1001")` | `(None, 0)` | `(None, 0)` |
