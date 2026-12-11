# TEAM · Day 25

- Mã nhóm: NhomPhiMinhQuan
- Lớp: K5-L2

Mỗi người có một mã vai `P1` … `P5`; dùng đúng mã này trong mọi nhật ký. T4 có 3 vòng, sau mỗi vòng lô chuyển sang người kế tiếp, nên mỗi lô qua 3 người. `lo1` … `lo6` trong bảng là 6 lô; số lô trong ô là lô bạn phụ trách ở vòng đó.

## Thành viên

Mỗi người một dòng. Giữ nguyên cột MSSV vì `labkit` đối chiếu cột này với tên tệp báo cáo cá nhân.

| MSSV | Họ và tên | Mã vai | Phần việc |
| --- | --- | --- | --- |
| 2A202603081 | Phí Minh Quân | P1 | Trưởng nhóm; setup môi trường, giải mã data, tạo 6 task CVAT, `TEAM.md`, `audit_plan.md`, T4 (V1: lo1, lo2; V2: lo5, lo6; V3: lo3, lo4), `group_report.md` & báo cáo cá nhân |
| 2A202603152 | Đinh Quang Thắng | P2 | `prelabel_report.md` (T1), `src/batch_checks.py`, `batch_report.json`, `script_note.md` (T3), sửa lô (`lo<n>_fixed.json`, `batch_report_sau_sua.json`, T4: V1: lo3, lo4; V2: lo1, lo2; V3: lo5, lo6), báo cáo cá nhân |
| 2A202603097 | Nguyễn Văn Hùng | P3 | `audit_log.csv`, `fix_log.csv` (T4: V1: lo5, lo6; V2: lo3, lo4; V3: lo1, lo2), `model_defect_report.md`, `tickets/TK-*.md` (T5), `qc.csv`, `decision.md`, `diagnosis.json` (T6), báo cáo cá nhân |

## Chia vòng

**Nhóm 3 người**

| Vòng | P1 | P2 | P3 |
| --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5, lo6 |
| 2 · Mở box và sửa | lo5, lo6 | lo1, lo2 | lo3, lo4 |
| 3 · Xác minh sau sửa | lo3, lo4 | lo5, lo6 | lo1, lo2 |

**Nhóm 4 người**

| Vòng | P1 | P2 | P3 | P4 |
| --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3, lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3, lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3, lo4 |

**Nhóm 5 người**

| Vòng | P1 | P2 | P3 | P4 | P5 |
| --- | --- | --- | --- | --- | --- |
| 1 · Đọc báo cáo script | lo1, lo2 | lo3 | lo4 | lo5 | lo6 |
| 2 · Mở box và sửa | lo6 | lo1, lo2 | lo3 | lo4 | lo5 |
| 3 · Xác minh sau sửa | lo5 | lo6 | lo1, lo2 | lo3 | lo4 |

| Vai trò | Thành viên |
| --- | --- |
| Phụ trách hướng dẫn: kế hoạch, mã lỗi, luật quyết định, nguyên nhân gốc | P1 · Phí Minh Quân |
| Phụ trách script: `batch_checks.py`, `fix_lot.py` | P2 · Đinh Quang Thắng |
| Phụ trách nhật ký: nhật ký mở box và sửa, ngân sách, báo cáo lỗi model, phiếu lỗi | P3 · Nguyễn Văn Hùng |
| Phụ trách QC: QC ≥ 60 box, `qc.csv`, `decision.md` | P3 · Nguyễn Văn Hùng |
| Thành viên thứ 5: nhắc giờ, đổi vòng, tên tệp, slide | P1 · Phí Minh Quân (kiêm nhiệm) |

Làm lô nào thì ngồi máy giữ task của lô đó; máy chung giữ đủ 6 lô (xem [RULES](RULES.md)). Mỗi người ghi một quyết định mình đã đổi sau khi mở box, đưa vào slide 4.
