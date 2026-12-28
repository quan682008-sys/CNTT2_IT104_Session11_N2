# N2 · Hai điểm ngắt cho phần đầu trang Lông Vũ

## 1. Chiều cao phần đầu trang

Kết quả đo trên Chromium 143 ở chế độ mô phỏng thiết bị, với phông Manrope đã tải xong. Chiều cao bao gồm phần đệm trên và dưới.

| Bề rộng màn hình (px) | Chiều cao của `.site-header` (px) |
| ---: | ---: |
| 390 | 168 |
| 768 | 113,6 |
| 1024 | 72 |
| 1280 | 72 |

## 2. Bề rộng nhỏ nhất để ba khối nằm cùng hàng

Khi tăng bề rộng từng pixel từ 768 px, tên nhà thi đấu, biểu mẫu tìm sân và menu lần đầu nằm cùng hàng ở **805 px**. Ở **804 px**, menu vẫn nằm ở hàng thứ hai.

Từ 768 px, phần đầu trang chuyển sang xếp ngang và cho phép xuống dòng. Ba khối cần tổng cộng 741 px, gồm tên nhà thi đấu (93 px), biểu mẫu (357 px) và menu (291 px). Hai khoảng cách giữa các khối chiếm thêm 32 px, phần đệm trái và phải chiếm thêm 32 px.

Vì vậy, bề rộng cần thiết trong lần đo này là **741 + 32 + 32 = 805 px**. Ở 768 px còn thiếu 37 px nên menu xuống dòng.
