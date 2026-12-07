# Phân tích lỗi: chèn điểm dừng vào lộ trình

## 1. Chạy tay chèn "Chợ Lớn" (mã hiện tại)

Ban đầu: `_data = ["Đón khách", "Bến Thành", "Sân bay", None]`, `_size = 3`, `_capacity = 4`.

Vòng lặp cũ chạy từ đầu đến cuối (`range(index, _size)`), nên ghi đè phần tử ở ô kế tiếp trước khi phần tử đó được chuyển đi.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 1 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", None]` |
| j = 2 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Bến Thành", "Bến Thành"]` |

Sau đó gán `_data[1] = "Chợ Lớn"` và tăng size, kết quả sai là `["Đón khách", "Chợ Lớn", "Bến Thành", "Bến Thành"]`. Vòng j = 1 đã ghi đè "Sân bay" tại ô 2; vòng j = 2 tiếp tục sao chép bản "Bến Thành" vừa bị lặp. Vì vậy "Sân bay" bị mất.

## 2. Vòng dịch đúng chiều; chạy tay lại

Dịch từ cuối về đầu: `for j in range(_size, index, -1)`, gán `_data[j] = _data[j - 1]`.

| Vòng (j) | Lệnh gán | _data sau vòng |
|---|---|---|
| j = 3 | `_data[3] = _data[2]` | `["Đón khách", "Bến Thành", "Sân bay", "Sân bay"]` |
| j = 2 | `_data[2] = _data[1]` | `["Đón khách", "Bến Thành", "Bến Thành", "Sân bay"]` |

Gán `_data[1] = "Chợ Lớn"` rồi tăng `_size` lên 4. Kết quả: `["Đón khách", "Chợ Lớn", "Bến Thành", "Sân bay"]`. Có đúng 2 tham chiếu được dịch (`moves = 2`).

## 3. Vì sao lần chèn thứ hai báo IndexError

Sau lần chèn đầu theo mã cũ, `_size = 4` và `_capacity = 4`: mảng đã đầy. Lần chèn thứ hai dùng `index = -1`, nhưng mã cũ không chuẩn hóa chỉ số âm. Vòng lặp bắt đầu tại j = -1 và cuối cùng cố ghi `_data[4]`, trong khi các chỉ số hợp lệ của mảng dung lượng 4 chỉ là 0 đến 3, nên phát sinh `IndexError`.

Cách sửa: chuẩn hóa chỉ số âm; nếu chỉ số âm nhỏ hơn vị trí đầu thì đưa về 0. Trước khi dịch, nếu `_size == _capacity` thì gọi `_resize(2 * _capacity)`.

## 4. Chỉ số âm

Mã cũ không chuẩn hóa `index = -1`: với `_size = 4`, vòng lặp bắt đầu tại `j = -1`, thực hiện `_data[0] = _data[-1]` (đọc ô cuối), rồi tiếp tục dịch với j = 0, 1, 2 và cuối cùng lỗi khi j = 3 cố ghi `_data[4]`. Theo đặc tả, `-1` phải được đổi thành `4 + (-1) = 3`, tức chèn trước điểm cuối. Với `index = -99`, `4 + (-99)` vẫn âm nên phải đưa về 0, tức chèn đầu. Chỉ số lớn hơn size (ví dụ 99) được đưa về size để chèn cuối.

## 5. Số tham chiếu phải dịch; Big-O

Với lộ trình có 6 điểm, chèn tại chỉ số i phải dịch `6 - i` tham chiếu.

| Chèn vào | Số tham chiếu dịch |
|---|---:|
| 0 | 6 |
| 2 | 4 |
| len (6) | 0 |

Trường hợp xấu nhất là chèn đầu, phải dịch n tham chiếu: O(n). Trường hợp tốt nhất là chèn cuối, không phải dịch phần tử nào: O(1). Nếu cần mở rộng mảng, thao tác mở rộng có thể chép các phần tử hiện có; độ phức tạp của một lần chèn trong trường hợp xấu nhất vẫn là O(n).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Lộ trình rỗng, `insert(0, "A")` | `["A"]`, size = 1 | Đạt |
| Mảng đầy `["A", "B"]`, `insert(0, "X")` | `["X", "A", "B"]`, tự mở rộng, không lỗi | Đạt |
| `["A", "B", "C"]`, `insert(-1, "X")`, sau đó `insert(-99, "Y")` | `["Y", "A", "B", "X", "C"]` | Đạt |
| `["A", "B"]`, `insert(99, "Z")` | `["A", "B", "Z"]` | Đạt |
