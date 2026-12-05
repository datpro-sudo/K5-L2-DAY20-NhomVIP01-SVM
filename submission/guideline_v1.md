# Guideline v1 · Nhóm VIP01 · Road v2.0 · Ngày 05/12/2026

> Phiên bản v1 cập nhật từ v0 theo **3 CR đã duyệt (`CR-01`, `CR-02`, `CR-03`)** trong `submission/changelog.md`. Giữ nguyên **5 lớp phần tử đường** cho cả hai vòng trên 7 clip bắt buộc (`clip_086`, `clip_002`, `clip_084`, `clip_092`, `clip_198`, `clip_226`, `clip_421`). **Tuyệt đối không gán** xe, người, biển quảng cáo hoặc bảng hiệu mặt tiền.

## 1. Năm lớp cốt lõi (giữ nguyên từ v0)

| Lớp | Hình học | Thuộc tính bắt buộc (in đậm = đổi theo frame) | Phạm vi áp dụng |
|---|---|---|---|
| `lane` | polyline | `position`, `style`, `color`, `kind` | Overlap `clip_086` và các clip có vạch làn rõ `≥ 30 px`. |
| `traffic_light` | rectangle | **`color`** (`red/yellow/green/off/unknown`), `type` | `clip_002`, `clip_084`, `clip_092` (chỉ đầu đèn, không gán bảng đếm ngược). |
| `traffic_sign` | rectangle | `group` (`prohibitory/mandatory/warning/information/supplementary/other`) | `clip_084`, `clip_092`, `clip_421`, `clip_086` (cạnh ngắn `≥ 12 px`). |
| `road_curb` | polyline | — | `clip_198`, `clip_226`, `clip_421`, `clip_086` (dài `≥ 30 px`). |
| `drivable` | polygon | `area_type` (`direct/alternative`) | Cả 7 clip bắt buộc (tách rõ `direct` và `alternative` theo `CR-02`). |

## 2. Năm quy tắc nền tảng từ v0 (giữ nguyên)

1. `[R-TRK-1]` Giữ 1 `track_id` trong Track mode; **(a) trên 1 bản gán:** `0` ID switch (QCV-21), lệch giữa 2 frame liền kề `≤ 10 px` (QCV-23); **(b) so 2 bản gán (IAA/gold):** polyline lệch TB `≤ 5 px`, box/polygon `IoU ≥ 0,5`.
2. `[R-TRK-2]` Bị che một phần hoặc che kín `< 5` frame liên tiếp: bật `occluded="1"` và giữ nguyên `track_id`, đạt `0` lỗi QCV-21/QCV-24.
3. `[R-TRK-3]` Ra khỏi khung hình, che kín `≥ 5` frame liên tiếp hoặc hộp có **cạnh ngắn `< 12 px`**: bật `outside="1"` tại frame biến mất đầu tiên; nếu xuất hiện lại sau `≥ 5` frame bị che kín thì **tạo `track_id` mới**, đạt `0` nhãn thừa.
4. `[R-TRK-4]` Phần tử hợp lệ đạt **cạnh ngắn `≥ 12 px`** (box) hoặc dài `≥ 30 px` (polyline): tạo track mới từ đúng frame đầu tiên đạt ngưỡng, đạt `F1 ≥ 0,85` và `0` nhãn ngoài taxonomy.
5. `[R-LIGHT-1]` Khi `traffic_light` đổi pha thật, đổi `color` **ngay tại frame đầu tiên** của pha mới; pha chói/nhấp nháy `< 3` frame (gồm LED tối 1 frame) giữ màu cũ hoặc gán `unknown`, đạt `0` flicker (QCV-22).

## 3. Ba quy tắc cập nhật trong v1 (đã duyệt theo CR)

6. `[R-AMB-2]` *(Cập nhật từ **CR-01** — IAA v0: α `lane.color` = `0,133`, kappa = `0,00`)*: Khi gán vạch làn ban đêm dưới ánh đèn vàng (`clip_086`), thì `lane.color` phải xác định theo quy ước QCVN 41 (vạch phân làn cùng chiều = `white`, vạch tim đường phân hai chiều ngược nhau = `yellow`) kết hợp vùng chiếu đèn pha xe, không dựa vào ám màu toàn ảnh; nếu mờ hoàn toàn không nhận diện được thì gán `other`, đạt `α ≥ 0,800` và `kappa ≥ 0,80`.
7. `[R-AMB-3]` *(Cập nhật từ **CR-02** — IAA v0: F1 `drivable` = `0,67` với Ngọc, `0,98` dat↔hung)*: Khi xe, người che một phần mặt đường hoặc xe qua nút giao (`clip_084`, `clip_086`, `clip_092`), thì `drivable` phải vẽ **xuyên dưới gầm xe** (không cắt né, `occluded="0"`), gán `area_type="direct"` cho làn xe ghi hình (giữa `L1–R1`; trong nút giao kéo thẳng) và `area_type="alternative"` cho các làn **cùng chiều** còn lại tới bó vỉa/dải phân cách, **không** gồm chiều ngược lại và nhánh đường ngang, đạt `IoU ≥ 0,5` và tâm polygon dịch `≤ 10 px/frame` (`0` QCV-23).
8. `[R-AMB-1]` *(Cập nhật từ **CR-03** — IAA v0: F1 `traffic_sign` = `0,00–0,29`)*: Khi nhiều biển báo gắn trên cùng cột/giàn (`clip_084`, `clip_421`), thì phải **tách từng biển** thành box `traffic_sign` riêng nếu khác `group` và có cạnh ngắn `≥ 12 px` (chỉ gộp 1 box với cụm tấm chỉ dẫn `information` liền khung); tuyệt đối **không gán** bảng xanh/biển hiệu gắn trên mặt tiền nhà (`clip_086`), đạt `F1 traffic_sign ≥ 0,75` và `0` nhãn ngoài taxonomy.
