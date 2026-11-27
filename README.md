# STM32F407 DevKit · intern-261-pcb-course

**Nguyễn Trọng Nhân** · Thiết kế PCB bằng KiCad 10 · Rev. R6 · **50 × 50 mm, 4 lớp** · Bản review

Board thực hành dùng STM32F407VET6 để đọc áp suất và nhiệt độ, hiển thị trên OLED và trao đổi frame CAN. RTC cung cấp thời gian cho bản ghi trên SPI Flash. Một đầu SPI riêng cho phép Raspberry Pi làm node CAN thứ hai để thử truyền và nhận giữa hai node. Repository chứa thiết kế phần cứng và tài liệu review. Các hành vi đọc cảm biến, hiển thị và ghi log cần firmware.

| Mặt trước · OLED, nút nhấn, đầu nối | Mặt sau · RTC, pin CR2032 và silkscreen |
|:---:|:---:|
| ![Mặt trước của PCB STM32F407](Review/3D_Front.png) | ![Mặt sau của PCB STM32F407](Review/3D_Back.png) |

[Xem schematic A2](Review/Schematic_A2.pdf) · [Bản vẽ lắp ráp](Review/Assembly_R6.pdf) · [Silkscreen mặt sau](Review/Gerber_Back.png)

## Chức năng và ngoại vi

| Khối | Linh kiện trên board | Vai trò |
|---|---|---|
| Xử lý và debug | U1 STM32F407VET6, U10 STLINK-V3MODS, J2 SWD | Nạp và debug qua ST-LINK tích hợp. J5 là cổng USB-C cấp nguồn chính. |
| Cảm biến | U2 BMP280, U3 TMP102 | Đọc áp suất và nhiệt độ qua I²C. Hai biến trở RV1/RV2 tạo tín hiệu analog để thử kênh IAT/MAP. |
| Thời gian và lưu trữ | U14 DS3231SN, BT1 CR2032, U13 W25Q32JVSS | RTC giữ giờ khi ngắt nguồn chính. MCU có thể gắn thời gian RTC vào bản ghi trên SPI Flash. |
| Hiển thị | DS1 ER-OLED0.96-1W, U8 XC6206P382MR-G | OLED 0,96 inch dùng giao tiếp SPI. U8 tạo rail 3,8 V cho khối hiển thị. |
| CAN | U4 và U12 SN65HVD230, U11 MCP2515, J3 | STM32 dùng CAN tích hợp. Raspberry Pi truy cập MCP2515 qua J4. JP1 và JP2 cho phép chọn termination 120 Ω theo vị trí hai đầu bus. |
| Điều khiển và chỉ báo | SW1–SW3, D2–D7, LED COM trên U10 | Ba nút RST, USER, MODE. PWR báo nguồn chính, DBG do ST-LINK điều khiển, RTC cần cấu hình SQW 1 Hz. RUN, CAN, LOG và SENS do firmware điều khiển. |

[Bảng LED, điện trở, GPIO và điều kiện sáng](Review/LED_status.csv) · [BOM mua linh kiện](STM32F407_DEVKIT_BOM.xlsx)

### Nối Raspberry Pi qua J4

Chân 1 của J4 nhận nguồn logic từ Pi. Net này tách khỏi nguồn 3,3 V chính của board. Hai hệ thống dùng GND chung.

| Chân J4 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Tín hiệu | PI_3V3 | GND | MOSI | MISO | SCLK | CE0 | GPIO25 / INT |
| Chân vật lý Raspberry Pi | 1 | 6 | 19 | 21 | 23 | 24 | 22 |

## Bố trí và phân lớp

- Bốn lỗ bắt vít nằm ở bốn góc. Cổng USB-C nguồn hướng ra cạnh dưới. Cổng USB của ST-LINK hướng ra cạnh trái. Màn hình, nút và các LED trạng thái nằm ở mặt trước.
- U14 và BT1 nằm cùng mặt sau để tiếp cận pin RTC. MCU nằm ở mặt trước. Logo ML IoT và chữ ký nằm trên silkscreen mặt sau.
- Bốn lỗ NPTH Ø2,20 mm dùng cho vít M2, với khoảng cách tâm 44,80 mm theo cả hai trục.

## Mở và kiểm tra thiết kế

1. Clone repository hoặc giải nén toàn bộ project. Mở [STM32F407_DEVKIT.kicad_pro](STM32F407_DEVKIT.kicad_pro) bằng KiCad 10.0.8. Giữ thư mục `symbols/`, `footprints/`, `models/` và hai file bảng thư viện cạnh file project.
2. Mở [schematic](STM32F407_DEVKIT.kicad_sch) hoặc [PCB](STM32F407_DEVKIT.kicad_pcb). Từ PCB Editor, nhấn **Alt+3** để xem mô hình lắp ráp.
3. Xem [ERC](Review/ERC.rpt) và [DRC kèm schematic–PCB parity](Review/DRC_Parity.rpt). Báo cáo của bản này ghi nhận **0 lỗi/cảnh báo ERC, 0 vi phạm hình học DRC và 0 lỗi parity**. KiCad báo riêng **4 kết nối còn hở** trên các net `/EN_U9`, `/OLED_DC` và `/DC_O`. Bản này dùng để review layout và routing. Xem [danh sách kết nối còn hở](Review/Open_connections.csv).

[Gerber đối chiếu silkscreen](Review/Gerber_Silk/) · [Ghi chú kỹ thuật R6](Review/README.md)
