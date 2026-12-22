
# Bài N1 – Kết quả kiểm tra

## 1. Bảng số đo

| Đo | Trước khi sửa | Sau khi sửa |
|---|---:|---:|
| Bề rộng `main` | 960 px | 90% chiều rộng phần tử cha |
| Bề rộng khung đặt lịch tính đến viền | Chưa đo | Chưa đo |
| Mép phải khung đặt lịch so với mép màn hình 390 px | Chưa đo | Chưa đo |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | Chưa đo | Chưa đo |

## 2. Giải thích

**Câu 1: Vì sao khung đặt lịch rộng 100% mà vẫn tràn?**

Vì mặc định `box-sizing` là `content-box`, chiều rộng 100% chỉ tính vùng nội dung. Padding và border được cộng thêm bên ngoài nên tổng chiều rộng lớn hơn phần tử cha.

**Câu 2: Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt?**

Vì `rem` được dùng cho cỡ chữ để chữ thay đổi theo cài đặt trình duyệt. Padding và border dùng `px` nên giữ kích thước cố định, không làm mất khả năng co giãn của chữ.
