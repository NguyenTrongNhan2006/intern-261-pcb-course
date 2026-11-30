# Phương án C1 · thử nghiệm đã dừng

Baseline 4 lỗi / 107 cảnh báo / 117 hở. C1 32 lỗi / 121 cảnh báo / 136 hở. Parity 0. U4 giữ nguyên. Di chuyển 20 footprint gồm 2 crystal và 18 linh kiện R/C (kể cả bốn tụ tải); gỡ 68 đối tượng track/via trong bản thử. Đây là placement thử, chưa route CAN. Mở ZIP bằng cách giải nén và chép riêng PCB thử vào một bản sao đầy đủ của project gốc, giữ nguyên tên PCB.

Bộ lọc placement ban đầu xét courtyard mặt sau và pad SMD; đã bỏ sót chân xuyên lỗ của nút ở mặt trước và các track GND được phép trong keepout nhưng có thể chạm pad crystal. DRC đã phát hiện chạm thật giữa Y2.2 và SW1.2 (/NRST), cũng như Y2.1 và SW2.1 (/USER_BUTTON). C1 bị loại. Bước tiếp theo là đưa toàn bộ hình đồng pad PTH trên B.Cu, vùng lỗ, đồng GND và hai courtyard vào bộ lọc trước khi thử tọa độ tiếp theo. Giữ nguyên các nút và U4. Cần Nhân cho phép tiếp tục thử trên bản sao sau mốc DRC tăng, theo điều kiện dừng của project.
