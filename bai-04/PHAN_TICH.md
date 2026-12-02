# Phân tích và thiết kế: bảng doanh số TGDĐ

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (2 cách xem) | Cách xem (1 hoặc 2) | Chọn 1: in theo thứ tự bảng. Chọn 2: in xếp hạng doanh số giảm dần (bằng nhau giữ thứ tự bảng) | Bẫy 1: NV02 trước NV04.<br>Bẫy 3 (bảng rỗng): Chưa có nhân viên nào. |
| 2 (2 thao tác) | Thao tác (1 hoặc 2), mã nhân viên (str); thao tác 1 nhập thêm doanh số (str, số nguyên dương) | Thao tác 1: Đã cập nhật: <thông tin>. Thao tác 2: Đã xóa <MÃ> - <tên>. Còn <n> nhân viên. | Bẫy 2: Lỗi: Không có nhân viên <MÃ> / Lỗi: Doanh số phải là số nguyên dương (bảng giữ nguyên) |
| 3 | Không có | Cao nhất: <thông tin> và Thấp nhất: <thông tin> | Bẫy 1: bằng nhau lấy người đứng trước.<br>Bẫy 3 (bảng rỗng): Chưa có nhân viên nào. |
| 4 (2 thống kê) | Thống kê (1 hoặc 2); nếu chọn 1 nhập thêm ngưỡng KPI (str, số nguyên dương) | Chọn 1: Đạt KPI <ngưỡng> triệu: <đếm>/<n> nhân viên. Chọn 2: Doanh số trung bình: <số dấu phẩy> triệu. | Bẫy 2: Lỗi: Ngưỡng KPI phải là số nguyên dương.<br>Bẫy 3 (bảng rỗng): Chưa có nhân viên nào. (không chia cho 0) |
| Menu chính, menu phụ | choice (str: 1-5 ở menu chính; 1-2 ở menu phụ) | Vào chức năng tương ứng; chọn 5 in Đã chốt bảng doanh số. Tạm biệt! rồi thoát | Bẫy 4: menu phụ sai in Lựa chọn không hợp lệ.; menu chính sai in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |

## 2. Luồng chương trình

1. Khởi tạo staff = make_staff().
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn 1-5.
3. Gọi view_menu, update_menu, best_and_worst, stats_menu tương ứng (bắt ValueError ở chức năng 2 và 4 để không dừng chương trình); nhập sai menu thì báo lỗi và hỏi lại; chọn 5 thì thoát.

## 3. Xếp hạng: sort() hay sorted()

- staff.sort(...): Sắp xếp trực tiếp tại chỗ (in-place), bộ nhớ phụ ít hơn (không tạo bản sao cả danh sách kết quả mới), nhưng làm thay đổi luôn thứ tự danh sách gốc dùng để chấm công.
- sorted(staff, ...): Tạo một list mới đã sắp xếp, tốn bộ nhớ phụ O(n) để chứa danh sách mới, nhưng giữ nguyên hoàn toàn thứ tự của staff gốc; đồng thời thuật toán Timsort có tính ổn định nên khi doanh số bằng nhau vẫn giữ đúng thứ tự trước-sau trong bảng.
- Lựa chọn: Chọn sorted(staff, key=lambda person: person[2], reverse=True) vì yêu cầu nghiệp vụ bắt buộc không được làm thay đổi bảng gốc dùng cho chấm công.

## 4. Cao nhất và thấp nhất trong một lượt

| Cách | Big-O thời gian | Bộ nhớ phụ |
|---|---|---|
| Một lượt duyệt | O(n) | O(1) |
| Sắp xếp rồi lấy đầu, cuối | O(n log n) | O(n) (với sorted) hoặc làm đổi bảng gốc (với sort) |

Nhận xét: Dùng một lượt duyệt với hai biến best và worst chỉ mất O(n) thời gian và O(1) bộ nhớ phụ, nhanh hơn O(n log n) khi có hàng trăm nghìn nhân viên và không cần tạo bản sao hay làm xáo trộn bảng gốc.
