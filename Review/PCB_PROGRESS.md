# STM32F407 DEVKIT · checkpoint layout

## 1. Git Anchor

Nhánh **review** · gốc `85c7182` · checkpoint **L4**. SHA chính xác của bản mới nhất: [origin/review](https://github.com/NguyenTrongNhan2006/intern-261-pcb-course/commit/review), lệnh `git fetch origin review && git rev-parse FETCH_HEAD`. Commit cha đã xác định: `7bf656db8ede03f983abb2d9b547177b00d6632b`. Git tính SHA sau khi ghi nội dung; `HEAD` trong hàng hiện tại là commit chứa nhật ký này.

## 2. Trạng thái L1..L7

Errors / Warnings tính trong Violations; Unconnected nằm ở cột riêng. DONE là hoàn tất phạm vi chỉnh hoặc kiểm tra của nhóm. Các kết nối cần route tay được liệt kê ở mục 4.

| Nhóm | Trạng thái | Commit | E / W / U trước → sau | Thay đổi |
|---|---|---|---|---|
| L1 | [DONE] | 88806ff | 0 / 44 / 35 → 3 / 44 / 34 | Đổi pour F.Cu sang GND, thermal F/B 0,30 / 0,45 mm; thêm /+5VP ưu tiên 1. |
| L2 | [DONE] | f529a20 | 3 / 44 / 34 → 3 / 97 / 89 | 164 segment nới, 206 gỡ; 12 stub mới, 17 via nguồn mới. Polygon sau cùng ở L2_polygon_mm.json. |
| L3 | [DONE] | 7bf656d | 3 / 97 / 89 → 5 / 108 / 103 | Đưa copper vào trong mép; dịch U8 0,05 mm; U3 xoay −90° và dịch (+0,280; +0,050) mm. |
| L4 | [DONE] | HEAD | 5 / 108 / 103 → 4 / 115 / 119 | 104 đoạn và 19 via gỡ khỏi hai vùng crystal. U4 giữ nguyên. |
| L5 | [PENDING] | — | — | Chưa ghi checkpoint |
| L6 | [PENDING] | — | — | Chưa ghi checkpoint |
| L7 | [PENDING] | — | — | Chưa ghi checkpoint |

## 3. Công việc đang làm dở / Blockers

**Fact.** KiCad 10.0.8, DRC mốc L4: 4 / 115 / 119, parity 0. Tọa độ dưới đây tính theo mm trong PCB Editor.
- Pad 2 [GND] of U5 on F.Cu tại (152.5, 128.4375) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).
- Pad 5 [GND] of U2 on B.Cu tại (125.025, 109.9) — Thermal relief connection to zone incomplete (layer B.Cu; zone min spoke count 2; actual 1).
- Pad 2 [GND] of R1 on F.Cu tại (141.1, 98.755) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).
- Pad 74 [GND] of U1 on F.Cu tại (134.925, 94.7) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).

**Fact.** Bbox courtyard + 0,5 mm của Y1 là (143,805; 92,205)–(158,395; 98,995), của Y2 là (144,405; 98,205)–(158,995; 104,995). U4.6 /CAN_L tại (151,235; 100,125) và U4.7 /CAN_H tại (149,965; 100,125) nằm trọn trong Y2. **Inference.** Giữ đồng thời vị trí U4 và keepout hiện tại sẽ chặn đường thoát CAN.

## 4. Danh sách việc người dùng phải làm tay trong KiCad GUI

1. Xử lý từng pad GND thiếu nan thermal theo DRC; giữ gap 0,30 và spoke 0,45 mm.
2. Khôi phục từng rail nguồn theo danh sách pad và ratsnest, ưu tiên +3.3V, /+5VP và VCAP.
3. Route lại chân TMP102 U3 và các đoạn sát mép đã gỡ; giữ copper–edge ≥ 0,50 mm.
4. Quyết định lại placement Y1/Y2 hoặc duyệt thay đổi keepout để giải phóng 10 pad SMD, gồm U4.6 và U4.7.

## 5. Exact Next Step

Chuyển sang L5. Gỡ 30 đoạn CAN còn lại, giữ 3 via và CAN_DIFF. Chạy `kicad-cli pcb drc --refill-zones --schematic-parity --severity-all STM32F407_DEVKIT.kicad_pcb`, cập nhật nhật ký, commit và push review.
