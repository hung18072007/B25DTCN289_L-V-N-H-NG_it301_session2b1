# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng làm đổi thứ tự; cách sửa; bộ nhớ phụ
- Dòng lỗi: prices.sort(reverse=True) vì sắp xếp tại chỗ làm đổi list gốc.
- Cách sửa:
    ranked = sorted(prices, reverse=True)
    return ranked[:k]
- Bộ nhớ phụ sau khi sửa: O(n) (do sorted tạo bản sao n phần tử).

## 2. Nếu viết ranked = prices.sort(reverse=True)
- prices vẫn bị đổi thứ tự.
- sort() trả về None nên ranked là None, khi cắt ranked[:k] sẽ báo lỗi TypeError.

## 3. Bản sao trong average_price
- Với 100.000 sản phẩm, copy = prices[:] tạo thêm 100.000 phần tử.
- Không cần bản sao vì hàm chỉ đọc để tính tổng, không sửa prices.
- Bộ nhớ phụ: trước sửa O(n), sau sửa O(1).

## 4. ZeroDivisionError và cách sửa
- Với [], len(copy) bằng 0 nên phép chia total / 0 gây lỗi ZeroDivisionError.
- Sửa: thêm kiểm tra ở đầu hàm: if not prices: return None.

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá
- Không, discounted và prices cùng trỏ tới một list.
- Lệnh làm giảm giá gốc: discounted[i] = discounted[i] * (100 - percent) // 100.

## 6. Viết lại cheapest_after_discount với bộ nhớ phụ O(1)
    def cheapest_after_discount(prices, percent):
        if not prices:
            return None
        cheapest = prices[0] * (100 - percent) // 100
        for p in prices:
            discounted_price = p * (100 - percent) // 100
            if discounted_price < cheapest:
                cheapest = discounted_price
        return cheapest

- Không cần tạo list mới vì chỉ cần tìm một giá nhỏ nhất, dùng 1 biến đơn là đủ.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| top_prices | O(n log n) | O(n) |
| average_price | O(n) | O(1) |
| cheapest_after_discount | O(n) | O(1) |
