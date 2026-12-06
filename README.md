# STM32F407 DEVKIT

**Nguyễn Trọng Nhân** · PCB 50 × 50 mm, 4 lớp · KiCad 10.0.8

Board thực hành STM32F407VET6 đọc áp suất và nhiệt độ, hiển thị trên OLED, lưu log có timestamp RTC vào SPI Flash và trao đổi dữ liệu qua CAN giữa STM32 và Raspberry Pi.

> **Bản bàn giao A43 · còn 10 kết nối hở.** KiCad ghi nhận 0 vi phạm DRC, 0 cảnh báo, 0 sai khác schematic–PCB và ERC 0 với cấu hình kiểm tra của project. Layout còn cần hoàn thiện routing trước khi xuất file chế tạo.

| Mặt trước · OLED, ST-LINK, nút nhấn và LED | Mặt sau · RTC, pin CR2032 và linh kiện SMD |
|:---:|:---:|
| ![Ảnh 3D mặt trước PCB A43](docs/images/A43_Front.webp) | ![Ảnh 3D mặt sau PCB A43](docs/images/A43_Back.webp) |

Ảnh 3D dựng trực tiếp từ PCB A43 trong repository.

## Mở project và tài liệu

- [Project KiCad](hardware/STM32F407_DEVKIT.kicad_pro) · [Schematic](hardware/STM32F407_DEVKIT.kicad_sch) · [PCB](hardware/STM32F407_DEVKIT.kicad_pcb)
- [Schematic A2 PDF](docs/pdf/Schematic_A2.pdf) · [BOM Excel](bom/STM32F407_DEVKIT_BOM.xlsx) · [BOM CSV](bom/STM32F407_DEVKIT.csv)
- [Báo cáo bàn giao và 10 kết nối hở](docs/README.md) · [DRC JSON](docs/reports/DRC_A43.json) · [ERC JSON](docs/reports/ERC.json)

Clone hoặc tải ZIP toàn bộ repository rồi mở project trong thư mục `hardware/` để KiCad tìm thấy thư viện footprint, symbol và model 3D.

## Các khối phần cứng

| Khối | Linh kiện và giao tiếp |
|---|---|
| MCU và cảm biến | STM32F407VET6, BMP280 và TMP102 qua I²C |
| Hiển thị và lưu log | OLED SPI qua buffer SN74LVC541A, Flash W25Q32 và RTC DS3231 có pin CR2032 |
| Nạp và debug | STLINK-V3MODS, TMUX1574 và đầu nối SWD J2 |
| CAN hai node | bxCAN của STM32 và MCP2515 qua SPI từ Raspberry Pi, mỗi node dùng một SN65HVD230 |
| Nguồn | USB-C 5 V, rail `+5VP` sau bảo vệ và các rail `+3.3V`, `+3V0`, `+3V8`. Raspberry Pi cấp `PI_3V3` riêng, dùng chung GND |

## PCB và CAN

| Lớp | Phân bổ |
|---|---|
| `F.Cu` | Tín hiệu, linh kiện mặt trước và đồng GND |
| `In1.Cu` | Mặt phẳng tham chiếu GND, 0 đường track |
| `In2.Cu` | Phân phối nguồn `+3.3V`, `+5VP` và một số đường kết nối |
| `B.Cu` | Tín hiệu, linh kiện mặt sau và đồng GND |

**Cặp vi sai `CAN_H` và `CAN_L` đã đi dây qua `F.Cu` và `B.Cu`.** Kiểm tra connectivity xác nhận cả hai transceiver U4/U12 nối tới CAN bus tại J3. Hai kết nối còn hở `/CAN1_TX` và `/CAN1_RX` là tín hiệu logic giữa U1 và U4.

![Đường đồng CAN_H và CAN_L trên hai lớp ngoài của PCB A43](docs/images/A43_CAN.png)

J3 dùng chân 1 cho `CAN_H`, chân 2 cho `CAN_L` và chân 3 cho GND. Hai nhánh termination dùng R4–JP1 và R22–JP2, mỗi nhánh 120 Ω.
