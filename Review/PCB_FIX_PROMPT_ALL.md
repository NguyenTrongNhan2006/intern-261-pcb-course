# Prompt sửa lỗi layout STM32F407_DEVKIT (copy nguyên văn cho ChatGPT / agent)

## Vai trò và ràng buộc
Bạn là Senior PCB Layout Engineer. Board 50x50 mm, 4 lớp, KiCad 10, file `STM32F407_DEVKIT.kicad_pcb` (edge: x 123.5..173.5, y 80..130).
- KHÔNG đọc/dump raw `.kicad_pcb`. Dùng script `pcbnew` Python hoặc parser S-expression để trích dữ liệu và sửa.
- KHÔNG auto-route. Tín hiệu chưa route để lại dạng ratsnest cho người route tay trong KiCad GUI.
- KHÔNG sửa schematic, KHÔNG xóa/đổi footprint, KHÔNG đụng `models/`, `footprints/`, `symbols/`.
- Backup file trước khi sửa. Sau mỗi nhóm lỗi: refill zone, chạy `kicad-cli pcb drc` và báo số lỗi trước/sau. Mỗi nhóm một commit riêng.
- Tách rõ Fact (đo được từ file/DRC), Inference, Assumption. Không bịa số liệu stackup.

## Kiến trúc cố định
- `F.Cu`: pour GND (thermal relief gap 0.3, spoke 0.45) + signal.
- `In1.Cu`: plane GND đặc, KHÔNG track (đã xóa 141 track; rule `No_tracks_on_In1_GND_plane` nằm trong `STM32F407_DEVKIT.kicad_dru`).
- `In2.Cu`: plane +3.3V + sub-zone `/+5VP` priority cao (D1/U5 tới U6/U8).
- `B.Cu`: pour GND (thermal relief) + signal.
- Power track >= 0.4 mm (`/+5V_IN` >= 0.5 mm); signal min 0.15; via 0.6/0.3; copper-to-edge >= 0.5 mm.

## Lỗi cần sửa (Fact đã đo, theo thứ tự ưu tiên)

### L1. Zone sai cấu hình (4 zone duy nhất)
Hiện có: `F.Cu` = **+3.3V**, `B.Cu` = GND, `In1.Cu` = GND, `In2.Cu` = +3.3V. Cả 4 zone có thermal gap 0.5 / spoke 0.5.
- Đổi net zone `F.Cu` thành GND. Xác nhận pad +3.3V trên F.Cu vẫn nối được qua via xuống `In2.Cu`; không để pad +3.3V nào chỉ còn nối bằng zone F.Cu cũ.
- Đặt thermal gap 0.3 / spoke 0.45 cho `F.Cu` và `B.Cu`.
- Thêm sub-zone `/+5VP` trên `In2.Cu`, priority cao hơn zone +3.3V, phủ đường từ D1 (160.4,126.23 B.Cu) / U5 (152.5,127.3) tới U6 (163.5,83.0) / U8 (157.0,82.155). Cung cấp polygon đề xuất và kiểm tra nó không cắt plane +3.3V của pad khác.

### L2. Track power dưới mức tối thiểu (100% số segment)
| Net | Yêu cầu | Segment vi phạm | Tổng dài |
|---|---|---|---|
| `/+5V_IN` | >= 0.5 | 10/10 | 11.9 mm |
| `/+5VP` | >= 0.4 | 38/38 | 84.1 mm |
| `+3.3V` | >= 0.4 | 201/201 | 339.9 mm |
| `/PI_3V3` | >= 0.4 | 40/40 | 110.1 mm |
| `/OLED_VCC` | >= 0.4 | 4/4 | 7.8 mm |
| `Net-(U10-5V_OUT)` | >= 0.4 | 9/9 | 14.7 mm |
| `Net-(U10-T_VCC)` | >= 0.4 | 6/6 | 10.1 mm |
| `Net-(U1-VCAP_1)` | >= 0.4 | 6/6 | 4.4 mm |
| `Net-(U1-VCAP_2)` | >= 0.4 | 2/2 | 2.5 mm |
Với `+3.3V`: ưu tiên thay các track dài bằng via xuống plane `In2.Cu`, chỉ giữ stub ngắn; không nới track nếu làm vi phạm clearance. Với các net còn lại: nới tới mức tối thiểu khi đủ chỗ, nếu không đủ chỗ thì xóa đoạn đó và để ratsnest, liệt kê danh sách đoạn cần người xử lý tay. Không tăng clearance vi phạm.

### L3. Copper cách mép < 0.5 mm
20 đầu track `GND` trên `F.Cu` nằm ở x = 124.0 (mép board x = 123.5; với width 0.157 chỉ còn ~0.42 mm). Dời vào x >= 124.1 hoặc xóa nếu là stitching dư. Quét lại cả 4 mép cho track, via, zone.

### L4. Keepout crystal Y1 (151.1, 95.6) và Y2 (151.7, 101.6), cả hai B.Cu
Có track và via của net lạ nằm trong vùng quanh crystal (box ước lượng: pad ±2 mm theo x, ±3 mm theo y):
- Y1: `/SWCLK`, `/DC_O`, `/MOSI_O`, `/SPI1_SCK` (via), `/I2C1_SCL` (via), `/TEMP_ALERT` (via) và các track B.Cu khác.
- Y2: `/NRST`, `/SPI1_SCK`, `/C1N`, `Net-(U11-TXCAN)` (via), `/CAN_L` (via).
Đây là Inference vì box ước lượng. Hãy đo bằng bbox thật của courtyard crystal + 0.5 mm margin, rồi liệt kê từng track/via vi phạm. Cho phép: GND pour/GND guard, net của chính crystal (`/HSE_IN`, `/HSE_OUT`, `/OSC1`, `/OSC2`). Không có nét lạ nào được đi xuyên hay đặt via trong keepout, trên cả B.Cu và F.Cu phía trên crystal. Xóa các đoạn vi phạm và để ratsnest cho người route tay.

### L5. CAN_H / CAN_L (người dùng route tay, bạn chỉ kiểm tra)
Xem `Review/CAN_diffpair_routing_prompt.md`. Nhiệm vụ của bạn: xóa phần track CAN cũ còn sót trên `F.Cu`/`B.Cu`/`In2.Cu`, giữ net class `CAN_DIFF`, và sau khi người dùng route xong thì đo chiều dài hai net (lệch <= 2 mm), xác nhận cùng lớp, không có track trên `In1.Cu`/`In2.Cu`.
Ngoài ra `U11` (MCP2515) và `R22` đang ở B.Cu, trong khi `U4`, `U12`, `J3`, `R4`, `JP1`, `JP2` ở F.Cu. Đề xuất, không tự thực hiện, phương án dời `U11`/`R22` sang F.Cu để cả chuỗi CAN nằm trên một lớp.

### L6. Dọn ratsnest sau khi xóa In1.Cu
30 net bị mất đoạn trên `In1.Cu` (ví dụ `/SPI1_MOSI`, `/I2C1_SDA`, `/MAP_ADC`, `/NRST`, `/TEMP_ALERT`, `/MODE_BUTTON`, `Net-(U10-T_JCLK/T_SWCLK)`, `Net-(U11-TXCAN)`). Liệt kê chúng cùng số ratsnest hiện tại. Có 2 via có thể thành via treo; báo vị trí, đừng tự xóa.

### L7. Chưa kiểm tra, cần kiểm tra và báo cáo
- VCAP/decoupling: loop GND < 2.0 mm, via GND <= 1.0 mm từ pad cho U1 (VCAP_1, VCAP_2, VDD) và các tụ B.Cu.
- Via stitching quanh các điểm chuyển lớp tín hiệu.
- Stackup thật (độ dày dielectric) trước khi chốt `diff_pair_width`/`diff_pair_gap`; hiện chỉ là giá trị tạm 0.2/0.25.
- DRC thật bằng `kicad-cli` (chưa chạy sau khi xóa `In1.Cu`).

## Đầu ra bắt buộc
1. Bảng trước/sau theo L1..L7: số lỗi, số segment đã sửa, số mục để người xử lý tay.
2. DRC report mới (số lỗi, số cảnh báo, số unconnected).
3. Danh sách việc người dùng phải làm tay trong KiCad GUI.
4. Không có `// TODO`, không bỏ qua mục nào; mục không làm được phải ghi rõ lý do.
