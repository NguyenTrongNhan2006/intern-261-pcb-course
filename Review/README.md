# STM32F407 DEVKIT R6 — Chuẩn OSH Park 4-Layer (60.0 × 60.0 mm)

## 1. Tổng quan Cải tiến so với Bản R5
- **Kích thước chuẩn vuông `60.0 × 60.0 mm`**: Bố trí 4 lỗ bắt ốc cơ khí M2 (`H1, H2, H3, H4`) đối xứng tuyệt đối tại **4 góc board** (`lưới tâm 53.6 × 53.6 mm`, cách mép `3.2 mm`).
- **Cùng hướng cổng kết nối Nguồn & Nạp**: Cả cổng nguồn `USB-C (J5)` và cổng `Micro-USB` của module nạp `STLINK-V3MODS (U10)` đều quay thẳng ra **cạnh dưới** (`Bottom Edge`).
- **Khôi phục vùng đặt phẳng OLED `0.96"` (`DS1`)**: Vùng mặt kính màn hình `ER-OLED0.96-1W` (`26.70 × 19.26 mm` + cáp FPC dẫn tới `DS1`) được chừa trống hoàn toàn ở góc trên-trái mặt trước `F.Cu` và có khung định vị in trực tiếp trên `F.Silkscreen`.
- **Khôi phục & Gom gọn Khối `RTC` (`B.Cu`)**: Đế pin `CR2032 (BT1)` và IC `DS3231SN (U14)` cùng tụ lọc `C42`, trở kéo `R33` được gom sát thành một khối `[RTC]` duy nhất có khung bao và nhãn phân biệt rõ ràng.
- **Phân lớp hợp lý `F.Cu` / `B.Cu` & Hiển thị đầy đủ `RefDes`**:
  - **`F.Cu` (Giao tiếp & Nguồn)**: `OLED (DS1)`, `ADC Simulation (RV1/R7/C22 IAT, RV2/R8/C23 MAP)`, toàn bộ khối `USB-C Power & 3 LDOs (J5, R26, R27, F1, D1, U5 +3.3V, U6 +3V0, U8 +3V8, C7, C8, C24, C25, C33, C34)`, `STLINK-V3MODS (U10)`, cụm `6 LED trạng thái + trở hạn dòng (D2–D7, R5, R28–R32)`, `3 nút nhấn (SW1 RST, SW2 USER, SW3 MODE + R6, R9)`, và các Header `J4 (PI SPI)`, `J3 (CAN)`, `JP1/JP2 (CAN TERM)`, `J2 (SWD)`.
  - **`B.Cu` (Xử lý & Ngoại vi số)**: Khối `STM32F407 CORE (U1, Y1, C19, C20, VCAP C1/C2, Decoupling)`, khối `RTC (BT1, U14, C42, R33)`, khối `OLED Driver (U7, C26–C32, R10–R15)`, khối `SPI Flash (U13, C41, R23–R25)`, khối `PI CAN Controller & Transceivers (U11, Y2, C37–C39, R19, R20, U12, U4, R4, R22, C40, C6)`, khối `ST-Link Mux (U9, Q1, R16–R18, C35)`, và khối `I2C Sensors (U2 BMP280, U3 TMP102, R2, R3, R21, C4, C5, C21)`.
  - Toàn bộ `117` linh kiện đều hiển thị nhãn `RefDes` trực tiếp trên `F.Silkscreen` / `B.Silkscreen` kèm khung phân vùng cho từng khối.

## 2. Cấu trúc 4 Lớp & Thông số OSH Park 4-Layer (`ENIG`)
- **`L1 (F.Cu)`**: Tín hiệu mặt trên & khối nguồn LDO (`Track Width: 0.20–0.50 mm`).
- **`L2 (In1.Cu)`**: Mặt phẳng `Solid GND Plane` liền khối toàn board (`Clearance: 0.20 mm`, `0` đoạn dây cắt mặt phẳng).
- **`L3 (In2.Cu)`**: Mặt phẳng `+3.3V Plane` toàn board (`Clearance: 0.20 mm`).
- **`L4 (B.Cu)`**: Tín hiệu mặt dưới & xung nhịp thạch anh `Y1/Y2` đi trực tiếp `0 Via`.
- **Thống kê định tuyến**:
  - Tổng đoạn mạch (`Segments`): `1542` (`F.Cu`: `540`, `B.Cu`: `974`, `In2.Cu`: `28`).
  - Tổng số `Via` (`0.60 mm / drill 0.30 mm`): **`226 Vias`** (giảm mạnh so với `345 Vias` của bản R5).

## 3. Kết quả Kiểm chứng Tự động trên KiCad 10 (`10.0.5`)
- **Schematic ERC (`ERC.rpt`)**: `0` lỗi / cảnh báo.
- **PCB DRC & Schematic Parity (`DRC_Parity.rpt`)**:
  - DRC Violations: **`0`**
  - Unconnected Items: **`0`**
  - Schematic-to-PCB Parity Errors: **`0`**
