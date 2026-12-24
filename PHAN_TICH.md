# Phân tích và thiết kế: lịch suất chiếu CGV

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Thông báo lỗi |
|---|---|---|---|
| Xem lịch | Tiêu chí 1, 2 hoặc 3 | In danh sách suất theo thứ tự tương ứng | `Lỗi: Tiêu chí phải là 1, 2 hoặc 3` |
| Đặt vé | Mã suất, số vé | Trừ ghế trống và in số ghế còn lại | Không có suất, hết vé hoặc số vé không hợp lệ |
| Xem suất còn vé | Không cần nhập thêm | In các suất có ghế trống theo giờ tăng | Không có lỗi dữ liệu |
| Thoát | Chọn 4 | In `Tạm biệt!` và kết thúc | — |

## 2. Luồng chương trình

1. Tạo danh sách suất chiếu bằng `make_shows()`.
2. Lặp và in menu chính.
3. Nếu chọn 1: in menu tiêu chí, gọi `sort_shows()` và in kết quả.
4. Nếu chọn 2: nhập mã suất và số vé, gọi `book()`.
5. Nếu chọn 3: gọi `still_open()` và in danh sách còn vé.
6. Nếu chọn 4: thông báo tạm biệt và dừng vòng lặp.
7. Lựa chọn menu không hợp lệ thì in thông báo lỗi và quay lại menu.

## 3. Khóa tuple của ba tiêu chí, chạy tay tiêu chí 2

- Tiêu chí 1: `(s[2], s[3])` — giờ tăng, sau đó phòng tăng.
- Tiêu chí 2: `(-s[4], s[2], s[3])` — ghế trống giảm, sau đó giờ tăng, rồi phòng tăng.
- Tiêu chí 3: `(s[1], s[2])` — tên phim A-Z, sau đó giờ tăng.

Với tiêu chí 2:
- S02 có 120 ghế → đứng đầu.
- S05 có 80 ghế → đứng thứ hai.
- S03, S06, S01 cùng 42 ghế → so tiếp giờ: S03 (09:15) trước S06 và S01 (19:30); cùng 19:30 thì phòng 1 của S06 trước phòng 3 của S01.
- S04 có 0 ghế → cuối cùng.

Kết quả: `S02, S05, S03, S06, S01, S04`.

## 4. Vì sao reverse=True sai

`reverse=True` đảo chiều toàn bộ khóa sắp xếp. Nếu khóa là `(ghế, giờ, phòng)`, khi đảo chiều thì cả giờ và phòng cũng giảm dần. Bài yêu cầu chỉ ghế trống giảm dần, còn giờ và phòng vẫn tăng dần. Vì vậy dùng khóa `(-s[4], s[2], s[3])` và không truyền `reverse=True`.

## 5. Big-O, sorted và list.sort()

- `sorted()` có độ phức tạp thời gian trung bình và xấu nhất `O(n log n)`, tạo danh sách mới và giữ nguyên danh sách gốc.
- `list.sort()` cũng có độ phức tạp `O(n log n)` nhưng sắp xếp trực tiếp trên danh sách ban đầu.
- Bài yêu cầu không sửa lịch gốc nên dùng `sorted()`.
- Mỗi tiêu chí chỉ gọi `sorted()` một lần; với 20.000 suất, thuật toán `O(n log n)` đáp ứng yêu cầu hiệu năng.
