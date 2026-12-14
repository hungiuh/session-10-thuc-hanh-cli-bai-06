# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | Chọn `1` | Các dòng `<mã> \| <món>`, cuối `Đang hiện k/6 đơn` | Không có lỗi |
| 2. Thêm đơn | Chọn `2`, tên món 1-40 ký tự | `Đã thêm JBxxx: <món>.`; nếu đầy thêm dòng `<mã> rời màn hình.` | Tên trống/dài: `Lỗi: Tên món phải có từ 1 đến 40 ký tự` |
| 3. Làm xong | Chọn `3`, mã đơn | `Đã xong <mã>: <món>.` | Mã không có: `Lỗi: Đơn <mã> không có trên màn hình` |
| 4. Đo | Chọn `4` | Bảng ba thời gian với `n = 1000, 2000, 4000` | Không có lỗi |
| 5. Thoát | Chọn `5` | `Bếp đóng ca. Tạm biệt!` | Menu khác: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Tạo `Board` mẫu 5 đơn.
2. In menu và đọc lựa chọn.
3. Lựa chọn 1: duyệt `deque` theo thứ tự, in mã/món và số lượng.
4. Lựa chọn 2: chuẩn hóa tên món, kiểm tra độ dài, cấp mã tiếp theo. Nếu deque đã đầy ghi nhận phần tử đầu; `append` tự thay đơn cũ.
5. Lựa chọn 3: chuẩn hóa mã chữ hoa, tìm và xóa bằng `deque.remove`.
6. Lựa chọn 4: đo ba hàm bằng `timeit`.
7. Lựa chọn 5: kết thúc; lựa chọn sai: in lỗi và quay lại menu.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo N) | m lần thêm |
|---|---|---|
| del items[0] | O(N) khi đảo dịch phần tử | O(mN) |
| cắt lát | O(N) để tạo/copy danh sách mới | O(mN) |
| deque(maxlen) | O(1) khi thêm; phần tử cũ bị loại tự động | O(m) |

Phiên bản Python, máy đo:

| N | del items[0] (ms) | cắt lát (ms) | deque (ms) |
|---|---|---|---|
| 1.000 | 6.34 | 34.39 | 0.49 |
| 2.000 | 12.46 | 72.12 | 0.52 |
| 4.000 | 20.11 | 115.32 | 0.50 |

Khi N tăng gấp đôi: cột `del` khoảng 1.96 lần rồi 1.61 lần; cắt lát khoảng 2.10 lần rồi 1.60 lần; deque dao động gần 1 (0.52/0.49 và 0.50/0.52), không tăng theo N.

## 4. finish và kết luận

`finish` dùng `remove` trên deque chỉ cần duyệt tối đa 6 phần tử, nên độ phức tạp thực tế là O(6) tức O(1) đối với giới hạn màn hình cố định. Nếu triển khai cùng deque cho N = 100.000, `remove` có thể duyệt đến N phần tử để tìm mã, tổng quát là O(N), và nạp thêm việc dịch phần tử trong deque; khi đó nên dùng chỉ mục tra cứu (dictionary theo mã) hoặc cấu trúc hỗ trợ xóa theo khóa. Với Jollibee, N cố định 6 nên `remove` đơn giản, rõ ràng và đủ hiệu quả.
