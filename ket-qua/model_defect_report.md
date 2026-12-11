# Báo cáo lỗi model · Nhóm NhomPhiMinhQuan

## 1. Tóm tắt

Qua kiểm định 6 lô pre-label PointPillars (`lo1`–`lo6`), nhóm phát hiện 3 lô bị lỗi cả lô rõ rệt: **`lo6` bị `L-Z`** (toàn bộ 192 box bay cao `+0,535 m` so với mặt đất), **`lo4` bị `L-SIZE`** (135 box `Car` bị thu nhỏ còn `3,54 × 1,49 × 1,27 m`, 0% đạt Bảng 4.3), và **`lo1` bị `L-XY`** (220 box lệch mặt bằng `dx ≈ -0,25 m, dy ≈ +0,35 m`). Ngoài ra `lo3` có dấu hiệu `L-YAW` (`7/17` cặp `Cyclist–Car` lệch > 135°) nhưng nghi ngờ do hai chiều lưu thông. Nhóm đã sửa `lo1`, `lo4`, `lo6` bằng `scripts/fix_lot.py`, giúp giảm tổng số cờ box từ **516** xuống **397**.

## 2. Lỗi theo class × khoảng cách × batch

Số box bị cảnh báo (ít nhất 1 mã E2/E3/E6) trên tổng số box trong khoảng cách đó (nguồn: `ket-qua/flags.csv` trước sửa và `data/lo<n>/prelabel.json`):

| Batch | Class | < 15 m | 15–30 m | 30–50 m | Nguồn số |
|---|---|---:|---:|---:|---|
| lo1 | Car | 10/29 | 22/55 | 24/57 | `flags.csv` (trước sửa) |
| lo1 | Cyclist | 7/9 | 23/35 | 8/25 | `flags.csv` (trước sửa) |
| lo1 | Pedestrian | 0/1 | 2/3 | 4/5 | `flags.csv` (trước sửa) |
| lo2 | Car | 1/17 | 3/17 | 4/27 | `flags.csv` |
| lo2 | Truck | 0/3 | 1/3 | 0/2 | `flags.csv` |
| lo2 | Bus | 0/0 | 0/0 | 1/2 | `flags.csv` |
| lo2 | Cyclist | 0/3 | 5/16 | 4/11 | `flags.csv` |
| lo2 | Pedestrian | 1/3 | 0/5 | 1/5 | `flags.csv` |
| lo3 | Car | 4/31 | 6/43 | 23/64 | `flags.csv` |
| lo3 | Cyclist | 4/9 | 5/15 | 6/14 | `flags.csv` |
| lo3 | Pedestrian | 0/0 | 1/3 | 2/4 | `flags.csv` |
| lo4 | Car | 17/28 | 24/51 | 24/56 | `flags.csv` (trước sửa) |
| lo4 | Cyclist | 3/4 | 10/16 | 1/10 | `flags.csv` (trước sửa) |
| lo4 | Pedestrian | 0/0 | 0/2 | 2/3 | `flags.csv` (trước sửa) |
| lo5 | Car | 8/29 | 17/36 | 16/58 | `flags.csv` |
| lo5 | Cyclist | 3/4 | 9/24 | 6/21 | `flags.csv` |
| lo5 | Pedestrian | 2/2 | 3/6 | 2/2 | `flags.csv` |
| lo6 | Car | 29/32 | 32/51 | 32/45 | `flags.csv` (trước sửa) |
| lo6 | Cyclist | 9/9 | 25/31 | 6/19 | `flags.csv` (trước sửa) |
| lo6 | Pedestrian | 0/0 | 2/3 | 2/2 | `flags.csv` (trước sửa) |

## 3. Nguyên nhân gốc

| Batch | Nguyên nhân (nhãn / model / cảm biến / quy trình) | Bằng chứng |
|---|---|---|
| lo1 | `cảm biến` / `quy trình` | Toàn bộ 220 box lệch `(dx, dy)` có hệ thống so với cụm điểm LiDAR (`med_xy_off` Cyclist `0,316 m`, Ped `0,352 m`). Khi dịch `(-0,25, +0,35)`, `med_pts` Cyclist tăng từ `52 → 91`. |
| lo2 | Không lỗi cả lô | Chỉ có lỗi lẻ ở khoảng cách xa (`Car` 8/61, `Pedestrian` 2/13), không có độ lệch hệ thống. |
| lo3 | `quy trình` (dấu hiệu chưa đủ khẳng định) | `Cyclist` lệch > 135° so với `Car` gần nhất chiếm 7/17 cặp (`41,2%`), cần kiểm tra camera để phân biệt `L-YAW` với xe đạp đi ngược chiều. |
| lo4 | `model` | Riêng class `Car` (`n=135`) bị co kích thước còn `3,54 × 1,49 × 1,27 m` (0% trong Bảng 4.3), trong khi `Cyclist` (`1,90 × 0,68 × 1,77 m`) và `Pedestrian` vẫn bình thường. |
| lo5 | `model` (lỗi lẻ trên Pedestrian) | `Car` và `Cyclist` bình thường; chỉ `Pedestrian` (`n=10`) có `E2=70%` và `E3=30%` rải rác (`diff` từ `-0,45 m` đến `+1,06 m`), không phải lỗi cả lô. |
| lo6 | `cảm biến` / `quy trình` | Toàn bộ 192 box bay cao hơn mặt đất: `base - ground_z` trung vị `+0,518 m` (Car), `+0,555 m` (Cyclist), `+0,873 m` (Pedestrian); tỉ lệ E2 > 68% ở mọi class. |

## 4. So với Day 24

Ở Day 24, lỗi chủ yếu đến từ **người gán nhãn** (quên chỉnh yaw chính xác 180°, vẽ box hơi thừa/thiếu kích thước trên từng vật thể đơn lẻ, hoặc bỏ sót vật ở xa). Ngược lại ở Day 25, lỗi của **pre-label model / pipeline** mang tính **hệ thống trên cả lô hoặc cả class** (dịch chuyển toàn bộ tọa độ `z` ở `lo6`, lệch `xy` ở `lo1`, co hệ số kích thước `Car` ở `lo4`), đồng thời PointPillars vẫn yếu ở nhóm `Pedestrian` và vùng `30–50 m` (tỉ lệ E2/E6 tăng rõ theo khoảng cách, ví dụ `lo3 Car` từ 4/31 ở `<15m` lên 23/64 ở `30–50m`).

## 5. Chưa xem

- Chưa kiểm tra hết các frame thuộc nhóm `30–50 m` có ít hơn 5 điểm LiDAR (`E6`) và chưa đối chiếu toàn bộ 7 cặp `Cyclist–Car` lệch yaw > 135° trong `lo3` trên ảnh camera CVAT (đã đưa `lo3` vào trạng thái `Hold` chờ xác minh trực quan).
- Các box `Bus` (`n=2`) và `Truck` (`n=8`) ở `lo2` có cỡ mẫu nhỏ nên không áp dụng quy tắc thống kê cả lô.
