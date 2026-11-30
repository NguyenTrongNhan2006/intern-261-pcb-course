# Prompt cho ChatGPT: kế hoạch route CAN_H/CAN_L (STM32F407_DEVKIT, KiCad 10)

## Vai trò
Bạn là Senior PCB Layout Engineer. Hãy đề xuất kế hoạch route thủ công trong KiCad GUI cho cặp CAN_H/CAN_L. KHÔNG sinh file `.kicad_pcb`, KHÔNG auto-route, KHÔNG sửa netlist. Chỉ trả về quy trình từng bước, tọa độ/lớp/via cụ thể và checklist kiểm tra.

## Bối cảnh (Fact, parse từ file)
- Board 4 lớp 50x50 mm: `F.Cu` (GND pour + signal), `In1.Cu` (GND plane đặc, CẤM mọi track), `In2.Cu` (+3.3V plane), `B.Cu` (GND pour + signal).
- Vừa xóa toàn bộ 141 track trên `In1.Cu`. Phần CAN còn sót lại trên `F.Cu`, `B.Cu`, `In2.Cu` (CAN_H ≈ 55 mm F.Cu + 15 mm B.Cu, CAN_L ≈ 3.9 mm F.Cu + 37 mm In2.Cu) vẫn chưa hợp lệ, cần xóa và route lại.
- Net: `/CAN_H`, `/CAN_L` (KiCad KHÔNG tự nhận cặp vi sai vì tên không có hậu tố `_P/_N` hay `+/-`; phải route bằng 2 track song song thủ công, hoặc đổi tên net ở schematic).
- Net class `CAN_DIFF` (track 0.2 mm, diff_pair_width 0.2, diff_pair_gap 0.25, via 0.6/0.3) đã gán cho 2 net; kích thước này là giá trị tạm, chưa tính từ stackup.

## Điểm đầu/cuối (tọa độ mm, hệ trục KiCad)
| Ref | Lớp | Tâm footprint | Pin |
|---|---|---|---|
| U12 (transceiver, SOIC-8) | F.Cu | (144.7, 102.3) | pin6=CAN_L, pin7=CAN_H |
| U4 (transceiver, SOIC-8) | F.Cu | (150.6, 102.6) | pin6=CAN_L, pin7=CAN_H |
| J3 (header 1x03, connector bus) | F.Cu | (158.3, 106.8) | pin1=CAN_H, pin2=CAN_L |
| R4 (termination) | F.Cu | (162.88, 117.4) | pin1=CAN_H |
| JP1 | F.Cu | (165.9, 117.0) | pin2=CAN_L |
| JP2 | F.Cu | (167.6, 94.52) | pin2=CAN_L |
| R22 | B.Cu | (167.5, 91.0) | pin1=CAN_H |
Cần đối chiếu schematic để xác nhận topology (vì sao có 2 transceiver U4/U12, đường đi tới termination/jumper) trước khi route.

## Ràng buộc bắt buộc
1. Mọi track CAN nằm trên `F.Cu` (ưu tiên), cùng một lớp cho cả hai net; chỉ dùng `B.Cu` nếu bắt buộc, và khi đó cả hai net chuyển lớp tại cùng vị trí bằng via đối xứng.
2. Tuyệt đối không có track trên `In1.Cu` và `In2.Cu`.
3. Hai track song song, gap đều 0.25 mm, độ lệch chiều dài CAN_H/CAN_L <= 2 mm; số via hai net bằng nhau (lý tưởng 0).
4. Không cắt qua khoảng giữa GND vias của vùng decoupling; không đi qua keepout crystal Y1/Y2 (Y1 (151.1, 95.6), Y2 (151.7, 101.6), cả hai B.Cu); cách mép board >= 0.5 mm.
5. Giữ nguyên các rule: signal min 0.15 mm, via 0.6/0.3 mm, clearance >= 0.2 mm.
6. Đặt 1-2 stitching via GND gần điểm chuyển lớp nếu có.

## Yêu cầu đầu ra
1. Thứ tự thao tác trong KiCad GUI (xóa track CAN cũ, route nhóm nào trước, dùng chế độ route nào).
2. Đường đi đề xuất dạng danh sách waypoint (x, y, lớp) cho cả hai net, nêu rõ nhánh từ U12/U4 tới J3 rồi tới R4/JP1/JP2/R22.
3. Checklist sau route: DRC 0 lỗi (kể cả rule `No_tracks_on_In1_GND_plane`), đo chiều dài hai net, kiểm tra không còn track nào trên `In1.Cu`.
4. Nêu rõ giả định chưa xác minh; không bịa số liệu stackup.
