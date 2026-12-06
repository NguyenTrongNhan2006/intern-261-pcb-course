# STM32F407 DEVKIT

**Nguyễn Trọng Nhân** · PCB 50 × 50 mm, 4 lớp · KiCad 10.0.8

Board thực hành STM32F407VET6 đọc áp suất và nhiệt độ, hiển thị trên OLED, lưu log có timestamp RTC vào SPI Flash và trao đổi dữ liệu qua CAN giữa STM32 và Raspberry Pi.

> **Bản bàn giao A43 · còn 10 kết nối hở.** KiCad ghi nhận 0 vi phạm DRC, 0 cảnh báo, 0 sai khác schematic–PCB và ERC 0 với cấu hình kiểm tra của project. Layout còn cần hoàn thiện routing trước khi xuất file chế tạo. [Xem 10 kết nối hở](docs/README.md#các-kết-nối-hở).

| Mặt trước · OLED, ST-LINK, nút nhấn và LED | Mặt sau · RTC, pin CR2032 và linh kiện SMD |
|:---:|:---:|
| ![Ảnh 3D mặt trước PCB A43](docs/images/A43_Front.webp) | ![Ảnh 3D mặt sau PCB A43](docs/images/A43_Back.webp) |

Ảnh 3D dựng trực tiếp từ PCB A43 trong repository. Bản có chú thích nằm ở [Bố trí hai mặt](#bố-trí-hai-mặt).

## Mở project và tài liệu

- [Project KiCad](hardware/STM32F407_DEVKIT.kicad_pro) · [Schematic](hardware/STM32F407_DEVKIT.kicad_sch) · [PCB](hardware/STM32F407_DEVKIT.kicad_pcb)
- [Schematic A2 PDF](docs/pdf/Schematic_A2.pdf) · [BOM Excel](bom/STM32F407_DEVKIT_BOM.xlsx) · [BOM CSV](bom/STM32F407_DEVKIT.csv)
- [Báo cáo bàn giao và 10 kết nối hở](docs/README.md) · [DRC JSON](docs/reports/DRC_A43.json) · [ERC JSON](docs/reports/ERC.json)

Clone hoặc tải ZIP toàn bộ repository rồi mở project trong thư mục `hardware/` để KiCad tìm thấy thư viện footprint, symbol và model 3D.

## Sơ đồ khối

```mermaid
flowchart LR
  subgraph PWR["Nguồn"]
    J5["J5 USB-C 5 V"] --> P5["F1 + D1 → +5VP"]
    P5 --> LDO["U5 +3.3V · U6 +3V0 · U8 +3V8"]
  end

  STL["U10 ST-LINK V3MODS"] -->|SWD| U9["U9 TMUX1574<br/>EN qua Q1"]
  U9 -->|SWDIO · SWCLK · NRST| MCU
  J2["J2 SWD header"] -->|SWD| MCU

  MCU["U1 STM32F407VET6"]
  MCU -->|I2C1| SENS["U2 BMP280<br/>U3 TMP102"]
  MCU -->|I2C1| RTC["U14 DS3231"]
  BT1["BT1 CR2032"] --> RTC
  MCU -->|SPI1| FLASH["U13 W25Q32"]
  MCU -->|"SPI1 + CS · DC · RST"| BUF["U7 74LVC541A"] --> OLED["DS1 OLED 0,96″"]

  MCU -.->|"CAN1_TX / CAN1_RX<br/>(còn hở)"| T1["U4 SN65HVD230<br/>node 1 · bxCAN"]
  PI["J4 Raspberry Pi"] -->|"SPI · INT"| MCP["U11 MCP2515"]
  MCP -->|TXCAN / RXCAN| T2["U12 SN65HVD230<br/>node 2 · Pi"]
  T1 <-->|CAN_H / CAN_L| BUS(("J3 CAN bus"))
  T2 <-->|CAN_H / CAN_L| BUS
```

Đường nét đứt là kết nối logic còn hở ở A43. Hai node CAN dùng chung bus `CAN_H`/`CAN_L` tại J3:

- **Node 1:** bộ bxCAN trong STM32 đi qua U4.
- **Node 2:** Raspberry Pi điều khiển MCP2515 qua SPI, MCP2515 đi qua U12. Node này dùng nguồn `PI_3V3` lấy từ J4.

| Khối | Linh kiện và giao tiếp |
|---|---|
| MCU và cảm biến | STM32F407VET6 với thạch anh HSE Y1 8 MHz. BMP280, TMP102 và RTC DS3231 dùng chung I²C1. `TEMP_ALERT` của TMP102 về MCU |
| Hiển thị và lưu log | OLED SPI qua buffer SN74LVC541A, Flash W25Q32 trên SPI1, RTC DS3231 có pin CR2032. `SQW` của RTC điều khiển LED RTC |
| Nạp và debug | STLINK-V3MODS qua TMUX1574. Q1 bật U9 khi U10 có nguồn `5V_OUT`. J2 dùng để nối SWD ngoài |
| CAN hai node | bxCAN của STM32 và MCP2515 qua SPI từ Raspberry Pi. Mỗi node dùng một SN65HVD230. Y2 8 MHz là thạch anh của MCP2515 |
| Nguồn | USB-C 5 V qua F1/D1 thành `+5VP`. Từ đó U5 tạo `+3.3V` cho MCU, U6 tạo `+3V0` cho U7 và logic OLED, U8 tạo `+3V8` cho OLED. Raspberry Pi cấp `PI_3V3` riêng, dùng chung GND |

## Quyết định thiết kế PCB

### Kích thước và stackup

Board 50 × 50 mm có bốn lỗ NPTH Ø2,2 mm cho vít M2 ở bốn góc. LQFP-100, panel OLED và module ST-LINK chiếm phần lớn mặt trước. Vì vậy linh kiện được chia ra cả hai mặt, mặt trước dành cho giao diện người dùng.

| Lớp | Độ dày điện môi tới lớp kế | Vai trò |
|---|---|---|
| `F.Cu` | prepreg 0,1 mm | Tín hiệu, linh kiện mặt trước, đổ đồng GND |
| `In1.Cu` | core 1,24 mm | **Mặt phẳng GND liền khối:** một vùng fill, 0 track |
| `In2.Cu` | prepreg 0,1 mm | Phân phối nguồn: vùng `+3.3V` chính, vùng `+5VP` ưu tiên cao từ D1/U5 tới U6/U8 |
| `B.Cu` | — | Tín hiệu, linh kiện mặt sau, đổ đồng GND |

- **Vì sao GND đặt ở In1.Cu:** In1.Cu chỉ cách F.Cu 0,1 mm, nên mọi tín hiệu ở mặt trên (MCU, OLED, CAN) có return path ngay bên dưới, vòng dòng nhỏ. File `.kicad_dru` có rule cấm track trên `In1.Cu` để giữ plane liền khối.
- **Vì sao nguồn đặt ở In2.Cu:** `+3.3V` và `+5VP` được phân phối trên plane, không cần track nguồn dài ở lớp ngoài. Lớp In2.Cu vẫn mang một số đoạn tín hiệu, nên vùng `+3.3V` bị chia thành nhiều đảo. Cần giữ đường nối liên tục giữa U5 và các chân VDD.
- **Rule riêng của project (`hardware/STM32F407_DEVKIT.kicad_dru`):**
  - Track nguồn tối thiểu 0,4 mm, `+5V_IN` tối thiểu 0,5 mm.
  - Netclass `CAN_DIFF` cho `CAN_H`/`CAN_L`.
  - Vùng cấm track/via quanh Y1 và Y2 (courtyard + 0,5 mm), chỉ cho phép net của chính thạch anh và GND.

### Bố trí hai mặt

![Mặt trước PCB A43 có chú thích: OLED, ST-LINK, J4 Raspberry Pi, SW1–SW3, J3 CAN và USB-C](docs/images/A43_Front_annotated.png)

- **Cạnh dưới:** USB-C J5 nằm ở cạnh dưới, LDO U5 đặt gần nên đường `+5VP` → `+3.3V` ngắn. J4 1×7 cho Raspberry Pi nằm ở cạnh dưới bên trái, tách khỏi khu vực OLED.
- **Cạnh trái:** module ST-LINK chiếm nửa dưới bên trái, cổng USB debug hướng ra cạnh trái, tách khỏi cổng nguồn. Sáu LED trạng thái xếp dọc cạnh trái, cạnh OLED.
- **Cạnh phải:** ba nút SW1 RST, SW2 USER, SW3 MODE xếp dọc. J3 CAN nằm giữa cột nút và OLED. Jumper termination JP1/JP2 nằm cùng phía.

![Mặt sau PCB A43 có chú thích: MCP2515, J2 SWD, RTC DS3231 và pin CR2032](docs/images/A43_Back_annotated.png)

- **RTC:** DS3231 (U14) và đế CR2032 (BT1) đặt ở mặt sau, mặt trước giữ cho giao diện. Pin thay từ mặt sau.
- **MCP2515 và thạch anh:** U11 MCP2515 nằm ở mặt sau, phía trên. Hai thạch anh Y1 (HSE) và Y2 (MCP2515) cũng ở mặt sau.
- **Debug và analog:** J2 SWD và hai biến trở RV1/RV2 (MAP/IAT) ở mặt sau.

## CAN: phần đã đi dây và phần còn hở

**Cặp vi sai `CAN_H` và `CAN_L` đã đi dây qua `F.Cu` và `B.Cu`.** Kiểm tra connectivity xác nhận cả hai transceiver U4/U12 nối tới CAN bus tại J3. Hai kết nối còn hở `/CAN1_TX` (U1.82 → U4.1) và `/CAN1_RX` (U1.81 → U4.4) là tín hiệu logic giữa MCU và transceiver, không thuộc bus CAN.

![Đường đồng CAN_H và CAN_L trên hai lớp ngoài của PCB A43](docs/images/A43_CAN.png)

J3 dùng chân 1 cho `CAN_H`, chân 2 cho `CAN_L` và chân 3 cho GND. Hai nhánh termination dùng R4–JP1 và R22–JP2, mỗi nhánh 120 Ω.

## Tiến độ và phần cần hoàn thiện

| Mốc | Kết nối hở | Vi phạm / cảnh báo DRC | Sai khác schematic–PCB | ERC | Thay đổi |
|---|---:|:---:|---:|---:|---|
| [A41](https://github.com/NguyenTrongNhan2006/intern-261-pcb-course/blob/68d110a/Review/A41_drc_all.json) | 12 | 0 / 0 | 0 | 0 | Mốc so sánh |
| [A43](docs/reports/DRC_A43.json) | **10** | 0 / 0 | 0 | 0 | Nối `/SPI1_MOSI` và `/OLED_RST` |

Theo khối, 10 kết nối còn hở gồm:

| Khối | Net còn hở |
|---|---|
| CAN logic | `/CAN1_TX`, `/CAN1_RX` |
| I²C | `/I2C1_SCL`, `/I2C1_SDA` |
| SWD | `/SWDIO`, `Net-(U10-T_JCLK/T_SWCLK)` |
| Khác | `/OSC2` của MCP2515, `/IAT_ADC`, `/TEMP_ALERT`, `/Base` của Q1 |

Pad hai đầu và lớp của từng mục có trong [bảng chi tiết](docs/README.md#các-kết-nối-hở).

Việc còn lại trước khi gia công:

1. Đi nốt 10 kết nối hở bằng interactive router. Giữ In1.Cu không có track và giữ vùng cấm quanh Y1/Y2.
2. Refill zone, chạy lại DRC parity và ERC theo [lệnh tái lập](docs/README.md#tái-lập-kiểm-tra). Mục tiêu là 0 ở mọi hạng mục.
3. Chốt 14 dòng `CHECK_LCSC` trong BOM, sau đó xuất Gerber, drill và CPL.
