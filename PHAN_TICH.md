# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

| Lượt | min_index | List sau lượt |
|---|---|---|
| 0 | 7 (giá trị 75) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 1 | 1 (giá trị 99) | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 | 5 (giá trị 99) | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

Kết quả trả về [75, 99, 99] đúng vì 3 phần tử đầu đã được xếp đúng vị trí nhỏ nhất tăng dần. Tuy nhiên trang shop vẫn bị lỗi vì Selection sort đổi chỗ trực tiếp trên list prices gốc, làm xáo trộn thứ tự đăng bán ban đầu.

## 2. Lỗi đổi list gốc

Dòng gây lỗi: prices[i], prices[min_index] = prices[min_index], prices[i] (do đổi chỗ trực tiếp lên tham số prices mà không sao chép trước).

Cách sửa: Tạo một bản sao result = prices[:] ở đầu hàm, chạy Selection sort trên result, rồi trả về result[:limit].

## 3. Lỗi với k âm

- Với k = -2, range(-2) rỗng nên vòng for chạy 0 lượt.
- Lệnh prices[:-2] là lát cắt bỏ đi 2 phần tử cuối cùng của list, nên trả về [75, 99, 99, 389, 129, 149, 459] (7 giá) thay vì list rỗng.
- Với k = 0, vòng for cũng chạy 0 lượt, và prices[:0] tình cờ trả về list rỗng [] nên trông có vẻ đúng.

## 4. Lỗi khi k lớn hơn số món

Với list 4 món (n = 4) và k = 10, lỗi xảy ra ở lượt i = 4, tại dòng prices[i], prices[min_index] = prices[min_index], prices[i]. Nguyên nhân là vòng lặp vẫn tiếp tục chạy khi i vượt quá chỉ số hợp lệ của list (0 đến 3), nên gây lỗi IndexError.

## 5. Số phép so sánh của k lượt

Khi giới hạn số lượt thực tế là m = min(k, n) với k > 0, tổng số phép so sánh là:

S = (n - 1) + (n - 2) + ... + (n - m) = m(n - 1) - m(m - 1) / 2

Với n = 2000, k = 5 (m = 5):
- Chạy 5 lượt tốn: 5 * 1999 - (5 * 4) / 2 = 9995 - 10 = 9985 phép so sánh.
- Xếp cả list bằng Selection sort tốn: (2000 * 1999) / 2 = 1999000 phép so sánh.
- Chạy 5 lượt tốn ít hơn khoảng 200 lần so với xếp cả list.

## 6. Khi nào chạy k lượt

- Nên chạy k lượt khi k nhỏ hơn nhiều so với n (ví dụ dải Giá tốt chỉ lấy 3 đến 6 món trên shop có hàng nghìn món) và không cần sắp xếp toàn bộ list.
- Hai cách tốn số phép so sánh như nhau khi k >= n - 1, vì Selection sort chỉ cần tối đa n - 1 lượt để sắp xếp toàn bộ list.

## 7. Bộ nhớ phụ

- Bộ nhớ phụ sau khi sửa là O(n) vì phải tạo bản sao result = prices[:] cùng lát cắt trả về kích thước k <= n.
- Ý tưởng giữ list gốc không cần chép cả list: duy trì một danh sách lưu các chỉ số đã chọn (kích thước k). Mỗi lượt duyệt toàn bộ prices, bỏ qua các chỉ số đã có trong danh sách đó để tìm phần tử nhỏ nhất tiếp theo, giúp giảm bộ nhớ phụ xuống O(k).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| prices = [], k = 3 | [] | [] |
| prices = [259, 99, 149], k = 0 | [] | [] |
| prices = [259, 99, 149], k = -2 | [] | [] |
| prices = [120, 80, 95, 60], k = 10 | [60, 80, 95, 120] | [60, 80, 95, 120] |
| prices = [259, 99, 149, 389, 129, 99, 459, 75, 199], k = 3 | [75, 99, 99] (giữ nguyên list gốc) | [75, 99, 99] (giữ nguyên list gốc) |