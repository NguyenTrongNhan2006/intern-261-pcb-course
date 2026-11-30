# STM32F407 DEVKIT · checkpoint layout

## 1. Git Anchor

Nhánh **review** · gốc `85c7182` · checkpoint **L7**. SHA chính xác của bản mới nhất: [origin/review](https://github.com/NguyenTrongNhan2006/intern-261-pcb-course/commit/review), lệnh `git fetch origin review && git rev-parse FETCH_HEAD`. Commit cha đã xác định: `aa571af8d2880db45fc7fe8e555b0724c999947c`. Git tính SHA sau khi ghi nội dung; `HEAD` trong hàng hiện tại là commit chứa nhật ký này.

**Vòng tiếp tục từ b48be31 · Bước 0 [DONE].** DRC đo lại 4 lỗi thermal / 107 cảnh báo / 117 hở, parity 0. BOM 113/113; CSV PCBA 101/101 sau khi tách 12 RefDes hàn tay. H1–H4 có exclude_from_bom.

**Vòng tiếp tục · Bước 1 [BLOCKED].** C1 đã thử trên bản sao; xem Trial_C1.md và mục 5. Hai PA đã kiểm tra và dừng trước khi sửa PCB. Chi tiết tại [Placement.md](Crystal_Review/Placement.md). Mốc baseline mới f7947ab. Bước 2–7 vòng mới [PENDING].

## 2. Trạng thái L1..L7

Errors / Warnings tính trong Violations; Unconnected nằm ở cột riêng. DONE là hoàn tất phạm vi chỉnh hoặc kiểm tra của nhóm. Các kết nối cần route tay được liệt kê ở mục 4.

| Nhóm | Trạng thái | Commit | E / W / U trước → sau | Thay đổi |
|---|---|---|---|---|
| L1 | [DONE] | 88806ff | 0 / 44 / 35 → 3 / 44 / 34 | Đổi pour F.Cu sang GND, thermal F/B 0,30 / 0,45 mm; thêm /+5VP ưu tiên 1. |
| L2 | [DONE] | f529a20 | 3 / 44 / 34 → 3 / 97 / 89 | 164 segment nới, 206 gỡ; 12 stub mới, 17 via nguồn mới. Polygon sau cùng ở L2_polygon_mm.json. |
| L3 | [DONE] | 7bf656d | 3 / 97 / 89 → 5 / 108 / 103 | Đưa copper vào trong mép; dịch U8 0,05 mm; U3 xoay −90° và dịch (+0,280; +0,050) mm. |
| L4 | [DONE] | 440dd14 | 5 / 108 / 103 → 4 / 115 / 119 | 104 đoạn và 19 via gỡ khỏi hai vùng crystal. U4 giữ nguyên. |
| L5 | [DONE] | 5ef4dd4 | 4 / 115 / 119 → 4 / 115 / 125 | Gỡ 30 đoạn CAN còn lại, giữ 3 via và CAN_DIFF. |
| L6 | [DONE] | aa571af | 4 / 115 / 125 → 4 / 107 / 117 | 8 đoạn đồng cô lập gỡ; 0 via gỡ. 141 đoạn lịch sử thuộc 31 net. |
| L7 | [DONE] | HEAD | 4 / 107 / 117 → 4 / 107 / 117 | Đo VCAP, decoupling, stitching, stackup và chạy DRC/parity cuối. |

## 3. Công việc đang làm dở / Blockers

**Fact.** KiCad 10.0.8, DRC mốc L7: 4 / 107 / 117, parity 0. Tọa độ dưới đây tính theo mm trong PCB Editor.
- Pad 2 [GND] of U5 on F.Cu tại (152.5, 128.4375) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).
- Pad 5 [GND] of U2 on B.Cu tại (125.025, 109.9) — Thermal relief connection to zone incomplete (layer B.Cu; zone min spoke count 2; actual 1).
- Pad 2 [GND] of R1 on F.Cu tại (141.1, 98.755) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).
- Pad 74 [GND] of U1 on F.Cu tại (134.925, 94.7) — Thermal relief connection to zone incomplete (layer F.Cu; zone min spoke count 2; actual 1).

**Fact.** Bbox courtyard + 0,5 mm của Y1 là (143,805; 92,205)–(158,395; 98,995), của Y2 là (144,405; 98,205)–(158,995; 104,995). U4.6 /CAN_L tại (151,235; 100,125) và U4.7 /CAN_H tại (149,965; 100,125) nằm trọn trong Y2. **Inference.** Giữ đồng thời vị trí U4 và keepout hiện tại sẽ chặn đường thoát CAN.

**Fact.** Hai net CAN có 0 segment; độ lệch chiều dài chỉ đánh giá sau khi route. U11 là controller SPI, U4/U12 là transceiver nối bus.

**Fact.** Danh sách từng net và từng cặp đầu hở ở L6_rats_by_net.csv và L6_rats_endpoints.csv. Mọi via bị DRC đánh dấu có tọa độ, hai lớp đầu/cuối và UUID trong L6_dangling_vias.csv. Hai via từng nghi treo vẫn được giữ, xem L6_two_vias.csv.

**Fact.** In1.Cu có 0 track. Sau toàn bộ các bước, 20/55 pad +3.3V và 4/9 pad /+5VP tới miền đồng chính tương ứng trên In2.Cu. Vùng /+5VP sau refill là một miền liên tục; polygon không đè lên pad xuyên lỗ hoặc via +3.3V.

**Assumption.** Khoảng cách xét stitching là 2 mm tâm–tâm để sàng lọc. 2/48 điểm đổi lớp tín hiệu có via GND trong bán kính này. Stackup trong file (đồng 0,035 mm mỗi lớp; dielectric 0,10 / 1,24 / 0,10 mm) là giá trị thiết kế. Nhà sản xuất chưa xác nhận; CAN 0,20/0,25 mm vẫn là giá trị tạm.

**Inference.** Khoảng cách hình học cho biết đường hồi ngắn nhất có thể; dòng trong mặt phẳng phân bố theo tần số. L7_U1_decoupling.csv và L7_capacitors.csv tách cận dưới và đường đồng thẳng đã xác nhận.

## 4. Danh sách việc người dùng phải làm tay trong KiCad GUI

1. Xử lý từng pad GND thiếu nan thermal theo DRC; giữ gap 0,30 và spoke 0,45 mm.
2. Khôi phục từng rail nguồn theo danh sách pad và ratsnest, ưu tiên +3.3V, /+5VP và VCAP.
3. Route lại chân TMP102 U3 và các đoạn sát mép đã gỡ; giữ copper–edge ≥ 0,50 mm.
4. Quyết định lại placement Y1/Y2 hoặc duyệt thay đổi keepout để giải phóng 10 pad SMD, gồm U4.6 và U4.7.
5. Sau khi giải phóng pad, route CAN_H/CAN_L cùng lớp ngoài, giữ termination sát bus; đo lệch ≤ 2 mm, kiểm tra zero track cả hai lớp trong. Chỉ cân nhắc chuyển R22 cạnh JP2 và U11 cạnh U12 sau khi kiểm tra chỗ lắp.
6. Route các đầu hở theo L6_rats_endpoints.csv; xem từng via trong L6_dangling_vias.csv, chỉ xóa sau khi xác định không cần.
7. Đưa tụ VCAP và decoupling gần chân IC, bổ sung via GND tại tụ và điểm đổi lớp; xác nhận stackup nhà sản xuất rồi refill, chạy DRC và parity lần cuối.

## 5. Exact Next Step

**[BLOCKED] C1**. Baseline 4 lỗi / 107 cảnh báo / 117 hở. C1 32 lỗi / 121 cảnh báo / 136 hở. Parity 0. U4 giữ nguyên. Di chuyển 20 footprint gồm 2 crystal và 18 linh kiện R/C (kể cả bốn tụ tải); gỡ 68 đối tượng track/via trong bản thử. Đây là placement thử, chưa route CAN. Mở ZIP bằng cách giải nén và chép riêng PCB thử vào một bản sao đầy đủ của project gốc, giữ nguyên tên PCB.

Bộ lọc placement ban đầu xét courtyard mặt sau và pad SMD; đã bỏ sót chân xuyên lỗ của nút ở mặt trước và các track GND được phép trong keepout nhưng có thể chạm pad crystal. DRC đã phát hiện chạm thật giữa Y2.2 và SW1.2 (/NRST), cũng như Y2.1 và SW2.1 (/USER_BUTTON). C1 bị loại. Bước tiếp theo là đưa toàn bộ hình đồng pad PTH trên B.Cu, vùng lỗ, đồng GND và hai courtyard vào bộ lọc trước khi thử tọa độ tiếp theo. Giữ nguyên các nút và U4. Cần Nhân cho phép tiếp tục thử trên bản sao sau mốc DRC tăng, theo điều kiện dừng của project.

