# Phân tích và thiết kế: khung giờ cao điểm

## 1. Input / Output

| Hàm                        | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ     | Trả về trong các bẫy                          |
| -------------------------- | ---------------------- | --------------------- | --------------------------------------------- |
| `parse_hour(text)`         | int                    | 20:15                 | Bẫy 1 — Thừa khoảng trắng                     |
| `parse_hour(text)`         | int                    | 20:15                 | Bẫy 2 — Chuỗi sai định dạng hoặc ngoài khoảng |
| `count_by_hour(times)`     | tuple(list[int], int)  | Từ 0 đến 23           | Bẫy 5 — Không có đơn hợp lệ                   |
| `peak_hour_message(times)` | str                    | 20:00 - 20:59 (3 đơn) | Bẫy 3 — Hai khung giờ bằng nhau               |
| `peak_hour_message(times)` | str                    | 20:00 - 20:59 (3 đơn) | Bẫy 4 — Giờ một chữ số khi hiển thị           |
| `peak_hour_message(times)` | str                    | 20:00 - 20:59 (3 đơn) | Bẫy 5 — Không có đơn hợp lệ                   |

## 2. Vì sao 24 ô đếm là đủ; các ô khác 0 sau kịch bản chạy thử

| Giờ | Số đơn |
| --- | ------ |
| 9   | 1      |
| 13  | 1      |
| 20  | 3      |
| 21  | 1      |

## 3. Các bước kiểm tra trong parse_hour

Xóa khoảng trắng hai đầu
Kiểm tra độ dài phải đúng 5 ký tự và ký tự ở giữa là dấu hai chấm
Tách phần giờ và phần phút, kiểm tra cả hai đều chỉ gồm chữ số
Ép kiểu sang số nguyên và kiểm tra miền giá trị

## 4. Mã giả của peak_hour_message

HÀM peak_hour_message(times):

    counts, invalid_count <= count_by_hour(times)
    best_hour <= -1
    max_orders <= 0

    DUYỆT hour TỪ 0 ĐẾN 23:
        NẾU counts[hour] > max_orders THÌ
            max_orders <= counts[hour]
            best_hour <= hour

    NẾU max_orders == 0 THÌ
        TRẢ VỀ "Chưa có đơn hàng hợp lệ. Bỏ qua {invalid_count} dòng lỗi."

    TRẢ VỀ "Giờ cao điểm: {best_hour:02d}:00 - {best_hour:02d}:59 ({max_orders} đơn). Bỏ qua {invalid_count} dòng lỗi."

## 5. Độ phức tạp

| Hàm                 | Thời gian | Bộ nhớ phụ |
| ------------------- | --------- | ---------- |
| `parse_hour`        | O(1)      | O(1)       |
| `count_by_hour`     | O(n)      | O(1)       |
| `peak_hour_message` | O(n)      | O(1)       |

So với cách lưu tất cả các giờ rồi sắp xếp:
Cách dùng 24 ô đếm chỉ duyệt danh sách đầu vào đúng 1 lần kết hợp quét 24 ô cố định nên đạt `O(n)`, nhanh hơn đáng kể so với cách lưu toàn bộ giờ hợp lệ rồi sắp xếp mất `O(n log n)`

## 6. Thêm khung giờ vắng nhất

Không cần thêm cấu trúc dữ liệu mới hay duyệt lại danh sách đơn hàng ban đầu
Độ phức tạp không thay đổi
