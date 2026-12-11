# Ghi chú script · Nhóm NhomPhiMinhQuan

1. **Quy tắc đo cả batch bắt được gì, với ngưỡng nào:**
   - `batch_rule_base` (`L-Z`): tính trung vị `base(box) - ctx.ground_z(box)` theo từng class (`n >= 15`), cờ khi `|median| > 0,25 m`. Bắt được **lo6 (`L-Z`)**: `Car` lệch `+0,518 m` (`n=128`), `Cyclist` `+0,555 m` (`n=59`), `Pedestrian` `+0,873 m` (`n=5`).
   - `batch_rule_size` (`L-SIZE`): tính trung vị `l, w, h` và tỉ lệ đạt Bảng 4.3 theo từng class (`n >= 15`), cờ khi tỉ lệ `< 0,50` hoặc trung vị ngoài Bảng 4.3. Bắt được **lo4 (`L-SIZE`)**: `Car` (`n=135`) có trung vị `3,54 × 1,486 × 1,274 m`, tỉ lệ đạt Bảng 4.3 là `0,000` (0%).
   - `batch_rule_xy` (`L-XY`): tính trung vị độ lệch ngang `hypot(dx, dy)` giữa tâm box và tâm cụm điểm `ctx.points_in(box)` trên `Cyclist` và `Pedestrian` (`n >= 15`), cờ khi `med_xy_off > 0,28 m`. Bắt được **lo1 (`L-XY`)**: `Cyclist` lệch `0,316 m` (`med_dx = -0,175 m`, `med_dy = +0,226 m`), `Pedestrian` lệch `0,352 m` (`med_dx = -0,199 m`, `med_dy = +0,249 m`).
   - `batch_rule_yaw` (`L-YAW`): tính tỉ lệ `Cyclist` có góc `yaw` lệch `> 135°` so với `Car` gần nhất trong 8 m (`pairs >= 10`), cờ khi tỉ lệ `> 0,38`. Bắt được dấu hiệu ở **lo3 (`L-YAW`)**: `7/17` cặp (`0,412`).
   - Tổng số cờ từng box (`flags.csv`) giảm từ **516** xuống **397** sau khi sửa `lo1`, `lo4`, `lo6`.

2. **Cảnh báo nhầm đã thấy (batch nào, vì sao):**
   - **lo3 (`L-YAW`, 41,2%):** `batch_rule_yaw` chỉ so sánh hướng `Cyclist` với `Car` gần nhất trong 8 m. Khi có xe đạp đi ngược chiều làn hoặc xe ô tô đỗ ngược chiều bên đường, tỉ lệ `> 135°` tăng lên ~41% nhưng không phải toàn bộ `Cyclist` bị xoay ngược 180°. Cần mở ảnh camera CVAT để xác nhận trước khi sửa.
   - **lo1 sau sửa (`L-Z` trên `Cyclist`):** Sau khi sửa `L-XY` (`dx=-0,25, dy=+0,35`), `batch_rule_base` vẫn cảnh báo `Cyclist` có `base - ground_z = +0,312 m`, nhưng đối chiếu với phân vị 5% độ cao điểm bên trong box (`base - pts_p5_z = -0,191 m`) cho thấy các xe đạp đang chạy trên vỉa hè/làn cao hơn mặt đường 0–4 m quanh nó, không phải box bị bay lơ lửng.
   - **lo5 (`Pedestrian n=10`):** Mẫu nhỏ (`n=10`) có `base - ground_z = +0,494 m` nhưng `Car` (`+0,143 m`) và `Cyclist` (`+0,026 m`) đều bình thường; ngưỡng `n >= 15` đã giúp tránh báo nhầm `L-Z` cho `lo5`.

3. **Thứ script không bắt được và cách nhóm bù bằng cách mở box:**
   - Script không có ground-truth nên không bắt được **E1** (xe quay ngược 180° nhưng cùng trục với làn), **E4** (nhầm class giữa `Car`/`Truck` nhỏ hoặc `Cyclist`/`Pedestrian`), **E5** (thiếu box cho vật có thật) và **E8** (sai thuộc tính `occluded`).
   - Nhóm bù bằng cách mở **40 box** theo ngân sách trong `audit_log.csv` (kết hợp góc nhìn BEV, side view và 7 ảnh camera trong CVAT) và rút **60 box QC** ở T6.
