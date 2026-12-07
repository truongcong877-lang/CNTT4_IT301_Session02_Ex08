# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
| ------ | ---------------- | ------------- |
| 6      | 2                | 2             |
| 7      | 2                | 3             |
| 0      | 0                | 0             |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng

start của trang 1 là 3, công thức đúng là: (page - 1) \* size

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

vì đang sử dụng công thức start = page \* size nên lát cắt vãn chạy bình thường và trả về 3 sản phẩm mới nhất

## 4. Bộ nhớ phụ của orders[::-1]

lát cắt của orders[::-1] dang tạo ra 1 bản sao mới của mảng gốc nên bộ nhớ phụ của get_page là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i   | Đơn thêm vào kết quả |
| ---- | --- | -------------------- |
| 1    | 3   | DH8004               |
| 2    | 2   | DH8003               |
| 3    | 1   | DH8002               |

## 6. Bảng độ phức tạp

|               | Thời gian | Bộ nhớ phụ |
| ------------- | --------- | ---------- |
| Trước khi sửa | O(n)      | O(n)       |
| Sau khi sửa   | O(size)   | O(size)    |
