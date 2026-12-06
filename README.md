# STM32F407 DEVKIT

**Nguyễn Trọng Nhân** · KiCad 10.0.8 · PCB 50 × 50 mm, 4 lớp

Board thực hành STM32F407VET6 gồm cảm biến áp suất và nhiệt độ, OLED, SPI Flash, RTC, CAN và ST-LINK. Hai node CAN dùng bxCAN của STM32 và MCP2515 do Raspberry Pi điều khiển qua SPI.

- [Project KiCad](STM32F407_DEVKIT.kicad_pro) · [Schematic](STM32F407_DEVKIT.kicad_sch) · [PCB](STM32F407_DEVKIT.kicad_pcb)
- [BOM Excel](STM32F407_DEVKIT_BOM.xlsx) · [BOM CSV](STM32F407_DEVKIT.csv)
- [Schematic A2](docs/pdf/Schematic_A2.pdf) · [ERC](docs/reports/ERC.rpt) · [Tín hiệu LED](docs/reports/LED_status.csv)
- [Tổng quan và báo cáo kỹ thuật trên nhánh main](https://github.com/NguyenTrongNhan2006/intern-261-pcb-course/tree/main)

Mở project bằng KiCad 10.0.8 cùng thư viện và model 3D đi kèm. File PCB ở thư mục gốc là bản layout cũ. Thư mục `Fabrication/` chứa dữ liệu xuất sẵn của nhánh này. Đối chiếu phiên bản và chạy DRC trước khi xuất bộ file chế tạo.
