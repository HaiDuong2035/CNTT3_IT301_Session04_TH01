# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output


| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ                                                                             | Thông báo trong các bẫy                                         |
| ----------- | ----------------------- | -------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------- |
| 1           | Không có              | Danh sách hóa đơn cũ trước mới sau, mỗi dòng có số thứ tự;`"Điểm: <p> - Hạng: <hạng>"` | `"Chưa có hóa đơn nào."`                                      |
| 2           | Số tiền:`str`         | `"Đã thêm hóa đơn <tiền>. Điểm mới: <p>."`                                                     | `"Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000"` |
| 3           | Ngưỡng:`str`          | `"Có <k> hóa đơn từ <ngưỡng> trở lên."`                                                         | `"Lỗi: Ngưỡng phải là số nguyên dương"`                    |
| 4           | Không có              | `"Hóa đơn lớn nhất: <tiền>"`                                                                       | Thông báo`"Chưa có hóa đơn nào."` nếu lịch sử rỗng      |
| 5           | Không có              | `"Cảm ơn quý khách. Hẹn gặp lại!"`                                                                | Không có                                                          |
| Menu        | Lựa chọn`str`         | Gọi đúng chức năng 1–5                                                                             | `"Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."`  |

## 2. Luồng chương trình

Khởi động

- tạo bản sao lịch sử hóa đơn mẫuhiển thị menu
- người dùng nhập lựa chọn
- lựa chọn 1: xem lịch sử, tính điểm và hạng
- lựa chọn 2: nhập số tiền, kiểm tra và thêm hóa đơn
- lựa chọn 3: nhập ngưỡng, đếm bằng đệ quy
- lựa chọn 4: tìm hóa đơn lớn nhất bằng đệ quy
- lựa chọn 5: thoát
- sau lựa chọn 1–4, quay lại menu

## 3. Ba hàm đệ quy


| Hàm                          | Trường hợp cơ sở                                       | Bước đệ quy                                                                                             | Vì sao dừng                                                                      |
| ----------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `total_points(bills)`         | Danh sách rỗng trả`0`                                    | Cộng`bills[0] // 10000` với kết quả tính trên phần còn lại                                         | Mỗi lời gọi bỏ phần tử đầu; cuối cùng danh sách rỗng                   |
| `count_big(bills, threshold)` | Danh sách rỗng trả`0`                                    | Cộng`1` nếu phần tử đầu lớn hơn hoặc bằng ngưỡng, rồi cộng kết quả trên phần còn lại    | Mỗi lời gọi bỏ phần tử đầu; cuối cùng danh sách rỗng                   |
| `largest(bills)`              | Rỗng trả`None`; một phần tử trả chính phần tử đó | Gọi đệ quy trên phần còn lại, rồi chọn giá trị lớn hơn giữa phần tử đầu và kết quả con | Mỗi lời gọi bỏ phần tử đầu; cuối cùng danh sách có 0 hoặc 1 phần tử |

Chuỗi lời gọi của `total_points([45000, 120000, 59000])`:

```text
total_points([45000, 120000, 59000])
= 4 + total_points([120000, 59000])
= 4 + (12 + total_points([59000]))
= 4 + (12 + (5 + total_points([])))
= 4 + 12 + 5 + 0
= 21
```

Với lịch sử mẫu `[45000, 120000, 59000, 35000, 210000, 65000]`:

- `45000 // 10000 = 4`
- `120000 // 10000 = 12`
- `59000 // 10000 = 5`
- `35000 // 10000 = 3`
- `210000 // 10000 = 21`
- `65000 // 10000 = 6`
- Tổng: `51` điểm, thuộc hạng `Bạc`.

Các hàm tính toán không làm thay đổi lịch sử vì chỉ đọc từng hóa đơn và không ghi vào danh sách.

## 4. Hội viên có 5.000 hóa đơn

Ba hàm đệ quy cần khoảng `5.000` cấp lời gọi khi lịch sử có `5.000` hóa đơn. Python có giới hạn chiều sâu call stack; nếu không đặt lại giới hạn hoặc chuyển sang cách lặp, chương trình có thể phát sinh `RecursionError`.

Nếu viết đệ quy bằng slicing `bills[1:]`, mỗi cấp còn tạo một bản sao phần còn lại; tổng bộ nhớ tạm ở thời gian thực tế cũng tiệm cận `O(n²)` trong trường hợp tệ nhất. Cách tốt hơn là truyền một chỉ số `index`:

```text
def recursion(bills, index):
    if index == len(bills):
        return 0
    xử lý bills[index]
    return kết_quả + recursion(bills, index + 1)
```


| Hàm           | Thời gian | Bộ nhớ call stack |
| -------------- | ---------: | ------------------: |
| `total_points` |     `O(n)` |              `O(n)` |
| `count_big`    |     `O(n)` |              `O(n)` |
| `largest`      |     `O(n)` |              `O(n)` |

Cách triển khai theo yêu cầu bài tập vẫn phải dùng đệ quy và không dùng vòng lặp trong ba hàm. Với dữ liệu 500 hóa đơn, ba hàm phải hoàn thành trong giới hạn kiểm tra. Với dữ liệu 5.000 hóa đơn, cần lưu ý giới hạn đệ quy của Python.
