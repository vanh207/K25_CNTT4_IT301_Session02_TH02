# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | Không nhập dữ liệu | Kho từng đầu sách theo số thứ tự và tổng đầu sách, số cuốn, trị giá | Khi kho rỗng: `Kho sách đang trống.` |
| 2 | Mã, tên sách, giá bán, số lượng nhập (chuỗi) | Mã đã có cộng tồn; mã mới thêm đầu sách cuối kho | Mã trống, trùng, tên trống, giá hoặc số lượng không hợp lệ: `Lỗi: <thông báo>` |
| 3 | Mã sách và số lượng bán (chuỗi) | `Đã bán. <tên> còn <n> cuốn.` | Mã không có, số lượng không hợp lệ, không đủ tồn: `Lỗi: <thông báo>` |
| 4 | Không nhập dữ liệu | `Top 3 sách tồn nhiều nhất:` và tối đa 3 đầu sách | Khi kho rỗng: `Kho sách đang trống.` |
| Menu | Chọn 1-5 (chuỗi) | Gọi đúng chức năng; chọn 5 thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

Chức năng 1: duyệt kho, in từng đầu sách kèm số thứ tự, cộng số cuốn và tổng giá trị tồn.

Chức năng 2:
1. Nhập mã sách.
2. Tìm mã trong kho.
3. Nếu mã đã có, hỏi số lượng nhập thêm, kiểm tra số nguyên dương rồi cộng vào tồn.
4. Nếu mã mới, hỏi tên, giá, số lượng; kiểm tra dữ liệu và thêm đầu sách mới vào cuối kho.

Chức năng 3:
1. Nhập mã và số lượng bán.
2. Kiểm tra mã có trong kho và số lượng là số nguyên dương.
3. Kiểm tra số lượng bán không vượt tồn.
4. Nếu hợp lệ, trừ tồn; nếu lỗi, không đổi kho.

Chức năng 4: tạo danh sách bản sao, sắp xếp giảm dần theo số tồn, lấy tối đa 3 phần tử.

Menu: tạo kho mẫu, lặp lại in menu, đọc lựa chọn và gọi chức năng tương ứng; chọn 5 thì thoát.

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

Top 3 không được sắp xếp thẳng trên danh sách kho vì cần giữ nguyên thứ tự gốc, đặc biệt để các đầu sách có cùng số tồn vẫn giữ thứ tự ban đầu. Cách triển khai tạo một danh sách mới bằng `sorted(...)` nên danh sách đầu sách gốc không đổi. Khi đầu sách bằng nhau, Python sort là stable nên thứ tự ban đầu được giữ.

Danh sách phụ chứa tối đa n tham chiếu đến các đầu sách, do đó bộ nhớ phụ là O(n).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| Xem kho | O(n) | Duyệt n đầu sách để in và tính tổng |
| Nhập sách | O(n) | Tìm mã mất O(n); cộng tồn hoặc thêm mới tùy trường hợp |
| Bán sách | O(n) | Tìm mã và kiểm tra tồn trong O(n) |
| Top 3 | O(n log n) | Tạo bản sao và sắp xếp n phần tử |
