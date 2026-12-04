# Báo cáo đồng thuận (IAA) · v0 (chạy lại kèm --v1 sau Task 6)

- File: VIP01_clip_086_dat.xml, VIP01_clip_086_hung.xml, VIP01_clip_086_ngoc.xml
- Frame dùng: tất cả 50
- Ghép box/polygon khi IoU ≥ 0,50; polyline khi lệch ≤ 20 px

## dat ↔ hung

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 98 | 2 | 2 | 0,98 | 0,98 | 0,98 | — | — |
| lane | polyline | 86 | 0 | 14 | 1,00 | 0,86 | 0,92 | 4,4 | 0,66 |
| road_curb | polyline | 50 | 40 | 0 | 0,56 | 1,00 | 0,71 | 7,9 | 0,32 |
| traffic_sign | rectangle | 0 | 29 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,84**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 86 | 1,00 | tốt (≥ 0,8) |
| lane.color | 86 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 234 track-frame đã khớp → **0,00 / 100 track-frame**

## dat ↔ ngoc

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 50 | 0 | 50 | 1,00 | 0,50 | 0,67 | — | — |
| lane | polyline | 59 | 22 | 41 | 0,73 | 0,59 | 0,65 | 6,8 | 0,44 |
| road_curb | polyline | 21 | 49 | 29 | 0,30 | 0,42 | 0,35 | 15,1 | 0,10 |
| traffic_sign | rectangle | 0 | 62 | 0 | 0,00 | 0,00 | 0,00 | — | — |

F1 gộp (micro): **0,51**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 59 | 1,00 | tốt (≥ 0,8) |
| lane.color | 59 | 0,00 | cần sửa quy tắc (< 0,6) |
| traffic_sign.group | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 130 track-frame đã khớp → **0,00 / 100 track-frame**

## hung ↔ ngoc

| Lớp | Kiểu | TP | FP | FN | Precision | Recall | F1 | Lệch TB (px) | ≤ 5 px |
|---|---|---|---|---|---|---|---|---|---|
| drivable | polygon | 50 | 0 | 50 | 1,00 | 0,50 | 0,67 | — | — |
| lane | polyline | 63 | 18 | 23 | 0,78 | 0,73 | 0,75 | 5,1 | 0,63 |
| road_curb | polyline | 55 | 15 | 35 | 0,79 | 0,61 | 0,69 | 10,3 | 0,22 |
| traffic_sign | rectangle | 13 | 49 | 16 | 0,21 | 0,45 | 0,29 | — | — |

F1 gộp (micro): **0,64**

| Thuộc tính | Số cặp | Kappa | Đọc |
|---|---|---|---|
| traffic_light.color | 0 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |
| lane.style | 63 | 1,00 | tốt (≥ 0,8) |
| lane.color | 63 | 1,00 | tốt (≥ 0,8) |
| traffic_sign.group | 13 | — | không xác định (không có cặp hoặc mọi cặp cùng một giá trị) |

ID switch: **0** trên 181 track-frame đã khớp → **0,00 / 100 track-frame**

## Krippendorff α (nominal, gộp mọi annotator)

| Thuộc tính | Số đơn vị | Số annotator | % thô | α | CI 95% (bootstrap, seed 20) | Đọc |
|---|---|---|---|---|---|---|
| traffic_light.color | 0 | 3 | — | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |
| lane.style | 86 | 3 | 100,0% | 1,000 | [1,000; 1,000] | tin dùng (≥ 0,800) |
| lane.color | 86 | 3 | 52,8% | 0,133 | [0,032; 0,226] | không dùng (< 0,667) |
| traffic_sign.group | 13 | 3 | 100,0% | — | — | không xác định (thiếu dữ liệu hoặc mọi người cùng một giá trị) |

α có thể thấp dù % thô cao khi một giá trị áp đảo (vd. phần lớn đèn đỏ).
CI bootstrap lấy mẫu lại theo track-frame trong clip này. Các frame liền nhau có thể phụ thuộc nhau.

## Flicker (thuộc tính đổi giữa frame liền kề mà không phải đổi thật)

| Annotator | Flicker | Track-frame | Track có flicker |
|---|---|---|---|
| dat | 0 | 250 | — |
| hung | 0 | 305 | — |
| ngoc | 0 | 263 | — |

Đổi thật được ước lượng bằng cách bỏ đoạn ngắn hơn `--min-run` frame; nếu có file `--real-changes`, dùng file đó.

## Phân tích bất đồng

Ba ca bất đồng từ IAA v0 trên clip_086 (đã mở frame để đối chiếu):

1. **`lane.color` của vạch L1, f0–f49 (`[R-AMB-2]`).** Đạt gán `white`, Hưng và Ngọc gán `yellow` trên cả 50 frame. Kappa dat↔hung và dat↔ngoc = 0,00, hung↔ngoc = 1,00; α 3 người = 0,133 (CI 95% [0,032; 0,226], % thô 52,8%) → không dùng được. Nguyên nhân: clip ban đêm, đèn đường vàng làm vạch trắng ngả vàng và ngược lại. Hướng xử lý: CR cho `[R-AMB-2]`, quy định cách xác định màu vạch ban đêm (so với vạch cùng loại dưới đèn pha xe, không dựa vào tông màu toàn ảnh).
2. **`traffic_sign` có gán hay không và gán từ frame nào (`[R-TRK-4]`, `[R-AMB-1]`).** Đạt gán 0 biển; Hưng gán 2 track `prohibitory` (f14–f18, hộp 12×12 px; f26–f49); Ngọc gán 1 track `information` f0–f39 (hộp 38×25 px ở f0) và 1 track `prohibitory` f28–f49. F1 traffic_sign: dat↔hung 0,00, dat↔ngoc 0,00, hung↔ngoc 0,29 (13 TP). Tấm `information` của Ngọc là bảng xanh gắn trên mặt tiền nhà, dễ lẫn với bảng hiệu cửa hàng (ngoài phạm vi). Biển cấm đỗ bắt đầu ở f26 (Hưng) và f28 (Ngọc), lệch 2 frame quanh ngưỡng 12 px. Hướng xử lý: thêm ví dụ âm/dương cho bảng xanh trên mặt tiền và đo cạnh ngắn bằng zoom 200% trước khi mở track.
3. **`drivable` alternative và `road_curb` (`[R-AMB-3]`).** Đạt và Hưng có 2 track drivable (`direct` + `alternative`), Ngọc chỉ có `direct` → F1 drivable với Ngọc = 0,67 (50 FN). `road_curb` lệch trung bình 7,9 px (dat↔hung), 10,3 px (hung↔ngoc) và 15,1 px (dat↔ngoc), chỉ 10–32% điểm ≤ 5 px; Hưng mở bó vỉa thứ hai từ f10, Ngọc từ f30, Đạt không có. Hướng xử lý: CR cho `[R-AMB-3]` quy định khi nào vẽ `alternative` (làn cùng chiều, không gồm nhánh đường ngang) và vẽ bó vỉa từ frame đầu tiên dài ≥ 30 px theo `[R-TRK-4]`.
