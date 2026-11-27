# STM32F407 DEVKIT R6 · 50 × 50 mm

Mở `STM32F407_DEVKIT.kicad_pro` bằng KiCad 10.0.8 sau khi giải nén toàn bộ thư mục. Các mô hình 3D sử dụng đường dẫn tương đối `${KIPRJMOD}/models`. Bản đồ có tên linh kiện và hình lắp hai mặt nằm trong `Assembly_R6.pdf`. Ảnh `3D_Front.png` và `3D_Back.png` do KiCad dựng từ PCB. `Gerber_Back.png` thể hiện mực in mặt sau khi lật PCB, bao gồm logo và chữ ký.

## Cơ khí

Đường tâm Edge.Cuts từ (0, 0) đến (50, 50) mm. Bốn lỗ NPTH Ø2,20 mm dùng với vít M2. Lấy góc trên trái làm gốc tọa độ, X tăng sang phải, Y tăng xuống dưới. H1 (2,60; 2,60), H2 (47,40; 2,60), H3 (2,60; 47,40), H4 (47,40; 47,40) mm. Khoảng cách tâm theo X và Y đều là 44,80 mm. Cả bốn footprint đã khóa. Khoảng cách nhỏ nhất từ tâm một lỗ đến mép pad linh kiện là 2.925 mm. Khoảng hở với long đen phụ thuộc đường kính long đen thực tế.

Mặt trước có panel OLED DS1 bên trái phía trên, dãy LED cạnh trái, ba nút dọc cạnh phải, J4 Raspberry Pi ở cạnh dưới. ST-LINK mở về bên trái và USB-C nguồn mở xuống dưới. Kiểm tra bằng hai đầu cáp mẫu. Mặt sau có RTC U14 DS3231SN và đế pin BT1 BS-6 cho CR2032. Logo ML IoT và chữ ký đặt ở mặt sau. 

Mô hình OLED thể hiện mặt dưới kính cách PCB 3,4 mm để chừa chỗ cho các IC dưới panel. Khi lắp cần gối đỡ cách điện phù hợp, kiểm tra FPC, chiều cao thực và lực đè lên kính. Kiểm mẫu BS-6 với footprint và chiều cao chân đế. Mô hình 3D đóng gói là mô hình hình học giản lược. Tên in trên thân mô hình hỗ trợ nhận diện trong Review.

## Điện và chỉ thị

J4 chân 1 đến 7 lần lượt là PI_3V3, GND, MOSI, MISO, SCLK, CE0, GPIO25/INT. Chân vật lý Raspberry Pi tương ứng 1, 6, 19, 21, 23, 24, 22. PI_3V3 là nguồn riêng phía Raspberry Pi. J3 chân 1/2/3 là CAN_H/CAN_L/GND. R4–JP1 và R22–JP2 mỗi nhánh 120 Ω. U8 XC6206P382MR-G có chân 1 GND, 2 VOUT đi +3V8, 3 VIN nhận +5VP. U3 dùng TMP102AIDRLR. Xem `LED_status.csv` để tra 7 chỉ thị, màu, điện trở và GPIO. DBG dùng COM trên U10. PWR sáng từ nguồn chính, RTC cần cấu hình SQW 1 Hz, RUN/CAN/LOG/SENS do firmware điều khiển.

## Kiểm tra bản R6

| Mục | Kết quả |
|---|---:|
| Lớp đồng | 4 |
| Footprint, gồm bốn lỗ | 117 |
| Via / via GND | 132 / 6 |
| Via GND của R5, để so sánh | 94 |
| ERC, lỗi / cảnh báo | 0 / 0 |
| DRC violations, lỗi / cảnh báo | 0 / 0 |
| Unconnected Items | 4 |
| Schematic–PCB parity | 0 |

Đã refill copper zones, chạy ERC, DRC và schematic–PCB parity trên project bàn giao. KiCad liệt kê Unconnected Items tách khỏi DRC violations trong hai báo cáo. `Open_connections.csv` liệt kê từng cặp còn hở và tọa độ do DRC xuất. Khi đầu mút là zone, tọa độ có thể là gốc của polygon. Các vi phạm hình học, nếu có, nằm ở `DRC_Parity.rpt`. Những loại kiểm tra được cấu hình Ignore của project được KiCad ghi cuối báo cáo.

**Trạng thái: bản review placement và routing, chưa đạt điều kiện đặt PCB.**
