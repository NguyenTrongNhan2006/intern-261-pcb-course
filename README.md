# STM32F407 DevKit · intern-261-pcb-course

**Nguyễn Trọng Nhân** · Thiết kế PCB bằng KiCad 10 · Rev. R6 OSH4L · **60 × 60 mm, 4 lớp**

Board thực hành dùng STM32F407VET6 để đọc áp suất và nhiệt độ, hiển thị trên OLED và trao đổi frame CAN. RTC cung cấp thời gian cho bản ghi trên SPI Flash. Một đầu SPI riêng cho phép Raspberry Pi làm node CAN thứ hai để thử truyền và nhận giữa hai node. Repository chứa thiết kế phần cứng và tài liệu review. Các hành vi đọc cảm biến, hiển thị và ghi log cần firmware.

| Mặt trước · OLED, nút nhấn, đầu nối | Mặt sau · MCU, RTC và pin CR2032 |
|:---:|:---:|
| ![Mặt trước của PCB STM32F407](Review/Preview_Top_3D.png) | ![Mặt sau của PCB STM32F407](Review/Preview_Bottom_3D.png) |

[Xem schematic A2](Review/Schematic_A2.pdf) · [Layout mặt trước](Review/Top_Layout.svg) · [Layout mặt sau](Review/Bottom_Layout.svg)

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

- Bốn lỗ bắt vít nằm ở bốn góc. Cổng USB-C nguồn và cổng USB của ST-LINK cùng hướng ra cạnh dưới để cắm cáp. Màn hình, nút và các LED trạng thái nằm ở mặt trước.
- U14 và BT1 nằm cùng mặt sau để tiếp cận pin RTC. MCU, các cảm biến I²C và SPI Flash cũng nằm ở mặt sau.
- F.Cu và B.Cu mang phần lớn đường tín hiệu. In1.Cu dành cho mặt phẳng GND. In2.Cu có vùng đồng +3.3V và một số đường tín hiệu.

## Mở và kiểm tra thiết kế

1. Clone repository hoặc giải nén toàn bộ project. Mở [STM32F407_DEVKIT.kicad_pro](STM32F407_DEVKIT.kicad_pro) bằng KiCad 10. Giữ thư mục `symbols/`, `footprints/` và hai file bảng thư viện cạnh file project.
2. Mở [schematic](STM32F407_DEVKIT.kicad_sch) hoặc [PCB](STM32F407_DEVKIT.kicad_pcb). Từ PCB Editor, nhấn **Alt+3** để xem mô hình lắp ráp.
3. Đối chiếu [ERC](Review/ERC.rpt) và [DRC kèm schematic–PCB parity](Review/DRC_Parity.rpt). Báo cáo đi kèm bản R6 được tạo bằng KiCad 10.0.5 ngày 25/11/2026, ghi nhận **0 lỗi/cảnh báo ERC, 0 vi phạm DRC, 0 unconnected items và 0 lỗi parity**. Các mục kiểm tra được bỏ qua có ghi ở cuối từng báo cáo.

[Gerber và drill](Fabrication_OSH4L/) · [Tải bộ Gerber dạng ZIP](Fabrication_OSH4L_Gerbers.zip) · [Ghi chú layout R6](Review/README.md)
