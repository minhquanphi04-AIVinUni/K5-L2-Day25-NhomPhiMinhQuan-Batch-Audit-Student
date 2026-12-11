# Báo cáo cá nhân · Đinh Quang Thắng (2A202603152 · P2)

- **Lớp:** K5-L2
- **Nhóm:** NhomPhiMinhQuan
- **Vai trò:** P2 — Phụ trách `prelabel_report.md` (T1), `src/batch_checks.py`, `batch_report.json`, `script_note.md` (T3), sửa cả lô (`scripts/fix_lot.py` → `lo<n>_fixed.json`, `batch_report_sau_sua.json`, T4) và tham gia T4 theo vòng (V1: lo3, lo4 → V2: lo1, lo2 → V3: lo5, lo6).

## Phiếu cá nhân

| Phần | Kết luận của tôi | Dấu hiệu tôi nhìn thấy | Cần xem thêm gì, làm gì tiếp |
| --- | --- | --- | --- |
| T1 · Frame đo mốc đối chiếu | Pre-label tiết kiệm đáng kể công với `Car` gần | `Car` < 25 m khớp tốt, `Pedestrian` xa dễ nhiễu | Đối chiếu thêm frame Day 24 v1 |
| Lô của tôi ở vòng 1 (lo3, lo4) | `lo4` bị `L-SIZE` rõ rệt; `lo3` có dấu hiệu `L-YAW` (41,2%) | `lo4 Car` 3,54×1,49×1,27 m (0% đạt Bảng 4.3); `lo3` 7/17 cặp > 135° | Chuyển `lo3, lo4` sang V2 mở CVAT kiểm chứng |
| Lô của tôi ở vòng 2 (lo1, lo2) | `lo1` bị `L-XY`; `lo2` sạch (`L-NONE`) | `lo1 Cyclist` lệch tâm điểm 0,316 m (`dx=-0,175, dy=+0,226`) | Sửa `lo1` bằng `dx=-0,25, dy=+0,35` |
| Lô của tôi ở vòng 3 (lo5, lo6) | `lo6` sau sửa hết `L-Z`; `lo5` giữ nguyên sạch | `lo6 Car` `base` về `-1,76 m` (từ `-1,23 m`), `lo5` `L-NONE` | Xác nhận 2 box `lo5, lo6` trên CVAT và bàn giao QC |
| Một cảnh báo của script mà tôi cho là nhầm | `lo3:L-YAW` (41,2%) và `lo1:L-Z` sau sửa trên `Cyclist` | `lo1 Cyclist` `base - pts_p5_z = -0,191 m` (vỉa hè cao) | Mở camera CVAT xác nhận 2 chiều đường ở `lo3` |
| Một box tôi định giữ nguyên nhưng xem kỹ lại phải sửa | Box ở `lo1` tưởng chỉ sai lẻ E2 nhưng thực chất cả lô bị lệch XY | Khi dịch `(-0,25, +0,35)` số điểm trong box tăng vọt | Đổi từ sửa lẻ sang sửa cả lô `lo1_fixed.json` |

Một điều tôi đổi hoặc vẫn còn phân vân sau khi tự đối chiếu: Cần kiểm tra thêm trên ảnh camera CVAT xem `lo3` có `Cyclist` nào bị quay ngược 180° thật hay hoàn toàn do làn xe đi ngược chiều.

## Exit ticket

1. **Lỗi cả lô của lô khác lỗi một box thế nào? Nêu một mã `L-*` và một số đo đủ để người khác xác minh kết luận của bạn.**
   - Lỗi một box là sai lệch cục bộ trên vài đối tượng đơn lẻ, còn lỗi cả lô là cùng một độ lệch hệ thống lặp lại trên đa số box của một class hoặc toàn bộ lô. Ví dụ mã **`L-SIZE`** ở `lo4`: trung vị kích thước `Car` (`n=135`) là `3,54 × 1,486 × 1,274 m` với tỉ lệ đạt Bảng 4.3 bằng **`0,000` (0%)**, trong khi các lô khác đều đạt `0,51–0,69`.
2. **Sau một phép sửa, bằng chứng nào cho bạn giữ hay hoàn tác? Nêu một chỉ số trước và sau sửa, và cách xác minh trên box khác.**
   - Giữ phép sửa khi chỉ số mục tiêu tiến sát tham chiếu, không làm xấu thêm các chỉ số khác và tổng số cờ giảm. Ví dụ ở `lo6` (`--dz -0,53`): trung vị đáy box `Car` (`n=128`) đổi từ **`-1,23 m` (`base - ground_z = +0,518 m`)** thành **`-1,76 m`** (sát tham chiếu `-1,74 m`), tổng cờ toàn bộ 6 lô giảm từ **516 → 397**. Sau sửa mở lại ít nhất 2 box khác với Vòng 2 trong CVAT (góc nhìn bên) để xác minh đáy box chạm mặt đường.
3. **Nếu lô sau sửa chỉ còn 7 box đủ điều kiện QC, nhóm chọn quyết định gì và ghi ở đâu?**
   - Theo quy định T6, lô có dưới 8 box đủ điều kiện QC phải chọn quyết định **`Hold`**, giữ nguyên `Hold` đến khi nộp, và ghi trường **`"qc_shortfall"`** (ví dụ `"qc_shortfall": "Còn 7 box trong bán kính 50 m sau sửa"`) trong **`ket-qua/diagnosis.json`**, đồng thời giải thích trong `ket-qua/decision.md`.
