# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `parse_hour(text)` | str|int |None |
| `count_by_hour(times)` | list| list| []|
| `peak_hour_message(times)` | list| tuple| []|

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

| Giờ | Số đơn |
|---|---|
| | |
1 ngày 24 giờ -> đủ cho một ngày 
## 3. Các bước kiểm tra trong parse_hour
Kiểm tra định dạng dữ liệu 
Kiểm tra độ dài của số nhập vào
Kiểm tra giờ và phút nằm trong khoảng hợp lý 
## 4. Mã giả của peak_hour_message
Từ list thời gian và đếm 24 ô từ hàm count by hour kiểm tra và lấy số lớn nhất trong list đếm 24 ô, sử dụng .index để tìm được khung giờ có nhiều đơn nhất từ số lượng đơn lấy được từ list 24 ô. Với số dòng bỏ qua do sai thì sử dụng biến đếm số lượng dòng bỏ qua từ hàm count by hour 
## 5. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(n)| O(n)|
| `count_by_hour` | o(n) | O(1) |
| `peak_hour_message` | O(n)| O(1)|

So với cách lưu tất cả các giờ rồi sắp xếp:
| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `parse_hour` | O(n)| O(n)|
| `count_by_hour` | O(n log(n)) | O(n) |
| `peak_hour_message` | O(n log(n))| O(n)|
## 6. Thêm khung giờ vắng nhất
Thay vì sử dụng max để tìm kiếm giờ đông khách nhất thì sử dụng min để tim khung giờ vắng nhất 