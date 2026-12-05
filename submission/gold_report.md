# So với team-gold và quyết định

Team-gold: `VIP01_clip_086_team-gold.xml`

| Annotator | F1 (micro) | Điểm F1 /15 | ID switch | IDsw/100 track-frame |
|---|---|---|---|---|
| VIP01_clip_086_dat | 0,96 | 15,0 | 0 | 0,00 |
| VIP01_clip_086_hung | 1,00 | 15,0 | 0 | 0,00 |
| VIP01_clip_086_ngoc | 0,90 | 15,0 | 0 | 0,00 |

F1 theo lớp:

| Annotator | Lớp | TP | FP | FN | F1 |
|---|---|---|---|---|---|
| VIP01_clip_086_dat | drivable | 98 | 2 | 2 | 0,98 |
| VIP01_clip_086_dat | lane | 86 | 14 | 0 | 0,92 |
| VIP01_clip_086_dat | road_curb | 90 | 0 | 0 | 1,00 |
| VIP01_clip_086_dat | traffic_sign | 24 | 0 | 5 | 0,91 |
| VIP01_clip_086_hung | drivable | 100 | 0 | 0 | 1,00 |
| VIP01_clip_086_hung | lane | 86 | 0 | 0 | 1,00 |
| VIP01_clip_086_hung | road_curb | 90 | 0 | 0 | 1,00 |
| VIP01_clip_086_hung | traffic_sign | 29 | 0 | 0 | 1,00 |
| VIP01_clip_086_ngoc | drivable | 100 | 0 | 0 | 1,00 |
| VIP01_clip_086_ngoc | lane | 81 | 2 | 5 | 0,96 |
| VIP01_clip_086_ngoc | road_curb | 68 | 22 | 22 | 0,76 |
| VIP01_clip_086_ngoc | traffic_sign | 29 | 12 | 0 | 0,83 |

Kappa thuộc tính trên cặp khớp với gold (n = số cặp):

| Annotator | Thuộc tính | n | kappa |
|---|---|---|---|
| VIP01_clip_086_dat | lane.style | 86 | 1,00 |
| VIP01_clip_086_dat | lane.color | 86 | 1,00 |
| VIP01_clip_086_dat | traffic_sign.group | 24 | — |
| VIP01_clip_086_hung | lane.style | 86 | 1,00 |
| VIP01_clip_086_hung | lane.color | 86 | 1,00 |
| VIP01_clip_086_hung | traffic_sign.group | 29 | — |
| VIP01_clip_086_ngoc | lane.style | 81 | 1,00 |
| VIP01_clip_086_ngoc | lane.color | 81 | 1,00 |
| VIP01_clip_086_ngoc | traffic_sign.group | 29 | — |

## Phiếu QC 2

Mẫu kiểm: 70 nhãn (≥ 60) · lỗi nặng: 0 · lỗi chính: 9 (12,9%) · lỗi nhẹ: 6 · ca mơ hồ chờ duyệt: 1

**Quyết định: ↻ Rework** — lý do: lỗi chính 9/70 = 12,9% > 5%.

| Clip | Nhãn đã kiểm | Nhãn trong XML | Trạng thái mẫu |
|---|---:|---:|---|
| clip_086 | 10 | 305 | Đã lấy mẫu |
| clip_002 | 10 | 225 | Đã lấy mẫu |
| clip_084 | 10 | 657 | Đã lấy mẫu |
| clip_092 | 10 | 356 | Đã lấy mẫu |
| clip_198 | 10 | 288 | Đã lấy mẫu |
| clip_226 | 10 | 255 | Đã lấy mẫu |
| clip_421 | 10 | 250 | Đã lấy mẫu |

Chép số liệu vào memo 5 dòng (templates/decision.md). Rủi ro còn lại lấy từ thẻ metadata clip.

## Tệp đầu vào (SHA-256)

- `VIP01_clip_002_dat.xml` · `93566a580c4770f92e053ad4493a959445248b9302bd100a7ca69acc8c2d71a9`
- `VIP01_clip_084_hung.xml` · `4291b0b486936ec0995c4e14f9d4335dd262693ac6b043829a0e511001d654bc`
- `VIP01_clip_086_dat.xml` · `c54718b7374803c1ec8b3beeaf728712c88d3e99a1aa1b2b88628e040c5989ad`
- `VIP01_clip_086_hung.xml` · `8860c4b9f5d7705c6f06e36adc1a94bca4583ffc0e7a1988459753b85f155c63`
- `VIP01_clip_086_ngoc.xml` · `5a46c9284736c5c5e9f06107b17e4c21fd70ad78a79f9714378d86814878f021`
- `VIP01_clip_086_team-gold.xml` · `0d7cbf8a5edad861c6519643cce35e684db407f1c621fc5a3dbf2c8536311a9c`
- `VIP01_clip_092_ngoc.xml` · `3edad3de24cc83e6d754a5a0b148fe17c942f8858d557842e70cd2d878a74ffc`
- `VIP01_clip_198_binh.xml` · `d0d4c49e2083677ac7555a1ec2cd18e4067b164a13cbf67da677c18c9ec1e566`
- `VIP01_clip_226_binh.xml` · `e1fdfdcc114eeb7256e078af14250e503dfe374bc22def25ed0e52e04cf61a76`
- `VIP01_clip_421_long.xml` · `e256e21344d087c3cd23afd58a5c3c6b8f45b674eaaac9b3e8b1cf9476dae124`
- `qc2_sheet.csv` · `632f1848e5eeee8426aa42bb4feba5566b312ad4f3d6a21ad348352e54f68912`
