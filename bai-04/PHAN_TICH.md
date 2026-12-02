Phân tích và thiết kế: bảng doanh số TGDĐ

1. Input / Output của từng chức năng

Chức năng 1 (Xem bảng doanh số):
- Nhập cách xem (chuỗi 1 hoặc 2).
- Khi hợp lệ: chọn 1 thì in bảng theo đúng thứ tự nhập ban đầu; chọn 2 thì in bảng xếp hạng doanh số giảm dần (bằng nhau giữ thứ tự trong bảng, không làm đổi bảng gốc). Mỗi dòng dạng stt. mã | tên | số triệu.
- Trong các bẫy: nếu bảng đang rỗng (đã xóa hết nhân viên) thì in ngay Chưa có nhân viên nào. Nếu gõ menu phụ khác 1, 2 thì in Lựa chọn không hợp lệ.

Chức năng 2 (Cập nhật nhân viên):
- Nhập thao tác (chuỗi 1 hoặc 2), mã nhân viên (chuỗi, không phân biệt hoa thường và bỏ khoảng trắng hai đầu). Nếu chọn 1 thì nhập thêm doanh số đơn mới (chuỗi đổi sang số nguyên dương).
- Khi hợp lệ: chọn 1 thì cộng thêm doanh số cho nhân viên đó và in Đã cập nhật: mã | tên | doanh số mới triệu. Chọn 2 thì xóa nhân viên khỏi bảng và in Đã xóa mã - tên. Còn k nhân viên.
- Trong các bẫy: mã không có trong bảng in Lỗi: Không có nhân viên MÃ; doanh số bằng 0, âm, số thực hoặc chữ in Lỗi: Doanh số phải là số nguyên dương; menu phụ sai in Lựa chọn không hợp lệ. Bảng giữ nguyên khi có lỗi.

Chức năng 3 (Cao nhất và thấp nhất):
- Không cần nhập thêm dữ liệu.
- Khi hợp lệ: in hai dòng Cao nhất: mã | tên | số triệu và Thấp nhất: mã | tên | số triệu. Nếu có nhiều người cùng cao nhất hoặc cùng thấp nhất thì lấy người đứng trước trong bảng.
- Bẫy bảng rỗng: nếu chưa có nhân viên nào thì in Chưa có nhân viên nào.

Chức năng 4 (Thống kê):
- Nhập loại thống kê (1 hoặc 2). Nếu chọn 1 thì nhập ngưỡng KPI (chuỗi số nguyên dương).
- Khi hợp lệ: chọn 1 đếm số nhân viên có doanh số lớn hơn hoặc bằng ngưỡng KPI, in Đạt KPI ngưỡng triệu: đếm/tổng nhân viên. Chọn 2 tính doanh số trung bình, in Doanh số trung bình: xx,x triệu (làm tròn 1 chữ số thập phân, dùng dấu phẩy).
- Trong các bẫy: bảng rỗng in ngay Chưa có nhân viên nào. (tránh lỗi chia cho 0 khi tính trung bình). Ngưỡng KPI sai định dạng in Lỗi: Ngưỡng KPI phải là số nguyên dương. Menu phụ sai in Lựa chọn không hợp lệ.

Chức năng 5 và menu chính:
- Nhập lựa chọn menu chính từ 1 đến 5. Chọn 5 thì in Đã chốt bảng doanh số. Tạm biệt! rồi kết thúc chương trình.
- Bẫy menu chính: nhập ngoài 1-5 thì in Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. và lặp lại hỏi tiếp.

2. Luồng chương trình

Bước 1: Nạp 5 nhân viên mẫu từ make_staff().
Bước 2: Bắt đầu vòng lặp menu: in 5 chức năng chính và đọc lựa chọn.
Bước 3: Nếu chọn 1, kiểm tra bảng rỗng; nếu có người thì hỏi cách xem rồi in bảng gốc hoặc danh sách xếp hạng mới.
Bước 4: Nếu chọn 2, hỏi thao tác cộng doanh số hay xóa nhân viên; kiểm tra mã tồn tại và số hợp lệ trước khi sửa bảng.
Bước 5: Nếu chọn 3, nếu bảng rỗng thì báo trống; ngược lại duyệt đúng 1 lượt để lấy người cao nhất và thấp nhất rồi in ra.
Bước 6: Nếu chọn 4, nếu bảng rỗng thì báo trống; ngược lại đếm đạt KPI hoặc tính trung bình cộng doanh số.
Bước 7: Nếu chọn 5, in lời chào kết thúc và thoát vòng lặp. Nếu chọn sai số, báo lỗi và quay lại Bước 2.

3. Xếp hạng: chọn sort() hay sorted()

- Hàm list.sort() sửa trực tiếp thứ tự của chính danh sách truyền vào, bộ nhớ phụ ít hơn (sắp xếp tại chỗ, với Timsort của Python tốn khoảng O(n) tạm trong lúc trộn nhưng không tạo list kết quả riêng). Tuy nhiên vì nó làm thay đổi bảng gốc nên sẽ phá hỏng thứ tự chấm công ban đầu của cửa hàng, muốn giữ bảng gốc thì phải tự sao chép list trước khi sort().
- Hàm sorted() tạo ra một list mới đã sắp xếp và giữ nguyên hoàn toàn thứ tự của list gốc; bộ nhớ phụ là O(n) cho list kết quả mới. Cả hai đều dùng thuật toán Timsort có tính ổn định (stable), nên khi hai nhân viên có doanh số bằng nhau (như NV02 và NV04 đều 95 triệu), thứ tự đứng trước sau trong bảng gốc vẫn được giữ nguyên.
- Chọn sorted() vì đề bài yêu cầu tuyệt đối không làm đổi thứ tự bảng gốc, dùng sorted() vừa ngắn gọn, rõ ràng, không lo vô tình làm xáo trộn dữ liệu gốc vừa giữ đúng thứ tự người đứng trước khi bằng điểm.

4. Cao nhất và thấp nhất trong một lượt duyệt

So sánh hai cách:
- Một lượt duyệt (dùng hai biến giữ người cao nhất và thấp nhất, cập nhật khi gặp người hơn hẳn hoặc kém hẳn):
  Thời gian: O(n), vì chỉ đi qua danh sách đúng 1 lần từ đầu đến cuối, mỗi phần tử so sánh tối đa 2 lần.
  Bộ nhớ phụ: O(1), vì chỉ lưu 2 biến tham chiếu tới nhân viên cao nhất và thấp nhất, không cấp phát thêm danh sách mới.
- Sắp xếp rồi lấy phần tử đầu và cuối:
  Thời gian: O(n log n) do phải chạy thuật toán sắp xếp trên toàn bộ n phần tử (chưa kể nếu dùng sorted() để giữ bảng gốc thì tốn thêm bộ nhớ).
  Bộ nhớ phụ: O(n) nếu tạo list mới bằng sorted() (hoặc bộ nhớ tạm của Timsort) để không làm đổi thứ tự bảng gốc.

Với chuỗi cửa hàng có hàng trăm nghìn nhân viên (ví dụ 200.000 người), một lượt duyệt chỉ mất khoảng vài trăm nghìn phép so sánh đơn giản và chạy trong tích tắc, nhanh hơn và tốn ít bộ nhớ hơn hẳn so với việc sắp xếp toàn bộ bảng chỉ để lấy 2 người ở hai đầu.
