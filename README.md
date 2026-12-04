# STM32F407 DevKit · intern-261-pcb-course

**Nguyễn Trọng Nhân** · Thiết kế PCB bằng KiCad 10 · **50 × 50 mm, 4 lớp** · Bản review, layout đang rework

Board thực hành dùng STM32F407VET6 để đọc áp suất và nhiệt độ, hiển thị trên OLED, ghi log có gắn thời gian RTC vào SPI Flash và trao đổi frame CAN giữa hai node: bxCAN của STM32 và MCP2515 do Raspberry Pi điều khiển qua SPI. Repository chứa thiết kế phần cứng, BOM tối ưu cho JLCPCB PCBA và tài liệu review. Phần đọc cảm biến, hiển thị và ghi log cần firmware.

> **Trạng thái:** schematic R6 đã qua ERC (0 lỗi / 0 cảnh báo). Layout 4 lớp trên `main` là bản rework **chưa có báo cáo DRC mới** và **chưa đủ điều kiện đặt PCB** (xem [mục 2.5](#25-kiểm-tra-drc)).

| Mặt trước · OLED, nút nhấn, đầu nối | Mặt sau · RTC, pin CR2032 |
|:---:|:---:|
| ![Mặt trước](docs/images/3D_Front.png) | ![Mặt sau](docs/images/3D_Back.png) |

<sub>Ảnh 3D dựng từ layout R6 trước rework, dùng để minh hoạ bố cục.</sub>

[Schematic A2](docs/pdf/Schematic_A2.pdf) · [BOM JLCPCB (xlsx)](bom/STM32F407_DEVKIT_BOM.xlsx) · [BOM upload JLCPCB (csv)](bom/STM32F407_DEVKIT.csv) · [Ghi chú review](docs/README.md) · [Project KiCad](hardware/STM32F407_DEVKIT.kicad_pro)

---

## 1. Tổng quan hệ thống và kiến trúc phần cứng

```mermaid
flowchart LR
  USB[J5 USB-C<br/>power-only] --> F1[F1 PTC 0.5A<br/>D1 SS14] --> P5[+5VP]
  P5 --> U5[U5 AP2112K<br/>+3.3V] --> MCU
  P5 --> U8[U8 XC6206<br/>+3V8] --> OLED[DS1 OLED 0.96''<br/>SPI]
  P5 --> U6[U6 TLV75530<br/>+3V0] --> U7
  U6 --> OLED
  STL[U10 STLINK-V3MODS<br/>J2 SWD] -- SWD --> U9[U9 TMUX1574<br/>cách ly SWD, EN_U9] -- SWDIO/SWCLK/NRST --> MCU
  MCU[U1 STM32F407VET6<br/>LQFP-100] -- I2C1 --> SENS[U2 BMP280<br/>U3 TMP102<br/>U14 DS3231 + BT1]
  MCU -- SPI1 --> FLASH[U13 W25Q32]
  MCU -- SPI --> U7[U7 74LVC541 buffer] --> OLED
  MCU -- CAN1 TX/RX --> U4[U4 SN65HVD230] --> BUS((J3 CAN_H/CAN_L<br/>JP1/JP2 120 Ω))
  PI[J4 Raspberry Pi<br/>PI_3V3] -- SPI --> U11[U11 MCP2515] --> U12[U12 SN65HVD230] --> BUS
  MCU --- UI[SW1 RST · SW2 USER · SW3 MODE<br/>D2–D7 LED · RV1/RV2 ADC]
```

| Khối | Linh kiện | Vai trò |
|---|---|---|
| MCU | U1 STM32F407VET6 (LQFP-100), Y1/Y2 8 MHz HC49-SD + C19/C20 16 pF, C38/C39 22 pF | Cortex-M4F; bxCAN, SPI, I²C, ADC |
| Nguồn | J5 USB-C power-only, F1 PTC 0,5 A, D1 SS14 → `+5VP`; U5 AP2112K-3.3 → `+3.3V`; U6 TLV75530 → `+3V0` (cấp U7 và logic DS1); U8 XC6206P382 → `+3V8` (OLED) | `PI_3V3` (J4 chân 1) là net riêng của Raspberry Pi; GND chung |
| Nạp/debug | U10 STLINK-V3MODS (module hàn tay), U9 TMUX1574, J2 SWD 1×5 | Nạp, debug. U9 đóng/cắt SWDIO/SWCLK/NRST giữa U10 và MCU qua `/EN_U9` |
| CAN | U4 + U12 SN65HVD230, U11 MCP2515-I/SO, J3, JP1/JP2 + R4/R22 120 Ω | Node 1: bxCAN STM32. Node 2: Raspberry Pi qua MCP2515. Chọn termination bằng jumper |
| I²C | U2 BMP280, U3 TMP102, U14 DS3231SN + BT1 CR2032 (mặt sau), R2/R3 4,7 kΩ pull-up | Áp suất, nhiệt độ, RTC |
| SPI | U13 W25Q32JVSSIQ, DS1 ER-OLED0.96-1W qua buffer U7 SN74LVC541A (MOSI/SCK/CS/DC/RST) | Lưu log, hiển thị |
| Giao diện | SW1–SW3 (RST/USER/MODE), D2–D7 LED 0603, RV1/RV2 3296W | Nút, chỉ thị trạng thái ([LED_status.csv](docs/reports/LED_status.csv)), tín hiệu analog thử ADC |

### Kết nối Raspberry Pi qua J4

| Chân J4 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Tín hiệu | PI_3V3 | GND | MOSI | MISO | SCLK | CE0 | GPIO25 / INT |
| Chân vật lý Raspberry Pi | 1 | 6 | 19 | 21 | 23 | 24 | 22 |

---

## 2. Kiến trúc PCB 4 lớp

Số liệu dưới đây trích bằng script từ `STM32F407_DEVKIT.kicad_pcb` trên `main` (KiCad 10.0, format `20260206`).

### 2.1 Cơ khí và stackup

| Thông số | Giá trị |
|---|---|
| Kích thước | 50 × 50 mm (Edge.Cuts 123,5;80 → 173,5;130), gốc aux/grid ở góc trên-trái |
| Lỗ bắt vít | 4 × NPTH Ø2,2 mm (M2), tâm cách mép 2,6 mm |
| Stackup | F.Cu · prepreg 0,1 · **In1.Cu** · core 1,24 · **In2.Cu** · prepreg 0,1 · B.Cu — tổng ≈ 1,6 mm, đồng 35 µm |
| Footprint | 117 = 113 linh kiện BOM + 4 lỗ. F.Cu: 49 SMD + 7 THT. B.Cu: 54 SMD + 3 THT |
| Net có pad | 183 |

### 2.2 Phân bổ lớp đồng

| Lớp | Zone (tên trong file) | Net | Diện tích fill (mm², ≈ trên 2500) | Track segment | Chiều dài track (mm) |
|---|---|---|---:|---:|---:|
| F.Cu | Main 3V3 outer fill | +3.3V | 1184 | 676 | 1012 |
| In1.Cu | GND reference | GND | 1893 | 141 | 536 |
| In2.Cu | Main supply | +3.3V | 1585 | 209 | 760 |
| B.Cu | Rear return | GND | 1358 | 643 | 978 |

Diện tích fill là tổng polygon đã fill (chưa trừ lỗ bên trong), chỉ dùng để so sánh tương đối.

**Nhận xét kỹ thuật:**

- **In1.Cu chưa phải mặt GND liền khối.** Lớp này mang 141 segment tín hiệu, gồm `/HSE_IN`, `/HSE_OUT`, `/CAN_H`, `/CAN_L`, `/SPI1_MOSI`, `/NRST`, `/SWDIO`, `/OLED_*`. Mỗi đường cắt qua plane tạo khe làm dòng hồi của tín hiệu ở F.Cu phải đi vòng. Ưu tiên chuyển các đường này lên F.Cu/B.Cu, đặc biệt là cặp HSE và cặp CAN.
- **In2.Cu (+3.3V)** cũng mang 209 segment, có cả `+5VP`, `+3V0`, `+3V8`. Plane nguồn bị chia nhỏ thì dễ chấp nhận hơn plane GND, nhưng cần giữ đường nối liên tục từ U5 đến các pin VDD của U1.
- F.Cu được fill +3.3V và B.Cu được fill GND. Đường tín hiệu ở F.Cu vì vậy tham chiếu In1.Cu (prepreg 0,1 mm, coupling tốt). Đường ở B.Cu tham chiếu In2.Cu +3.3V.

### 2.3 Decoupling

- Có 6 tụ decoupling (C3, C4, C12, C35, C41 100 nF; C5 10 nF) cùng mặt F.Cu với U1, cách tâm U1 9,7–10,8 mm. Hàng pin LQFP-100 cách tâm ≈ 8 mm, nên các tụ này nằm ngay ngoài hàng pin.
- Tụ VCAP C1/C2 (2,2 µF) và tụ tải thạch anh C19/C20 cần soát lại vị trí khi chạy DRC mới. C19 nằm ở B.Cu, cách tâm U1 6,2 mm.

### 2.4 Đi dây và quy tắc

| Mục | Giá trị |
|---|---|
| Rule tối thiểu | clearance 0,2 · track 0,15 · via 0,6/0,3 · copper–edge 0,3 · hole–hole 0,25 mm |
| Bề rộng track | 0,157 mm chiếm 1506/1669 segment. Đường nguồn 0,35–0,42 mm chỉ có 12 segment |
| Via | 135 via xuyên 0,6/0,3 mm. Nhiều nhất trên +3.3V (10), /PI_MISO (7), GND (6) |
| Netclass | `Default` và `POWER` cùng 0,2/0,2 mm. **`POWER` chưa gán net nào**, nên đường nguồn đang theo rule Default |
| Zone | Thermal gap 0,5 mm, clearance 0,22 mm, cả 4 zone đều cấp `connect_pads yes` |

### 2.5 Kiểm tra DRC

| Báo cáo | Áp dụng cho | Kết quả |
|---|---|---|
| [ERC.rpt](docs/reports/ERC.rpt) | Schematic hiện tại (không đổi từ R6) | 0 lỗi / 0 cảnh báo, có 4 loại kiểm tra bị Ignore |
| [archive_r6/DRC_Parity.rpt](docs/archive_r6/DRC_Parity.rpt) | Layout R6 gốc | 0 vi phạm, 4 unconnected |
| [archive_r6/DRC_v1.json](docs/archive_r6/DRC_v1.json) | Rework v1 (`e7dd0ef`) | 29 vi phạm, 86 unconnected |
| **Layout hiện tại** | `main` @ `34fe291` | **Chưa chạy DRC** |

`.kicad_pro` đặt 5 loại DRC ở mức Ignore: `missing_courtyard`, `track_not_centered_on_via`, `footprint_filters_mismatch`, `footprint_type_mismatch`, `tuning_profile_track_geometries`. Vì vậy "0 vi phạm" không đồng nghĩa với kiểm tra đầy đủ.

---

## 3. Tối ưu chi phí BOM JLCPCB

File: [STM32F407_DEVKIT_BOM.xlsx](bom/STM32F407_DEVKIT_BOM.xlsx) gồm 3 sheet (`Summary_Cost`, `JLCPCB_BOM_Full`, `Assembly_Check`), công thức động. File [STM32F407_DEVKIT.csv](bom/STM32F407_DEVKIT.csv) là bản upload JLCPCB (4 cột `Comment, Designator, Footprint, LCSC Part #`, chỉ gồm dòng SMT).

| Nhóm | Số mã | Linh kiện/bo | Tỷ lệ mã | Chi phí lô 5 bo (ước tính) |
|---|---:|---:|---:|---:|
| JLCPCB Basic | 21 | 82 | 45,7 % | $1.24 |
| JLCPCB Extended | 17 | 19 | 37,0 % | $65.12 + $51 phí feeder (17 × $3) |
| Hand-Solder / THT | 8 | 12 | 17,4 % | $75.15 (mua riêng, chủ yếu U10 STLINK-V3MODS) |
| DNP | 0 | 0 | — | — |
| **Tổng** | **46** | **113** | | **≈ $192.50 (≈ $38.50/bo)** |

**Các tối ưu đã áp dụng:**

- **Gộp feeder:** từ 64 dòng BOM xuống 46 dòng. Gộp các giá trị ghi khác nhau nhưng cùng linh kiện: `10K`/`10k` (13 điện trở), `100K`/`100k`, `5,1 k` → 5.1k, `120R` R4+R22, tụ 100 nF 0805 (C32 + C35–C42). LED cùng màu dùng chung một mã Basic, U4/U12 gộp chung một dòng.
- **Basic Parts:** toàn bộ điện trở 0603, MLCC, LED 0603 và SS14 dùng mã Basic nên không mất phí feeder $3.
- **Hand-Solder:** 8 dòng (header J2/J3/J4/JP1/JP2, SW1–3, RV1/RV2, module U10, panel OLED DS1) đã được loại khỏi file CSV nên không phát sinh phí lắp ráp trên JLCPCB.

**Rủi ro chi phí lớn hơn phí feeder:** board có 54 SMD ở B.Cu, gồm U2, U3, U6–U9, U11, U14, Y1/Y2, BT1. Như vậy bắt buộc dùng PCBA Standard lắp hai mặt. Muốn giảm mạnh chi phí lắp ráp thì phải dồn SMD về một mặt, việc này cần sửa layout.

**Còn phải chốt trước khi đặt (14 dòng `CHECK_LCSC`):** U1, U6, U7, U8, U11, U14, Q1, F1, J5, Y1/Y2, BT1, R12 390k, R4/R22 120 Ω 1206, C19/C20 16 pF. Có 7 dòng mang mã ứng viên cần xác minh: C49217, C83291, C99269, C12084, C51118, C2673443, C179173. Tụ 4,7 µF/2,2 µF Basic là loại 25 V X5R trong khi schematic ghi 50 V X7R, cần duyệt thay thế.

> Đơn giá và mã LCSC chưa được kiểm tồn kho realtime vì mạng phiên làm việc chặn `lcsc.com`/`jlcpcb.com`. Số tiền chỉ là ước tính, chưa gồm phí làm PCB, setup/stencil, lắp mặt thứ hai, hàn tay và vận chuyển.

---

## 4. Quy trình xuất file chế tạo (KiCad 10 → JLCPCB)

1. **Trước khi xuất:** nhấn `B` để refill toàn bộ zone. Chạy DRC với *Test for parity between PCB and schematic*. Cần đạt 0 error và 0 unconnected.
2. **Gerber:** *File → Fabrication Outputs → Gerbers*. Chọn các lớp F.Cu, In1.Cu, In2.Cu, B.Cu, F/B.Paste, F/B.Silkscreen, F/B.Mask, Edge.Cuts. Bật *Use Protel filename extensions*, tắt *Subtract soldermask from silkscreen* nếu JLCPCB khuyến nghị.
3. **Drill:** cùng hộp thoại → *Generate Drill Files*. Định dạng Excellon, đơn vị mm, *PTH and NPTH in single file* tắt (4 lỗ M2 là NPTH). Nén Gerber và drill vào một file `.zip`.
4. **BOM:** dùng trực tiếp [STM32F407_DEVKIT.csv](bom/STM32F407_DEVKIT.csv). Hoàn tất các mã `CHECK_LCSC` trước khi upload.
5. **CPL (Pick & Place):** *File → Fabrication Outputs → Component Placement (.pos)*. Chọn CSV, mm, *Separate files for front and back* hoặc một file, bật *Use drill/place file origin* (origin hiện ở góc trên-trái nên Y sẽ âm). Đổi header thành `Designator, Mid X, Mid Y, Layer, Rotation` như JLCPCB yêu cầu. Bỏ các dòng hàn tay.
6. **Đặt hàng:** PCB 4 lớp, 1,6 mm, 50 × 50 mm → bật PCBA, chọn **Standard, cả hai mặt**. Upload BOM và CPL, rồi đối chiếu hướng pin 1 và cực tính trong preview theo sheet `Assembly_Check` (27 linh kiện phân cực, có toạ độ tâm và rotation).

---

## Cấu trúc repository

```
├── README.md          Báo cáo kỹ thuật (file này)
├── CLAUDE.md          Quy tắc cho trợ lý AI khi review repo — tạm giữ, xoá khi không cần
├── hardware/          Project KiCad 10: .kicad_pro / .kicad_sch / .kicad_pcb,
│                      fp-lib-table, sym-lib-table, symbols/, footprints/, models/
├── bom/               STM32F407_DEVKIT_BOM.xlsx (3 sheet) · STM32F407_DEVKIT.csv (upload JLCPCB)
└── docs/
    ├── README.md      Ghi chú review, trạng thái từng tài liệu
    ├── images/        Ảnh 3D mặt trước/sau, silkscreen mặt sau
    ├── pdf/           Schematic A2, bản vẽ lắp ráp R6
    ├── reports/       ERC (.rpt/.json), bảng LED_status.csv
    ├── gerber_silk/   Gerber mask/silk/edge đối chiếu (layout R6)
    └── archive_r6/    Báo cáo DRC cũ, không còn khớp layout hiện tại
```

Mở thiết kế: giữ nguyên toàn bộ thư mục `hardware/` rồi mở `hardware/STM32F407_DEVKIT.kicad_pro` bằng KiCad 10.0.8. Thư viện và mô hình 3D dùng đường dẫn `${KIPRJMOD}` nên vẫn hoạt động sau khi dời thư mục.
