# Báo cáo pre-label

- Model: YOLOE-26s-seg (Ultralytics 8.4.222)
- Pre-label: VIP01_clip_198_model.xml (2 track)
- Đã sửa: VIP01_clip_198_review.xml (9 track)
- Đã review: 2/2 track pre-label

| Accept | Edit | Delete | Missed |
|---|---|---|---|
| 0 (0%) | 0 (0%) | 2 (100%) | 9 |

Tỉ lệ accept / edit / delete tính trên số track pre-label đã review.
Missed là số track chỉ có trong bản đã sửa. Số này phản ánh các track bỏ sót mà nhóm đã bổ sung.

> Tỉ lệ edit bằng 0: bạn đã mở xem từng track chưa? Giữ nguyên lỗi của model làm đồng thuận cao giả.

## Model bỏ sót (dài nhất trước, chọn tối đa 3 điểm cho báo cáo)

| Track | Lớp | Frame | Số frame |
|---|---|---|---|
| #1 | road_curb | f0–f49 | 50 |
| #5 | drivable | f0–f49 | 50 |
| #0 | traffic_sign | f0–f48 | 49 |
| #4 | road_curb | f0–f48 | 49 |
| #2 | road_curb | f0–f39 | 40 |
| #3 | road_curb | f0–f19 | 20 |
| #6 | traffic_sign | f40–f49 | 10 |
| #7 | traffic_sign | f40–f49 | 10 |
| #8 | traffic_sign | f40–f49 | 10 |

## Chi tiết theo track

| Trạng thái | Track model | Track đã sửa | Lớp | Lý do sửa |
|---|---|---|---|---|
| delete | 0 | — | traffic_sign | — |
| delete | 1 | — | traffic_sign | — |

## Giải thích kết quả review và 3 ví dụ model bỏ sót (missed)

- **Nguồn pre-label:** Chạy model `YOLOE-26s-seg` (Ultralytics 8.4.222) trên `clip_198.mp4` (50 frame, đường đô thị chạng vạng). Đã review `2/2` track pre-label (`ID: 0, 1`): `accept = 0 (0%)`, `edit = 0 (0%)`, `delete = 2 (100%)`, `missed = 9`.
- **Lý do xóa 2/2 track pre-label:** Cả track `#0` (`f5–f44`, `23` frame) và track `#1` (`f26–f43`, `4` frame) của model đều nhận nhầm mái nhà/bảng hiệu cửa hàng ven đường thành `traffic_sign` (ngoài phạm vi theo `[R-TRK-4]`), đồng thời bị đứt đoạn (`12` ứng viên `QCV-24`) và nhảy hộp (`3` ứng viên `QCV-21`). Do đó tỷ lệ `edit = 0%` không phải vì giữ nguyên lỗi model mà vì cả 2 track đều phải xóa bỏ hoàn toàn.
- **3 ví dụ bỏ sót (missed) tiêu biểu:**
  1. **`#1 road_curb` (`clip_198`, `f0–f49`, `50/50` frame):** Bó vỉa bê tông bên trái phân cách mặt đường nhựa với dải phân cách/vỉa hè. `YOLOE-26s-seg` hoàn toàn không phát hiện được đường bó vỉa dạng polyline trong ánh sáng chạng vạng.
  2. **`#5 drivable` (`clip_198`, `f0–f49`, `50/50` frame):** Toàn bộ mặt đường nhựa chính xe đang di chuyển. Model open-vocabulary không phân đoạn được polygon vùng chạy xe liên tục khi có nhiều xe máy che phía trước.
  3. **`#0 traffic_sign` (`clip_198`, `f0–f48`, `49/50` frame):** Cụm biển báo giao thông gắn trên cột đèn lề phải; model lại bắt nhầm sang bảng hiệu cửa hàng màu xanh bên cạnh thay vì biển báo thật.

