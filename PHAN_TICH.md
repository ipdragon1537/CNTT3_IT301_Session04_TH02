# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng                | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy                |
|--------------------------|---------------------|--------------------------|----------------------------------------|
|Nhập tiền gửi và lãi suất |int,str              |Thông tin đã lưu          |Tiền hoặc lãi suất không hợp lệ         |
|Số dư sau n tháng         |int                  |Số dư sau n tháng         |Số tháng ngoài 1–600                    |
|Số tháng đạt mục tiêu     |int                  |Số tháng cần thiết        |Số dư không tăng hoặc cần hơn 600 tháng |
|Bảng số dư cuối mỗi năm   |int                  |Số dư từng năm            |Số năm ngoài 1–50                       |
|Thoát                     |chọn "5"             |Lời cảm ơn                |_                                       |

## 2. Luồng chương trình

1. Khởi tạo tiền gửi và lãi suất ở trạng thái chưa có dữ liệu.
2. Hiển thị menu gồm 5 chức năng.
3. Nhập lựa chọn từ người dùng.
4. Kiểm tra lựa chọn và thực hiện chức năng tương ứng:
   - Chức năng 1: Nhập tiền gửi và lãi suất. Kiểm tra dữ liệu, nếu hợp lệ thì lưu thông tin và hiển thị kết quả, nếu không thì thông báo lỗi.
   - Chức năng 2: Kiểm tra đã có thông tin tiết kiệm chưa. Nếu có, nhập số tháng, kiểm tra tính hợp lệ, gọi hàm balance_after và in số dư sau số tháng đã nhập.
   - Chức năng 3: Kiểm tra đã có thông tin tiết kiệm chưa. Nếu có, nhập số tiền mục tiêu, kiểm tra tính hợp lệ, gọi hàm months_to_reach và in số tháng cần thiết để đạt mục tiêu.
   - Chức năng 4: Kiểm tra đã có thông tin tiết kiệm chưa. Nếu có, nhập số năm, kiểm tra tính hợp lệ, gọi hàm yearly_table và in số dư cuối mỗi năm.
   - Chức năng 5: In lời cảm ơn và kết thúc chương trình.
   - Lựa chọn khác: Thông báo lựa chọn không hợp lệ.
5. Nếu chưa có thông tin tiết kiệm khi chọn chức năng 2–4 thì thông báo yêu cầu thực hiện chức năng 1 trước.
6. Nếu xảy ra lỗi trong quá trình nhập hoặc tính toán thì hiển thị thông báo lỗi, không kết thúc chương trình.
7. Sau khi thực hiện xong chức năng hoặc xử lý lỗi, quay lại bước 2.
8. Chương trình chỉ kết thúc khi người dùng chọn chức năng 5.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
| --- | --- | --- | --- |
| balance_after | months == 0: trả về số dư hiện tại. | Tính số dư mới, gọi lại hàm với số tháng giảm 1. | Số tháng giảm dần về 0, kể cả khi lãi bằng 0. |
| months_to_reach | Số dư đã đạt mục tiêu thì trả về số tháng.Lãi = 0 hoặc đã đủ 600 tháng mà chưa đạt thì báo lỗi. | Tính số dư mới, gọi lại hàm với số tháng giảm 1. | Số dư tăng dần đến mục tiêu hoặc chạm giới hạn 600 tháng. Nếu số dư không tăng thì báo lỗi ngay. |
| yearly_table | years == 0: trả về danh sách rỗng. | Tính số dư sau 12 tháng, đưa vào danh sách kết quả và gọi lại hàm với số năm giảm 1. | Số tháng giảm dần về 0, kể cả khi lãi bằng 0. |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

Hàm months_to_reach bắt đầu với months = 0. Sau mỗi lần gọi đệ quy, số tháng tăng thêm 1.

- Số lần gọi đệ quy tối đa: 600 lần.
- Tổng số tầng gọi hàm tối đa: 601 tầng, tính cả lần gọi đầu tiên.

Giới hạn 600 tháng giúp tránh đệ quy quá sâu và hạn chế xảy ra lỗi RecursionError.
