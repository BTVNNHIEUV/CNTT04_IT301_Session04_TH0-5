# Phân tích lỗi: bộ đệm điểm GPS

## 1. _size và _capacity sau 6 lần append (mã hiện tại)

| Lần append | _size | _capacity | Số tham chiếu chép thêm |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 2 | 2 | 3 | 1 |
| 3 | 3 | 3 | 0 |
| 4 | 4 | 5 | 3 |
| 5 | 5 | 5 | 0 |
| 6 | 6 | 7 | 5 |

Vì sao len ra 7: hàm __len__ trả về self._capacity (là 7) thay vì self._size (là 6)

## 2. Chỉ số _normalize_index cho qua; chỉ số trỏ vào ô dự phòng

Với 6 điểm (_size = 6, _capacity = 7), _normalize_index của mã hiện tại kiểm tra 0 <= index < _capacity (từ 0 đến 6), còn số âm thì cộng thêm _size (6)

Do đó các chỉ số dương được cho qua là 0, 1, 2, 3, 4, 5, 6 và các chỉ số âm được cho qua là -6, -5, -4, -3, -2, -1

Trong đó chỉ số 6 trỏ vào ô dự phòng _data[6] đang chứa None nên đọc points[6] bị ra None thay vì báo lỗi

## 3. Tổng số lần chép khi mở rộng thêm 2 ô; Big-O

Khi mỗi lần đầy chỉ cộng thêm 2 ô thì mở rộng xảy ra ở lúc _size bằng 1, 3, 5, 7, ..., n - 1 (với n chẵn)

Tổng số tham chiếu đã chép là tổng các số lẻ 1 + 3 + 5 + ... + (2k - 1) = k^2, với k = n / 2 nên tổng số lần chép là (n / 2)^2 = n^2 / 4

Thử với n = 10.000: (10.000 / 2)^2 = 5.000^2 = 25.000.000 tham chiếu

Vì tổng công việc tỉ lệ với n^2 nên một lần append trung bình mất O(n)

## 4. Các lần mở rộng khi gấp đôi; vì sao 16.383

Khi ghi 10 điểm theo cách gấp đôi (bắt đầu _capacity = 1):

- Lần append thứ 2: mở rộng 1 -> 2, chép 1 tham chiếu
- Lần append thứ 3: mở rộng 2 -> 4, chép 2 tham chiếu
- Lần append thứ 5: mở rộng 4 -> 8, chép 4 tham chiếu
- Lần append thứ 9: mở rộng 8 -> 16, chép 8 tham chiếu

Tổng số tham chiếu đã chép cho 10 điểm là 1 + 2 + 4 + 8 = 15

Với 10.000 điểm: vì 2^13 = 8.192 < 10.000 <= 16.384 = 2^14 nên các lần mở rộng chép số phần tử là 1 + 2 + 4 + ... + 8.192 = 2^14 - 1 = 16.383 tham chiếu

## 5. Bộ nhớ dự phòng lớn nhất; đánh đổi

Ngay sau khi vừa mở rộng gấp đôi từ k lên 2k (khi có k + 1 phần tử), số ô dự phòng nhiều nhất là k - 1 ô, xấp xỉ gần bằng số phần tử thật (chiếm gần 50% vùng nhớ cấp phát)

Đánh đổi: chấp nhận dư thêm tối đa gần gấp đôi bộ nhớ để đổi lấy tốc độ append trung bình O(1) khấu hao

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Mảng rỗng (0 điểm), gọi len(a) và a[0] | len = 0, a[0] báo IndexError | len = 0, a[0] báo IndexError |
| Mảng 6 điểm, đọc chỉ số size là a[6] | Báo IndexError | Báo IndexError |
| Mảng 5 điểm, đọc chỉ số -size là a[-5] | Trả về GPS1 | Trả về GPS1 |
| 8 lần append (vừa đầy capacity = 8) | len = 8, copies = 7 (1 + 2 + 4) | len = 8, copies = 7 |
