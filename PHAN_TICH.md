# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

| Lần append thứ | size trước khi ghi | capacity cũ → mới | Số tham chiếu phải chép |
| -------------- | ------------------ | ----------------- | ----------------------- |
| 1              | 0                  | 1 (không mở rộng) | 0                       |
| 2              | 1                  | 1 -> 2            | 1                       |
| 3              | 2                  | 2 -> 4            | 2                       |
| 5              | 4                  | 4 -> 8            | 4                       |
| 9              | 8                  | 8 -> 16           | 8                       |

Tổng phải chép: 1 + 2 + 4 + 8 = 15

Dòng đếm sai: `copies += 1` trong `simulate_append`, mỗi lần mở rộng chỉ cộng 1 trong khi phải chép toàn bộ `size` tham chiếu, sửa thành `copies += size`

## 2. Tổng số tham chiếu đã chép với n = 2^k; O(1) khấu hao

Các lần mở rộng chép 1 + 2 + 4 + ... + 2^(k-1) = 2^k − 1 = n − 1 tham chiếu

n lần append tốn tổng cộng khoảng n − 1 lần chép, trung bình chưa tới 1 lần chép cho mỗi append, nên mỗi append là O(1) khấu hao dù một vài lần đơn lẻ rất tốn

## 3. Chi phí của log = log + [event]

Mỗi lần tạo list mới và chép toàn bộ log hiện có: lần thứ i chép i − 1 tham chiếu

Tổng cho n sự kiện: n(n − 1)/2, với n = 100.000 khoảng 5 × 10^9 tham chiếu

Big-O: O(n²), sửa bằng `log.append(event)` để còn O(n)

## 4. Thời gian đo được

| Số sự kiện | Thời gian (giây) |
| ---------- | ---------------- |
| 5.000      | 0,040            |
| 10.000     | 0,172            |
| 20.000     | 0,627            |

Khi n gấp đôi, thời gian tăng khoảng 4 lần, đúng với O(n²)

Phiên bản Python và máy đo: Python 3.12.3, Linux x86_64

## 5. sys.getsizeof đo phần nào

`sys.getsizeof(log)` chỉ đo bản thân list, gồm phần đầu đối tượng và vùng liền nhau chứa các tham chiếu (mỗi tham chiếu 8 byte), không đo các đối tượng mà list trỏ tới

List chứa một bản ghi 1.000 ký tự vẫn nhỏ vì chỉ chứa một tham chiếu 8 byte trỏ tới chuỗi, bản thân chuỗi nằm ngoài list (`getsizeof([record])` = 64, `getsizeof(record)` = 1048)

Sửa: cộng `sys.getsizeof` của list với `sys.getsizeof` của từng bản ghi

## 6. Bộ dữ liệu thử

| Hàm             | Dữ liệu                             | Kết quả mong đợi   | Sau khi sửa  |
| --------------- | ----------------------------------- | ------------------ | ------------ |
| simulate_append | n = 5                               | (8, 7)             | (8, 7)       |
| simulate_append | n = 1000                            | (1024, 1023)       | (1024, 1023) |
| simulate_append | n = 0                               | (1, 0)             | (1, 0)       |
| log_bytes       | []                                  | getsizeof([]) = 56 | 56           |
| log_bytes       | [record] với record dài 1.007 ký tự | 64 + 1048 = 1112   | 1112         |
| log_bytes       | ['a', 'b']                          | 72 + 42 + 42 = 156 | 156          |
