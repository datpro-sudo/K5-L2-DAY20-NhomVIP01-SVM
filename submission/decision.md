# Memo quyết định (5 dòng)

Nhóm: VIP01 · Guideline: v1 · Ngày: 05/12/2026
Mẫu kiểm: 70 nhãn (≥ 60, phủ 7/7 clip bắt buộc) · lỗi nặng: 0 · lỗi chính: 9/70 = 12,9% · lỗi nhẹ: 6 · ca mơ hồ chờ duyệt: 1
Đồng thuận (overlap `clip_086`, 3 annotator): F1 micro dat↔hung 0,84 → 0,96, dat↔ngoc 0,51 → 0,85, hung↔ngoc 0,64 → 0,90; kappa `lane.color` 0,00 → 1,00; Krippendorff α `lane.color` 0,133 (CI 95% [0,032; 0,226]) → 1,000 (CI 95% [1,000; 1,000]); ID switch/100 track-frame 0,00 → 0,00; F1 so team-gold đạt TB 15,0/15 (dat 0,96, hung 1,00, ngoc 0,90).
Quyết định: ↻ Rework — lý do: lỗi chính 9/70 = 12,9% > 5% (tập trung ở 4 lỗi `clip_002`, 3 lỗi `clip_092`, 2 lỗi `clip_226`) và còn 1 ca `ambiguous_pending` ở `clip_092`.
Rủi ro còn lại: 3/7 clip ban đêm (`clip_086`, `clip_002`, `clip_084`) và 1/7 clip chạng vạng (`clip_198`) dễ lóa đèn/sai thuộc tính `traffic_light.color`; 2/7 clip (`clip_092`, `clip_226`) có vùng làm mờ bổ sung 1–3 frame; cần sửa dứt điểm lỗi thuộc tính `clip_002`, xóa 2 track 1-frame `clip_226` và kiểm lại `clip_092` trước khi phát hành.
