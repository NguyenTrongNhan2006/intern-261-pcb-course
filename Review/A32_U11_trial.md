# A32 · Thử cấp nguồn Pi cho U11.18
A31 e9e2452 là bản đã kiểm tra. Bản thử được Nhân duyệt cho phép đi lại /OLED_RST và Net-(U11-RXCAN). Không thay đổi schematic. Các tọa độ sau tính bằng mm tuyệt đối, chưa phải thiết kế bàn giao.
- /PI_3V3 B.Cu 0.40: (142.05,81.52) → (143.05,81.52) → (144.19,82.66) → (144.19,83.90). Via 0.60/0.30. In2.Cu 0.40: (144.19,83.90) → (138.1876,83.90) → (137.7458,83.4582).
- /OLED_RST F.Cu 0.157: thay 40aa706b và ccc19516 bằng (144.36,82.86) → (144.36,83.23) → (144.84,83.71) → (144.84,84.40) → (144.8928,84.4528).
- Net-(U11-RXCAN) In2.Cu: đoạn c93f276d từ (145.775,81.0197) đến (137.7055,89.0892) cắt đồng /PI_3V3 đề xuất. Sàng lọc gợi ý vùng đặt via tây U11, gần (135.3065,82.5323) và (137.4355,84.6290), chuyển qua F.Cu. Cần đo từng đoạn và xác nhận đường đồng sau refill. Chưa lưu bản PCB chưa hoàn chỉnh vào repo.
