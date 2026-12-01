# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm                                        | Đầu vào (kiểu dữ liệu)                  | Trả về khi hợp lệ                                           | Trả về / báo lỗi trong các bẫy                                                                                                                                                   |
| ------------------------------------------ | --------------------------------------- | ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `discounted_price(price, percent)`         | `price`: `int`, `percent`: `int`        | `int` (giá sau giảm, làm tròn xuống hàng nghìn, $\ge 1000$) | - `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`<br>- Sau giảm/làm tròn $< 1000$ (vd `1500` giảm `15%` -> `1275` hoặc ra `0`đ): trả về `1000` |
| `apply_discount_in_place(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `None` (sửa giá mới trực tiếp trên `prices`)                | - `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`<br>- `prices == []`: không đổi gì, trả về `None`                                             |
| `discounted_copy(prices, percent)`         | `prices`: `list[int]`, `percent`: `int` | `list[int]` (list mới giữ đúng thứ tự, `prices` giữ nguyên) | - `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`<br>- `prices == []`: trả về list mới `[]`, `prices` giữ nguyên                               |
| `total_after_discount(prices, percent)`    | `prices`: `list[int]`, `percent`: `int` | `int` (tổng giá sau giảm, không tạo list mới)               | - `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`<br>- `prices == []`: trả về `0`                                                              |

## 2. Công thức làm tròn xuống đến nghìn đồng

Chỉ dùng phép toán số nguyên:
$$\text{ket\_qua} = \max\left(1000,\ \left(\frac{\text{price} \times (100 - \text{percent})}{100} \mathbin{//} 1000\right) \times 1000\right)$$

| Giá gốc   | Giảm 15%                      | Sau làm tròn                              |
| --------- | ----------------------------- | ----------------------------------------- |
| `259.000` | `259000 * 85 // 100 = 220150` | `(220150 // 1000) * 1000 = 220000`        |
| `99.000`  | `99000 * 85 // 100 = 84150`   | `(84150 // 1000) * 1000 = 84000`          |
| `1.500`   | `1500 * 85 // 100 = 1275`     | `max(1000, (1275 // 1000) * 1000) = 1000` |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

- **`apply_discount_in_place(prices, percent)`**: 1 list duy nhất (`prices`), sửa trực tiếp tại chỗ và trả về `None`.
  prices ──► [ giá sau giảm ]

- **`discounted_copy(prices, percent)`**: 2 list độc lập (`prices` giữ nguyên giá gốc, list mới chứa giá sau giảm).
  prices ──► [ giá gốc ]
  mới ──► [ giá sau giảm ]

- **`total_after_discount(prices, percent)`**: 1 list (`prices` giữ nguyên), biến tổng chỉ là số nguyên (`int`), không tạo list nào.
  prices ──► [ giá gốc ]
  total ──► int

## 4. Độ phức tạp

| Hàm                       | Thời gian | Bộ nhớ phụ |
| ------------------------- | --------- | ---------- |
| `discounted_price`        | O(1)      | O(1)       |
| `apply_discount_in_place` | O(n)      | O(1)       |
| `discounted_copy`         | O(n)      | O(n)       |
| `total_after_discount`    | O(n)      | O(1)       |

- **Với 200.000 sản phẩm, hàm nào tạo thêm 200.000 phần tử?** Chỉ `discounted_copy` tạo thêm một list mới gồm 200.000 phần tử.
- **Vì sao màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè?** Vì `discounted_copy` tạo thêm list mới kích thước O(n) trước khi gán đè, tốn thêm bộ nhớ với gian hàng lớn; đồng thời dễ gán nhầm kết quả `None` của hàm áp dụng tại chỗ làm mất bảng giá.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

- **Số lần kiểm tra `percent` trong `discounted_copy` (200.000 sản phẩm):** Chạy **200.000 lần** (n lần) vì mỗi phần tử đều gọi `discounted_price`.
- **Có làm đổi Big-O không:** **Không**, kiểm tra `percent` tốn O(1) mỗi lần nên độ phức tạp vẫn là O(n) thời gian và O(n) bộ nhớ phụ.
- **List có bị giảm giá dở dang khi `percent` sai không:** **Không**, vì `discounted_price` kiểm tra ngay ở đầu hàm nên ném `ValueError` ở phần tử đầu tiên trước khi có phần tử nào bị ghi đè.
