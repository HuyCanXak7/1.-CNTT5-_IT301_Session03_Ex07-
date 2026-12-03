# Phân tích lỗi

## Hàm balance_after

Mã cũ luôn tính lãi trên tiền gốc ban đầu:

- Năm 1: 10.000.000 + 600.000 = 10.600.000đ
- Năm 2: 10.600.000 + 600.000 = 11.200.000đ
- Năm 3: 11.200.000 + 600.000 = 11.800.000đ

Năm 1 đúng vì số dư đầu năm là tiền gốc. Từ năm 2, phải tính lãi trên số dư năm trước. Kết quả đúng sau 3 năm là 11.910.160đ.

Trường hợp nhỏ nhất là `years == 0`, nhưng mã cũ chỉ dừng khi `years == 1`. Hàm tiếp tục gọi với -1, -2, ... đến khi gây `RecursionError`. Cơ sở đúng là trả về `principal` khi `years == 0`.

## Hàm history

`list.append()` sửa list tại chỗ nhưng trả về `None`. Vì vậy tầng `years=1` trả về `None`, rồi tầng `years=2` gây `AttributeError` khi gọi `.append` trên `None`.

Bản sửa trả về list sau khi thêm số dư. Nó gọi `balance_after` n lần với `years=n`. Có thể giảm xuống n lời gọi tổng cộng bằng cách dùng số dư cuối list để tính năm tiếp theo, không gọi `balance_after` bên trong `history`.

## Làm tròn lãi

Lãi phải làm tròn xuống mỗi năm theo quy định. Ví dụ gửi 1đ, lãi 50%, trong 2 năm: làm tròn mỗi năm cho kết quả 1đ; tính gộp rồi làm tròn cuối kỳ cho 2đ.