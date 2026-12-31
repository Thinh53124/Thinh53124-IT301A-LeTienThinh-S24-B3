# Phân tích và thiết kế: khung giờ đông chuyến của Be

## 1. Input / Output

- Chức năng 1 — Input: không có. Output: in từng dòng `<giờ>h: <số> chuyến`, sau cùng `Có 24 giờ`. Dữ liệu gốc không thay đổi.
- Chức năng 2 — Input: `k` từ 1 đến 24. Output: `Đông nhất: <khung>, <tổng> chuyến`. Với `k=1`, kết quả là `8h-8h, 510`; với `k=24`, kết quả là `0h-23h, 5550`. Hàm nghiệp vụ trả `None` khi k không hợp lệ.
- Chức năng 3 — Input: `k` từ 1 đến 24. Output: `Vắng nhất: <khung>, <tổng> chuyến`. Với `k=1`, kết quả là `3h-3h, 10`; với `k=24`, kết quả là `0h-23h, 5550`. Hàm nghiệp vụ trả `None` khi k không hợp lệ.
- Chức năng 4 — Input: `k` từ 1 đến 24. Output: `Trung bình trượt <k> giờ (<m> khung): <các trung bình, 1 chữ số thập phân>`. Hàm nghiệp vụ trả list rỗng khi k không hợp lệ.
- Chức năng 5 — Input: không có. Output: `Tạm biệt!` rồi kết thúc; EOF cũng kết thúc an toàn.
- Nhập k ở menu — 0, 25, chữ hoặc chuỗi rỗng in `Lỗi: Số giờ phải là số nguyên từ 1 đến 24`, sau đó menu tiếp tục.
- Chọn chức năng — Giá trị ngoài 1-5 in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi menu tiếp tục.

Các hàm nghiệp vụ chỉ nhận dữ liệu và trả kết quả; không gọi `input()` hoặc `print()`. Các hàm không sửa list chuyến ban đầu.

## 2. Luồng chương trình

1. Tạo list chuyến bằng `make_trips()` và lấy số giờ `n = len(trips)`.
2. In menu, đọc lựa chọn.
3. Nếu chọn 1, in chuyến của từng giờ và số giờ; nếu chọn 5, in lời chào tạm biệt và dừng.
4. Nếu chọn 2, 3 hoặc 4, đọc `k` rồi kiểm tra bằng `check_window`. Khi dữ liệu sai, in tiền tố `Lỗi:` cùng thông báo và quay lại menu.
5. Với dữ liệu hợp lệ, gọi hàm tương ứng: `busiest`, `quietest` hoặc `moving_average`; định dạng và in kết quả.
6. Với lựa chọn ngoài 1-5, in thông báo lựa chọn không hợp lệ và tiếp tục vòng lặp.

## 3. Các bước và lưu đồ của `window_sums`

1. Nếu `k` không phải số nguyên hợp lệ trong khoảng 1 đến `n`, trả list rỗng.
2. Cộng `k` phần tử đầu để có tổng cửa sổ đầu tiên; đưa tổng đó vào kết quả.
3. Với mỗi vị trí kết thúc tiếp theo, cộng phần tử mới ở bên phải và trừ phần tử vừa rời cửa sổ bên trái.
4. Thêm tổng mới vào kết quả rồi trả list. Dữ liệu đầu vào không bị sửa.

Lưu đồ dạng chữ:

```text
 Bắt đầu
    |
 Kiểm tra 1 <= k <= n?
   / \
 Không  Có
  |     |
 Trả [] Tính tổng giờ 0 đến k-1, lưu vào kết quả
          |
    Còn giờ mới để thêm?
       /       \
     Không      Có
      |          |
 Trả kết quả   Tổng = tổng + giờ mới - giờ cũ
                 |
          Thêm tổng vào kết quả
                 |
                 └──── quay lại kiểm tra
```

Bảng chạy tay với `k = 3`; khung đầu tiên gồm giờ 0-2, tổng ban đầu là 80:

| Khung | Giờ thêm vào | Giờ bỏ ra  | Tổng mới |
|-------|--------------|------------|----------|
| 0h-2h | —            | —          | 80       |
| 1h-3h | 3h: 10       | 0h: 40     | 50       |
| 2h-4h | 4h: 20       | 1h: 25     | 45       |
| 3h-5h | 5h: 60       | 2h: 15     | 90       |
| 4h-6h | 6h: 180      | 3h: 10     | 260      |

## 4. Số khung và cách giữ khung sớm nhất

Với `n` giờ và khung hợp lệ `1 <= k <= n`, số khung là `n - k + 1`: giờ bắt đầu lần lượt từ 0 đến `n-k`. Nếu `k > n`, không đủ giờ liên tiếp để tạo một khung nên số khung bằng 0.

Trong `busiest`, cập nhật kết quả chỉ khi tổng mới `>` tổng tốt nhất hiện tại, không dùng `>=`. Do đó khi bằng nhau, vị trí đầu tiên được giữ lại. Với `k=1`, giờ 8 và giờ 18 đều có 510 chuyến; khi xét giờ 18, tổng không lớn hơn 510 nên vẫn chọn khung sớm `8h-8h`. `quietest` dùng tương tự với dấu `<`.

## 5. Số phép cộng và Big-O

Với `n = 300.000`, `k = 100.000`, số khung là `300.000 - 100.000 + 1 = 200.001`.

| Cách tính          | Phép cộng                                              | Độ phức tạp                  |
|--------------------|--------------------------------------------------------|------------------------------|
| Cộng từng khung    | 20.000.100.000 (200.001 * 100.000 lượt cộng phần tử)   | O((n-k+1)k), tổng quát O(nk) |
| Cửa sổ trượt       | 300.000 phép cộng và 200.000 phép trừ                  | O(n)                         |

Cửa sổ trượt cộng 100.000 giá trị để tính khung đầu; 200.000 khung tiếp theo cần thêm một phép cộng và một phép trừ mỗi khung. Vì vậy chỉ có 300.000 phép cộng và 200.000 phép trừ, tuyến tính theo số giờ thay vì tính lại toàn bộ `k` giờ cho từng khung.
