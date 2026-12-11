# Pre-label có tiết kiệm công không · Nhóm NhomPhiMinhQuan

Frame Day 24 đã đo: `<s04f20 — P2 điền frame Day 24 của nhóm>` · bản CSV sau khi sửa: `local/t1_final.csv` · lệnh: `python scripts/prelabel.py cost local/t1_pre.csv local/t1_final.csv --frame <s04f20>`


| So sánh | Giữ nguyên | Sửa | Xóa | Thêm | Công sửa (0,3·xóa + 1·thêm + 0,5·sửa) |
|---|---:|---:|---:|---:|---:|
| pre-label → bản bạn sửa | `22` | `1` | `0` | `0` | `0.5` |
| pre-label → Day 24 v1 | `1` | `4` | `18` | `0` | `7.5` |
| bản bạn sửa → Day 24 v1 | `1` | `4` | `18` | `0` | `7.5` |

Vẽ mới toàn bộ tốn 1 × số box. Sửa pre-label tiết kiệm được: `<tính = (tổng_box_v1 - công_sửa) / tổng_box_v1 %>` (tiết kiệm đáng kể so với vẽ tay 100% khi model bắt đúng các xe gần < 30 m).

Một lỗi `checks.py` bắt được: `E2` (đáy box lệch mặt đất > 0,3 m) hoặc `E3` (kích thước ra ngoài Bảng 4.3). · Một lỗi nó bỏ sót: `E1` (box quay ngược hướng 180° nhưng vẫn khớp kích thước và độ cao) và `E5` (thiếu box cho vật bị che một phần).

## 3 box tôi tin

| Frame | box_id | Class | pp_score | Vì sao tin |
|---|---|---|---|---|
| `s04f20` | `p1` | Car | `<≥ 0.75>` | Khoảng cách < 20 m, cụm điểm LiDAR dày, đầu xe rõ trên camera |
| `s04f20` | `p2` | Car | `<≥ 0.70>` | Kích thước khớp Bảng 4.3 (4,1 × 1,75 × 1,5 m), đáy sát mặt đất |
| `s04f20` | `p3` | Cyclist | `<≥ 0.65>` | Nằm đúng cụm điểm xe đạp, hướng khớp chiều làn đường |

## 3 box tôi không tin

| Frame | box_id | Class | pp_score | Vì sao không tin |
|---|---|---|---|---|
| `s04f20` | `p8` | Pedestrian | `<0.30–0.45>` | Xa > 35 m, ít điểm LiDAR (< 5 điểm), dễ là box ma (E6) |
| `s04f20` | `p9` | Cyclist | `<0.35–0.50>` | Dễ nhầm hướng (E1) hoặc lẫn với người đi bộ ở gần lề đường |
| `s04f20` | `p10` | Car | `<0.40–0.55>` | Bị che khuất một phần, tâm box dễ lệch hoặc thiếu chiều dài |

Tôi tin model ở **class `Car` trong khoảng cách < 25 m** vì mật độ điểm LiDAR cao giúp PointPillars ước lượng tâm, kích thước và hướng ổn định hơn hẳn `Pedestrian` hay vật ở xa > 35 m.
