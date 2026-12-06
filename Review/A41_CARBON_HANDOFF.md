# Bàn giao A41 cho Antigravity Carbon High

Tiếp tục layout STM32F407 DEVKIT trên nhánh `review` của `NguyenTrongNhan2006/intern-261-pcb-course`. Mở project trong `Review/Crystal_Review/STM32F407_A41_review.zip` sau khi giải nén vào thư mục làm việc riêng. PCB ở thư mục gốc repository thuộc phiên bản khác. SHA-256 của PCB A41 là `01e979b10787e8279fdf95256829da05e9287083f038999b5f5846643d997ee2`.

## Mốc đã đo

KiCad CLI 10.0.8 trên ZIP A41 vừa giải nén cho kết quả 12 kết nối hở, 0 vi phạm hình học, 0 cảnh báo, 0 sai khác schematic–PCB và ERC 0. Từ A35 tới A41 đã nối /MOSI_O, /RST_O, /DC_O, /OLED_DC, /SPI1_SCK và /OLED_CS. Báo cáo native nằm trong `Review/A41_drc_all.json`, `Review/A41_erc_all.json` và `Review/A41_connectivity.json`.

Mười hai net còn hở là /SPI1_MOSI, /OLED_RST, /CAN1_TX, /CAN1_RX, /I2C1_SDA, /I2C1_SCL, /IAT_ADC, /TEMP_ALERT, /SWDIO, Net-(U10-T_JCLK/T_SWCLK), /Base và /OSC2. Xem UUID, layer và tọa độ hai phía trong trường `unconnected_items`. Tên /CAN1_TX và /CAN1_RX chỉ tín hiệu logic giữa MCU và transceiver. Cặp bus /CAN_H và /CAN_L đã route.

## Thực hiện

1. Chạy baseline khi đứng trong thư mục project vừa giải nén. Đọc báo cáo JSON và đối chiếu số trên trước khi sửa.

   ```sh
   kicad-cli pcb drc --refill-zones --all-track-errors --severity-all --schematic-parity --format json -o baseline-drc.json STM32F407_DEVKIT.kicad_pcb
   kicad-cli sch erc --severity-all --format json -o baseline-erc.json STM32F407_DEVKIT.kicad_sch
   ```

2. Đi dây thủ công theo từng net. Có thể dùng pcbnew để đọc hình học và thêm các đoạn đã thiết kế. Ưu tiên /SPI1_MOSI tới R14.1, sau đó /OLED_RST tới R11.2. Vùng gần (155.00, 87.30) mm ở nhánh MOSI B.Cu là vị trí khảo sát cho một via. Đây mới là kết quả sàng lọc hình học ở A41, cần kiểm tra DRC, lớp đồng và solder mask. Kiểm tra lại cả hai đầu trước khi sửa.
3. Giữ PCB 50 × 50 mm, bốn lỗ ở góc, U4, đầu nối, keepout Y1/Y2 và các track /CAN_H, /CAN_L hiện có. Giữ In1.Cu làm GND plane liên tục và In2.Cu cấp nguồn. Nhân đã duyệt dời cục bộ U7 và linh kiện thụ động lân cận nếu cần. Giữ schematic, footprint, model và design rules. Không autoroute, sửa netlist, thêm DRC exclusion hay đổi mức severity để làm mất lỗi.
4. Sau mỗi nhóm, refill và lưu PCB. Chạy lại DRC với bộ tùy chọn ở trên, kiểm tra cả ba trường violations, unconnected_items, schematic_parity và so sánh các nhóm pad trước/sau. Kiểm tra kỹ /+5VP và +3.3V vì một track trên In2.Cu có thể chia đôi vùng cấp nguồn. Ghi checkpoint local theo nhóm và cập nhật Review/PCB_PROGRESS.md với số trước/sau.
5. Nghiệm thu bằng cách mở lại project đã đóng gói, refill rồi chạy DRC và ERC. Mục tiêu là 0 kết nối hở, 0 vi phạm, 0 cảnh báo, parity 0 và ERC 0. Bàn giao ZIP project, báo cáo JSON và commit tương ứng. Nếu bị chặn, ghi rõ net, pad, layer và vật cản đã đo.
