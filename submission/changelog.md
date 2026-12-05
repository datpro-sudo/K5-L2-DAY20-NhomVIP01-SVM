# Changelog guideline v0 → v1

Mỗi dòng trỏ tới một đề xuất (CR) đã được duyệt áp dụng cho vòng 2 (`v1`). Chi tiết bằng chứng và nội dung đề xuất lưu tại `submission/cr_form.csv`.

| Rule ID | Thay đổi (thêm / sửa / bỏ) | CR | Lý do (có số liệu) |
|---|---|---|---|
| R-AMB-2 | sửa | CR-01 | `clip_086` v0 (50 frame ban đêm): `Krippendorff α lane.color = 0,133` (CI 95% `[0,032; 0,226]`, % thô `52,8%`), `kappa dat↔hung = dat↔ngoc = 0,00` do lệch `white` vs `yellow` dưới đèn đường vàng. Bổ sung tiêu chí QCVN 41 (phân làn cùng chiều = `white`, tim đường hai chiều = `yellow`, mờ hẳn = `other`). |
| R-AMB-3 | sửa | CR-02 | `clip_086` v0: `F1 drivable` của cặp có Ngọc chỉ đạt `0,67` (`50 FN`) so với `0,98` của `dat↔hung` do Ngọc chỉ vẽ `direct`; trên `clip_084` f0–f49 xe máy dịch `15–28 px/frame` gây QCV-23 nếu cắt né xe, còn vẽ xuyên gầm đạt `0` QCV-23 (tâm dịch `≤ 5,8 px`). Chuẩn hóa vẽ `drivable` xuyên dưới gầm xe (`occluded=0`) và tách rõ `direct` (làn ego) vs `alternative` (làn cùng chiều, không gồm nhánh đường ngang). |
| R-AMB-1 | sửa | CR-03 | `clip_086` v0: `F1 traffic_sign` đạt `0,00` (`dat↔hung`, `dat↔ngoc`) và `0,29` (`hung↔ngoc`, `13 TP`) do lẫn bảng xanh gắn mặt tiền nhà (`38×25 px`) và lệch tách cụm biển (`clip_084` f20 có 3 biển khác group trên cùng cột). Chuẩn hóa tách riêng box khi khác `group` và cạnh ngắn `≥ 12 px`, chỉ gộp cụm biển chỉ dẫn `information` liền khung, loại trừ bảng hiệu mặt tiền. |
