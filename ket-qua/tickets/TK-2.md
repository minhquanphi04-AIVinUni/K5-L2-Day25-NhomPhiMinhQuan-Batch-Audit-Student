# TK-2 · Toàn bộ box Car trong lo4 bị thu nhỏ kích thước ~18% (L-SIZE)

- **Mã:** TK-2
- **Batch:** lo4
- **Mức:** nang (nặng)
- **Trạng thái:** mở
- **Kiểu:** L-SIZE
- **Hiện tượng:** Toàn bộ 135 box `Car` trong `lo4` có kích thước trung vị `3,54 × 1,486 × 1,274 m`, tỉ lệ đạt Bảng 4.3 bằng `0,000` (0%).
- **Bằng chứng:** `ket-qua/batch_report.json` bật cờ `L-SIZE` cho `lo4`: `med_lwh_car = [3.54, 1.486, 1.274]`, `in_table_4_3_car = 0.0`, tỉ lệ cờ E3 = `36%` (dù `rule_size` nới biên ±15%). Trong khi đó `Cyclist` (`1,901 × 0,684 × 1,769 m`, đạt `96,7%`) và `Pedestrian` (`0,841 × 0,757 × 1,743 m`) đều bình thường.
- **Ví dụ:** `lo4`, `Car` trong `flags.csv` (V2 `audit_log.csv` đã kiểm 4 box `lo4`).
- **Tác động:** 135/170 box (79,4% tổng số box của `lo4`) bị hụt kích thước dài/rộng/cao, cắt mất phần đầu/đuôi điểm LiDAR của ô tô nếu Release.
- **Đề nghị:** Đội model kiểm tra lại anchor size hoặc post-processing scaling cho class `Car` trong pipeline suy luận của `lo4`.
- **Đã làm:** Nhóm đã chạy `scripts/fix_lot.py data/lo4/prelabel.json --out ket-qua/lo4_fixed.json --class Car --scale-l 1.15 --scale-w 1.18 --scale-h 1.18 --keep-base`, đưa trung vị `Car` về `4,07 × 1,75 × 1,50 m` (61% trong Bảng 4.3) và `batch_report_sau_sua.json` hết cờ (`L-NONE`).
