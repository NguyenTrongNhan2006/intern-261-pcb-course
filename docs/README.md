# Báo cáo bàn giao PCB STM32F407 DEVKIT A43

**Nguyễn Trọng Nhân** · KiCad 10.0.8

Cặp vi sai `CAN_H` và `CAN_L` đã route trên hai lớp ngoài và đều thông mạch giữa U4, U12 và J3. A43 đã nối thêm `/SPI1_MOSI` và `/OLED_RST` so với A41. Layout còn **10 kết nối hở**.

## Kết quả kiểm tra

| Mục | Kết quả |
|---|---:|
| Vi phạm DRC | 0 |
| Cảnh báo DRC | 0 |
| Kết nối hở | **10** |
| Sai khác schematic–PCB | 0 |
| Vi phạm ERC | 0 |

Đã refill zone và chạy DRC parity trên PCB trong `hardware/`. `In1.Cu` có một vùng GND và 0 track. PCB có outline 50 × 50 mm và bốn lỗ bắt vít. DRC và ERC dùng cấu hình của project. Danh sách phép kiểm tra ở mức Ignore có trong trường `ignored_checks` của mỗi JSON.

- [DRC A43](reports/DRC_A43.json) · [ERC JSON](reports/ERC.json) · [ERC dạng text](reports/ERC.rpt)
- [Schematic A2](pdf/Schematic_A2.pdf) · [Bảng LED](reports/LED_status.csv) · [BOM Excel](../bom/STM32F407_DEVKIT_BOM.xlsx)
- [Mặt trước](images/A43_Front.webp) · [Mặt sau](images/A43_Back.webp) · [Chi tiết CAN](images/A43_CAN.png)
- [Mặt trước có chú thích](images/A43_Front_annotated.png) · [Mặt sau có chú thích](images/A43_Back_annotated.png) · [Tổng quan, sơ đồ khối và tiến độ](../README.md)

## Các kết nối hở

| Khối | Net | Đầu nối cần hoàn thiện |
|---|---|---|
| Analog | `/IAT_ADC` | U1.15 tới nhánh R7.2/C22.1 |
| Clock MCP2515 | `/OSC2` | U11.7 tới C39.1/Y2.2 |
| CAN logic | `/CAN1_TX` | U1.82 tới U4.1 |
| CAN logic | `/CAN1_RX` | U1.81 tới U4.4 |
| Điều khiển transistor | `/Base` | Q1.2 tới nhánh R17.1/R18.1 |
| I²C | `/I2C1_SCL` | U1.95 tới nhánh SCL đã route |
| I²C | `/I2C1_SDA` | U1.96 tới nhánh SDA đã route |
| Cảnh báo nhiệt độ | `/TEMP_ALERT` | U1.18 tới nhánh TMP102 đã route |
| SWD | `/SWDIO` | Nhánh U1/U9 tới J2.2 |
| SWD | `Net-(U10-T_JCLK/T_SWCLK)` | U9.5 tới U10.13 |

Tên net, tọa độ và UUID từng mục có trong `unconnected_items` của báo cáo DRC.

## Tái lập kiểm tra

Chạy các lệnh sau từ thư mục `hardware/` của repository.

~~~sh
kicad-cli pcb drc --refill-zones --all-track-errors --severity-all --schematic-parity --format json -o drc.json STM32F407_DEVKIT.kicad_pcb
kicad-cli sch erc --severity-all --format json -o erc.json STM32F407_DEVKIT.kicad_sch
~~~

Bản bàn giao này phục vụ nộp và tiếp tục thiết kế. Hoàn tất 10 kết nối hở rồi chạy lại kiểm tra trước khi xuất bộ file chế tạo.
