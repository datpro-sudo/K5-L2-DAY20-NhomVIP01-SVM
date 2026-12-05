# Exit ticket và retro · Day 20 · Nhóm VIP01

Mỗi thành viên điền phần tự chấm dưới tài khoản GitHub của mình. Nhóm trả lời retro một lần.
Mọi câu trả lời phải có số liệu thật lấy từ `iaa_report.md`, `gold_report.md`, `qc2_sheet.csv` (rubric trừ 5 điểm mỗi kết luận không có số).

## Tự chấm (7 điểm)

Câu hỏi:

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### Long · `@NguyenCongBaoLong`

1. Trên overlap `clip_086` (3 annotator `dat`, `hung`, `ngoc`), chỉ số đổi rõ nhất là **Krippendorff α `lane.color`** tăng từ **0,133** (CI 95% `[0,032; 0,226]`, % thô `52,8%`) lên **1,000** (CI 95% `[1,000; 1,000]`, % thô `100,0%`), cùng **kappa `lane.color`** (`dat↔hung` và `dat↔ngoc`) từ **0,00 → 1,00** và **F1 gộp** tăng `0,84 → 0,96` (`dat↔hung`), `0,51 → 0,85` (`dat↔ngoc`), `0,64 → 0,90` (`hung↔ngoc`).
2. `[R-AMB-1]` (`CR-03`) và `[R-TRK-4]`: trên `clip_421` f0 có cụm 3 biển chỉ dẫn xanh trên cầu vượt ghép sát nhau (hộp `236×106 px`) cùng nhiều biển quảng cáo thương mại (*NSG Ads*, *carek.vn*); trên `clip_086` v0, F1 `traffic_sign` chỉ đạt `0,00–0,29` do lẫn bảng xanh mặt tiền nhà, sau `CR-03` tăng lên `0,74–0,91`.
3. Nhóm quyết định **`↻ Rework`**. Căn cứ từ `gold_report.md` và `qc2_sheet.csv`: mẫu kiểm **70 nhãn** (≥ 60, phủ đủ 7/7 clip bắt buộc), **0 lỗi nặng**, **9 lỗi chính (`9/70 = 12,9% > 5%`)** (4 lỗi ở `clip_002`, 3 lỗi ở `clip_092`, 2 lỗi `QCV-24` track 1-frame ở `clip_226`), **6 lỗi nhẹ** và **1 ca `ambiguous_pending`**. Dù điểm F1 v1 so `team-gold` đạt tối đa **15,0/15** (`dat 0,96`, `hung 1,00`, `ngoc 0,90`), tỷ lệ lỗi chính vượt ngưỡng `5%` bắt buộc Rework.

### Đạt · `@datpro-sudo`

1. Chỉ số đổi rõ nhất ở phần gán của mình trên `clip_086` là **kappa `lane.color`** (`dat↔hung` và `dat↔ngoc`) từ **0,00 → 1,00**, **F1 `traffic_sign`** (`dat↔hung`) từ **0,00 → 0,91** (24 TP, 5 FP), **F1 `road_curb`** (`dat↔hung`) từ **0,71 → 1,00**, kéo **F1 gộp** tăng từ **0,84 → 0,96** (`dat↔hung`) và **0,51 → 0,85** (`dat↔ngoc`).
2. `[R-AMB-2]` (`CR-01`, `EC-07` tại `clip_086` f0–f49): ban đêm dưới đèn đường vàng, mình gán vạch L1 là `white` còn Hưng và Ngọc gán `yellow` trên cả 50 frame làm `α lane.color` chỉ đạt `0,133` và `kappa = 0,00`. Sau khi `CR-01` chốt theo QCVN 41, cả 3 annotator đạt `100,0%` đồng thuận (`α = 1,000`).
3. Nhóm quyết định **`↻ Rework`** dựa trên **70 nhãn QC** (phủ 7/7 clip): **0 lỗi nặng**, **9 lỗi chính (`12,9% > 5%`)**, **6 lỗi nhẹ**, **1 ca mơ hồ chờ duyệt** — trong đó `clip_002` của mình còn 4 lỗi chính (3 lỗi `QC1-04` sai `traffic_light.color=unknown` và 1 lỗi `QCV-24` đèn `#6` f20), cần sửa lại trước khi Release.

### Hưng · `@QuangHung259`

1. Trên `clip_086` (3 annotator), **Krippendorff α `lane.color`** nhảy từ **0,133** (`[0,032; 0,226]`) lên **1,000** (`[1,000; 1,000]`), **F1 `drivable`** cặp `hung↔ngoc` tăng từ **0,67** (50 FN) lên **1,00** (100 TP, 0 FP, 0 FN), **F1 `traffic_sign`** tăng `0,00 → 0,91` (`dat↔hung`) và `0,29 → 0,83` (`hung↔ngoc`), kéo **F1 gộp** lên **0,96** (`dat↔hung`) và **0,90** (`hung↔ngoc`).
2. `[R-AMB-3]` (`CR-02`, `EC-01` và `EC-02` tại `clip_084` f0–f49): xe máy che làn dịch `15–28 px/frame` làm polygon cắt né xe nhảy `> 10 px` (QCV-23) liên tục và gây lệch `direct`/`alternative` (`F1 drivable = 0,67` với Ngọc). Khi chuyển sang vẽ xuyên gầm xe (`occluded=0`) theo `CR-02`, `clip_084` v1 đạt `0` QCV-23 (tâm dịch `≤ 5,8 px/frame`) và `F1 drivable hung↔ngoc` đạt `1,00`.
3. Nhóm quyết định **`↻ Rework`** vì trên mẫu **70 nhãn** (≥ 60, đủ 7 clip) có **0 lỗi nặng**, **9 lỗi chính (`9/70 = 12,9% > 5%`)**, **6 lỗi nhẹ** và **1 ca `ambiguous_pending`** (`H10` ở `clip_092`). Dù `F1` của cả 3 người so `team-gold` đều ≥ 0,90 (`15,0/15` điểm), tỷ lệ lỗi chính vượt ngưỡng `5%` nên không được Release.

### Ngọc · `@ngocngoc0406`

1. `lane.color` trên overlap `clip_086` (3 annotator, 86 đơn vị): kappa `dat↔ngoc` **0,00 → 1,00** và Krippendorff α **0,133** `[0,032; 0,226]` → **1,000** `[1,000; 1,000]` sau CR-01 (`[R-AMB-2]`). F1 `drivable` (`hung↔ngoc`) tăng **0,67 → 1,00** sau CR-02, F1 `traffic_sign` (`hung↔ngoc`) tăng **0,29 → 0,83** sau CR-03, kéo F1 gộp tăng **0,51 → 0,85** (`dat↔ngoc`) và **0,64 → 0,90** (`hung↔ngoc`) (`iaa_report.md`).
2. `[R-AMB-1]` (CR-03) và `[R-TRK-4]`: khó nhất là phạm vi biển và frame mở track. Trên `clip_086` v0, F1 `traffic_sign` hung↔ngoc chỉ 0,29 (13 TP, 49 FP, 16 FN): mình gán bảng xanh trên mặt tiền nhà là `information` f0–f39 (40/62 track-frame biển của mình), CR-03 đã loại trường hợp này trong guideline v1. Trên `clip_092`, QC chéo của Hưng bắt 3 lỗi QCV-24 do mở/đóng track lệch ngưỡng `[R-TRK-4]`/`[R-TRK-3]`: đèn #6 mở f46 dù bóng đỏ rộng 6 px không đổi từ f38 đến f45 (sửa thành mở f41, hộp 12×22 px), vạch trắng #1 mở f25 dù đã dài ≥ 30 px từ f17, vạch đứt #2 kết thúc f43 dù còn thấy tới f49. Sau khi sửa và tách `drivable` thành `direct` + `alternative` theo `[R-AMB-3]` (CR-02), `check_tracks` còn 0 ứng viên QCV trên 356 track-frame.
3. Nhóm quyết định **`↻ Rework`** dựa trên **70 nhãn QC** (phủ 7/7 clip bắt buộc): **0 lỗi nặng**, **9 lỗi chính (`9/70 = 12,9% > 5%`)**, **6 lỗi nhẹ** và **1 ca `ambiguous_pending`**. Dù cả 3 annotator đều đạt **15,0/15** điểm F1 so với `team-gold` (`dat 0,96`, `hung 1,00`, `ngoc 0,90`), tỷ lệ lỗi chính vượt quá ngưỡng cho phép `5%`.

### Bình · `@binhbui8112004`

1. Chỉ số tăng mạnh nhất từ v0 sang v1 trên `clip_086` (3 annotator) là **Krippendorff α `lane.color`** từ **0,133 → 1,000** (`CI 95% [1,000; 1,000]`) và **F1 gộp** tăng từ **0,51–0,84** lên **0,85–0,96** (`ID switch = 0`, `flicker = 0`), giúp cả 3 bản v1 so với `team-gold` đều đạt **F1 ≥ 0,90** (điểm trung bình **15,0/15**).
2. `[R-TRK-3]` và `[R-AMB-3]` (`CR-02`): trong Task 2 pre-label trên `clip_198`, cả 2/2 track YOLOE-26s-seg (`100%`) đều nhận nhầm bảng hiệu cửa hàng nên phải delete và vẽ mới 9 track missed. Khi QC chéo `clip_226`, `check_tracks` phát hiện 2 lỗi chính `QCV-24` ở `#7 road_curb f49` và `#8 lane f49` (track chỉ có 1 frame `< 3`) và 15 ứng viên `QCV-23` nhảy `> 10 px` trên `#4 drivable`.
3. Nhóm quyết định **`↻ Rework`**. Tổng hợp `qc2_sheet.csv` gồm **70 nhãn** (10 nhãn × 7 clip bắt buộc) cho **0 lỗi nặng**, **9 lỗi chính (`12,9% > 5%`)**, **6 lỗi nhẹ** và **1 ca mơ hồ chờ duyệt** — bắt buộc quay lại sửa các lỗi chính ở `clip_002` (4 lỗi), `clip_092` (3 lỗi) và `clip_226` (2 lỗi) rồi kiểm lại.

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
   - **Đo IAA v0 độc lập kết hợp Triage + 3 CR có số liệu trước khi gán v1**, và **chạy `svmlab.check_tracks` trước khi nộp XML**. Nhờ có bảng IAA v0 chỉ thẳng `α lane.color = 0,133`, `F1 drivable = 0,67` và `F1 traffic_sign = 0,00–0,29`, 3 CR (`CR-01/02/03`) đã nâng F1 gộp lên `0,85–0,96` (`α = 1,000`) và giúp cả 3 annotator đạt trọn **15,0/15** điểm F1 so với `team-gold`.
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
   - **Khâu chuẩn hóa ranh giới `drivable` và kiểm chéo clip riêng ban đêm.** Cụ thể trên `clip_086` v0, Ngọc chỉ vẽ `direct` còn Đạt và Hưng tách `direct` + `alternative` làm lệch `50/100` track-frame (`F1 = 0,67`); trên `clip_002` (ban đêm), 3/10 nhãn QC bị lỗi `QC1-04` do để `traffic_light.color=unknown` dù đèn đỏ/xanh nhìn rõ, góp phần đẩy tỷ lệ lỗi chính lên `9/70 = 12,9% > 5%` (`↻ Rework`).
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
   - **Bắt buộc chạy `check_tracks` và kiểm soát thuộc tính bắt buộc (`traffic_light.color`, `lane.position`, xóa track `< 3` frame) trước khi xuất XML cuối cho từng clip riêng**, do **QA Lead (Bình)** kiểm tra vòng 1 ngay khi từng thành viên nộp clip, và **Guideline Owner (Long)** chèn ví dụ âm/dương bằng hình cắt (đã làm mờ) ngay từ Guideline v0 để giảm tỷ lệ lỗi chính từ `12,9%` xuống `≤ 5%` (`✓ Release`).
