# STM32F407 DEVKIT · bản review

**Fact.** Layout 50 × 50 mm, 4 lớp; baseline 85c7182. Mỗi L có DRC JSON riêng. E/W/U lần lượt là lỗi trong Violations, cảnh báo trong Violations và Unconnected Items. Trên L7, nếu cộng riêng lỗi hở thì có 121 mục severity error. Parity cuối bằng 0.

| Nhóm | E/W/U trước | E/W/U sau | Thay đổi | Cần làm tay |
|---|---:|---:|---|---|
| L1 | 0/44/35 | 3/44/34 | 2 zone ngoài đổi, 1 sub-zone thêm; thêm 1 stub và 3 via | 3 pad thiếu nan thermal tại mốc L1 |
| L2 | 3/44/34 | 3/97/89 | 164 nới, 206 gỡ, 12 stub và 17 via nguồn thêm | 60 mục hở thuộc các net nguồn đã xét ở L2 |
| L3 | 3/97/89 | 5/108/103 | 22 track và 5 via ở lượt chỉnh đầu; tổng cộng gỡ 14 track + 4 via, đổi placement U3/U8 | 0 vi phạm mép; route lại các đoạn đã gỡ theo L3_removed.csv |
| L4 | 5/108/103 | 4/115/119 | 104 track + 19 via gỡ | 10 pad nằm trọn trong keepout; cần quyết định placement hoặc rule |
| L5 | 4/115/119 | 4/115/125 | 30 segment CAN gỡ | 11 airwire CAN_H/L; kiểm tra 3 via CAN còn lại |
| L6 | 4/115/125 | 4/107/117 | 8 đoạn rời gỡ, 0 via gỡ | 117 airwire toàn board, 42 via bị cảnh báo |
| L7 | 4/107/117 | 4/107/117 | 0 segment; audit 11 chân nguồn/VCAP U1 và 42 tụ | 4 thermal, 65 track dangling, 42 via dangling, 117 mục hở |

**Nguồn.** Trên 9 net nêu đích danh có 316 segment ban đầu. Trong đó 137 được nới, 179 được gỡ. 54 segment khác thuộc /+3V0, /+3V8, Net-(D1-A), Net-(BT1-+). Tọa độ, width và lý do của từng segment ở L2_segments.csv. Không còn segment nguồn dưới ngưỡng. Mở L7_pads_3V3.csv và L7_pads_5VP.csv để xem từng pad nối/hở tới miền đồng chính.

**Keepout.** L4_hits.csv liệt kê từng track/via theo UUID, lớp và tọa độ. Có 135 lần giao vùng nhưng chỉ 123 đối tượng riêng biệt vì hai bbox chồng nhau. L7_pads_inside_crystal_areas.csv chỉ rõ 10 pad bị bao kín.

**Đường hồi.** L7_GND_copper_paths.csv đo từ tâm pad GND của tụ đến tâm GND IC ứng viên trên đồng hiện có. Khoảng cách XY là cận dưới. Độ dài đường khả thi theo lưới 0,10 mm là cận trên; cạnh lưới được giới hạn trong miền đồng và tính chiều dài barrel theo stackup thiết kế. Ô trống nghĩa là chưa tìm được đường liên tục trên lưới. Tiêu chí <2 mm kiểm theo cận, không suy diễn độ tự cảm từ phép đo này. Tụ C26 và C27 thuộc charge pump, không có chân GND. Khoảng cách tới via tính từ tâm pad, khoảng cách mép pad có cột riêng. Các IC/tụ dùng chung rail được ghép theo khoảng cách hình học, cần xác nhận với chức năng của tụ.

**Stitching.** L7_return_vias.csv phân biệt via có track tiếp xúc trên ít nhất hai lớp với via còn một phía. Khoảng cách sàng lọc 2 mm là giả định review. Không có kết quả đo EMI thực nghiệm.

**Stackup.** F.Cu/In1.Cu/In2.Cu/B.Cu đều 0,035 mm theo file, dielectric danh nghĩa 0,10 / 1,24 / 0,10 mm. Cần dữ liệu nhà sản xuất để chốt impedance, width và gap của CAN.

**Các việc trong KiCad GUI**

Xem danh sách chuẩn tại [PCB_PROGRESS.md](../PCB_PROGRESS.md).
