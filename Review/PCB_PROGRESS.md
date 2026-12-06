# STM32F407 DEVKIT · checkpoint layout

## 1. Git Anchor

**Bàn giao A41** · [Chỉ dẫn cho Carbon High](A41_CARBON_HANDOFF.md) · [ZIP project đang dùng](Crystal_Review/STM32F407_A41_review.zip) · còn 12 kết nối hở.

**A41** · nhánh local review-a34 · base 85c7182 · cha 05181e3. [Project A41](Crystal_Review/STM32F407_A41_review.zip).

Nối U1.35 vào /OLED_CS của U7 và R10, chỉnh fanout /PI_3V3, /PI_CE0, /OLED_RST và /FLASH_CS. Sau refill: 0 lỗi hình học, 0 cảnh báo, 12 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A40** · nhánh local review-a34 · base 85c7182 · cha a785d80. [Project A40](Crystal_Review/STM32F407_A40_review.zip).

Nối /SPI1_SCK tới R13.1, chỉnh /USER_BUTTON, /OLED_DC và biên zone để duy trì đường cấp /+5VP. Sau refill: 0 lỗi hình học, 0 cảnh báo, 13 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A39** · nhánh local review-a34 · base 85c7182 · cha 3c55008. [Project A39](Crystal_Review/STM32F407_A39_review.zip).

Nối /OLED_DC tới R15.1, chỉnh hai via /OLED_CS và /+3V0 ở cạnh trên. Sau refill: 0 lỗi hình học, 0 cảnh báo, 14 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A38** · nhánh local review-a34 · base 85c7182 · cha a305045. [Project A38](Crystal_Review/STM32F407_A38_review.zip).

Nối /DC_O từ U7.15 đến DS1.15, xoay R12 và dịch 0,12 mm để đi dây. Sau refill: 0 lỗi hình học, 0 cảnh báo, 15 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A37** · nhánh local review-a34 · base 85c7182 · cha 8ab6f49. [Project A37](Crystal_Review/STM32F407_A37_review.zip).

Nối /RST_O U7.14 tới DS1.14 bằng một via. Dời một đoạn RV1-W, giữ các via GND của tụ và kiểm lại connectivity. Sau refill: 0 lỗi hình học, 0 cảnh báo, 16 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A36** · nhánh local review-a34 · base 85c7182 · cha 045ff68. [Project A36](Crystal_Review/STM32F407_A36_review.zip).

Nối /MOSI_O giữa U7.17 và DS1.19. Đi lại fanout /SCK_O, /CS_O, GND và /+3V0 ở U7. Sau refill: 0 lỗi hình học, 0 cảnh báo, 17 hở, parity 0, ERC 0. Không mất nhóm pad; In1.Cu 0 track.

**A35** · review · base 85c7182 · cha 3ce168b. [Project A35](Crystal_Review/STM32F407_A35_review.zip). Dùng ZIP khi mở KiCad.

A35 · /MODE_BUTTON nối U1.17 tới SW3.1 và R9.2. A34 → A35: 0/0/19/0 → 0/0/18/0. ERC 0/0. Đã chỉnh một đoạn /NRST trên In2.Cu, nối hai vùng +3.3V bằng track F.Cu 0,40 mm và mở rộng cục bộ biên zone /+5VP. Refill xác nhận GND 131/131 pad, +3.3V 55/55, /+5VP 9/9, /PI_3V3 7/7. Zone +3.3V từ 9 thành 10 vùng đồng, các pad vẫn thông. Hai via tín hiệu mới 0,60/0,30 mm. In1.Cu một vùng GND, 0 track. Cặp CAN_H/L giữ nguyên 121 đối tượng. Keepout và placement giữ nguyên.

**A34** · review · base 85c7182 · cha 2f70b77. [Project A34](Crystal_Review/STM32F407_A34_review.zip). Dùng ZIP khi mở KiCad.

A34 · Dọn 34 đoạn track và 12 via trên các nhánh cụt. Sau từng lượt refill, các nhóm pad vẫn giữ nguyên. A33 → A34: 0/12/19/0 → 0/0/19/0 (lỗi hình học / cảnh báo / kết nối hở / parity). ERC 0/0. Tiếp tục nối /MODE_BUTTON tại U1.17 và SW3.1.

**A33 · diagnostic /OSC2**. Nhánh `review`, gốc `85c7182`, PCB A32 `fdf503f` ([ZIP](Crystal_Review/STM32F407_A32_review.zip)). SHA của nhật ký này: `git log -1 --format=%H -- Review/A33_Y2_sites.json`.

**Mốc hiện hành A32** · nhánh `review` · gốc `85c7182` · cha `36bb00a`. [Project A32](Crystal_Review/STM32F407_A32_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A32_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**A32 [IN_PROGRESS]** Nhánh `review`, gốc `85c7182`, cha `e9e2452`. PCB đã phát hành là ZIP A31. Tra SHA checkpoint bằng `git log -1 --format=%H -- Review/A32_U11_trial.md`.

**Mốc hiện hành A31** · nhánh `review` · gốc `85c7182` · cha `62ae18c`. [Project A31](Crystal_Review/STM32F407_A31_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A31_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**Mốc hiện hành A30** · nhánh `review` · gốc `85c7182` · cha `213fa1e`. [Project A30](Crystal_Review/STM32F407_A30_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A30_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**Mốc hiện hành A29** · nhánh `review` · gốc `85c7182` · cha `2f413e2`. [Project A29](Crystal_Review/STM32F407_A29_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A29_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**Mốc hiện hành A28** · nhánh `review` · gốc `85c7182` · cha `49cb901`. [Project A28](Crystal_Review/STM32F407_A28_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A28_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**A28 [IN_PROGRESS]** · Nhánh `review`, gốc `85c7182`, cha `d568da1`. PCB đã bàn giao là [ZIP A27](Crystal_Review/STM32F407_A27_review.zip). Checkpoint này lưu [các thay đổi A28 có thể khôi phục](A28_TEMP_ALERT_wip.json). Tra SHA checkpoint bằng `git log -1 --format=%H -- Review/A28_TEMP_ALERT_wip.json`.

**Mốc hiện hành A27** · nhánh `review` · gốc `85c7182` · cha `01d6aba`. [Project A27](Crystal_Review/STM32F407_A27_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A27_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**Mốc hiện hành A26** · nhánh `review` · gốc `85c7182` · cha `2833327`. [Project A26](Crystal_Review/STM32F407_A26_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A26_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**Mốc hiện hành A25** · nhánh `review` · gốc `85c7182` · cha `9158497`. [Project A25](Crystal_Review/STM32F407_A25_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A25_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

**A24 [BLOCKED]** · Nhánh `review`, gốc `85c7182`, cha A23 `e3681d2`. PCB bàn giao ở [ZIP A22](Crystal_Review/STM32F407_A22_review.zip), commit `ef852a9`. Xem SHA checkpoint bằng `git log -1 --format=%H -- Review/A24_trial_drc_all.json`. Các mục trước A24 bên dưới là lịch sử.

**A23 [BLOCKED]** · nhánh `review` · gốc `85c7182` · PCB đã nghiệm thu A22 tại `ef852a9b095f5f35a7f8389793e036622dc99b44`. [Tải ZIP A22](Crystal_Review/STM32F407_A22_review.zip). Commit báo cáo A23 tra bằng `git log -1 --format=%H -- Review/A23_trial_drc_all.json`. Các mốc bên dưới là lịch sử.

**Mốc hiện hành A22** · nhánh `review` · gốc `85c7182` · cha `b73a04d`. [Project A22](Crystal_Review/STM32F407_A22_review.zip). Xác minh SHA bằng `git log -1 --format=%H -- Review/A22_drc_all.json`. Các mục bên dưới có ghi checkpoint cũ là lịch sử.

Nhánh **review**, gốc `85c7182`, cha A19 `238634753e9001325f9ff0ed81340c019e0382c0`. Checkpoint PCB đã nghiệm thu **A20 – U1.11**, commit `8db031b3c7089c489225a1707df53aa816b555a2`. A21 là checkpoint báo cáo thử nghiệm [BLOCKED], commit báo cáo bằng `git log -1 --format=%H -- Review/A21_trial_drc_all.json`. Xác minh SHA của checkpoint bằng `git log -1 --format=%H -- Review/A20_drc_all.json`. Mở [project A20](Crystal_Review/STM32F407_A20_review.zip).

**Vòng tiếp tục từ b48be31 · Bước 0 [DONE].** DRC đo lại 4 lỗi thermal / 107 cảnh báo / 117 hở, parity 0. BOM 113/113; CSV PCBA 101/101 sau khi tách 12 RefDes hàn tay. H1–H4 có exclude_from_bom.

**Vòng tiếp tục · Bước 1 [BLOCKED] trên PCB chính · 4d5d846.** Nhân đã duyệt thử tiếp sau C1. Đã khảo sát C2/C3 trên bản sao, chi tiết tại mục 3. Bước 2–7 vòng mới [PENDING]. DRC mới và danh sách UUID từng đối tượng ở [C2_C3_checks.zip](Crystal_Review/C2_C3_checks.zip).

## 2. Trạng thái L1..L7

A35 cập nhật routing. Còn 18 kết nối. Các nhóm L1..L7 khác theo A33.

**L4/A33 [BLOCKED]**. Chỉ sàng lọc vị trí, 0 footprint/track thay đổi. Refill và DRC severity-all + parity trên A32: trước/sau **0/12/19/0**, ERC 0/0.

**A32 [DONE]** U11.18 đã thông đủ 7 pad /PI_3V3. A31 0/12/20/0 → A32 0/12/19/0 (Errors/Warnings/Unconnected/Parity), KiCad 10.0.8 default và severity-all. ERC 0/0.

**A32 [IN_PROGRESS]** L2 cấp nguồn /PI_3V3 U11.18. Đo lại A31 bằng DRC severity-all + parity: 0/12/20/0. Các bước thử A32 mới sàng lọc hình học.

**A31 [DONE]** Dọn via SCL. KiCad 10.0.8 DRC default và severity-all 0/12/20/0 (Errors/Warnings/Unconnected/Parity), A30 0/13/20/0. ERC 0/0.

**A30 [DONE]** Dọn hai nhánh cụt /PI_3V3. DRC default và severity-all từ 0/15/20/0 xuống 0/13/20/0 (Errors/Warnings/Unconnected/Parity), ERC 0/0. U11.18 vẫn cần nối.

**A29 [DONE] – reset ST-LINK.** A28 0/15/21/0 → A29 0/15/20/0 (Errors/Warnings/Unconnected/Parity). DRC default và severity-all, ERC 0/0.

**A28 [DONE] – /TEMP_ALERT và GND U2.7.** A27 0/16/22/0 → A28 0/15/21/0 (Errors/Warnings/Unconnected/Parity). KiCad 10.0.8 DRC default và severity-all khớp số liệu. ERC 0/0.

**A28 [IN_PROGRESS] – nhánh U3.3 tới R21 của /TEMP_ALERT.** A27 đã push **0/16/22/0**. Bản thử A28 đã refill và chạy DRC severity-all + parity **0/16/21/0** trước khi mất môi trường KiCad. Thứ tự là Errors / Warnings / Unconnected / Parity. Chưa nghiệm thu hay phát hành ZIP A28.

**A27 [DONE]** – /PI_MOSI header Raspberry Pi. A26 0/18/23/0 → A27 0/16/22/0 (Errors/Warnings/Unconnected/Parity). DRC default và severity-all, ERC 0/0.

**A26 [DONE]** – Dọn các nhánh dangling của 8 net đã nối đủ pad. A25 0/36/23/0 → A26 0/18/23/0 (Errors/Warnings/Unconnected/Parity). DRC default và severity-all, ERC 0/0.

**A25 [DONE] – I²C cục bộ U3.** Board A22 → A25, DRC Errors / Warnings / Unconnected / Parity = 0/36/24/0 → 0/36/23/0. Default và severity-all cho cùng số liệu. ERC 0/0.

**A24 [BLOCKED]**. Bản được chấp nhận A22: 0/36/24/0. A24 sau refill và severity-all + parity: 1/36/23/0 (Errors/Warnings/Unconnected/Parity). Dừng theo điều kiện tăng lỗi.

**A22 [DONE]** SDA 0/36/24/0. **A23 [BLOCKED]** SCL thử 1/36/23/0, dừng, giữ A22. Thứ tự Errors / Warnings / Unconnected / Parity.

**A22 [DONE] – TMP102 SDA.** A20 → A22, DRC Errors / Warnings / Unconnected / Parity = 0/37/25/0 → 0/36/24/0. Default và severity-all trùng số liệu. ERC 0/0.

| Mốc tiếp nối | Trạng thái | DRC E/W/U/P | Quyết định |
|---|---|---|---|
| A20 (nguồn U1.11) | [DONE] | 0/37/25/0 | Dùng project ZIP tại `8db031b` |
| A21 (I²C U3) | [BLOCKED] | 1/36/23/0 (trial) | Giữ PCB A20, chờ duyệt thử lại |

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

Đường thẳng U11.7 → C39.1 cắt keepout Y1 từ (151.815,92.505) đến (152.505,97.495). Đã thử hình học 5.972 tư thế Y2 với bước 0,50 mm và 4 góc vuông, trong cửa sổ và giới hạn ghi ở A33_Y2_sites.json. Phép sàng lọc chỉ chọn tư thế có khoảng cách chân–chân dài nhất ngắn hơn hiện tại 13,304 mm. Tại (155.50,100.00), góc giữ nguyên, hai khoảng cách là 9,965/12,122 mm. Keepout cắt hai track /HSE_OUT và chồng vùng Y1 theo trục Y 1,090 mm. Tại (146.00,90.50), hai khoảng cách là 5,368/5,674 mm, có 9 via và 38 track net khác. Không có tư thế nào qua sàng lọc. Các số khoảng cách là đường thẳng, chưa route. Sàng lọc bỏ qua track/via GND, đồng của OSC1/2 và footprint Y2/C38/C39, chưa đánh giá placement tụ tải. Kết quả chỉ là cận dưới của xung đột trên lưới đã thử.

A32 còn 11 via_dangling và 1 track_dangling; 19 kết nối hở. U14.2 đã thông với đủ 55 pad nguồn chính. Số vùng đồng riêng của zone +3.3V sau refill tăng 7 → 9. Kiểm tra continuity trên PCB xác nhận đường cấp điện, chưa đo trở kháng nguồn trên prototype.

A32: via (144.190,83.900) hiện đủ khoảng cách đồng trong phép sàng lọc. Đi lại RXCAN để vượt đường nguồn mới và kiểm tra native DRC cả cụm.

Còn 11 via_dangling và một track_dangling (/TEMP_ALERT). U1.95/96 còn hở. Tại U11.18 đang chờ quyết định về việc đi lại /OLED_RST và Net-(U11-RXCAN) cục bộ trên bản sao.

Còn 12 via_dangling và một track_dangling trên /TEMP_ALERT. Ghép từng net theo endpoints thật rồi kiểm tra lại các cảnh báo này. In1.Cu 0 track. Cặp CAN_H/L giữ nguyên 121 đối tượng.

**A29** còn 12 via dangling, 3 track dangling và 20 kết nối hở. /NRST đã nối U9.9, U1.14, C3.1, SW1.2 và J2.5, KiCad xác nhận chúng cùng miền pad.

**A28** còn 12 via dangling, 3 track dangling, 21 kết nối hở. U3.3 và R21.2 đã cùng miền /TEMP_ALERT. Nhánh tới U1.18 còn hở.

**A28** mất quyền truy cập môi trường chạy KiCad trước khi lưu ZIP. Cảnh báo via R21 đã hết. Xuất hiện `track_dangling` trên đoạn GND B.Cu `78dc7d06` dài 0,0048 mm, từ (126,325 / 110,4400) tới (126,325 / 110,4352), thuộc nhánh U2.7. Via GND mới cách mép đồng C4.2 0,899859 mm tính tới tâm. Phép đo này chưa xác minh toàn bộ vòng dòng hồi. Nhánh /TEMP_ALERT về U1 còn hở.

**A27** 13 via_dangling, 3 track_dangling, 22 mục hở. J4.3 và U11.14 đã vào cùng miền /PI_MOSI. /SPI1_MOSI của STM32 là một net riêng và còn hở.

**A26** 15 via_dangling, 3 track_dangling và 23 mục hở. Các via và trace dùng làm điểm thoát trên những net hở cần xét cùng đường nối mới. So với A25 không mất cặp pad đã thông; số miền có pad bằng nhau.

**A25 [Cần review lắp ráp]** Lỗ khoan via SCL lấn vào pad U3.1 phía B.Cu khoảng 0,098 mm. Via SDA của A22 lấn vào U3.6 khoảng 0,100 mm. Kiểm quy trình via-in-pad với nhà lắp ráp hoặc thiết kế lại fan-out trước chế tạo. Hai nhánh SCL/SDA tới STM32 còn hở.

**A24**. SCL và SDA đều thông trong cụm ngoại vi. Spoke phía trái U2.5 GND, B.Cu (125,025 / 109,900) mất khi refill. A24 còn 1/2 spoke. Hai chân I²C của STM32 và các endpoint có trong DRC của A22 vẫn cần đi dây.

**A23** SCL vẫn làm mất spoke phía trái U2.5 sau refill. KiCad DRC yêu cầu 2, thực tế 1 trên B.Cu tại (125,025 / 109,900). Nguồn U11.18, các nhánh I²C đến U1 và các endpoint trong A22_drc_all.json vẫn chờ.

**A22** còn 24 kết nối hở. SDA của cụm cảm biến đã nối nội bộ. Nhánh MCU U1.96 còn hở. U3.1 SCL chưa nhập bus.

**A21** tuyến /I2C1_SCL thử ở B.Cu cản thermal khi ghép với thay đổi SDA. Sau refill, U2.5 GND (125,025 / 109,900 mm) có 1 spoke, yêu cầu 2. Đã dừng theo điều kiện DRC tăng. Xem A21_trial_drc_all.json.

**U11.18** Sàng lọc cục bộ chưa cho lối nối đủ: giữa U14.1 và U14.2 chỉ còn 1,27 − 0,60 = 0,67 mm. Đường nguồn 0,40 với clearance 0,20 mỗi phía cần 0,80 mm. Vị trí via thử (144,20 / 83,45) vướng /OLED_RST, (145,50 / 84,30) vướng /SPI1_MOSI. Các cửa sổ này chưa loại trừ mọi phương án khác.

**A20** còn /PI_3V3 U11.18 (142,050 / 81,520 mm, B.Cu) và 24 mục hở tín hiệu. Bản ở thư mục gốc của commit A19 có 39 cảnh báo và 4 sai khác parity ở Y1/Y2. Project trong ZIP A19 có thư viện ECX53 và parity 0. A20 tiếp nối ZIP.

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

### Khảo sát ECX-53 sau checkpoint 6d2e5ee

**Fact.** PCB nguồn có blob `35d57505950ddc296f3c588da87c574fc2f44da1`. Parser S-expression cho Y1/Y2 cùng mã Abracon ABLS-8.000MHZ-B4-T. C19/C20 = 16 pF ở U1. C38/C39 = 22 pF ở U11. Tập RefDes lắp ráp của schematic trùng 113 RefDes trong báo cáo BOM của chính thiết kế. Lần khảo sát chỉ ghi tài liệu. Kết quả DRC gần nhất của PCB chính vẫn là 4 lỗi thermal / 107 cảnh báo / 117 hở, parity 0, chưa có lần DRC mới cho PA bên dưới.

**Đối chiếu điện.** ECS-80-12-30-JGN-TR là ứng viên hai chân, fundamental 8 MHz, CL 12 pF, ESR tối đa 100 Ω, C0 tối đa 5 pF, drive tối đa 100 µW, thân 5,0 × 3,2 mm. Hãng chỉ định hai land 2,0 × 2,4 mm, tâm cách 3,6 mm. Đối với U1, công thức sàng của ST cho gmcrit ≈ 0,292 mA/V với các số trên, so với giới hạn 1 mA/V và gm khởi động tối thiểu 5 mA/V trong DS8626. Đây là phép sàng tại tải danh định. Với hai tụ bằng nhau, CL ≈ C/2 + Cstray. Muốn giữ 16 pF cho Y1 thì cần Cstray ≈ 4 pF; muốn giữ 22 pF cho Y2 thì cần ≈ 1 pF. Microchip đã thử cặp 22 pF ở 8 MHz với crystal khác tại bảng 8-2, không cung cấp bảo đảm start-up hoặc drive cho mã ECS. Cần xác nhận ký sinh, startup và drive trên từng oscillator, cũng như độ lệch tần số cho CAN. Chưa có quyết định thay MPN hoặc giá trị tụ.

**Hai placement khảo sát trên B.Cu.** Tọa độ và cự ly theo mm. Góc là góc KiCad, hình học ECX-53 dựng từ bản vẽ hãng. Giả định courtyard chữ nhật 6,10 × 3,90 gồm dung sai thân và khoảng sân 0,25 mỗi cạnh; keepout 7,10 × 4,90 gồm margin 0,50 cả hai mặt. Quét tâm bước 0,25 mm trong miền X 126..170, Y 83..109 với 4 góc vuông; xét bbox courtyard hiện có, pad hai mặt, chân xuyên lỗ và track/via lớp ngoài. Số giao track/via dưới đây là kết quả sàng hình học với đồng hiện có; DRC và refill KiCad vẫn bắt buộc khi dựng bản thử.

| PA | Y1 (X, Y, góc) | Y1 → U1 pad 12/13 | Y2 (X, Y, góc) | Y2 → U11 pad 8/7 | Track/via net lạ trong Y1/Y2 |
|---|---|---|---|---|---|
| A | 154,75 / 95,00 / 0° | 5,94 / 8,54 | 155,50 / 101,25 / 90° | 13,30 / 11,11 | 0 / 0 |
| B | 155,50 / 101,25 / 90° | 14,34 / 11,50 | 154,75 / 95,00 / 0° | 4,86 / 7,83 | 2 / 8 |

Khoảng hở mép pad U4.6 và U4.7 đến keepout gần nhất trong cả hai PA lần lượt 1,515 và 1,940 mm (bbox copper). Hai vị trí crystal cách mép bo hơn 10 mm. Đường thẳng trong mỗi cặp oscillator không cắt nhau, nhưng cự ly là tâm–tâm XY; chưa xác nhận hành lang đồng đi được toàn tuyến. A có nhánh dài nhất 13,30 mm; B là 14,34 mm. C2/C3 với footprint cũ từng có nhánh dài nhất 24,49/25,07 mm. PCB gốc hiện có nhánh dài nhất 13,28 mm và keepout chắn CAN.

| Tụ tải (B.Cu) | A — tâm / góc | B — tâm / góc |
|---|---|---|
| C19 | 150,70 / 94,25 / 90° | 152,00 / 103,05 / 180° |
| C20 | 158,80 / 94,25 / 90° | 152,00 / 99,45 / 180° |
| C38 | 152,00 / 103,05 / 180° | 150,70 / 94,25 / 90° |
| C39 | 152,00 / 99,45 / 180° | 158,80 / 94,25 / 90° |

**Inference.** Ưu tiên thử A. Khoảng cách tâm pad oscillator của tụ đến tâm land crystal là 2,25–2,72 mm. Via GND hiện hữu gần nhất cách tâm pad GND của các tụ thử khoảng 12–15 mm; phải tìm vị trí via GND cục bộ và kiểm tra loop. Với 3 tụ 100 nF lân cận, phép sàng cho C14 dời sang (152,32;97,19), góc 90°. C4 có thể giữ tâm (152,32;92,76) và xoay 270° nếu xử lý hai segment GND. C21 có thể thử (159,50;96,90), góc 180°, dịch 2,72 mm, nếu xử lý hai segment GND và một segment /HSE_OUT. Chưa xác nhận đường hồi hoặc hiệu quả decoupling sau khi dời. Không áp dụng placement nếu làm xấu vòng cấp nguồn hoặc tăng lỗi DRC.

Nguồn: [ECX-53, bảng mã hàng](https://ecsxtal.com/products/crystals/surface-mount-crystals/ecx-53/) · [ECS, land pattern hình 2](https://ecsxtal.com/store/pdf/ecx-53r.pdf) · [ST DS8626, bảng 32](https://www.st.com/resource/en/datasheet/stm32f407ve.pdf) · [ST AN2867](https://www.st.com/resource/en/application_note/an2867-oscillator-design-guide-for-stm8afals-stm32-mcus-and-mpus-stmicroelectronics.pdf) · [MCP2515 DS20001801K, mục 8 và bảng 8-2](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP2515-Family-Data-Sheet-DS20001801K.pdf).

**[BLOCKED] PA A trên bản sao, KiCad 10.0.8, ngày 01/12/2026.** Đã sao lưu PCB nguồn và dựng hai footprint ECX-53 theo land 2 × 2,4 mm. So sánh sau refill và chạy schematic parity trong cùng môi trường:

| Phiên bản | Errors | Warnings | Unconnected | Parity |
|---|---:|---:|---:|---:|
| PCB chính | 4 | 107 | 117 | 0 |
| PA A thử | 6 | 115 | 125 | 4 |

**Fact.** Hai lỗi tăng thêm cùng liên quan Y1.1 /HSE_IN (152,95;95,00) và via /HSE_OUT (154,0867;93,4317) trên F.Cu–B.Cu, gồm clearance và hole_clearance. Bốn lỗi thermal cũ vẫn còn. Schematic gốc được giữ để so sánh. Bốn mục parity gồm hai khác biệt footprint, một MPN và một Manufacturer. Đã gỡ 9 segment, thêm 4 via GND 0,60/0,30 mm với 4 stub trong bản thử. 0 track In1.Cu. CAN vẫn chưa route. Cả 10 pad đã nằm ngoài keepout; khoảng cách đồng mép pad U4.6/U4.7 đến keepout là 1,470/1,9345 mm. C14.1 chỉ cách keepout 0,020 mm. Chưa xác nhận toàn tuyến CAN.

**Fact.** Trong phép thử via tâm–tâm tối đa 1 mm, tìm được via cho C20 (0,800 mm), C38 (0,800 mm), C39 (0,850 mm) và C21 (0,850 mm). C19/C4/C14 chưa tìm được vị trí trong lưới khảo sát. Đối với C4/C14/C21, khoảng cách tâm pad GND tới tâm VSS U1 gần nhất lần lượt 3,496/4,245/10,481 mm. Đây là khoảng cách XY; chưa xác nhận loop đồng <2 mm. Bản thử đã dừng ngay sau lần DRC tăng.

[Bản thử + DRC trước/sau + tọa độ via](Crystal_Review/PA_A_native_trial.zip). Cách mở: tạo một bản sao của toàn bộ project ở commit 8273fe5, giải nén ZIP vào thư mục gốc của bản sao để thay PCB và fp-lib-table, rồi mở .kicad_pro. Bản thử dành để xem lỗi. PCB chính và BOM vẫn ở trạng thái trước thử.

**[DONE] A2 — xử lý via /HSE_OUT.** GetConnectedTracks và GetConnectedPads của KiCad xác nhận via ba3ae4d7-f528-42ff-b9e3-376830377306 tại (154,0867;93,4317) và đoạn B.Cu 60bbdd60-68fd-482e-99a8-e5989a0cf376 dài 1,1902 mm chỉ nối với nhau; cả hai trả về 0 pad. Đã gỡ hai đối tượng đồng cô lập trên bản thử. Via tại U1.13 vẫn còn. Refill và DRC/parity KiCad 10.0.8 cho kết quả 6/115/125, parity 4 → **4/113/124, parity 4**. Không còn lỗi clearance/hole_clearance. Bốn lỗi còn lại là thermal U5.2, U2.5, R1.2, U1.74. [ZIP A2 cùng DRC trước/sau](Crystal_Review/PA_A2_HSE.zip). Giải nén trên bản sao toàn project.

**[DONE] A3 — via GND cục bộ.** Dùng A2 làm nguồn và kiểm tra rule Y1/Y2: GND được phép trong keepout. Bổ sung 3 via 0,6/0,3 mm với stub GND cho C19 (151,5863;93,3187; tâm–tâm 0,900 mm), C4 (152,8342;92,9222; 0,800 mm), C14 (153,045;96,7531; 0,800 mm). Giữ nguyên courtyard + margin. Trên board sau refill, mỗi C19/C20/C38/C39/C4/C14/C21 đều có via GND trong 1 mm với tâm nằm trên đồng GND In1.Cu. DRC trước/sau 4/113/124 → 4/113/124, parity 4 → 4. [ZIP A3, gồm PCB thử và báo cáo trước/sau](Crystal_Review/PA_A3_GND.zip).

**Đính chính mục tiêu loop.** Schematic đặt C4/C21 (100 nF) trong khối 06 I2C TEMPERATURE / PRESSURE, C14 trong khối 05 MCU DECOUPLING. C4/C21 chỉ nối hai net chung +3.3V/GND. Bảng L7 dùng U1 làm IC ứng viên theo vị trí PCB; không đủ căn cứ để gán C4/C21 riêng cho U1. Trên PA A3, từ tâm pad GND C4/C21 đến pad GND gần nhất của BMP280 lần lượt 29,33/33,73 mm, của TMP102 là 32,20/36,33 mm. Với C14, khoảng cách GND tới VSS gần nhất của U1 là 4,245 mm tâm–tâm. Via ngắn chưa xác nhận được loop <2 mm. Cần tái phân bổ decoupling theo IC/pin. Đây là thay đổi ngoài việc dịch cục bộ quanh Y1/Y2 đã duyệt.

### A4 · thử placement decoupling đã được Nhân duyệt

**[IN_PROGRESS]** Bản sao A3 là đầu vào. A4a thử C21 gần U2.8 (VDD). A4b ưu tiên U2.6 (VDDIO) vì U2.8 cùng C16/C18 đã có kết nối tới miền +3.3V chính trên In2. U3.5 là V+, U3.2 là GND. C14 nhắm cặp U1.100 VDD / U1.99 VSS. Schematic/BOM chính không đổi.

| Mốc đã chạy KiCad 10.0.8 sau refill | Errors | Warnings | Unconnected | Parity |
|---|---:|---:|---:|---:|
| A3 | 4 | 113 | 124 | 4 |
| A4a | 4 | 113 | 123 | 4 |
| A4b placement | 4 | 116 | 123 | 4 |
| A4b sau dời nhãn BMP280 và nối nguồn cho ba tụ | 4 | 113 | 121 | 4 |

**Placement A4b đã kiểm tra.** Tọa độ tâm / góc KiCad: C14 B.Cu (148,750;96,575) 180°, C21 B.Cu (128,375;109,150) 90°, C4 F.Cu (125,805;111,340) 90°. Nhãn BMP280 B.Silkscreen (130,85;110,8). Ba stub GND tạm cũ của A3 được gỡ, các via cũ giữ làm stitching. Via GND cục bộ mới (tâm via theo mm): C14 (148,233819;95,609074), C21 (127,682180;108,775), C4 (126,406041;111,166041). Stub GND 0,20 mm; via 0,60/0,30. Đã thêm đường GND trực tiếp C21 tới U2.1 dài 1,402 mm. Khoảng cách tâm pad GND đến via cục bộ lần lượt 1,00 / 0,80 / 0,85 mm.

**Fact tại mốc 4/113/121/4.** Cả ba pad nguồn của tụ nối vào vùng +3.3V chính trên In2 qua stub 0,40 mm tại tọa độ via C14 (150,225;96,575), C4 (126,505;112,115), C21 (127,5612;109,9). Truy vết đồng cho U1.100, U2.6 và U3.5 vẫn trả về chưa nối miền nguồn chính. Không thể kết luận loop đã đạt <2 mm. DRC còn bốn lỗi thermal cũ, 72 cảnh báo track treo và 41 cảnh báo via treo. CAN chưa route.

**Lưu trữ.** Đã khởi chạy thử nối riêng ba chân IC và đo đường hồi trên lưới đồng 0,10 mm. Môi trường thực thi ngắt trước khi lấy được kết quả. Chỉ bảng phía trên là các mốc đo đã xác minh. Checkpoint hiện chỉ chứa nhật ký; ZIP board mới nhất trên GitHub vẫn là A3.

## 4. Danh sách việc người dùng phải làm tay trong KiCad GUI

A33: cross-probe U11.7 và C39.1 rồi highlight /OSC1, /OSC2, /HSE_IN, /HSE_OUT. Ưu tiên thử hành lang B.Cu ở vị trí crystal hiện tại bằng interactive router hoặc duyệt bố trí lại đồng thời hai cụm clock nếu cần. Giữ hai keepout và so sánh trước/sau phạm vi track lân cận. Các việc còn lại trong mục A32 vẫn áp dụng.

Trong GUI: dùng ZIP A32 và báo cáo cùng phiên bản. Rà /OSC2 U11.7–C39.1/Y2.2, hai chân I²C U1.95/96, giao tiếp SWD, SPI/OLED và CAN digital. Rà fanout I²C khi đặt via gần cầu +3.3V tại (147.46,95.24). Kiểm tra DFM hai via sát U3.1/6 với bên lắp ráp.

A32: danh sách của A31 còn hiệu lực cho đến khi có DRC trên ứng viên hoàn chỉnh.

Đối chiếu 20 mục hở trong A31_drc_all.json. U11.18 cần nguồn Pi riêng. Bản A31 còn hai via sát pad U3.1/6 cần review DFM.

Review đường cấp nguồn cho U11.18 và hai via TMP102 U3.1/U3.6 sát pad. Bản review còn 20 nối hở.

**A29 – GUI** Rà các via treo theo từng net còn hở, ưu tiên /PI_3V3, /OSC2, /CAN1_TX, /CAN1_RX, /SWDIO và các nhánh I²C. Dùng A29_drc_all.json. Xác nhận 2 via tại U3.1 và U3.6 với bên lắp ráp.

**Review GUI** Kiểm /PI_3V3 U11.18 tách nguồn chính, /OSC2, các đầu hở về MCU và OLED trong A28_drc_all.json. Hai via U3.1/6 cần xác nhận quy trình lắp ráp.

**A28 khi tiếp tục review.** Kiểm tra hai đầu đoạn GND `78dc7d06` và cách U2.7 nối vào vùng đồng. Xem lối qua của /TEMP_ALERT tại U3, đường về In1.Cu của C4.2, hai thermal spoke tại U2.5. Dùng DRC trong ZIP A27 khi mở A27; kết quả 21 mục hở thuộc bản thử riêng.

**A27 – GUI** Rà /TEMP_ALERT giữa TMP102 và R21, chân U11.18, /OSC2 và danh sách A27_drc_all.json. Hai via U3.1/6 vẫn cần đánh giá lắp ráp.

**A26 – GUI** Dùng A26_drc_all.json làm danh sách endpoint; kiểm nhánh I²C về U1, /PI_3V3, /OSC2, /PI_MOSI, OLED, SWD, CAN digital và các tín hiệu khác. Hai via tại U3 cần review lắp ráp như ở A25.

**A25 – việc GUI** Kiểm via/pad U3.1 và U3.6 trên Gerber mask/drill; xác nhận xử lý via với nhà sản xuất. Rà và đi các đầu tới U1.95/SCL, U1.96/SDA cùng các mục nguồn, clock và ngoại vi còn hở trong A25_drc_all.json. Giữ 2 spoke U2.5 sau mỗi refill.

**Sau A24**. Mở ZIP A22 để review. Tại U2.5, kiểm cả hai đường đồng thoát pad sau refill. Rà vị trí via gần U3.1 và khoảng hở solder mask nếu dùng vị trí đối chứng. Các việc về rail, clock và nhánh MCU ở A22 còn hiệu lực.

**Sau A23** giữ A22 làm nền. Trong GUI rà đường chuyển SCL sang F.Cu và hành lang SDA tại mép trái TMP102. Kiểm tra DRC, hai spoke U2.5 và tính liên tục của SDA sau từng thay đổi. Cần Nhân duyệt trước khi thử lại.

**A22 – review GUI** rà U3.1 SCL và hai spoke của U2.5. Sau đó xử lý nhánh tới U1.95/96, /PI_3V3 U11.18, /OSC2 và các endpoint khác trong A22_drc_all.json.

**A21 [BLOCKED]** Sau khi duyệt làm tiếp, rà spoke U2.5 ở B.Cu khi đi vòng ngoài từ U3.1 về via (124,9315 / 109,0701), từng lần refill. U3.6 đi độc lập để tách ảnh hưởng. Đọc các đầu hở từ A20_drc_all.json khi mở ZIP A20.

**Sau A20** kiểm tra neck tại toe U1.11 khi duyệt Gerber. Rà từng endpoint trong A20_drc_all.json, ưu tiên nguồn U11.18 và /OSC2. Các ngoại lệ tụ/ground stitching cùng thử nghiệm oscillator trong ghi chú A19 vẫn còn.

1. Xử lý từng pad GND thiếu nan thermal theo DRC; giữ gap 0,30 và spoke 0,45 mm.
2. Khôi phục từng rail nguồn theo danh sách pad và ratsnest, ưu tiên +3.3V, /+5VP và VCAP.
3. Route lại chân TMP102 U3 và các đoạn sát mép đã gỡ; giữ copper–edge ≥ 0,50 mm.
4. Giữ U4 và đủ keepout. Dựng thử PA A theo mục 5, rà C4/C14/C21 và via GND trước khi chốt placement.
5. Sau khi placement được duyệt, Nhân đã giao trợ lý route CAN_H/CAN_L cùng lớp ngoài, giữ termination sát bus; đo lệch ≤ 2 mm, kiểm tra zero track cả hai lớp trong. Chỉ cân nhắc chuyển R22 cạnh JP2 và U11 cạnh U12 sau khi kiểm tra chỗ lắp.
6. Route các đầu hở theo L6_rats_endpoints.csv; xem từng via trong L6_dangling_vias.csv, chỉ xóa sau khi xác định không cần.
7. Đưa tụ VCAP và decoupling gần chân IC, bổ sung via GND tại tụ và điểm đổi lớp; xác nhận stackup nhà sản xuất rồi refill, chạy DRC và parity lần cuối.

## 5. Exact Next Step

**Sau A35**. Cross-probe /OSC2 giữa U11.7 và C39.1/Y2.2 trong PCB Editor. Hành lang B.Cu phía tây Y1 gặp /OSC1, /HSE_IN, /HSE_OUT và C14.1. F.Cu phía tây hẹp giữa U1 và rule area. Giữ oscillator trên lớp ngoài. Tiếp theo là U1.95/96 I²C, SWD và CAN digital. Mỗi lần mở fanout, refill và kiểm lại cả hai rail. DRC JSON liệt kê từng đầu hở.


Giữ board A32. Dừng thay đổi vị trí crystal vì hai ứng viên không đạt. Để xử lý /OSC2 ở GUI, thử đường B.Cu đi vòng vùng Y1 kể trên và giữ lối thoát /OSC1. Nếu cần đụng các track đang nối của khối clock khác, trình bày net, vị trí và khoảng cách của phương án mới trước khi sửa.

Mở ZIP A32. Cross-probe /OSC2 ở U11.7 và C39.1/Y2.2; rà hành lang B.Cu quanh courtyard Y1 và các fanout HSE hiện hữu trước khi đổi bất kỳ track cản nào. Xem các endpoint còn lại trong A32_drc_all.json.

Khôi phục các điểm trong Review/A32_U11_trial.md trên bản sao A31, đo đường chuyển lớp F.Cu của RXCAN ở phía tây U11.18, rồi refill và chạy DRC default/all + parity.

Mở A31, nạp báo cáo DRC và cross-probe U11.18. Nếu duyệt thay đổi các track đã nối, thử fanout /PI_3V3 trên bản sao và chạy lại DRC. Nếu không, giữ đầu hở này cho GUI. Đối chiếu tiếp /TEMP_ALERT và các via còn hở theo net.

Đối chiếu topology /TEMP_ALERT còn hở, đo hành lang từ U1.18 đến cụm hai cảm biến. Nếu vướng, chỉ thử đoạn fanout được kiểm tra clearance trên bản sao.

Rà các điểm thoát của /CAN1_TX, /CAN1_RX, /SWDIO, MCU I²C và /PI_3V3 trên bản A29. Nếu phải dùng lại một hành lang đang có track, đánh giá cả hai net và plane trước khi thay đổi. Tránh In2 cho oscillator, giữ nguyên cặp CAN bus.

Từ ZIP A28, đo đường thoát U7 và connector OLED, ưu tiên /RST_O, /DC_O, /MOSI_O. Giữ keepout Y1, kiểm tra bằng refill, DRC và parity. Sau đó rà rail U11.18 và các đầu còn lại theo DRC mới.

**Ưu tiên A28.** Nếu `checks/a28/STM32F407_DEVKIT.kicad_pcb` còn, chạy lại `kicad-cli pcb drc --refill-zones --severity-all --schematic-parity --format json` trên bản đó. Nếu mất bản thử, giải nén ZIP A27 sang thư mục mới, kiểm SHA-256 PCB và khôi phục các thao tác trong `Review/A28_TEMP_ALERT_wip.json` bằng pcbnew. Sau refill, đối chiếu các miền pad với A27 và xử lý cảnh báo tại U2.7. Chạy DRC mặc định và severity-all, ERC, parity; đóng ZIP và push khi kết quả đã kiểm tra. Tiếp tục 21 mục hở theo report mới.

Từ ZIP A27, kiểm tra lối thoát U3.3 /TEMP_ALERT qua B.Cu và ảnh hưởng tới đường GND U2.7. Sau đó rà các đầu hở khác trong A27_drc_all.json.

Soát đường ngắn /PI_MOSI và các nhánh tín hiệu có thể nối ra lớp ngoài. Trước khi giữ thay đổi phải xác nhận thêm một kết nối thực qua pad, refill và chạy DRC/parity.

Mở ZIP A25. Trước khi gia công, rà và chốt cách xử lý hai via sát pad U3 với nhà sản xuất. Để tiếp tục kết nối, xác định hành lang hai nhánh I²C tới U1.95/U1.96 từ A25_drc_all.json và rà /PI_3V3 U11.18 cùng /OSC2. Refill và kiểm tra parity tại mỗi checkpoint.

**Mốc hiện hành A24 – chờ duyệt.** Bắt đầu từ ZIP A22. Giữ đường SDA vòng về via (128,1485 / 111,5856) như mô tả A24. Dùng chính hình học SCL của bản đối chứng tại (124,505 / 110,610), rồi refill; kiểm thermal U2.5, connectivity, clearance và lỗ via so với pad U3.1, DRC + parity. Kết quả ghép này chưa được kiểm thử.

**Mốc hiện hành A23 – chờ quyết định.** DRC của thử nghiệm SCL tăng 0 → 1. Đề xuất khảo sát cùng lúc 2 tuyến trong GUI từ ZIP A22: đổi SCL sang F.Cu gần U3.1, chỉnh cục bộ SDA nếu cần. Via SCL ứng viên (124,505 / 110,610) cách đường tâm SDA hiện tại x=124,3265 chỉ 0,1785 mm, yêu cầu từ tâm via tới tâm track ít nhất 0,5785 mm. Cần kiểm toàn bộ hành lang, refill + DRC/parity.

Từ ZIP A22, đi riêng SCL của U3.1, giữ cả hai spoke U2.5; refill và chạy DRC/parity trước khi commit.

**Hiện tại – chờ Nhân duyệt thử lại sau DRC tăng.** Bắt đầu từ ZIP A20 ở `8db031b`. Nếu duyệt, thử riêng U3.6 SDA (via 124,505 / 112,190), refill + DRC/parity, checkpoint kết quả đạt. Thử U3.1 SCL riêng và kiểm hai spokes U2.5. Không hạ ngưỡng spoke, không dùng exclusion. Sau đó trở lại /PI_3V3 và các net A19 còn hở.


**Sau A20** mở ZIP A20, đo hành lang B.Cu quanh /PI_3V3 U11.18 và /SPI1_MOSI. Chỉ chấp nhận ứng viên rộng ≥ 0,40 mm có DRC/parity sạch lỗi và kết nối hở giảm sau refill. Giữ hai miền 3V3 riêng. Các ghi chú dưới đây là lịch sử.

**A5 thermal [DONE].** Bản tiếp nối A4b. Trước/sau KiCad 10.0.8 refill + DRC: 4/113/121, parity 4 → 0/113/121, parity 4. Hướng nan U1.74, U5.2, R1.2 = 45°, U2.5 = 75°. Gap 0,30 và spoke 0,45 mm của zone giữ nguyên. Tập đầy đủ project và DRC ở Review/Crystal_Review/STM32F407_A5_review.zip. Đây là bản review. Commit cha decee11.

**A6 [DONE] Kiểm tra dangling.** KiCad xác nhận ba via đơn lẻ không tiếp xúc pad, track nào hoặc miền đồng cùng net trên lớp đi qua. Đã ghi UUID, net, tọa độ, lớp và kết quả kiểm tra kết nối cho cả 113 mục ở Review/dangling_audit.json trong ZIP A6. Chỉ gỡ ba via đơn lẻ đã xác nhận. Kết quả trước/sau = 0/113/121 → **0/110/118**, parity 4. Ba mục hở giảm do loại đảo đồng, chưa nối thêm chân IC. Cặp CAN có 0 segment, 0 mm chênh lệch không có ý nghĩa. Commit cha 2cbb22e.

**[IN_PROGRESS]** Cần quyết định về placement R22 ở B.Cu hay chuyển F.Cu sát JP2 để hoàn tất cặp CAN trên cùng lớp, và duyệt đồng bộ Y1/Y2 compact sang schematic/BOM. Ba chân U1.100, U2.6, U3.5 chưa nối miền In2; ưu tiên xử lý các đầu thoát thực trước khi route các net còn lại. 72 cảnh báo track treo, 38 cảnh báo via treo. Mốc mới là STM32F407_A6_review.zip.

**A7 [DONE] Synchronisation Y1/Y2.** Nhân duyệt R22 sang F.Cu và ECS-80-12-30-JGN-TR. Đồng bộ schematic, PCB, CSV PCBA và XLSX; 113/113 RefDes lắp trong BOM đầy đủ. CSV đặt máy gồm 101 RefDes, 12 còn lại lắp tay. DRC 10.0.8 refill và parity: 0/110/118/4 → 0/110/118/0. Cần xác minh tụ tải/startup cho từng oscillator. Mở ZIP A7 trong Review/Crystal_Review. Bước kế: đo vị trí R22 cạnh JP2, kiểm tra các kết nối termination hiện hữu trước khi lật R22. CAN chưa route.

**A8 [BLOCKED] Placement R22 cạnh JP2.** So với A7, PCB giữ nguyên; đã refill + chạy DRC/parity 0/110/118/0. Tâm pad JP2.1 (167,600;94,520) mm. Courtyard R22 4,55 × 2,25 mm. Khe theo Y giữa courtyard SW1 và JP2 = 0,110 mm, giữa JP2 và SW2 = 0,220 mm. Đã sàng lọc 15.680 tổ hợp vị trí/góc F.Cu trên lưới 0,25 mm (tâm x 158,75..172,50; y 86,00..103,25; 0/90/180/270°), loại giao courtyard, pad/track/via net khác với clearance 0,20 mm, và vượt cửa sổ khảo sát. Không có ứng viên trong phép thử. Đây là kết quả trên lưới và với placement hiện tại. Không cắt nhánh termination B.Cu đang nối. Exact Next Step: duyệt giữ R22 trên B.Cu và một via cho nhánh CAN_H termination, giữ trunk CAN trên F.Cu; hoặc cho phép dời thêm footprint để dành chỗ cho R22 trên F.Cu. Các mục hở và đường hồi tại A6 vẫn còn.

**A9 [DONE] Đi dây từ R22 trên B.Cu theo phê duyệt.** R22.1 (167,5000;92,4625) nối tới via CAN_H hiện có tại (167,3177;90,6666), đường kính/lỗ khoan 0,60/0,30 mm, bằng hai đoạn B.Cu rộng 0,20 mm, tổng dài 1,8714 mm. Đã tận dụng via cũ. Đầu F.Cu của via còn hở. KiCad 10.0.8 refill/parity trước/sau: 0/110/118/0 → 0/110/117/0. **Exact Next Step:** đi trunk ngoài và hai nhánh tới U4/U12/J3 theo hình học đồng; đo từng tuyến H/L giữa các đầu tương ứng, mục tiêu lệch ≤2 mm. Chưa có cặp CAN hoàn chỉnh. Các mục nguồn còn hở của A8 vẫn còn.

**A10 [DONE] Nhánh J3 đến termination R4/JP1.** Đã nối J3.1↔R4.1 (/CAN_H) và J3.2↔JP1.2 (/CAN_L) trên F.Cu, không có via trên hai đường này. Cả hai dài 16,704 mm (làm tròn 0,001 mm), chênh <0,001 mm theo tim đồng trong board. Đoạn chạy song song dùng width 0,20 và gap 0,25 mm; khoảng cách mở rộng tại các pad. KiCad 10.0.8 refill + parity: 0/110/117/0 → 0/110/115/0. Chưa nối U4, U12 và termination R22/JP2 tới J3. Exact Next Step: thiết kế fanout U4/U12, rà track GND nối U4.8/U12.8 và keepout Y2; hoàn thành nhánh J3 tới R22/JP2 trên mặt ngoài. Tiếp tục xử lý các rail và đầu hở A8. Thông số trở kháng chưa xác nhận.

**A11 [BLOCKED] Hành lang trực tiếp U4–U10 tới J3.** Khoảng đồng pad–pad là 0,980010 mm tại cả bốn cặp U4.4/U10.17, U4.3/U10.18, U4.2/U10.19 và U4.1/U10.20. Hai track 0,20 + gap 0,25 + clearance ngoài 2 × 0,20 yêu cầu 1,050 mm. Hành lang này thiếu 0,069990 mm. Không suy ra mọi đường F.Cu khác đều bị chặn. Via GND (151,8378;103,5642) nối C38.2, cách tâm pad 0,800 mm; không phải via treo. Giữ board A10. Refill, DRC, parity: 0/110/115/0. Exact Next Step: nếu được duyệt, thử chuyển lớp đối xứng cục bộ F.Cu–B.Cu–F.Cu cho cặp ngoài vùng crystal, kiểm tra keepout cả hai mặt, đường hồi, chiều dài hai tuyến và DRC. Nếu vẫn bắt buộc chỉ F.Cu, cần tìm đường vòng/đi lại đồng lân cận trong GUI.

**A12 [DONE] Nối CAN giữa hai transceiver.** Từ U12.7 tới U4.7 và từ U12.6 tới U4.6 đều dài 13,088546 mm theo tim đồng XY, hai via xuyên cho mỗi dây. Cặp via U12 ở (145,10;101,35)/(144,20;101,35), cặp U4 ở (149,80;101,65)/(150,70;101,65). B.Cu rộng 0,20 mm, gap nhỏ nhất 0,25 mm giữa hai track trên B.Cu. Hai via GND lân cận (145,25;102,45) và (150,45;102,75) đều nằm trong đồng GND đã refill trên F.Cu/B.Cu/In1.Cu. In2 dưới đoạn B.Cu có chỗ khuyết đồng +3.3V; chưa xác nhận trở kháng/EMI. DRC 10.0.8 sau refill: 0/110/115/0 → 0/110/113/0. Bus hiện có hai cụm độc lập U4–U12 và J3–R4/JP1; còn cụm R22/JP2. Exact Next Step: thiết kế và kiểm tra đường từ U4/U12 tới J3 qua vùng U4–U10, sau đó tới nhánh R22/JP2; đo lại mọi tuyến và chạy DRC trên board cuối.

**A13 [DONE] U12–J3, nối hai transceiver vào nhánh R4/JP1.** Dùng hành lang B.Cu phía nam U12 vòng qua cụm U4–U10. Cả hai đường U12→J3 dài 19,479560 mm theo tim đồng XY; mỗi dây hai via 0,60/0,30. Cặp vào ở (145,15;106,42)/(144,25;106,42), cặp ra ở (147,95;109,50)/(147,95;110,40). Đã bổ sung via GND tại (143,40;106,42) và (147,95;111,95). Không route trên lớp trong. Refill + DRC + parity 0/110/113/0 → 0/110/111/0. Exact Next Step: hoàn tất nhánh còn lại J3–R22/JP2 rồi kiểm tra đường H/L từ từng transceiver tới từng đầu bus; 111 mục hở là số toàn board. Cần kiểm tra stackup và đường hồi trước khi sản xuất.

**A14 [BLOCKED] Sàng lọc nhánh cuối J3–R22/JP2.** Giữ copper A13. Với cặp song song 0,20/0,25 mm, mô hình tim cặp cần tránh đồng net ngoài 0,525 mm. Trong cửa sổ x=155..172,675 / y=88..115 mm, khi giữ pad/keepout/đồng F.Cu hiện hữu, miền tiếp cận J3 không tới khu vực termination. Lọc thử từng net và từng tổ hợp hai net không mở được miền trong mô hình. Khi bỏ qua riêng hình học track/via của /C2P, /C2N, +3.3V và Net-(RV2-W), mô hình cho miền thông nhau. Đây là phép thử hình học, chưa chứng minh cần dời đúng bốn net, chưa kiểm chứng các fanout hay một tuyến hai lớp hoàn chỉnh. Không sửa bốn net đó. Exact Next Step: thử đường đi tay trong GUI với đồng lân cận hoặc mở rộng phạm vi chuyển lớp đồng thời của hai dây tới riêng vùng J3–JP2/R22; khi có tuyến phải đo skew từng nhánh và rà đường hồi. DRC refill/parity toàn board 0/110/111/0. Stackup/EMI và các đầu hở khác vẫn cần kiểm tra.
**A15 [DONE] Hoàn tất nhánh cuối J3–R22/JP2 và kiểm chứng toàn tuyến CAN (KiCad 10.0.5).** Dùng đầy đủ project `STM32F407_A14_review.zip` (PCB blob `f8b74f4b34`, khác bản gốc repo `35d5750595`). Baseline KiCad 10.0.5 trước/sau refill khớp 100% mốc A14: `0 / 110 / 111 / 0`.
- **Thay đổi lớp ngoài & connectivity GND/NRST:** Rà bằng `GetConnectivity()` và zone hit-test xác nhận 2 via CAN treo lịch sử (`5844a02d`, `c4c9c490`) cô lập 0 pad/0 track/0 plane; gỡ 2 via này và cụm stub A9 cũ (`36a13455`, `a8f70fc5`, `b1c639ab`) để thay bằng via sát `R22.1` cân bằng chiều dài. Đi lại cục bộ 9 đoạn chuỗi cầu `GND B.Cu` quanh `x 157,79–164,50 / y 102,34–104,52` (`0976111f`, `2c2e5a74`, `786a3c67`, `7539e46e`, `20d42476`, `f49b5826`, `8a3719c5`, `e0430024`, `66486b5c`) và neo trực tiếp cụm 17 pad `GND` bên trái xuống `In1.Cu` bằng via `GND` tại `(156,3950;105,3000)`; bổ sung via `GND` tại `(166,4250;107,8000)` khử đảo nhiệt `J2.3`, cùng 2 via `GND` hồi gần điểm chuyển lớp CAN ở `(170,0000;103,8500)` và `(169,8500;92,9500)` (tất cả 24 via `GND` chạm `In1.Cu`, 0 `unconnected_items` mới trên `GND`). Đi vòng cục bộ 3 đoạn `B.Cu /NRST` (`81565af6`, `f4049349`, `8ec9f40a`) xuống khe `y=110,6100` giữa `J3.2` và `J3.3` giữ nguyên kết nối tới `J2.5`.
- **Định tuyến J3 ↔ R22/JP2:** Từ `J3.1/J3.2` đi cặp `B.Cu` (`w=0,20 mm`, đoạn song song `gap=0,25 mm`) qua khe tây `J2.1` dọc hành lang `y=104,28/104,73` → cặp via đổi lớp đồng thời `B.Cu→F.Cu` tại `(168,6000;103,6000)` (`/CAN_H`) và `(169,2500;104,2500)` (`/CAN_L`) → `F.Cu` cặp dọc `x=168,60/169,05` → `/CAN_L` vào `JP2.2` trên `F.Cu`, `/CAN_H` qua via `(168,8700;92,9500)` xuống `B.Cu` vào `R22.1`. `0` track trên `In1.Cu`, `0` track CAN trên `In2.Cu`, `0` vi phạm keepout `Y1/Y2` và mép board.
- **Đo tim đồng từng tuyến riêng lẻ (XY / 3D với via 1,545 mm):**
  - `U4 ↔ U12`: `CAN_H` `13,0886 mm` (2 via) / `CAN_L` `13,0885 mm` (2 via) → `skew = 0,0000 mm`.
  - `U12 ↔ J3`: `CAN_H` `19,4796 mm` (2 via) / `CAN_L` `19,4796 mm` (2 via) → `skew = 0,0000 mm`.
  - `J3 ↔ R4/JP1`: `CAN_H` `16,7036 mm` (0 via) / `CAN_L` `16,7036 mm` (0 via) → `skew = 0,0000 mm`; stub `R4.2↔JP1.1` = `3,4601 mm`.
  - `J3 ↔ R22/JP2`: `CAN_H` `24,6856 mm` (2 via) / `CAN_L` `25,5838 mm` (1 via) → `skew_XY = 0,8982 mm`, `skew_3D = 0,6468 mm` (đạt `≤ 2,0 mm`); stub `R22.2↔JP2.1` = `6,5364 mm`.
- **Tách thông số trở kháng:** Kích thước `0,20/0,25 mm` là giá trị routing tạm theo netclass `CAN_DIFF`, tách biệt với tính toán trở kháng vi sai `120 Ω` theo stackup nhà sản xuất thực tế.
- **Kết quả DRC/Parity KiCad 10.0.5 sau refill (cả mặc định lẫn `--severity-all`):** `0 / 110 / 111 / 0 → 0 / 107 / 107 / 0` (`72` `track_dangling`, `35` `via_dangling`, `0` mục hở trên `/CAN_H`, `/CAN_L`, `Net-(JP1-A)`, `Net-(JP2-A)`). Báo cáo chi tiết tại `Review/can_measurements.json`.
- **Công việc còn dở & Exact Next Step (Nhóm 3A – A16):** Đã hoàn tất ở mốc A16 bên dưới.

**A16 [DONE] Khôi phục 14 rail nguồn, tối ưu via GND decoupling và kiểm tra plane In2.Cu (KiCad 10.0.5).** Bắt đầu từ bản `c4d9fff` (A15 `0/107/107/0`).
- **Thay đổi đối tượng đồng:** Gỡ 10 track `GND` dư trên `In2.Cu` ở bước 1 (`0/107/107/0`) và 51 đoạn/via chướng ngại cục bộ đã kiểm chứng; bổ sung đường nguồn công suất (`≥ 0,40 mm`, riêng `/+5V_IN ≥ 0,50 mm`), cầu ngắn `In2.Cu` cục bộ cho `/+3V8`, `/+3V0`, `Net-(BT1-+)`, `/PI_3V3` ở vùng kẹt lớp ngoài, 4 via stitching đảo `GND`, 1 stub `GND B.Cu` `(163,50;84,70)→(163,95;85,15)` (`w=0,20 mm`) giữ đủ spoke thermal `U6.2` mà vẫn giữ cầu `/+5VP`, và 11 via `GND` (`0,60/0,30 mm`, `w=0,25 mm`) sát chân tụ decoupling (`C2, C7, C13, C15, C17, C18, C29, C32, C33, C34, C37, C42`, dist_edge `≤ 1,0 mm`). Tổng thay đổi so với A15: `1285 → 1857` track segments (`+572`), `156 → 208` vias (`+52`), PCB SHA-256 xem `Review/verified.json`.
- **Trạng thái 14 rail nguồn (`Review/rails.json`):**
  - Hoàn tất `0` mục hở: `GND` (kể cả `U6.2`, `U3.4`, `U9.13`, `D2.1/D6.1/D7.1`), `/+5VP`, `Net-(U1-VCAP_1)`, `Net-(U1-VCAP_2)`, `/+5V_IN`, `Net-(D1-A)`, `/OLED_VCC`, `/+3V8`, `/+3V0`, `Net-(BT1-+)`, `Net-(U10-5V_OUT)`, `Net-(U10-T_VCC)`. Ngoài ra `/LED_CAN`, `/LED_SENS`, `R16.1 (+3.3V)`, `U1.100`, `U2.6`, `U3.5` đều đã nối.
  - `/PI_3V3` giữ tách biệt hoàn toàn khỏi `+3.3V`; `0` track trên `In1.Cu`; `In2.Cu` `+3.3V` (`8` outline, `hits=[50, 8, 2, 1, 5, 9, 1, 2]`) và `/+5VP` (`1` outline, `hits=[7]`) đều nối đủ, `0` đảo đồng mồ côi.
- **Ngoại lệ nguồn (cần Nhân duyệt nếu muốn đóng nốt mà không dời linh kiện):**
  - `+3.3V U1.11` (`150,275; 90,200`, `F.Cu`): bị bao vây bởi pad `U1` lân cận và 3 đoạn `/HSE_IN` (`f1f72030`, `a96376bc`, `8bf83d68`); giữ nguyên `/HSE_IN` sạch lỗi để tránh phá tuyến xương sống `+3.3V` trong lòng `U1`.
  - `/PI_3V3 U11.18` (`142,050; 81,520`, `B.Cu`): giữ nguyên `/SPI1_MOSI` (`8d9c81e1`, `729a885b`, `1674e233`) khiến `U11.18` không có lối thoát hợp lệ mà không dời linh kiện hay đổi lớp `SPI1_MOSI`.
- **Đo đường hồi tụ decoupling (`Review/ground_paths.json`):** `31/35` tụ đạt cả `dist_edge ≤ 1,0 mm` và `return_len < 2,0 mm` (đo theo min độ dài track thực hoặc khoảng cách pour cùng outline `GND`); `4` ngoại lệ mật độ dày (`C5.2` `edge=1,961/ret=2,615 mm`, `C16.2` `edge=1,462/ret=1,947 mm`, `C28.2` `edge=2,577/ret=3,451 mm`, `C40.1` `edge=1,104/ret=1,973 mm`) do pad/track xung quanh không đủ khe đặt via `0,60/0,30 mm`.
- **Kết quả DRC/Parity KiCad 10.0.5 sau refill (cả mặc định lẫn `--severity-all`):** `0 / 107 / 107 / 0 → 0 / 76 / 54 / 0` (`0 Errors`, `76 Warnings` dangling cũ/chờ tín hiệu, `54 Unconnected`, `0 Parity`).
- **Công việc còn dở & Exact Next Step (Nhóm 3B – A17):** Đã hoàn tất ở mốc A17 bên dưới (cập nhật diễn đạt ngoại lệ `/PI_3V3 U11.18` thành ngoại lệ chờ Nhân duyệt).

**A17 [DONE] Khôi phục clock, SWD/Reset/Boot, CAN digital và bổ sung via GND stitching (KiCad 10.0.5).** Bắt đầu từ bản `6e68535` (A16 `0/76/54/0`).
- **Thay đổi đối tượng đồng & quy tắc routing:** Áp dụng ngoại lệ keepout theo net trong router (`Y1` cho `GND, /HSE_IN, /HSE_OUT`; `Y2` cho `GND, /OSC1, /OSC2`), cấm hoàn toàn clock đi vào `In2.Cu`, chỉ cho phép fallback `In2.Cu` có điều kiện trên nhóm net chậm (`CAN digital / SWD / NRST / BOOT0`) kèm kiểm tra không suy giảm kết nối `+3.3V`/`/+5VP` bằng `GetUnconnectedCount`. Tổng thay đổi so với A16: `1857 → 2070` track segments (`+213`), `208 → 227` vias (`+19`, gồm `11` via tín hiệu và `8` via `GND` stitching `≤ 0,849 mm` quanh điểm chuyển lớp mới). `In1.Cu = 0 track`, `0` track clock trên `In2.Cu`.
- **Kết quả theo net & số đo (`Review/clock_signals.json`):**
  - Hoàn tất pad: `/HSE_OUT` (`0` hở), `/BOOT0` (`0` hở), `/SWCLK` (`0` hở), `Net-(U11-TXCAN)` (`0` hở), `/HSE_IN` (đủ cả `U1.12, C19.1, Y1.1`; `1` mục còn lại là mảnh L4 cũ không pad sẽ xử lý ở A18), `/OSC1` (đủ cả `U11.8, C38.1, Y2.1`; `1` mục còn lại là mảnh L4 cũ không pad), `/NRST` (nối xong `U1.14/C3.1 ↔ SW1.2 ↔ J2.5`, còn `U9.9`).
  - Nhánh clock: `U1.12↔C19.1` `9,1446 mm`, `C19.1↔Y1.1` `2,275 mm`; `U1.13↔C20.1` `23,7345 mm`, `U1.13↔Y1.2` `21,5095 mm`; `U11.8↔C38.1` `24,1307 mm`, `C38.1↔Y2.1` `2,725 mm`; `C39.1↔Y2.2` `2,725 mm`.
  - Độ dài trên `In2.Cu`: `Net-(U11-TXCAN)` `46,5055 mm`, `/SWCLK` `15,1083 mm`, `/NRST` `24,7095 mm` (toàn bộ `8` outline `+3.3V` và `1` `/+5VP` trên `In2.Cu` còn kết nối nguyên vẹn, `0` hồi quy A16).
- **Ngoại lệ / ratsnest giữ lại để không vi phạm keepout hay cắt plane:** `/OSC2` (`U11.7↔C39.1`, cấm dùng `In2.Cu`), `/CAN1_RX` (tuyến `In2` bị chặn do cắt plane `+3.3V` `46→47` và đã revert), `/CAN1_TX`, `/SWDIO`, `Net-(U10-T_JCLK/T_SWCLK)`, `/NRST` nhánh `U9.9`, cùng `3` via mới chưa có khe `1,0 mm` cho via GND stitching (`Net-(U11-TXCAN) (147,4;99,4)`, `/NRST (156,2;109,0)`).
- **Kết quả DRC/Parity KiCad 10.0.5 sau refill (cả mặc định lẫn `--severity-all`):** `0 / 76 / 54 / 0 → 0 / 68 / 40 / 0` (`0 Errors`, `68 Warnings`, `40 Unconnected`, `0 Parity`).
- **Công việc còn dở & Exact Next Step (Nhóm 3C – A18):** Đã hoàn tất ở mốc A18 bên dưới.

**A18 [DONE] Khôi phục ngoại vi còn lại và kiểm toán dọn dangling (KiCad 10.0.5).** Bắt đầu từ bản `bb2f58e` (A17 `0/68/40/0`).
- **Định tuyến ngoại vi (`w ≥ 0,157 mm`):** Hoàn tất 100% pad trên `/MAP_ADC`, `/C1P`, `/C1N`, `/CS_O`, `/PI_MISO`, `/USER_BUTTON`, và nối thêm các cầu chuyển lớp cho `/I2C1_SDA`, `/I2C1_SCL` (hoàn nguyên đoạn vòng sát `U2.5` về ratsnest để giữ `U2.5` `≥ 2` thermal spokes `GND` `E=0`), `/MODE_BUTTON`, `/OLED_CS`, `/OLED_DC`; hoàn nguyên tuyến mới `/TEMP_ALERT` trên `In2.Cu` để giữ nguyên vẹn cổ chai `+3.3V` (`+3.3V = 1`, `0` hồi quy A16/A17). Bổ sung via `GND` stitching `≤ 0,900 mm` tại các via chuyển lớp mới. `In1.Cu = 0 track`, `In2.Cu` `+3.3V` (`7` outline, `hits=[53, 8, 2, 1, 9, 1, 2]`) và `/+5VP` (`1` outline, `hits=[7]`).
- **Kiểm toán dangling (`Review/dangling_cleanup_audit.json`):** Xuất phát từ `63` cờ `track_dangling`/`via_dangling` của KiCad DRC trên các net tín hiệu (giữ nguyên toàn bộ via/track `GND`, via stitching và các rail nguồn A16 đã đóng), kiểm chứng `p.HitTest` + không chạm zone + `GetUnconnectedCount(False)` không tăng. Đã xóa `62` cụm/lá tự do và via cô lập thừa, qua đó đóng luôn `2` đầu hở mảnh treo L4 trên `/HSE_IN` (`1→0`) và `/OSC1` (`1→0`), giảm `OSC2` (`2→1`) và `OLED_DC` (`2→1`). Tổng thay đổi so với A17: `2070 → 2153` track segments (`+83`), `227 → 243` vias (`+16`).
- **Các đầu hở (`26` mục) còn lại ở dạng ratsnest do hành lang dày không dời linh kiện/sửa rule (tọa độ chi tiết trong `Review/verified.json`):**
  - Nguồn (`2` mục từ A16): `+3.3V` (`U1.11`), `/PI_3V3` (`U11.18`).
  - Nhóm A17 (`6` mục): `/CAN1_RX` (1), `/CAN1_TX` (1), `/NRST` (`U9.9`, 1), `/OSC2` (`U11.7↔C39.1`, 1), `/SWDIO` (1), `Net-(U10-T_JCLK/T_SWCLK)` (1).
  - Ngoại vi A18 (`18` mục): `/Base` (1), `/DC_O` (1), `/I2C1_SCL` (2), `/I2C1_SDA` (2), `/IAT_ADC` (1), `/MODE_BUTTON` (1), `/MOSI_O` (1), `/OLED_CS` (1), `/OLED_DC` (1), `/OLED_RST` (1), `/PI_MOSI` (1), `/RST_O` (1), `/SPI1_MOSI` (1), `/SPI1_SCK` (1), `/TEMP_ALERT` (2).
- **Kết quả DRC/Parity KiCad 10.0.5 sau refill (cả mặc định lẫn `--severity-all`):** `0 / 68 / 40 / 0 → 0 / 37 / 26 / 0` (`0 Errors`, `37 Warnings`, `26 Unconnected`, `0 Parity`).
- **Công việc còn dở & Exact Next Step (Nhóm 5 – A19 bàn giao cuối):** Đã hoàn tất ở mốc A19 bên dưới.

**A19 [DONE · PARTIAL CLOSURE — CHƯA SẴN SÀNG SẢN XUẤT] Bàn giao kiểm chứng tổng hợp, Gerber/drill và ảnh review (KiCad 10.0.5).** Bắt đầu từ bản `fc03c48` (A18 `0/37/26/0`).
- **Tổng hợp tiến trình A14 → A19 (DRC KiCad 10.0.5 sau refill, cả mặc định lẫn `--severity-all`):**

| Mốc | Commit | Errors | Warnings | Unconnected | Parity | Ghi chú |
|---|---|---:|---:|---:|---:|---|
| A14 (Baseline) | `7a9dffe` | 0 | 110 | 111 | 0 | Mốc gốc từ `STM32F407_A14_review.zip` (`0/110/111/0`). |
| A15 (CAN) | `c4d9fff` | 0 | 107 | 107 | 0 | Hoàn tất `J3–R22/JP2`; 0 hở CAN; cả 4 tuyến skew `≤ 0,8982 mm`. |
| A16 (Nguồn & GND) | `6e68535` | 0 | 76 | 54 | 0 | Đóng 12/14 rail; `31/35` tụ decoupling đạt `< 2,0 mm` & `≤ 1,0 mm`. |
| A17 (Clock/SWD/CAN-dig) | `bb2f58e` | 0 | 68 | 40 | 0 | Đóng `/HSE_IN` (pad), `/HSE_OUT`, `/OSC1` (pad), `/BOOT0`, `/SWCLK`, `TXCAN`, nhánh chính `/NRST`; `+8` via stitching. |
| A18 (Ngoại vi & Audit) | `fc03c48` | 0 | 37 | 26 | 0 | Đóng `/MAP_ADC`, `/C1P/C1N`, `/CS_O`, `/PI_MISO`, `/USER_BUTTON`; xóa `62` mục dangling; đóng sạch mảnh treo `/HSE_IN`, `/OSC1`. |
| A19 (Bàn giao cuối) | Xem Git Anchor | 0 | 37 | 26 | 0 | ERC `0 Errors / 0 Warnings`; DRC mặc định & `--severity-all` khớp `0/37/26/0`; Gerber/drill & render đầy đủ. |

- **Kiểm tra đối chiếu baseline (`Review/A19_parity_audit.json`):**
  - ERC KiCad 10.0.5 (`--severity-all`): `0 Errors / 0 Warnings` (khớp `backup_A14`).
  - SHA-256 trên `181` file phi-PCB (`.kicad_sch`, `.kicad_dru`, BOM/CSV/XLSX, thư viện riêng `*.kicad_sym`, `*.pretty/*`, `fp-lib-table`, `sym-lib-table`): `180/181` file trùng khớp 100%; duy nhất `STM32F407_DEVKIT.kicad_pro` khác 3 trường siêu dữ liệu/serialize (`net_colors`, `netclass_assignments` `{}` vs `null`, `teardrop_parameters`), toàn bộ design rules, DRC exclusions và severities giữ nguyên hoàn toàn so với `backup_A14`.
- **Kiểm tra chế tạo Gerber & Excellon Drill (`Review/A19_fab_check.json`, `Fabrication/`):**
  - Bbox `Edge.Cuts`: `50,05 × 50,05 mm` (lồng nét vẽ `0,05 mm` quanh board `50 × 50 mm`).
  - `4` lỗ góc M2 (`H1–H4`, `2,20 mm`) tại `(126,1; 82,6)`, `(170,9; 82,6)`, `(126,1; 127,4)`, `(170,9; 127,4)` xác nhận khớp cả PCB lẫn `STM32F407_DEVKIT.drl` (`288` lỗ khoan tổng cộng).
  - `0` vi phạm `copper_edge_clearance`; `In1.Cu = 0 track`; `/PI_3V3` tách biệt khỏi `+3.3V`.
  - Xác nhận hiện diện đủ đầu nối (`J2, J3, J4, J5, JP1, JP2`), OLED (`DS1`), RTC/pin (`BT1, Y1, Y2`), `7` LED (`D1–D7`), logo `ML IoT` (`HCMUT EE MACHINE LEARNING & IOT LAB`) và chữ `Nguyễn Trọng Nhân` trên `B.Silkscreen` (đối chiếu trực quan qua `A19_render_top.png`, `A19_render_bottom.png`, `A19_CAN_zoom_F.png`, `A19_CAN_zoom_B.png`).
- **Tách biệt xác minh KiCad vs phụ thuộc stackup/prototype:**
  - *Đã xác minh từ KiCad:* hình học tuyến đồng, skew XY/3D bus CAN (`≤ 0,8982 mm`), connectivity tất cả rail đã nối và plane `In2.Cu`, khoảng cách đường hồi decoupling và stitching via, ERC/DRC/Parity và Gerber/Excellon drill.
  - *Chưa thể kết luận chỉ từ KiCad (cần stackup nhà sản xuất & đo prototype thực tế):* trở kháng vi sai `120 Ω` thực tế của cặp CAN (kích thước `0,20/0,25 mm` là thông số routing tạm theo netclass), khả năng startup/drive và sai số tần số của `Y1/Y2` với tụ tải `C19/C20` & `C38/C39`, và chất lượng EMI/SI vùng chuyển lớp trên `In2.Cu`.
- **Trạng thái sản xuất & các mục gắn nhãn `[Cần review / duyệt]`:** Bản PCB hiện tại **chưa sẵn sàng sản xuất** (còn `37 Warnings`, `26 Unconnected`, chưa chốt stackup nhà sản xuất):
  1. `[Cần review]` `2` đầu nguồn ngoại lệ: `+3.3V U1.11` (`150,275; 90,200`) và `/PI_3V3 U11.18` (`142,050; 81,520`).
  2. `[Cần review]` `24` đầu hở tín hiệu (ratsnest sạch do hành lang dày không dời linh kiện/sửa rule): `6` net nhóm A17 (`/CAN1_RX`, `/CAN1_TX`, `/NRST` nhánh `U9.9`, `/OSC2` nhánh `U11.7↔C39.1`, `/SWDIO`, `Net-(U10-T_JCLK/T_SWCLK)`) và `18` net nhóm A18 (`/Base`, `/DC_O`, `/I2C1_SCL`×2, `/I2C1_SDA`×2, `/IAT_ADC`, `/MODE_BUTTON`, `/MOSI_O`, `/OLED_CS`, `/OLED_DC`, `/OLED_RST`, `/PI_MOSI`, `/RST_O`, `/SPI1_MOSI`, `/SPI1_SCK`, `/TEMP_ALERT`×2).
  3. `[Cần review]` `4` tụ decoupling ngoại lệ (`C5.2`, `C16.2`, `C28.2`, `C40.1`) vượt ngưỡng `edge ≤ 1,0 mm` / `return < 2,0 mm` và `3` via chuyển lớp A17 (`Net-(U11-TXCAN) (147,4;99,4)`, `/NRST (156,2;109,0)`) không đủ khe `1,0 mm` đặt via GND stitching; cùng `37` cảnh báo `track_dangling`/`via_dangling` còn lại gắn với các nhánh đang chờ hoàn thiện thủ công trên KiCad GUI.
- **Hồ sơ bàn giao đầy đủ:** [STM32F407_A19_handover_review.zip](Crystal_Review/STM32F407_A19_handover_review.zip).

**A20 [DONE] Nối U1.11 tới plane +3.3V.** KiCad CLI 10.0.8. ZIP A19 → A20, Errors / Warnings / Unconnected / Parity = 0/37/26/0 → 0/37/25/0 (default và severity-all trên A20, ERC 0/0). 21 via_dangling và 16 track_dangling. BOM lắp ráp XLSX có đủ 113 RefDes, schematic có thêm 4 mounting holes H1–H4. CSV mua lắp chọn lọc có 101 RefDes.
- F.Cu thêm 3 đoạn nguồn 0,40 mm từ (149,317 / 90,200) qua (149,250 / 90,200), (148,950 / 90,500) tới (148,950 / 92,700). Không thêm via. Vị trí bắt đầu ở toe pad nhằm giữ clearance hai chân lân cận. Connectivity KiCad sau refill xác nhận U1.11, U1.6 và zone In2.Cu cùng miền.
- Chỉnh bend trên 3 đoạn /HSE_IN (f1f72030, a96376bc, 8bf83d68). Đi qua (149,000 / 89,700), (148,2358 / 90,4642). U1.12, Y1.1, C19.1 vẫn thông. Không đổi footprint, schematic, BOM, rule, track CAN. In1.Cu vẫn 0 track.
- Nội dung PCB trong ZIP này là bản review đang đi dây. Gerber, drill, render của A19 không dùng làm đầu ra sản xuất A20. Kết quả EMI và oscillator cần phép đo trên mẫu.

**A21 [BLOCKED] Thử nghiệm trên bản sao A20.** 6 segment 0,157 mm, 1 via 0,60/0,30. /I2C1_SCL trên B.Cu qua (124,400 / 110,605) và (124,400 / 109,6016). /I2C1_SDA đổi B→F tại (124,505 / 112,190), kết thúc tại via (124,3265 / 108,300). KiCad 10.0.8 severity-all + parity sau refill cho 1 error starved_thermal U2.5, 36 warnings, 23 unconnected, 0 parity. PCB bàn giao vẫn là A20 (0/37/25/0).

**A22 [DONE]** U3.6 → U2.3, R3.2 và U14.15 đã cùng miền SDA. Ba đoạn 0,157 mm, via xuyên 0,60/0,30 tại (124,505 / 112,190). Giữ 2 spoke của pad B.Cu U2.5 với thermal 0,30/0,45 mm: tại vòng lấy mẫu cách biên pad 0,14 mm, polygon GND cắt hai cung góc 51–101° và 138–197° (X dương, Y dương theo tọa độ KiCad). 20 via_dangling, 16 track_dangling. Không dùng exclusion. BOM lắp 113 RefDes khớp schematic, 4 lỗ cơ khí H1–H4.

**A23 [BLOCKED] – thử SCL trên bản sao A22.** Bốn đoạn 0,157 mm trên B.Cu qua (124,705 / 110,910), (124,140 / 110,345), (124,140 / 109,370), (124,4399 / 109,0701) tới via hiện có (124,9315 / 109,0701). Mép đồng so với mép trái 0,5615 mm. Sau refill, U3.1 nối U2.4, R2.2 và U14.16. So với A22, cung đồng của spoke U2.5 ở góc 138–197° biến mất khi khảo sát cách biên pad 0,14 mm; cung 51–101° còn. DRC severity-all + parity 1/36/23/0; lỗi duy nhất starved_thermal. A23 chỉ lưu báo cáo; PCB bàn giao là A22.

**A24 [BLOCKED]** KiCad 10.0.8. Chỉ thử trên bản sao. SDA F.Cu từ (124,505 / 112,190) qua (125,315 / 113,000), (126,7341 / 113,000), tới via cũ (128,1485 / 111,5856). Bỏ 2 đoạn F.Cu cũ 7946c645, b5471271 và nhánh dẫn tới via cf24ada4 gồm 3042c8b2, 45bdca22, 9faf590f. SCL từ U3.1 B.Cu qua (124,320 / 110,525) tới via 0,60/0,30 ở (124,320 / 110,360), lên F.Cu qua (124,9315 / 109,7485) tới via (124,9315 / 109,0701). Track 0,157 mm. Native connectivity: U3.1, U2.4, R2.2, U14.16 cùng miền SCL. U3.6, U2.3, R3.2, U14.15 cùng miền SDA. U2.5 chỉ còn cung 51–101° khi lấy mẫu cách mép pad 0,14 mm, mất cung 138–197° so với A22. Lỗi duy nhất starved_thermal.

**Đối chứng** đã chạy lại DRC trên bản trial18 cũ (SCL nối, U3.6 SDA còn riêng), kết quả 0/37/25/0 và U2.5 giữ hai cung. Via SCL (124,505 / 110,610), B.Cu đi U3.1 → (124,505 / 110,710) → via; F.Cu đi tới (124,9315 / 110,1835) → via SCL có sẵn. Xem A24_scl_control_drc_all.json. Đây là đối chứng riêng, không phải kết quả nghiệm thu A22 hoặc A24.

**A25 [DONE]** Bản sao A22, đường SDA F.Cu vòng dưới C4 qua (125,315 / 113,000), (126,7341 / 113,000), nối vào via SDA (128,1485 / 111,5856). Bỏ hai segment F.Cu và nhánh B.Cu kết thúc ở via cf24ada4 như biên bản A24; toàn bộ các pad đã thông của A22 vẫn thông trên A25. SCL từ U3.1 B.Cu qua (124,505 / 110,710) tới via (124,505 / 110,610), đi F.Cu qua (124,9315 / 110,1835) tới via cũ (124,9315 / 109,0701). Signal 0,157 mm, via 0,60/0,30 mm. KiCad xác nhận SCL nối U3.1/U2.4/R2.2/U14.16, SDA nối U3.6/U2.3/R3.2/U14.15. U1.95/96 còn chưa nối bus. Đo polygon GND cách biên U2.5 0,14 mm có 2 cung 51–101° và 140–197°. Thermal B.Cu 0,30/0,45 mm. Sau refill, không mất bất kỳ cặp pad đã thông nào, giảm một miền pad cô lập; In1.Cu 0 track. 121 đối tượng CAN kiểm tra theo UUID, net, lớp, đầu mút và bề rộng trùng A22. 20 via_dangling, 16 track_dangling. BOM lắp 113 RefDes + 4 mounting holes. Bản review, chưa phát hành Gerber để gia công.
**Chi tiết lỗ khoan:** từ tâm via SCL đến biên ngoài polygon đồng U3.1 là 0,051965 mm, từ tâm via SDA đến U3.6 là 0,050000 mm. Bán kính lỗ là 0,150 mm. KiCad cấu hình tenting mặt B cho hai via; cần kiểm khẩu độ mask tại chính pad và khả năng hút thiếc trên sản phẩm.

**A26 [DONE]** KiCad 10.0.8. Đã gỡ 21 đoạn track và 7 via dangling, cắt ngắn 1 track tại junction, giữ nguyên pad/via nối thật. Xem A26_cleanup.json (UUID, net, lớp, tọa độ, thao tác). Kiểm topology từng nhóm pad trước/sau, 0 trường hợp tách; 121 đối tượng CAN_H/CAN_L đối chiếu theo UUID, net, lớp, bề rộng, hai đầu trùng A25. In1.Cu 0 track. 113 RefDes BOM lắp khớp schematic, còn 4 lỗ H1–H4.

**A27 [DONE]** Đi 5 đoạn B.Cu 0,157 mm từ via (140,4638 / 91,4223), vòng qua (140,4638 / 92,0300), (140,7488 / 92,3150), (143,9100 / 92,3150), (144,2600 / 91,9650) đến (144,2600 / 90,5000). Bỏ via 81fc8a6f tại điểm cuối: tất cả track tại đây trên cùng B.Cu, via được DRC báo dangling. PCB native xác nhận J4.3 ↔ U11.14, không tách cặp pad cũ; 121 đối tượng CAN_H/L khớp A26, In1.Cu 0 track. BOM lắp khớp 113 RefDes, 4 lỗ cơ khí.

**A28 [DONE]** Khôi phục bản thử theo A28_TEMP_ALERT_wip.json, sau đó bỏ nhánh GND cụt phía dưới U2.7 gồm 78dc7d06, c31a34ae và 986cda62, tổng dài 0,5400 mm. Đã xác nhận U2.7, C4.2 và plane In1.Cu cùng miền GND. Đường C4.2 đến via mới dài 1,5245 mm theo tâm track F.Cu; từ mép đồng pad đến tâm via 0,899859 mm. Hai spoke U2.5 còn cả hai sau refill. Kiểm tất cả cặp pad: không mất kết nối cũ, nối thêm một miền. In1.Cu 0 track; 121 đối tượng CAN_H/L trùng A27 theo UUID, lớp, đầu mút, bề rộng. BOM lắp có đủ 113 RefDes tương ứng schematic, 4 lỗ cơ khí.

**A29 [DONE]** Thay mẩu /NRST dài 0,0048 mm tại U9.9 bằng 10 đoạn B.Cu 0,157 mm tới via /NRST sẵn có (156,200 / 109,000). Lối qua C15 nằm tại X=148,670 giữa Y=105,035 và 106,330. Không thêm via, không dùng lớp nguồn. 0 cặp pad cũ mất liên kết, thêm 1 miền pad nối được. CAN_H/CAN_L giữ nguyên 121 đối tượng và In1.Cu có 0 track; BOM lắp đã đối chiếu 113 RefDes và 4 lỗ.

### A30 · Dọn đồng thừa /PI_3V3
Đã xóa một segment F.Cu (143.5231,100.3669)–(144.065,99.825) mm và hai segment B.Cu từ (132.5,127.65) qua (133.6352,127.65) đến (133.6352,127.4371) mm. So toàn bộ nhóm pad dẫn thông bằng pcbnew trước/sau thấy 0 nhóm bị tách hoặc nhập. B.Cu U2.5 còn hai spoke. Schematic, rules và BOM theo bản cha.

### A31 · Bỏ via SCL thừa trên đoạn liên tục của In2.Cu
Via 66698ac6 ở (128.2370,100.8882) mm chỉ tiếp xúc track In2.Cu. Hai track chung endpoint tại tâm via, không có pad chạm via. Xóa via, giữ nguyên track. So sánh nhóm pad trước/sau cho kết quả 0 nhóm tách hoặc nhập. CAN_H/L giữ nguyên 121 đối tượng. In1.Cu có 0 track và U2.5 còn 2 spoke.
Đã sàng lọc /TEMP_ALERT từ U1.18 tới U3.3/R21.2. Đường chéo In2.Cu từ (150.6872,96.0880) tới (129.3500,117.4252) xung đột nhiều net, trong đó có via /CAN_H và /PI_3V3. Chưa xác nhận hành lang khác phù hợp. Ở nguồn U11.18, via dự kiến (144.20,83.45) vướng hai đoạn /OLED_RST trên F.Cu. Đường In2.Cu hướng thẳng về via (137.7458,83.4582) vướng via +3.3V và Net-(U11-RXCAN). Chưa sửa các net này.

### A32 · Cấp nguồn riêng Raspberry Pi tới MCP2515
/PI_3V3: thêm ba đoạn 0.40 mm trên B.Cu và ba đoạn 0.40 mm trên In2.Cu, qua via (144.190,83.900) 0.60/0.30 mm tới via nguồn có sẵn (137.7458,83.4582). Nhánh In2 cuối qua (142.44,82.15) và (139.054,82.15). Đã thay stub cũ trong U11.18. OLED_RST được dời hai đoạn trên F.Cu; nhánh OLED_RST tại đầu màn hình vẫn có tên trong danh sách hở. RXCAN logic U12.4↔U11.2 chạy qua hai via (135.3065,82.5323) và (137.37,84.72).
Sau refill lần đầu, U14.2 bị cô lập trên +3.3V. Đã nối lại các vùng đồng bằng đoạn F.Cu 0.40 mm dài 2.08 mm giữa hai via 0.60/0.30 tại (145.38,95.24) và (147.46,95.24). Đã xác nhận 55/55 pad +3.3V cùng miền, 7/7 pad Pi thuộc miền riêng; /+5VP đủ 9/9 pad. Tổng cộng thêm 5 via. So sánh các nhóm pad A31→A32: không mất nhóm cũ, thêm đúng 1 kết nối. In1.Cu một vùng GND, 0 track; /+5VP một vùng; CAN_H/L giữ nguyên 121 đối tượng; U2.5 còn hai spoke. BOM 113 RefDes lắp và 4 lỗ khớp.
