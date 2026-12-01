# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào | Trả về thông thường | Trường hợp biên / lỗi |
|---|---|---|---|
| `discounted_price(price, percent)` | Hai số nguyên: giá và phần trăm | Giá sau giảm, làm tròn xuống nghìn đồng và tối thiểu 1.000 | `percent` ngoài 1..90: `ValueError` với thông báo quy định |
| `apply_discount_in_place(prices, percent)` | List số nguyên và phần trăm | `None`, đồng thời sửa list hiện tại | List rỗng vẫn chạy; phần trăm sai báo `ValueError` trước khi sửa |
| `discounted_copy(prices, percent)` | List số nguyên và phần trăm | List mới cùng thứ tự, chứa giá sau giảm | List gốc không đổi; list rỗng trả `[]`; phần trăm sai báo `ValueError` |
| `total_after_discount(prices, percent)` | List số nguyên và phần trăm | Tổng giá sau giảm | List rỗng trả `0`; phần trăm sai báo `ValueError` |

## 2. Công thức làm tròn xuống đến nghìn

Với giá nguyên tính bằng đồng:
`(price * (100 - percent) // 100_000) * 1_000`, sau đó lấy giá lớn hơn giữa kết quả và `1_000`.

| Giá gốc | Giá chính xác sau giảm 15% | Làm tròn xuống nghìn |
|---:|---:|---:|
| 259.000 | 220.150 | 220.000 |
| 99.000 | 84.150 | 84.000 |
| 1.500 | 1.275 | 1.000 |

## 3. Các list trong bộ nhớ

- `apply_discount_in_place(prices, 15)`: chỉ một list. Tên `prices` của hàm và biến bên gọi cùng trỏ tới list đó; các phần tử được thay trực tiếp. Không có list mới.
- `discounted_copy(prices, 15)`: hai list: tham số `prices` vẫn là list gốc; `result` là list mới. Biến bên gọi `preview` trỏ tới `result`, còn `prices` trỏ tới list cũ.
- `total_after_discount(prices, 15)`: chỉ list đầu vào `prices` và một biến số nguyên `total`; không tạo list mới.

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | `O(1)` | `O(1)` |
| `apply_discount_in_place` | `O(n)` | `O(1)` |
| `discounted_copy` | `O(n)` | `O(n)` cho list kết quả |
| `total_after_discount` | `O(n)` | `O(1)` |

Với 200.000 sản phẩm, `discounted_copy` tạo thêm list 200.000 phần tử. Màn hình áp dụng không dùng bản sao rồi gán đè vì cách đó tạo thêm `O(n)` bộ nhớ, trái yêu cầu cập nhật ngay trên list hiện có.

## 5. Kiểm tra phần trăm và tính an toàn khi cập nhật

`discounted_price` tự kiểm tra phần trăm. Trong `discounted_copy` với 200.000 sản phẩm, hàm này được gọi 200.000 lần nên phép kiểm tra bên trong chạy 200.000 lần; hàm danh sách kiểm tra thêm một lần ở đầu để phần trăm sai vẫn bị báo lỗi với list rỗng. Tổng cộng 200.001 lần, vẫn là `O(n)` vì phép kiểm tra mỗi lần có chi phí `O(1)`.

`apply_discount_in_place` cũng kiểm tra phần trăm trước vòng lặp, nên phần trăm sai bị báo lỗi trước khi thay đổi bất kỳ phần tử nào. List không thể bị giảm dở dang do lỗi phần trăm.
