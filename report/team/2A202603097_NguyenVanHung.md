# Báo cáo cá nhân · Nguyễn Văn Hùng (2A202603097 · P3)

- **Lớp:** K5-L2
- **Nhóm:** NhomPhiMinhQuan
- **Vai trò:** P3 — Phụ trách `audit_log.csv`, `fix_log.csv` (T4), `model_defect_report.md` và 3 phiếu lỗi `tickets/TK-1..3.md` (T5), `qc.csv`, `decision.md`, `diagnosis.json` (T6), và tham gia T4 theo vòng (V1: lo5, lo6 → V2: lo3, lo4 → V3: lo1, lo2).

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Hiểu rõ chi phí sửa `add`/`edit`/`delete` | Model tốt ở gần, yếu ở xa > 30 m | Đối chiếu thêm tỉ lệ lỗi theo khoảng cách ở T5 |
| Lô của tôi ở vòng 1 (lo5, lo6) | `lo6` bị `L-Z` nặng; `lo5` là `L-NONE` | `lo6` `base - gz = +0,535 m` trên cả 3 class; `lo5` chỉ lẻ ở 10 Ped | Đề xuất sửa `lo6` bằng `dz = -0,53 m` |
| Lô của tôi ở vòng 2 (lo3, lo4) | `lo4` bị `L-SIZE` trên `Car`; `lo3` cảnh báo `L-YAW` | `lo4 Car` `3,54×1,49×1,27 m` (0% Bảng 4.3); `lo3` 7/17 cặp > 135° | Sửa `lo4`, giữ `lo3` để xem camera thêm |
| Lô của tôi ở vòng 3 (lo1, lo2) | `lo1` đã hết `L-XY` sau sửa; `lo2` sạch hoàn toàn | `lo1` `med_pts` Cyclist tăng `52 → 91`, `lo2` QC 0/12 lỗi | Chốt `lo1` Hold (chờ xem Cyclist vỉa hè), `lo2` Release |
| Một cảnh báo của script mà tôi cho là nhầm | `lo3:L-YAW` (41,2% Cyclist lệch > 135° so với Car) | Tỉ lệ gần 40–50% thường do đường 2 chiều hơn là lỗi model quay 180° | Xác minh ảnh camera trong CVAT trước khi đổi sang Release |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Box `Car` ở `lo4` nhìn sơ vẫn có điểm LiDAR nhưng kích thước hụt 18% | Tỉ lệ trong Bảng 4.3 của `Car` ở `lo4` bằng 0% | Scale `Car` `(1.15, 1.18, 1.18 --keep-base)` |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: `lo1` đã hết `L-XY` nhưng còn cảnh báo `L-Z` trên `Cyclist` (`+0,312 m` so với `ground_z`), nên tạm đặt `Hold` để kiểm chứng trực quan trên CVAT.

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box chỉ xảy ra đơn lẻ trên từng đối tượng, còn lỗi cả lô là sai lệch lặp lại có hệ thống trên cả lô hoặc cả một class. Ví dụ mã **`L-Z`** ở `lo6`: trung vị `base - ground_z` là **`+0,518 m`** (`Car`, `n=128`) và **`+0,555 m`** (`Cyclist`, `n=59`), làm 68–71% box bị cờ E2.
2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số sau sửa đạt chuẩn Bảng 4.3 / mặt đất và tổng cờ box giảm. Ví dụ ở `lo4` (`--class Car --scale-l 1.15 --scale-w 1.18 --scale-h 1.18 --keep-base`): trung vị `Car` tăng từ **`3,54 × 1,49 × 1,27 m` (0% Bảng 4.3)** lên **`4,07 × 1,75 × 1,50 m` (61% Bảng 4.3)**, và xác minh bằng cách mở 2 box `Car` khác trong CVAT ở Vòng 3 để kiểm tra khung box ôm khít điểm LiDAR.
3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Chọn quyết định **`Hold`**, giữ nguyên `Hold` đến khi nộp, và ghi trường **`"qc_shortfall"`** trong **`ket-qua/diagnosis.json`** (cùng giải thích trong `ket-qua/decision.md`).
