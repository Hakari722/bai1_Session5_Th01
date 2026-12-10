# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Không nhập thêm dữ liệu (nhận `bills` là `list` các số nguyên `int`) | Từng dòng đánh số `1. <money(bill)>` ... rồi dòng `Điểm: <p> - Hạng: <tier(p)>` | `Chưa có hóa đơn nào.` (khi `bills` rỗng); hóa đơn `< 10.000đ` được `0` điểm, đúng `10.000đ` được `1` điểm |
| 2. Thêm hóa đơn | Số tiền hóa đơn (`str` qua `input()`) | Thêm vào cuối `bills` và in `Đã thêm hóa đơn <money(tiền)>. Điểm mới: <p>.` | `Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000` (khi rỗng, không phải số nguyên, `< 1.000` hoặc `> 5.000.000`; lịch sử giữ nguyên) |
| 3. Đếm hóa đơn lớn | Ngưỡng số tiền (`str` qua `input()`) | In `Có <k> hóa đơn từ <money(ngưỡng)> trở lên.` (bằng ngưỡng cũng tính) | `Lỗi: Ngưỡng phải là số nguyên dương` (khi rỗng, không phải số nguyên, `<= 0`) |
| 4. Hóa đơn lớn nhất | Không nhập thêm dữ liệu (nhận `bills`) | In `Hóa đơn lớn nhất: <money(m)>` | `Chưa có hóa đơn nào.` (khi `bills` rỗng, `largest([])` trả về `None`) |
| Menu | Lựa chọn chức năng (`str` qua `input()`, kỳ vọng `"1"`–`"5"`) | Gọi chức năng `1`–`4`; chọn `"5"` in `Cảm ơn quý khách. Hẹn gặp lại!` và thoát vòng lặp | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (hỏi lại) |

## 2. Luồng chương trình

1. Khởi tạo lịch sử hóa đơn bằng `bills = make_bills()` (bản sao của `SAMPLE_BILLS` để không làm đổi dữ liệu mẫu gốc).
2. Vào vòng lặp `while True`: gọi `show_menu()` để in menu chính và đọc lựa chọn `choice = input("Chọn chức năng (1-5): ").strip()`.
3. Nếu `choice == "1"`: gọi `show_history(bills)` — nếu `bills` rỗng thì in `Chưa có hóa đơn nào.`; ngược lại duyệt in từng hóa đơn kèm số thứ tự, tính tổng điểm bằng `total_points(bills)` và suy ra hạng bằng `tier(points)` rồi in `Điểm: <p> - Hạng: <hạng>`.
4. Nếu `choice == "2"`: đọc chuỗi số tiền qua `input("Số tiền hóa đơn (đồng): ")`, gọi `add_bill(bills, amount_text)` để kiểm tra số nguyên trong đoạn `[1.000, 5.000.000]` trước khi `bills.append(amount)`; nếu hợp lệ thì tính điểm mới bằng `total_points(bills)` và in kết quả; nếu lỗi `ValueError` thì in `Lỗi: <thông báo>`, lịch sử giữ nguyên.
5. Nếu `choice == "3"`: gọi `count_menu(bills)` đọc chuỗi ngưỡng qua `input("Ngưỡng (đồng): ")`, kiểm tra số nguyên dương; nếu sai in `Lỗi: Ngưỡng phải là số nguyên dương`, ngược lại gọi `count_big(bills, threshold)` và in `Có <k> hóa đơn từ <money(threshold)> trở lên.`.
6. Nếu `choice == "4"`: gọi `largest(bills)` — nếu kết quả là `None` thì in `Chưa có hóa đơn nào.`, ngược lại in `Hóa đơn lớn nhất: <money(max_bill)>`.
7. Nếu `choice == "5"`: in `Cảm ơn quý khách. Hẹn gặp lại!` và `break` thoát vòng lặp.
8. Các lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và quay lại đầu vòng lặp.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `total_points(bills)` | `bills == []` -> trả về `0` | `(bills[0] // 10000) + total_points(bills[1:])` | Mỗi lần gọi cắt bỏ phần tử đầu (`bills[1:]`), độ dài danh sách giảm đi `1` nên chắc chắn tiến về `[]` |
| `count_big(bills, threshold)` | `bills == []` -> trả về `0` | `(1 if bills[0] >= threshold else 0) + count_big(bills[1:], threshold)` | Mỗi lần gọi truyền `bills[1:]`, độ dài danh sách giảm đi `1` nên chắc chắn tiến về `[]` |
| `largest(bills)` | `bills == []` -> trả về `None`; `len(bills) == 1` -> trả về `bills[0]` | `rest_max = largest(bills[1:])`; trả về `bills[0]` nếu `bills[0] >= rest_max` ngược lại `rest_max` | Với `len(bills) >= 2`, mỗi lần gọi truyền `bills[1:]` làm độ dài giảm đi `1`, chắc chắn chạm cơ sở `len(bills) == 1` |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
  = (45000 // 10000) + total_points([120000, 59000])
  = 4 + (120000 // 10000) + total_points([59000])
  = 4 + 12 + (59000 // 10000) + total_points([])
  = 4 + 12 + 5 + 0
  = 21
```

## 4. Hội viên có 5.000 hóa đơn

- Khi hội viên có `5.000` hóa đơn, các hàm đệ quy trên sẽ tạo ra khoảng `5.000` (hoặc `5.001`) tầng lời gọi lồng nhau trên call stack.
- Vì giới hạn độ sâu đệ quy mặc định của Python (`sys.getrecursionlimit()`) chỉ khoảng `1.000` tầng, chương trình sẽ bị ngắt và báo lỗi **`RecursionError: maximum recursion depth exceeded`**.
- Ngoài ra, phép cắt `bills[1:]` ở mỗi tầng tạo một bản sao danh sách mới nên tổng thời gian và bộ nhớ phụ còn lên tới $O(n^2)$. Với quy mô nghìn hóa đơn trở lên, thực tế cần chuyển sang dùng vòng lặp để đạt bộ nhớ phụ $O(1)$ và thời gian $O(n)$.
