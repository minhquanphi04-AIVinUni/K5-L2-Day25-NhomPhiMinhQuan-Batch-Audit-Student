# Báo cáo cá nhân · Phí Minh Quân (2A202603081 · P1)

- **Lớp:** K5-L2
- **Nhóm:** NhomPhiMinhQuan
- **Vai trò:** P1 — Trưởng nhóm; phụ trách setup môi trường, giải mã dữ liệu, tạo 6 task CVAT, điền `TEAM.md`, lập `audit_plan.md` (T2), điều phối ngân sách 40 lượt mở box, tham gia T4 theo vòng (V1: `lo1, lo2` → V2: `lo5, lo6` → V3: `lo3, lo4`), tổng hợp `group_report.md` và `ket-qua/present.pdf`.

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label `Car` gần giúp tiết kiệm công sửa; `Pedestrian` xa dễ nhiễu | Công sửa `prelabel -> bản sửa` thấp (`0,5`), nhưng nhiều box xa/ít điểm cần lọc | Chia ngân sách 40 lượt tập trung vào các lô có cờ script |
| Lô của tôi ở vòng 1 (lo1, lo2) | `lo1` có dấu hiệu `L-XY` trên nhiều class; `lo2` sạch (`L-NONE`) | `lo1` `Cyclist` lệch ngang `0,316 m` (`dx=-0,175, dy=+0,226`), `Pedestrian` `0,352 m`; `lo2` không cờ | Đẩy `lo1, lo2` sang V2 mở CVAT kiểm chứng trực tiếp |
| Lô của tôi ở vòng 2 (lo5, lo6) | `lo6` bị `L-Z` hệ thống; `lo5` chỉ có lỗi lẻ trên `Pedestrian` | `lo6` mọi class bay cao (`Car +0,518 m`, `Cyclist +0,555 m`); `lo5` `Car/Cyclist` sát đất | Chạy sửa `lo6` bằng `--dz -0.53`, giữ nguyên `lo5` |
| Lô của tôi ở vòng 3 (lo3, lo4) | `lo4` sau sửa `L-SIZE` đạt chuẩn; `lo3` vẫn còn dấu hiệu `L-YAW` | `lo4` sau scale về `L-NONE` (từ 0% lên 61% Bảng 4.3); `lo3` còn `7/17` cặp > 135° | Mở thêm box `lo3` xác minh camera hai chiều trước khi chốt `Hold` |
| Một cảnh báo của script mà tôi cho là nhầm | `lo5` (`Pedestrian n=10`) và cờ `L-Z` sau sửa trên `lo1 Cyclist` | `lo1 Cyclist` `base - pts_p5_z = -0,191 m` (nằm trên vỉa hè cao hơn mặt đường) | Chốt `Hold` cho `lo1` thay vì ép `dz` làm hỏng `Car` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Box ở `lo6` nhìn riêng lẻ tưởng chỉ lệch nhẹ nhưng cả lô đều bay cao | Toàn bộ 128 `Car` và 59 `Cyclist` ở `lo6` cùng lệch `+0,52` đến `+0,56 m` | Áp dụng phép dịch chung `--dz -0.53` cho toàn bộ `lo6` |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Ở `lo1`, sau khi sửa `L-XY` hết lệch ngang thì xuất hiện cờ `L-Z` riêng trên `Cyclist` (`+0,312 m`); nhóm quyết định **Hold** thay vì **Release** hay sửa thêm `dz` để tránh làm lệch `Car` (`+0,089 m`), nhưng vẫn cần kiểm tra thêm ảnh camera các frame `Cyclist` trên vỉa hè.

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box là sai sót cục bộ trên một vật thể đơn lẻ (như box ma hoặc lệch đáy ở vài pedestrian xa), không lặp lại có hệ thống. Lỗi cả lô là cùng một độ lệch lặp lại trên đa số box của một class hoặc toàn bộ lô. Ví dụ mã **`L-Z`** ở `lo6`: trung vị `base(box) - ground_z` của `Car` (`n=128`) là **`+0,518 m`** (`median_base_car = -1,23 m` so với tham chiếu `-1,74 m`) và `Cyclist` (`n=59`) là **`+0,555 m`**, vượt xa ngưỡng `|median| > 0,25 m`.
2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số mục tiêu tiến sát giá trị tham chiếu, tổng số cờ giảm và không phát sinh lỗi nặng ở các class còn lại; hoàn tác nếu phép sửa làm lệch thêm. Ví dụ ở `lo4` với phép scale `Car` `(1.15, 1.18, 1.18 --keep-base)`: trung vị kích thước `Car` (`n=135`) tăng từ **`3,54 × 1,486 × 1,274 m` (tỉ lệ đạt Bảng 4.3 = `0,000`)** lên **`4,07 × 1,75 × 1,50 m` (tỉ lệ đạt Bảng 4.3 = `0,61`)**, `batch_report_sau_sua.json` hết cờ `L-SIZE` (về `L-NONE`) và tổng cờ toàn bộ 6 lô giảm từ **516 → 397**. Xác minh bằng cách mở lại ở Vòng 3 ít nhất 2 box `Car` khác với Vòng 2 trong CVAT (chiếu BEV + side view) để kiểm tra khung xe ôm khít cụm điểm LiDAR và đáy vẫn sát mặt đường.
3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Theo quy định T6, lô chỉ có 7 box đủ điều kiện QC (< 8 box) thì phải chọn quyết định **`Hold`**, giữ nguyên `Hold` đến khi nộp, và ghi rõ trường **`"qc_shortfall"`** vào mục của lô đó trong **`ket-qua/diagnosis.json`**, đồng thời giải thích trong `ket-qua/decision.md`.
