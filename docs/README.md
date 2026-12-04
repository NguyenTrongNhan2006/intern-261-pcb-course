# Docs — STM32F407 DEVKIT · 50 × 50 mm · 4 lớp

Mở `../hardware/STM32F407_DEVKIT.kicad_pro` bằng KiCad 10.0.8 sau khi giải nén toàn bộ thư mục. Mô hình 3D dùng đường dẫn tương đối `${KIPRJMOD}/models`.

## Trạng thái từng tài liệu

| File | Nguồn | Còn khớp layout `main`? |
|---|---|---|
| `pdf/Schematic_A2.pdf`, `reports/ERC.rpt`, `reports/ERC.json` | Schematic R6 (file `.kicad_sch` không đổi từ R6) | **Có** — ERC 0 lỗi / 0 cảnh báo, 4 loại kiểm tra bị Ignore (xem cuối `ERC.rpt`) |
| `reports/LED_status.csv` | Schematic R6 | **Có** — 7 LED, điện trở, GPIO |
| `images/3D_Front.png`, `images/3D_Back.png`, `pdf/Assembly_R6.pdf`, `images/Gerber_Back.png`, `gerber_silk/` | Layout R6 gốc | **Không chắc** — dựng từ layout trước rework 4 lớp; vị trí một số linh kiện có thể đã đổi. Dùng để minh hoạ, cần xuất lại trước khi đặt hàng |
| `archive_r6/` (DRC, parity, kết nối hở) | Layout R6 gốc và rework v1 | **Không** — xem `archive_r6/README.md` |

## Cơ khí (trích từ `.kicad_pcb` hiện tại)

- Edge.Cuts: hình chữ nhật (123,5; 80) → (173,5; 130) mm trong toạ độ KiCad, tức 50 × 50 mm. Aux/grid origin đặt tại góc trên-trái (123,5; 80).
- Bốn lỗ NPTH Ø2,20 mm cho vít M2, tâm cách mép 2,6 mm, khoảng cách tâm 44,8 mm theo cả hai trục.
- Stackup 1,6 mm: F.Cu / prepreg 0,1 mm / In1.Cu / core 1,24 mm / In2.Cu / prepreg 0,1 mm / B.Cu, đồng 35 µm.

## Điện và chỉ thị

J4 chân 1–7: PI_3V3, GND, MOSI, MISO, SCLK, CE0, GPIO25/INT (chân vật lý Raspberry Pi 1, 6, 19, 21, 23, 24, 22). PI_3V3 là nguồn riêng phía Raspberry Pi, GND chung. J3 chân 1/2/3 là CAN_H/CAN_L/GND. R4–JP1 và R22–JP2 mỗi nhánh 120 Ω. U8 XC6206P382MR-G: chân 1 GND, 2 VOUT (+3V8), 3 VIN (+5VP).

## Việc phải làm trước khi đặt PCB/PCBA

1. Chạy lại DRC + schematic parity trên layout hiện tại, lưu báo cáo mới vào `docs/reports/`.
2. Gán netclass `POWER` (đang có nhưng chưa có net nào được gán) cho +5VP, +3.3V, +3V0, +3V8, PI_3V3.
3. Xuất lại 3D, Assembly và Gerber từ layout hiện tại.
4. Chốt 14 mã `CHECK_LCSC` trong `../bom/STM32F407_DEVKIT_BOM.xlsx`.

**Trạng thái: layout đang rework, chưa đạt điều kiện đặt PCB.**
