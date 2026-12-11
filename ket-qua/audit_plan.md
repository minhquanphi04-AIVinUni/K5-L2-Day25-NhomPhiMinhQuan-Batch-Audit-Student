# Kế hoạch kiểm định · Nhóm NhomPhiMinhQuan (K5-L2)

## 1. Giả thuyết (≥ 3, mỗi giả thuyết có cách bác bỏ)

- **H1 (Sai độ cao cả lô – `L-Z`):** Một hoặc nhiều lô (đặc biệt các lô nhiều `Car` và `Cyclist` như `lo1`, `lo3`, `lo4`, `lo5`, `lo6`) bị lệch độ cao đáy box hàng loạt do sai lệch trục z giữa cảm biến/mặt đường và hệ tọa độ VF (tham chiếu `Car` −1,74 m, `Cyclist` −1,56 m). **Bác bỏ nếu** trung vị độ cao đáy box và độ lệch so với `ctx.ground_z` của mọi class (n ≥ 5) đều nằm trong khoảng ±0,20 m so với tham chiếu/mặt đất quanh box.
- **H2 (Sai kích thước cả lô – `L-SIZE`):** Một lô có kích thước (dài, rộng, cao) bị co giãn hệ thống (scale/calib sai hoặc hậu xử lý model) khiến tỉ lệ box nằm trong Bảng 4.3 giảm mạnh. **Bác bỏ nếu** trung vị dài, rộng, cao của từng class (n ≥ 5) nằm gọn trong Bảng 4.3 và tỉ lệ box đạt Bảng 4.3 ≥ 85% ở tất cả các lô.
- **H3 (Lệch vị trí mặt bằng – `L-XY`):** Tâm box trên mặt bằng (x, y) bị dịch chuyển có hệ thống so với cụm điểm LiDAR bên trong/quanh box (`ctx.points_in`). **Bác bỏ nếu** trung vị độ lệch tâm box so với tâm cụm điểm LiDAR bên trong box nhỏ hơn 0,25 m trên mọi class có đủ mẫu (n ≥ 5).
- **H4 (Ngược hướng – `L-YAW`):** Một lô bị xoay ngược hướng (lệch yaw ≈ π hoặc > 135°) trên nhóm `Cyclist` hoặc `Car` (kiểm tra đối xứng qua hướng chuyển động của `Car` lân cận trong bán kính 8 m bằng `ctx.neighbors` và đối chiếu ảnh camera). **Bác bỏ nếu** tỉ lệ `Cyclist` lệch yaw > 135° so với `Car` gần nhất < 25% và không thấy quay đầu hàng loạt khi mở ảnh camera đối chiếu.

## 2. Thống kê sẽ tính (script)

| Chỉ số | Theo class | So với | Ngưỡng cảnh báo |
| --- | --- | --- | --- |
| Trung vị đáy box (`z − h/2`) & độ lệch `ground_z` | Car, Truck, Bus, Cyclist, Pedestrian (n ≥ 5) | Đáy tham chiếu VF (README) & `ctx.ground_z` | `|median_base - ref| > 0,25 m` hoặc `|median(base - ground_z)| > 0,25 m` |
| Trung vị dài/rộng/cao & tỉ lệ trong Bảng 4.3 | Car, Truck, Bus, Cyclist, Pedestrian (n ≥ 5) | Bảng 4.3 (README) | Tỉ lệ đạt Bảng 4.3 < 0,80 hoặc trung vị ra ngoài Bảng 4.3 |
| Độ lệch tâm box vs tâm điểm LiDAR (`ctx.points_in`) | Car, Truck, Bus, Cyclist, Pedestrian (n ≥ 5) | Tâm cụm điểm LiDAR (≥ 5 điểm/box) | Trung vị độ lệch ngang `hypot(dx, dy) > 0,30 m` |
| Tỉ lệ Cyclist quay ngược yaw > 135° | Cyclist (n ≥ 5 cặp lân cận) | Yaw của Car gần nhất trong 8 m (`ctx.neighbors`) | Tỉ lệ > 0,35 (dấu hiệu nghi ngờ, mở camera xác nhận) |
| Tỉ lệ box bị cảnh báo theo mã E (E2, E3, E6) | Tất cả class | Ngưỡng từng box Day 24 | Tỉ lệ E2 hoặc E3 > 0,30 trong một lô |

## 3. Ngân sách 40 lần mở box

| Batch | T1 đã mở | Vòng 2 | Vòng 3 | Dự phòng | Tổng |
| --- | ---: | ---: | ---: | ---: | ---: |
| lo1 | 0 | 4 | 2 | 1 | 7 |
| lo2 | 0 | 4 | 2 | 1 | 7 |
| lo3 | 0 | 4 | 2 | 1 | 7 |
| lo4 | 0 | 4 | 2 | 1 | 7 |
| lo5 | 0 | 4 | 2 | 0 | 6 |
| lo6 | 0 | 4 | 2 | 0 | 6 |
| **Cộng** | **0** | **24** | **12** | **4** | **40** |

Cách rút box: Ở Vòng 2, ưu tiên mở tối đa 3 box bị script cảnh báo nặng nhất (lệch đáy, kích thước, tâm điểm hoặc yaw ngược) + 1 box ngẫu nhiên trong lô (dùng `random.seed("NhomPhiMinhQuan")`). Ở Vòng 3, mở 2 box khác với Vòng 2 để xác minh sau khi sửa (hoặc kiểm chứng lô sạch).

## 4. Khi nào dừng, khi nào kết luận

- **Script cảnh báo một batch:** Mở tối đa **3–4 box** (Vòng 2), xem góc nhìn bên (side view), nhìn từ trên (BEV) và ảnh camera trong CVAT để xác nhận lỗi lặp trước khi chạy `fix_lot.py` sửa cả batch.
- **Coi batch không có lỗi hàng loạt khi:** `batch_checks.py` không bật cờ `L-*` nào (`L-NONE`), tỉ lệ cờ E2/E3 thấp, và khi mở ngẫu nhiên **2–4 box** trong CVAT không thấy cùng một sai lệch hệ thống lặp lại.
- **Kết luận là lỗi hàng loạt khi:** Script bật cờ trên class có đủ mẫu (`n ≥ 5`), độ lệch trung vị rõ ràng so với các lô còn lại và được xác nhận trực quan trên ít nhất **2–3 box** mở trong CVAT (với `L-YAW` phải xác nhận bằng ảnh camera).

## 5. Thay đổi sau khóa (ghi giờ và lý do)

- Chưa có thay đổi.
