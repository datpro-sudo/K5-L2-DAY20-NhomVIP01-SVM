# Exit ticket và retro · Day 20 · Nhóm VIP01

Mỗi thành viên điền phần tự chấm dưới tài khoản GitHub của mình. Nhóm trả lời retro một lần.
Mọi câu trả lời phải có số liệu thật lấy từ `iaa_report.md`, `gold_report.md`, `qc2_sheet.csv` (rubric trừ 5 điểm mỗi kết luận không có số).

## Tự chấm (7 điểm)

Câu hỏi:

1. Chỉ số đồng thuận nào thay đổi rõ nhất từ v0 sang v1? Ghi cả hai giá trị.
2. Quy tắc hoặc ca biên nào khó xử lý nhất? Ghi Rule ID hoặc CR ID và một clip/frame minh họa.
3. Nhóm quyết định Release, Hold hay Rework? Dẫn cỡ mẫu và số liệu QC giải thích quyết định.

### Long · `@…`

1. …
2. …
3. …

### Đạt · `@…`

1. …
2. …
3. …

### Hưng · `@…`

1. …
2. …
3. …

### Ngọc · `@ngocngoc0406`

1. `lane.color` trên overlap `clip_086` (dat ↔ hung, 86 cặp): kappa 0,00 → 1,00 và Krippendorff α −0,402 [−0,513; −0,305] → 1,000 [1,000; 1,000] sau CR-01 (`[R-AMB-2]`). F1 `traffic_sign` cũng tăng 0,00 → 0,91 (24 TP, 5 FP) sau CR-03; F1 gộp 0,84 → 0,96 (`iaa_report.md`).
2. `[R-AMB-1]` (CR-03) và `[R-TRK-4]`: khó nhất là phạm vi biển và frame mở track. Trên `clip_086` v0, F1 `traffic_sign` hung↔ngoc chỉ 0,29 (13 TP, 49 FP, 16 FN): mình gán bảng xanh trên mặt tiền nhà là `information` f0–f39 (40/62 track-frame biển của mình), CR-03 đã loại trường hợp này trong guideline v1. Trên `clip_092`, QC chéo của Hưng bắt 3 lỗi QCV-24 do mở/đóng track lệch ngưỡng `[R-TRK-4]`/`[R-TRK-3]`: đèn #6 mở f46 dù bóng đỏ rộng 6 px không đổi từ f38 đến f45 (sửa thành mở f41, hộp 12×22 px), vạch trắng #1 mở f25 dù đã dài ≥ 30 px từ f17, vạch đứt #2 kết thúc f43 dù còn thấy tới f49. Sau khi sửa và tách `drivable` thành `direct` + `alternative` theo `[R-AMB-3]` (CR-02), `check_tracks` còn 0 ứng viên QCV trên 356 track-frame.
3. … (điền theo `gold_report.md` và `decision.md`)

### Bình · `@…`

1. …
2. …
3. …

## Retro nhóm (3 điểm)

1. Bước nào trong quy trình nhóm muốn giữ lại? Vì sao?
   - …
2. Bước nào khiến nhóm mất thời gian hoặc bất đồng nhiều nhất? Nêu một tình huống cụ thể.
   - …
3. Lần sau nhóm sẽ đổi việc gì và ai sẽ phụ trách?
   - …
