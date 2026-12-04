# CR-02 · bản soạn (Hưng)

Nguồn: ca **B** `EC-01`, `EC-02` trong `submission/edge_cases.csv`; số liệu từ `submission/iaa_report.md` (v0) và `qc/qc2_clip_092_hung.csv`. Rule ID `R-AMB-3` giữ nguyên ở mọi tệp (`edge_cases.csv`, `cr_form.csv`, `changelog.md`, `qc2_sheet.csv`).

Long chép dòng CSV cuối trang vào `submission/cr_form.csv` (hoặc `CR-02 - chờ duyệt - <nơi gửi>` vào `cr_ids.txt`) sau khi gửi lên kênh Coach.

| Trường | Nội dung |
|---|---|
| cr_id | CR-02 |
| team | VIP01 |
| proposer | hung |
| evidence | (1) `clip_086` f0–f49, IAA v0: F1 `drivable` dat↔hung = 0,98 nhưng dat↔ngoc = hung↔ngoc = 0,67 (50 FN) vì Ngọc chỉ vẽ `direct`, Đạt và Hưng vẽ `direct` + `alternative`. (2) `clip_084` f0–f49: xe máy che làn dịch 15–28 px/frame; polygon cắt né xe sẽ nhảy > 10 px (QCV-23) ở hầu hết frame; bản vẽ xuyên gầm xe trên `clip_084` v1 có 0 ứng viên QCV-23, tâm polygon dịch tối đa 5,8 px/frame. (3) `clip_084` f0–f29: vùng `alternative` có/không gồm nhánh đường ngang trong nút giao (ranh giới qua (1280;571) ở f0). (4) `clip_092` f49 track #7: `direct` phủ cả làn bên phải vạch R1 → QC đánh `ambiguous_pending=yes` |
| rule_id | R-AMB-3 |
| current_rule | `[R-AMB-3]` Ranh giới `drivable` và `road_curb` khi xe đông che sát mép đường (`clip_421 f0`, `clip_226`): cắt polygon `drivable` sát thân xe chắn trước hay vẽ xuyên dưới gầm xe. (ca để ngỏ, chưa có hành vi bắt buộc) |
| problem | Guideline v0 không quy định (a) có cắt `drivable` quanh xe/người hay không, (b) `direct` và `alternative` gồm những phần nào. Ba cách hiểu trên overlap clip: dat và hung tách `direct` (làn ego) + `alternative` (làn cùng chiều); ngoc gộp mọi thứ vào 1 `direct` → 50/100 track-frame drivable lệch (F1 0,67). Trên clip riêng cũng lệch: `clip_092` gộp 2 làn vào `direct`, `clip_084` ban đầu cắt né xe máy |
| proposed_rule | `[R-AMB-3]` Khi xe, người che một phần mặt đường hoặc xe đi trong nút giao, thì `drivable` phải vẽ **xuyên dưới gầm xe** (không cắt né, `occluded=0`), gán `area_type=direct` cho làn xe ghi hình đang đi (giữa L1–R1; trong nút giao kéo dài theo hướng đi thẳng) và `area_type=alternative` cho các làn **cùng chiều** còn lại tới bó vỉa/dải phân cách, **không** gồm phần đường ngược chiều và nhánh đường ngang, đạt IoU `drivable` ≥ 0,5 giữa các annotator và tâm polygon dịch ≤ 10 px giữa 2 frame liền kề (0 QCV-23). |
| impact | F1 `drivable` của cặp có Ngọc từ 0,67 lên ≈ 0,98 (mức dat↔hung khi cùng quy ước); 0 QCV-23 trên `drivable`; bỏ `ambiguous_pending=yes` ở `clip_092` H10 → gỡ một nguyên nhân ⏸ Hold trong `decision.md` |
| status | chờ duyệt (cập nhật `đã duyệt` / `từ chối` khi Coach phản hồi) |
| coach_note | (người duyệt hoặc link phản hồi) |

Sau khi duyệt, cần sửa: Ngọc thêm `alternative` trên `clip_086` v1 và tách `direct`/`alternative` trên `clip_092`; Hưng kiểm lại vùng `alternative` bên trái `clip_084`.

```csv
cr_id,team,proposer,evidence,rule_id,current_rule,problem,proposed_rule,impact,status,coach_note
CR-02,VIP01,hung,"clip_086 f0–f49 IAA v0: F1 drivable dat↔hung 0,98, dat↔ngoc = hung↔ngoc 0,67 (ngoc không vẽ alternative); clip_084 f0–f49: xe máy dịch 15–28 px/frame, bản vẽ xuyên gầm xe 0 QCV-23 (tâm dịch ≤ 5,8 px); clip_092 f49 #7 direct gộp 2 làn → ambiguous_pending=yes",R-AMB-3,"[R-AMB-3] Ranh giới drivable và road_curb khi xe đông che sát mép đường (clip_421 f0, clip_226): cắt polygon drivable sát thân xe chắn trước hay vẽ xuyên dưới gầm xe.","v0 không quy định cắt quanh xe hay không và direct/alternative gồm phần nào; dat, hung tách direct + alternative, ngoc gộp 1 direct → 50/100 track-frame lệch","[R-AMB-3] Khi xe, người che một phần mặt đường hoặc xe đi trong nút giao, thì drivable phải vẽ xuyên dưới gầm xe (không cắt né, occluded=0), gán area_type=direct cho làn xe ghi hình (giữa L1–R1; trong nút giao kéo dài theo hướng đi thẳng) và area_type=alternative cho các làn cùng chiều còn lại tới bó vỉa/dải phân cách, không gồm phần đường ngược chiều và nhánh đường ngang, đạt IoU drivable ≥ 0,5 giữa các annotator và tâm polygon dịch ≤ 10 px giữa 2 frame liền kề (0 QCV-23).","F1 drivable cặp có ngoc 0,67 → ≈ 0,98; 0 QCV-23 drivable; bỏ ambiguous_pending ở clip_092 H10",chờ duyệt,
```

---

## Gợi ý cho CR-01 (phần của Đạt, chỉ để tham khảo)

Bất đồng lớn nhất còn lại trên overlap clip là `lane.color` vạch L1 `clip_086` f0–f49 (`[R-AMB-2]`): dat gán `white`, hung và ngoc gán `yellow` trên cả 50 frame; α `lane.color` = 0,133 (CI 95% [0,032; 0,226]), kappa dat↔hung = dat↔ngoc = 0,00. Đạt có thể dùng ca này cho CR-01 để ba CR không trùng nhau.
