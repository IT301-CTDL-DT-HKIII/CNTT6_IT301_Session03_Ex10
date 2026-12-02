# Phân tích và thiết kế: định dạng số tiền trên biên lai

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money` | amount (số nguyên int) | Chuỗi số tiền có dấu chấm ngăn cách mỗi 3 chữ số từ phải sang (ví dụ 1234567 trả về 1.234.567) | Bẫy 1 (dưới 1.000): 0 trả về 0, 950 trả về 950; Bẫy 2 (nhóm có số 0 đầu): 1005 trả về 1.005, 1000005 trả về 1.000.005; Bẫy 3 (số âm): -1500000 trả về -1.500.000, -999 trả về -999; Bẫy 4 (số rất lớn): 2500000000 trả về 2.500.000.000 |
| `receipt_line` | name (chuỗi str), amount (số nguyên int) | Chuỗi biên lai dạng Chuyển tiền cho <tên đã bỏ khoảng trắng thừa>: <số tiền đã định dạng>đ | Bẫy 5 (tên chỉ gồm khoảng trắng): trả về Chuyển tiền cho Không rõ người nhận: <số tiền>đ |

## 2. Ba câu hỏi kiểm tra cho format_money

- Trường hợp cơ sở là gì: Khi amount < 1000 (số không âm có từ 1 đến 3 chữ số), trả về luôn str(amount) vì không cần dấu chấm ngăn cách.
- Phần ghép từ kết quả nhỏ hơn ra sao: Lấy kết quả của phần đầu format_money(amount // 1000), nối thêm dấu chấm ".", rồi nối tiếp 3 chữ số cuối (amount % 1000) được đệm thêm số 0 ở đầu cho đủ 3 chữ số.
- Mỗi lần gọi tiến về cơ sở thế nào: Mỗi bước đệ quy chia nguyên cho 1000 (amount // 1000), làm số chữ số của amount giảm đi 3 chữ số nên chắc chắn giảm dần về nhỏ hơn 1000.

## 3. Chạy tay format_money(1005000)

| Lời gọi | amount | Phần đầu | Ba chữ số cuối | Trả về |
|---|---|---|---|---|
| 1 | 1005000 | 1005 | 000 | 1.005.000 |
| 2 | 1005 | 1 | 005 | 1.005 |
| 3 | 1 | (cơ sở) | (cơ sở) | 1 |

Bước làm cách viết nhanh ra 1.5.0: Cách viết nhanh nối trực tiếp str(amount % 1000) mà không đệm thêm số 0 ở đầu cho đủ 3 chữ số, nên ở lời gọi 2 phần dư 5 thành "5" (thay vì "005") và ở lời gọi 1 phần dư 0 thành "0" (thay vì "000"), dẫn đến kết quả sai là 1.5.0.

## 4. Xử lý số âm ở đâu

Nên xử lý số âm trước khi đệ quy (ở đầu hàm, kiểm tra nếu amount < 0 thì trả về "-" + format_money(-amount)). Lý do là nếu đưa số âm vào đệ quy thì phép chia nguyên // 1000 và chia dư % 1000 trên số âm trong Python cho kết quả khác (ví dụ -1005 // 1000 ra -2, -1005 % 1000 ra 995) hoặc dễ bị chèn dấu chấm giữa dấu "-" và chữ số (như -.999). Xử lý trước khi đệ quy giúp tách dấu "-" ra ngoài một lần duy nhất và phần đệ quy chỉ làm việc với số không âm.

## 5. Số lời gọi với số có d chữ số

- Với số có d chữ số, mỗi lần gọi đệ quy bỏ đi 3 chữ số cuối nên tổng số lời gọi là làm tròn lên của d / 3 (tức khoảng (d + 2) // 3 lời gọi; ví dụ số 10 chữ số chỉ cần 4 lời gọi).
- Không cần lo RecursionError vì giới hạn đệ quy mặc định của Python là 1000, tương ứng với số có tới gần 3000 chữ số (lớn hơn rất nhiều so với mọi số tiền thực tế).
- Về cách chuyển str(amount) rồi chèn dấu chấm từ phải sang: Cách này không cần dùng đệ quy (có thể dùng vòng lặp hoặc cắt chuỗi). Một ưu điểm là dễ hình dung trực tiếp trên chuỗi ký tự; một nhược điểm là phải tự xử lý riêng dấu "-" ở đầu chuỗi và căn chỉnh vị trí chèn dấu chấm khi độ dài chuỗi không chia hết cho 3.

## 6. Độ phức tạp

- Theo số chữ số d của số tiền: O(d), vì số lời gọi đệ quy là khoảng d / 3 và mỗi lời gọi chỉ thực hiện các phép toán số học, nối chuỗi ngắn có thời gian hằng số O(1) (hoặc O(d^2) nếu tính chi phí tạo chuỗi mới qua mỗi lần nối, nhưng với d nhỏ như số tiền thì coi như O(d)).
- Theo giá trị n của số tiền: O(log n), vì mỗi bước chia cho 1000 làm giảm giá trị n theo cấp số nhân. Hai cách ghi đều đúng vì số chữ số d tỉ lệ thuận với log10(n) (d xấp xỉ log10(n) + 1).

Bảng bộ dữ liệu thử (phủ đủ 5 bẫy):

| Đầu vào | Kết quả mong đợi (tính tay) | Kết quả chạy thật |
|---|---|---|
| format_money(0) | 0 | 0 |
| format_money(950) | 950 | 950 |
| format_money(1005) | 1.005 | 1.005 |
| format_money(1000005) | 1.000.005 | 1.000.005 |
| format_money(-1500000) | -1.500.000 | -1.500.000 |
| format_money(-999) | -999 | -999 |
| format_money(2500000000) | 2.500.000.000 | 2.500.000.000 |
| receipt_line("  Nguyễn   Văn An ", 1005000) | Chuyển tiền cho Nguyễn Văn An: 1.005.000đ | Chuyển tiền cho Nguyễn Văn An: 1.005.000đ |
| receipt_line("   ", 20000) | Chuyển tiền cho Không rõ người nhận: 20.000đ | Chuyển tiền cho Không rõ người nhận: 20.000đ |
