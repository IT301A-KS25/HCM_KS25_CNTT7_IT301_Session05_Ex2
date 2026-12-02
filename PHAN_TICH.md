# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
|Nhập tiền gửi và lãi suất |principal: str; rate: str |Lưu tiền gửi và lãi suất, hiển thị thông tin đã lưu |Tiền gửi không hợp lệ: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000; lãi suất không hợp lệ: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân |
|Số dư sau n tháng |months: int |Số dư sau n tháng |Chưa nhập thông tin: Chưa nhập tiền gửi và lãi suất (chức năng 1).; số tháng không hợp lệ: Số tháng phải là số nguyên từ 1 đến 600 |
|Số tháng để đạt mục tiêu |target: int |Số tháng ít nhất để đạt số tiền mục tiêu |Chưa nhập thông tin; mục tiêu không hợp lệ; Số dư không tăng, không bao giờ đạt mục tiêu; Cần hơn 600 tháng để đạt mục tiêu |
|Bảng số dư cuối mỗi năm |years: int |Danh sách số dư cuối mỗi năm |Chưa nhập thông tin; số năm không hợp lệ: Số năm phải là số nguyên từ 1 đến 50 |
|Thoát |choice: str |Cảm ơn quý khách đã sử dụng dịch vụ Techcombank! |Không có |
|Chọn menu |choice: str |Thực hiện chức năng tương ứng |Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |


## 2. Luồng chương trình
Khởi tạo principal = None và rate_bp = None
Hiển thị menu gồm 5 chức năng
Người dùng nhập lựa chọn
Kiểm tra lựa chọn:
    Chọn 1: Nhập tiền gửi và lãi suất, kiểm tra dữ liệu rồi lưu lại
    Chọn 2: Nhập số tháng, tính và hiển thị số dư sau n tháng
    Chọn 3: Nhập số tiền mục tiêu, tính số tháng cần thiết để đạt mục tiêu
    Chọn 4: Nhập số năm, tính và hiển thị bảng số dư cuối mỗi năm
    Chọn 5: In lời cảm ơn và kết thúc chương trình
    Lựa chọn khác: Thông báo không hợp lệ
Trước khi thực hiện chức năng 2, 3 hoặc 4, kiểm tra người dùng đã nhập tiền gửi và lãi suất hay chưa
Nếu dữ liệu không hợp lệ, bắt lỗi ValueError, hiển thị thông báo lỗi
Nếu chưa chọn thoát, quay lại bước 3

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after |Nếu months == 0, trả về số dư hiện tại |Tính tiền lãi tháng, cộng vào số dư rồi gọi lại hàm với months - 1 |Mỗi lần gọi giảm số tháng đi 1, đến 0 thì dừng |
| months_to_reach |Nếu principal >= target, trả về số tháng đã tính |Tính tiền lãi tháng, cộng vào số dư rồi gọi lại hàm với số tháng tăng thêm 1 |Số dư đạt mục tiêu thì dừng; nếu lãi tháng bằng 0 hoặc vượt 600 tháng thì báo lỗi |
| yearly_table |Nếu years == 0, trả về danh sách rỗng [] |Tính số dư sau 12 tháng, ghép số dư cuối năm vào danh sách và gọi lại hàm với years - 1 |Mỗi lần gọi giảm số năm đi 1, đến 0 thì dừng |

## 4. Độ sâu đệ quy và giới hạn 600 tháng
Hàm balance_after: Mỗi lần gọi xử lý một tháng. Nếu tính 600 tháng thì có 601 lần gọi hàm, tính cả lần gọi cuối cùng với months == 0
Hàm months_to_reach: Mỗi lần gọi xử lý một tháng và tăng biến months lên 1. Hàm chỉ cho phép tính tối đa 600 tháng
Hàm yearly_table: Mỗi lần gọi xử lý một năm, trong đó sử dụng balance_after() để tính số dư của 12 tháng
Python có giới hạn số lần gọi hàm đệ quy để tránh tràn bộ nhớ ngăn xếp. Giới hạn mặc định thường khoảng 1.000 lần gọi