# Quyết định cho 6 batch · Nhóm NhomPhiMinhQuan

Seed QC: `random.seed("NhomPhiMinhQuan")` · lệnh: `python scripts/qc_sample.py draw data --group NhomPhiMinhQuan --fixed ket-qua --out ket-qua/qc.csv` · số box: 60

| Batch | Quyết định | Lỗi hàng loạt | Số lỗi `chinh` trong mẫu | Số lỗi `nang` | Nguyên nhân gốc | Số liệu |
|---|---|---|---:|---:|---|---|
| lo1 | **Hold** | L-XY (đã sửa) / cảnh báo L-Z Cyclist | 4/10 | 0 | cảm biến | Đã sửa `dx=-0.25, dy=+0.35` (hết `L-XY`), nhưng `batch_report_sau_sua.json` còn cờ `L-Z` trên `Cyclist` (`+0.312m`) và QC có 4/10 E2 -> Hold chờ xác nhận CVAT |
| lo2 | **Release** | L-NONE | 0/12 | 0 | — | Không cờ trước và sau sửa; QC 0/12 lỗi chính, 0 lỗi nặng |
| lo3 | **Hold** | L-YAW (dấu hiệu) | 5/10 | 0 | quy trình | `batch_report_sau_sua.json` còn cờ `L-YAW` (`7/17 = 41,2%` cặp Cyclist–Car > 135°); cần kiểm tra camera xác nhận |
| lo4 | **Release** | L-SIZE (đã sửa) | 1/9 | 0 | — | Đã scale `Car` `(1.15, 1.18, 1.18 --keep-base)`: `batch_report_sau_sua.json` về `L-NONE`, QC chỉ còn 1/9 lỗi chính (11,1%) |
| lo5 | **Release** | L-NONE | 5/11 | 0 | — | `batch_report_sau_sua.json` là `L-NONE`; 5/11 E2 trong QC nằm rải rác ở Pedestrian/xa (lỗi lẻ của model, ghi nhận trong `model_defect_report.md`) |
| lo6 | **Release** | L-Z (đã sửa) | 3/8 | 0 | — | Đã dịch `dz=-0.53`: `batch_report_sau_sua.json` về `L-NONE`, `median_base_car` từ `-1,23 m` về `-1,76 m`; 3/8 E2 còn lại là lỗi lẻ |

Luật quyết định nhóm dùng: Giữ nguyên luật trong `README.md` (xét trên bản sau khi sửa ở `final_file`): hết cờ lỗi cả lô trong `batch_report_sau_sua.json` và không có lỗi hệ thống lặp lại thì **Release**; còn cảnh báo mơ hồ hoặc cần thêm bằng chứng camera (`lo1` Cyclist vỉa hè, `lo3` Cyclist yaw) thì **Hold** kèm `root_cause`.
