# Báo cáo nhóm · Day 25

- **Mã nhóm:** `NhomPhiMinhQuan`
- **Lớp / Level:** `K5-L2`
- **Phân công:** Xem chi tiết trong [TEAM.md](../../TEAM.md)
  - **P1 · Phí Minh Quân (`2A202603081`):** Trưởng nhóm; setup môi trường, giải mã dữ liệu, tạo 6 task CVAT, kế hoạch ngân sách (`audit_plan.md`), T4 (V1: `lo1, lo2`; V2: `lo5, lo6`; V3: `lo3, lo4`), tổng hợp `group_report.md`, `present.pdf` & báo cáo cá nhân.
  - **P2 · Đinh Quang Thắng (`2A202603152`):** `prelabel_report.md` (T1), `src/batch_checks.py`, `batch_report.json`, `script_note.md` (T3), sửa lô (`lo<n>_fixed.json`, `batch_report_sau_sua.json`), T4 (V1: `lo3, lo4`; V2: `lo1, lo2`; V3: `lo5, lo6`), báo cáo cá nhân.
  - **P3 · Nguyễn Văn Hùng (`2A202603097`):** Nhật ký mở box và sửa (`audit_log.csv`, `fix_log.csv`), T4 (V1: `lo5, lo6`; V2: `lo3, lo4`; V3: `lo1, lo2`), `model_defect_report.md`, `tickets/TK-*.md` (T5), `qc.csv`, `decision.md`, `diagnosis.json` (T6), báo cáo cá nhân.

## Bảng tổng hợp 6 batch

| Batch | Chẩn đoán ban đầu (`batch_report.json`) | Phép sửa giữ lại (`fix_lot.py`) | Kết quả QC (`qc.csv`) | Quyết định (`diagnosis.json`) | Nguyên nhân gốc |
| --- | --- | --- | --- | --- | --- |
| `lo1` | `L-XY` (`Cyclist` lệch `0,316 m`: `dx=-0,175, dy=+0,226`; `Pedestrian` lệch `0,352 m`) | `--dx -0.25 --dy 0.35` (`lo1_fixed.json`) | 4/10 lỗi `chinh` (E2), 0 `nang` | **Hold** | `cảm biến` |
| `lo2` | `L-NONE` (không có lỗi cả lô) | Không sửa | 0/12 lỗi `chinh`, 0 `nang` | **Release** | — |
| `lo3` | `L-YAW` (`7/17 = 41,2%` cặp `Cyclist–Car` trong 8 m lệch > 135°) | Không sửa (chờ xác nhận camera) | 5/10 lỗi `chinh` (E2), 0 `nang` | **Hold** | `quy trình` |
| `lo4` | `L-SIZE` (`Car` `n=135` trung vị `3,54 × 1,486 × 1,274 m`, 0% đạt Bảng 4.3) | `--class Car --scale-l 1.15 --scale-w 1.18 --scale-h 1.18 --keep-base` (`lo4_fixed.json`) | 1/9 lỗi `chinh` (E2), 0 `nang` | **Release** | `model` |
| `lo5` | `L-NONE` (`Pedestrian` `n=10` có E2 rải rác, `Car`/`Cyclist` bình thường) | Không sửa | 5/11 lỗi `chinh` (E2), 0 `nang` | **Release** | — |
| `lo6` | `L-Z` (`base - ground_z` trung vị `Car` `+0,518 m`, `Cyclist` `+0,555 m`, `Ped` `+0,873 m`) | `--dz -0.53` (`lo6_fixed.json`) | 3/8 lỗi `chinh` (E2), 0 `nang` | **Release** | `cảm biến` |

## Dẫn chứng trong thư mục bài nộp

- **Kế hoạch & ngân sách ([audit_plan.md](../../ket-qua/audit_plan.md), [audit_log.csv](../../ket-qua/audit_log.csv)):** Dùng đúng **40/40 lượt mở box** (`P1=14`, `P2=12`, `P3=14`; `lo1=7, lo2=7, lo3=7, lo4=7, lo5=6, lo6=6`), `budget_left = 0`, `fixed = 11`.
- **Script & kết quả trước/sau sửa ([src/batch_checks.py](../../src/batch_checks.py), [batch_report.json](../../ket-qua/batch_report.json), [batch_report_sau_sua.json](../../ket-qua/batch_report_sau_sua.json), [script_note.md](../../ket-qua/script_note.md)):** Tổng số cờ box (`flags.csv`) giảm từ **516** xuống **397** sau khi sửa `lo1`, `lo4`, `lo6`.
- **Nhật ký sửa & phiếu lỗi ([fix_log.csv](../../ket-qua/fix_log.csv), [model_defect_report.md](../../ket-qua/model_defect_report.md), [tickets/](../../ket-qua/tickets/)):** Ghi nhận 3 phép sửa giữ lại và các phiếu lỗi `TK-*` cho lỗi lẻ của model (`Pedestrian` xa, `E6` box ma, `lo5` E2 rải rác).
- **QC & Quyết định ([qc.csv](../../ket-qua/qc.csv), [decision.md](../../ket-qua/decision.md), [diagnosis.json](../../ket-qua/diagnosis.json)):** Rút 60 box theo `random.seed("NhomPhiMinhQuan")` (`lo1=10, lo2=12, lo3=10, lo4=9, lo5=11, lo6=8`), giữ nguyên phán quyết đã khóa tại `lock-d25`.

## Kết luận sau phản biện và điều nhóm bỏ sót

- **Quyết định cuối:** Giữ nguyên toàn bộ phán quyết ở `diagnosis.json` (4 **Release**: `lo2, lo4, lo5, lo6`; 2 **Hold**: `lo1, lo3`).
- **Điều nhóm bỏ sót / cần lưu ý:**
  1. Ở `lo1`, sau khi sửa `L-XY` (`dx=-0,25, dy=+0,35`), script vẫn báo `L-Z` trên `Cyclist` (`+0,312 m`) trong khi `base - pts_p5_z = -0,191 m` (dấu hiệu xe đạp chạy trên vỉa hè cao hơn mặt đường). Nhóm chưa mở đủ ảnh camera trên toàn bộ frame `Cyclist` của `lo1` để tách bạch vỉa hè hay lệch độ cao thật, nên chọn **Hold** an toàn.
  2. Ở `lo3`, cảnh báo `L-YAW` (`41,2%` cặp `Cyclist–Car` lệch > 135°) mới dựa trên khoảng cách tương đối 8 m giữa hai class; chưa kiểm tra hết 7 cặp trên ảnh camera để phân biệt đường hai chiều với lỗi quay ngược 180°.
  3. Script thống kê không tự phát hiện được `E1` (ngược hướng đồng trục), `E4` (nhầm class), `E5` (thiếu box) và `E8` (`occluded`), cần kết hợp mở box có chọn lọc và QC trực quan.
