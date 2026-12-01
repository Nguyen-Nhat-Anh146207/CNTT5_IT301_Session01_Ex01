# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

- Danh sách `today` có 4 đơn (`len(orders) = 4`), nên `len(orders) - 1 = 3`.
- Điều kiện `while i < len(orders) - 1` (tức `i < 3`) chỉ cho biến `i` chạy qua các giá trị: `0`, `1`, `2`.
- Đơn ở vị trí cuối cùng (`i = 3`, mã `DH1004`, trạng thái `"Đang giao"`) không bao giờ được xét.

## 2. Bảng chạy tay lần tra DH0903

(Chạy mã ban đầu trên danh sách `week` gồm 3 đơn, điều kiện `i < 2`; trước vòng lặp `i = 0`, `checked = 0`.)

| Lượt | i | checked | Đơn đang xét | Ghi chú |
|---|---|---|---|---|
| 1 | 1 | 1 | `week[0]` (`DH0901`, `Đã giao`) | Không phải `Đã hủy`, `checked` tăng lên 1; khác `DH0903`, `i` tăng lên 1 |
| 2 | 1 | 1 | `week[1]` (`DH0902`, `Đã hủy`) | Gặp `status == "Đã hủy"` nên chạy `continue`, bỏ qua `checked += 1` và `i += 1` |
| 3 | 1 | 1 | `week[1]` (`DH0902`, `Đã hủy`) | Vẫn xét `week[1]`, tiếp tục `continue`, `i` và `checked` không đổi |

- **Từ lượt nào trở đi giá trị của `i` không còn thay đổi:** Từ lượt 2 trở đi (giá trị `i` kẹt mãi ở `1`).
- **Vì sao vòng lặp không dừng:** Khi `i = 1` gặp đơn `DH0902` có trạng thái `"Đã hủy"`, câu lệnh `continue` nhảy ngay về đầu vòng lặp `while` mà bỏ qua dòng `i += 1` ở cuối thân vòng lặp. Vì `i` mãi bằng `1` và điều kiện `1 < 2` luôn đúng nên vòng lặp lặp vô hạn.

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

- Dòng lệnh làm vòng lặp bỏ qua `i += 1` là câu lệnh `continue` (dòng 11 trong mã nguồn ban đầu, bên trong khối `if orders[i]["status"] == "Đã hủy":`).
- Viết lại vòng lặp sao cho ở mọi lượt `i` đều tăng (trừ khi đã tìm thấy đơn hợp lệ và `return`), đồng thời sửa luôn điều kiện dừng thành `i < len(orders)` và cộng `checked` cho cả đơn đã hủy:

```python
while i < len(orders):
    checked += 1
    if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
        return i, checked
    i += 1
```

## 4. Đơn đã hủy có được cộng vào checked không

- **Không.** Trong mã hiện tại, khối `if orders[i]["status"] == "Đã hủy": continue` nằm trước dòng `checked += 1`. Khi gặp đơn `"Đã hủy"`, lệnh `continue` làm vòng lặp quay lại đầu ngay lập tức nên `checked += 1` bị bỏ qua, không đúng với quy ước "mỗi đơn được đọc tính là 1, kể cả đơn bị bỏ qua".

## 5. Tra mã DH0902 phải trả về gì

- Tra mã `DH0902` trên danh sách `week` phải trả về `(None, 3)`.
- **Không được trả về vị trí `1` vì:** theo quy tắc nghiệp vụ, đơn có trạng thái `"Đã hủy"` được coi như không có. Khi gặp `DH0902` ở vị trí `1`, hàm phải bỏ qua đơn này và tiếp tục xét hết phần còn lại của danh sách (tổng cộng 3 đơn), cuối cùng trả về `(None, 3)`.

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

Khi danh sách có `n` đơn (`n >= 1`):
- **Trường hợp tốt nhất:** xét `1` đơn (khi đơn đầu tiên ở vị trí `0` không bị hủy và có mã trùng với mã cần tìm). *(Nếu danh sách rỗng `n = 0`, số đơn đã xét là `0`.)*
- **Trường hợp xấu nhất:** xét `n` đơn.
- **Trường hợp xấu nhất xảy ra khi:**
  - Đơn cần tìm nằm ở vị trí cuối cùng của danh sách (`n - 1`) và không bị hủy, hoặc
  - Mã cần tìm không có trong danh sách (hoặc có nhưng đơn đó đang ở trạng thái `"Đã hủy"`), khiến hàm phải duyệt hết toàn bộ `n` đơn.

## 7. Ba bộ dữ liệu thử

| Bộ | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Mã có | `orders = today`, `code = "DH1004"` | `(3, 4)` | `(3, 4)` |
| Mã không có | `orders = today`, `code = "DH9999"` | `(None, 4)` | `(None, 4)` |
| Danh sách rỗng | `orders = []`, `code = "DH1001"` | `(None, 0)` | `(None, 0)` |
