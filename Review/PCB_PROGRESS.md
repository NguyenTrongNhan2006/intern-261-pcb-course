# STM32F407 DEVKIT · checkpoint layout

## 1. Git Anchor

Nhánh **review** · gốc `85c7182` · checkpoint **C2/C3**. SHA chính xác của bản mới nhất: [origin/review](https://github.com/NguyenTrongNhan2006/intern-261-pcb-course/commit/review), lệnh `git fetch origin review && git rev-parse FETCH_HEAD`. Commit cha đã xác định: `4d5d84616b6132cb9837c85b330743f8521a7f07`. Git tính SHA sau khi ghi nội dung; `HEAD` trong hàng hiện tại là commit chứa nhật ký này.

**Vòng tiếp tục từ b48be31 · Bước 0 [DONE].** DRC đo lại 4 lỗi thermal / 107 cảnh báo / 117 hở, parity 0. BOM 113/113; CSV PCBA 101/101 sau khi tách 12 RefDes hàn tay. H1–H4 có exclude_from_bom.

**Vòng tiếp tục · Bước 1 [BLOCKED] · 4d5d846.** Nhân đã duyệt thử tiếp sau C1. Đã khảo sát C2/C3 trên bản sao, chi tiết tại mục 3. Bước 2–7 vòng mới [PENDING]. DRC mới và danh sách UUID từng đối tượng ở [C2_C3_checks.zip](Crystal_Review/C2_C3_checks.zip).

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
| L7 | [DONE] | b48be31 | 4 / 107 / 117 → 4 / 107 / 117 | Đo VCAP, decoupling, stitching, stackup và chạy DRC/parity cuối. |

## 3. Công việc đang làm dở / Blockers

**Fact — kiểm tra lại trên PCB gốc của nhánh review ngày 30/11/2026.** KiCad 10.0.8, refill và schematic parity: 4 lỗi thermal, 107 warnings, 117 unconnected, 0 parity. RefDes từ schematic BOM và sheet JLCPCB_BOM_Full trùng đủ 113/113. Y1 và Y2 đều là crystal 8 MHz, footprint Crystal_SMD_HC49-SD. Bố trí hiện tại có cự ly tâm pad 1/2 tới oscillator tương ứng 6,82/8,17 mm cho Y1 và 11,85/13,28 mm cho Y2.

**Fact — thử C2 và C3 trong bộ nhớ.** Quét cả board theo lưới 0,25 mm và bước xoay 15°, xét hình đồng pad cố định B.Cu, lỗ khoan, courtyard B.Cu, pad SMD bị phủ kín và hai đường tâm oscillator cắt nhau. So với 131 vị trí lọt sàng cho mỗi crystal có 768 tổ hợp có hai bbox rời nhau. C2/C3 tối thiểu hóa nhánh dài nhất trong từng cách gán crystal trái/phải. Đo lại hai phương án bằng pcbnew tại góc KiCad +90° cho cả hai crystal.

| PA | Tâm Y1 (mm) | Tâm Y2 (mm) | Y1 pad 1/2 → U1 (mm) | Y2 pad 1/2 → U11 (mm) | Số track/via lạ trong vùng Y1 / Y2 |
|---|---|---|---|---|---|
| C2 | 129,25 / 98,00 | 156,25 / 99,50 | 24,49 / 21,51 | 14,21 / 7,83 | 86 / 10 |
| C3 | 156,25 / 99,50 | 129,25 / 98,00 | 15,27 / 8,50 | 25,07 / 22,58 | 6 / 86 |

Cả hai phương án đưa 10 pad cũ ra ngoài hai keepout. Khoảng cách từ mép pad U4.6 /CAN_L và U4.7 /CAN_H đến keepout gần nhất lần lượt 1,32 và 2,59 mm. Hai pad C4.1 và C14.1 chỉ cách keepout 0,06 mm. Đồng của hai crystal cách Edge.Cuts ít nhất 4,75 mm. Còn một via GND gần pad crystal bên trái tại (127,9975; 104,6833) và hai segment GND gần pad bên phải, đều lọt bộ lọc khoảng cách đồng 0,201 mm. Giá trị này là ngưỡng sàng hình học, chưa tính thành lỗi DRC. File native_pair.json trong ZIP chứa từng UUID và đầy đủ khoảng cách của 10 pad.

**Inference.** Đưa CAN ra ngoài keepout giải quyết được xung đột tại U4. Tuy nhiên nhánh oscillator dài nhất trong C2/C3 có khoảng cách tâm–tâm ít nhất 24,49/25,07 mm và còn nhiều track/via lạ phải gỡ. Cả hai không đáp ứng mục tiêu placement oscillator ngắn, gần IC; dừng trước khi áp dụng lên PCB. Hai net CAN vẫn có 0 segment.

**Assumption.** Phép quét khảo sát các vị trí rời rạc, giữ hai bbox riêng, có tính dung sai sàng. Số đo oscillator là khoảng cách thẳng tâm–tâm trong XY, chiều dài đường đồng và dung tải thực tế chưa đo. Kết quả chưa loại trừ mọi tọa độ/góc liên tục. Giới hạn chiều dài oscillator tối đa chưa được chỉ định thành số.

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
4. Giữ U4 và đủ keepout; chờ quyết định tại mục 5 trước khi triển khai placement crystal.
5. Sau khi placement được duyệt, Nhân đã giao trợ lý route CAN_H/CAN_L cùng lớp ngoài, giữ termination sát bus; đo lệch ≤ 2 mm, kiểm tra zero track cả hai lớp trong. Chỉ cân nhắc chuyển R22 cạnh JP2 và U11 cạnh U12 sau khi kiểm tra chỗ lắp.
6. Route các đầu hở theo L6_rats_endpoints.csv; xem từng via trong L6_dangling_vias.csv, chỉ xóa sau khi xác định không cần.
7. Đưa tụ VCAP và decoupling gần chân IC, bổ sung via GND tại tụ và điểm đổi lớp; xác nhận stackup nhà sản xuất rồi refill, chạy DRC và parity lần cuối.

## 5. Exact Next Step

**CHECKPOINT_PUSH — đã dừng ngày 30/11/2026.** Mốc đo gần nhất là `4d5d846`. Đã hoàn tất phép đo C2/C3 và lưu JSON DRC; chưa áp dụng placement, chưa thay linh kiện. PCB chính còn 4 lỗi thermal / 107 cảnh báo / 117 kết nối hở, parity 0. Hai net CAN có 0 segment. Các bước 2–7 của vòng hiện tại còn chờ. Checkpoint này chỉ cập nhật nhật ký; phiên sau tiếp tục từ quyết định dưới đây.

**[BLOCKED]** Cần Nhân quyết định có cho phép khảo sát thay footprint HC49-SD bằng crystal SMD 8 MHz nhỏ hơn hay không. Nếu duyệt, đối chiếu datasheet của MPN cụ thể với yêu cầu oscillator của U1 và U11 (CL, ESR, drive level, tụ tải), dựng hai placement mới sát IC và đo lại đường thoát CAN trước khi áp dụng. Trước mọi thay đổi, fetch origin/review và đối chiếu blob PCB `35d57505950ddc296f3c588da87c574fc2f44da1`. Bản chính hiện còn 4 / 107 / 117. C2/C3 chỉ là phương án sàng hình học; báo cáo DRC kèm theo được chạy trên chính PCB hiện hành.
