# TK-3 · Toàn bộ box trong lo1 bị lệch vị trí mặt bằng XY (L-XY)

- **Mã:** TK-3
- **Batch:** lo1
- **Mức:** chinh (đáng kể)
- **Trạng thái:** mở
- **Kiểu:** L-XY
- **Hiện tượng:** Tâm các box trong `lo1` bị dịch chuyển có hệ thống trên mặt bằng `(x, y)` so với cụm điểm LiDAR thực tế (`med_xy_off = 0,316 m` trên `Cyclist` và `0,352 m` trên `Pedestrian`).
- **Bằng chứng:** `ket-qua/batch_report.json` bật cờ `L-XY` cho `lo1`: `med_dx_cyclist = -0,175 m`, `med_dy_cyclist = +0,226 m` (`n=65`); `med_dx_pedestrian = -0,199 m`, `med_dy_pedestrian = +0,249 m`. Khi kiểm tra dịch thử `(-0,25, +0,35)`, trung vị số điểm bên trong box `Cyclist` tăng từ `52,0` lên `91,0` điểm và `Pedestrian` từ `10,0` lên `32,0` điểm.
- **Ví dụ:** `lo1`, các box `Cyclist` và `Car` kiểm tra tại V2 trong `ket-qua/audit_log.csv`.
- **Tác động:** 220 box trong `lo1` bị lệch tâm ~0,43 m so với vật thể thật, làm giảm IoU 3D nghiêm trọng nếu dùng làm nhãn huấn luyện.
- **Đề nghị:** Kiểm tra đồng bộ thời gian (timestamp / ego-motion compensation) giữa LiDAR và hệ tọa độ xuất pre-label ở `lo1`.
- **Đã làm:** Nhóm đã sửa bằng `scripts/fix_lot.py data/lo1/prelabel.json --out ket-qua/lo1_fixed.json --dx -0.25 --dy 0.35`, xóa sạch cờ `L-XY` trong `batch_report_sau_sua.json` (còn cảnh báo `L-Z` trên `Cyclist` do chạy trên vỉa hè cao nên tạm đặt `Hold` để xác nhận thêm trên CVAT).
