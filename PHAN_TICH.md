# Phân tích và thiết kế: mã vận đơn J&T

## 1. Input / Output

| Chức năng | Đầu vào | Kết quả | Trường hợp lỗi |
|---|---|---|---|
| Kiểm tra mã | Chuỗi mã | Mã hợp lệ | Sai dạng hoặc sai chữ số kiểm tra |
| Tính chữ số kiểm tra | Chuỗi 9 chữ số | Mã JT đầy đủ | Cần đúng 9 chữ số |
| Nhận đơn | Chuỗi mã và tên | Thêm đơn mới | Sai mã, trùng mã hoặc tên trống |
| Kiểm tra lô | Chuỗi mã cách nhau bởi dấu phẩy | Số mã đúng và danh sách mã sai | Lô rỗng in 0/0, không có mã sai thì không in dòng mã sai |
| Xem đơn | Không | Danh sách đơn |
| Thoát | Số 5 | Kết thúc | Menu sai thì báo lỗi |

Mã có dấu cách, gạch ngang và chữ thường được làm sạch trước khi kiểm tra

## 2. Luồng chương trình

- Tạo danh sách đơn mẫu
- In menu và nhập lựa chọn
- Gọi hàm tương ứng, nếu sai thì báo lỗi
- Quay lại menu đến khi chọn 5

## 3. Ba hàm đệ quy

| Hàm | Điều kiện dừng | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| clean | Chuỗi rỗng trả về "" | Xử lý ký tự đầu rồi gọi với text[1:] | Giảm một ký tự |
| luhn_sum | Chuỗi rỗng trả về 0 | Tính chữ số cuối rồi gọi với digits[:-1], đảo double | Giảm một chữ số |
| invalid_codes | List rỗng trả về [] | Kiểm tra mã đầu rồi gọi với codes[1:] | Giảm một mã |

Chạy tay luhn_sum("8402193752", False)

| Tầng | Chữ số | Gấp đôi | Giá trị cộng |
|---|---|---|---|
| 1 | 2 | Không | 2 |
| 2 | 5 | Có | 1 |
| 3 | 7 | Không | 7 |
| 4 | 3 | Có | 6 |
| 5 | 9 | Không | 9 |
| 6 | 1 | Có | 2 |
| 7 | 2 | Không | 2 |
| 8 | 0 | Có | 0 |
| 9 | 4 | Không | 4 |
| 10 | 8 | Có | 7 |
| 11 | Rỗng | Không | 0 |

Tổng = 40, chia hết cho 10 nên mã hợp lệ

## 4. Chi phí chép chuỗi khi cắt text[1:]

Số ký tự phải chép là (n - 1) + (n - 2) + ... + 0 = n(n - 1)/2

Thời gian O(n²), bộ nhớ phụ O(n²) do các chuỗi con được giữ khi gọi đệ quy
