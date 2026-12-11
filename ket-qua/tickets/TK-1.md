# TK-1 · Toàn bộ box trong lo6 bay cao hơn mặt đường ~0,53 m (L-Z)

- **Mã:** TK-1
- **Batch:** lo6
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-Z
- **Hiện tượng:** Toàn bộ 192 box ở cả 3 class trong `lo6` đều bị dịch lên theo trục `z` khoảng `+0,53 m` so với mặt đất quanh box (`median(base - ground_z) = +0,535 m`).
- **Bằng chứng:** `ket-qua/batch_report.json` ghi nhận `lo6` bật cờ `L-Z`: `Car` (`n=128`) có `median_base = -1,23 m` (so với tham chiếu `-1,74 m`), `base - ground_z = +0,518 m`, tỉ lệ E2 = `71%`; `Cyclist` (`n=59`) có `median_base = -0,89 m`, `base - ground_z = +0,555 m`, E2 = `68%`; `Pedestrian` (`n=5`) có `base - ground_z = +0,873 m`, E2 = `80%`. Đã ghi nhận trong `audit_log.csv` (lo6 V2/V3).
- **Ví dụ:** `lo6`, `s01f29:p1` (`Car`) và các box `Car`/`Cyclist` trong `flags.csv` của `lo6`.
- **Tác động:** Ảnh hưởng 192/192 box (100% lô); nếu Release trực tiếp, toàn bộ nhãn 3D sẽ lệch độ cao > 0,5 m, không khớp point cloud mặt đường.
- **Đề nghị:** Đội model/pipeline kiểm tra lại phép hiệu chuẩn trục `z` (ground-plane offset / LiDAR extrinsic height) trước khi xuất pre-label cho `lo6`.
- **Đã làm:** Nhóm đã chạy `scripts/fix_lot.py data/lo6/prelabel.json --out ket-qua/lo6_fixed.json --dz -0.53`, đưa `median_base_car` về `-1,76 m` và `median_base_cyclist` về `-1,42 m`; `batch_report_sau_sua.json` hết cờ `L-Z` (`L-NONE`).
