# Tài liệu bàn giao STM32F407 DEVKIT

- [Schematic A2](pdf/Schematic_A2.pdf)
- [Báo cáo ERC](reports/ERC.rpt) và [dữ liệu ERC JSON](reports/ERC.json)
- [Bảng tín hiệu LED](reports/LED_status.csv)
- [Project KiCad](../hardware/STM32F407_DEVKIT.kicad_pro)

Báo cáo ERC áp dụng cho schematic cùng phiên bản. Xem danh sách hạng mục ở mức Ignore trong báo cáo.

## Cơ khí (trích từ `.kicad_pcb` hiện tại)

- Edge.Cuts: hình chữ nhật (123,5; 80) → (173,5; 130) mm trong toạ độ KiCad, tức 50 × 50 mm. Aux/grid origin đặt tại góc trên-trái (123,5; 80).
- Bốn lỗ NPTH Ø2,20 mm cho vít M2, tâm cách mép 2,6 mm, khoảng cách tâm 44,8 mm theo cả hai trục.
- Stackup 1,6 mm: F.Cu / prepreg 0,1 mm / In1.Cu / core 1,24 mm / In2.Cu / prepreg 0,1 mm / B.Cu, đồng 35 µm.

## Điện và chỉ thị

J4 chân 1–7: PI_3V3, GND, MOSI, MISO, SCLK, CE0, GPIO25/INT (chân vật lý Raspberry Pi 1, 6, 19, 21, 23, 24, 22). PI_3V3 là nguồn riêng phía Raspberry Pi, GND chung. J3 chân 1/2/3 là CAN_H/CAN_L/GND. R4–JP1 và R22–JP2 mỗi nhánh 120 Ω. U8 XC6206P382MR-G: chân 1 GND, 2 VOUT (+3V8), 3 VIN (+5VP).
