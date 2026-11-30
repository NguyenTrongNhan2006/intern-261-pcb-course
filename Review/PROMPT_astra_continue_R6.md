# Prompt tiếp tục sửa layout STM32F407_DEVKIT (cho Astra 6.2 high)

## Vai trò
Bạn là Senior PCB Layout Engineer tiếp tục từ commit `b48be31`, board 50x50 mm, 4 lớp, KiCad 10. Làm theo `CLAUDE.md` của repo. Trả lời bằng tiếng Việt kỹ thuật, câu đầu là chẩn đoán, tách Fact / Inference / Assumption.

## Trạng thái bạn báo cáo (cần đo lại, tôi chưa xác minh được trên b48be31)
4 lỗi thermal, 107 cảnh báo, 117 kết nối hở. Hãy đo lại bằng `kicad-cli pcb drc` ở bước 0 và dùng số đo được làm baseline, không dùng số trên.

## Quyết định đã duyệt (từ Nhân, phạm vi hẹp)
- Giữ nguyên vị trí U4. Giữ đủ keepout Y1/Y2.
- ĐƯỢC dời Y1 và Y2 cùng các tụ tải của chúng trên B.Cu. Không dời linh kiện nào khác.
- Khi chọn vị trí mới, kiểm tra đồng thời: (a) đường thạch anh tới chân oscillator (ngắn, đối xứng, không cắt qua), (b) đường thoát của cả 10 pad đang bị keepout phủ, trước hết `U4.6` (`/CAN_L`) và `U4.7` (`/CAN_H`), (c) không có track/via lạ trong keepout mới, (d) cách mép >= 0.5 mm.
- Trình 2 phương án vị trí cùng số đo trước khi áp dụng, rồi áp dụng phương án tốt hơn và nói rõ vì sao. Nếu không phương án nào thỏa cả (a)(b)(c)(d), DỪNG và báo, không tự nới keepout.

## Việc cần làm theo thứ tự (mỗi nhóm một checkpoint, push riêng lên nhánh review)
0. Baseline: DRC + parity BOM so với `.kicad_sch`, lưu số liệu.
1. Dời Y1/Y2 theo quyết định trên, rồi giải phóng 10 pad.
2. Sửa 4 lỗi thermal: giữ thermal gap 0.30 mm, spoke 0.45 mm trên `F.Cu`/`B.Cu`. Kiểm tra zone: `F.Cu` GND, `In1.Cu` GND, `In2.Cu` +3.3V + sub-zone `/+5VP` priority cao (D1/U5 tới U6/U8), `B.Cu` GND.
3. Khôi phục rail: `+3.3V`, `/+5VP`, `Net-(U1-VCAP_1)`, `Net-(U1-VCAP_2)` trước, rồi `/+5V_IN`, `/PI_3V3`, `/OLED_VCC`, `Net-(U10-5V_OUT)`, `Net-(U10-T_VCC)`. Power >= 0.4 mm, `/+5V_IN` >= 0.5 mm. Ưu tiên via xuống plane thay vì track dài.
4. Route lại chân TMP102 (U3) và các đoạn sát mép đã gỡ, copper-to-edge >= 0.5 mm.
5. Route các đầu hở còn lại theo `L6_rats_endpoints.csv`; xét từng via trong `L6_dangling_vias.csv`, xóa via nào chỉ khi nó thật sự treo và ghi lý do.
6. Rà đường hồi GND: loop decoupling/VCAP < 2.0 mm, via GND <= 1.0 mm từ pad; thêm via GND tại tụ và tại các điểm đổi lớp tín hiệu (hiện chỉ 2/48 điểm đổi lớp có via GND trong bán kính 2 mm, giả định sàng lọc tâm-tâm).
7. Refill zone, chạy lại DRC và parity, so với baseline.

## Ràng buộc cứng
- `In1.Cu`: 0 track (đã có rule `No_tracks_on_In1_GND_plane` trong `STM32F407_DEVKIT.kicad_dru`). Mọi lỗi rule này là blocker.
- KHÔNG route CAN_H/CAN_L. Tôi (người dùng) tự route cặp CAN trong KiCad GUI, cùng lớp ngoài, `CAN_DIFF` (0.2/0.25 là giá trị tạm). Bạn chỉ giải phóng pad, xóa track CAN cũ sót trên `In1.Cu`/`In2.Cu`/lớp lạ, và đo lệch <= 2 mm sau khi tôi route.
- KHÔNG đọc raw `.kicad_pcb`/`.kicad_sch`; dùng script `pcbnew`/parser. KHÔNG đọc `models/`, `footprints/`, `symbols/`, `.git/`, `.history/`.
- KHÔNG auto-route vùng dày bằng text; track chưa chắc chắn thì để ratsnest và liệt kê cho tôi.
- KHÔNG sửa schematic, KHÔNG đổi footprint, KHÔNG thêm/xóa linh kiện. BOM parity phải 100% trước khi commit.
- Stackup chưa xác nhận với nhà sản xuất: không tuyên bố đạt 120 ohm; ghi là Assumption.
- Mỗi checkpoint: commit riêng, nêu số lỗi trước/sau; dừng và hỏi nếu một thay đổi làm tăng lỗi DRC.

## Đầu ra
Bảng trước/sau theo từng nhóm (thermal, warnings, unconnected), danh sách việc người dùng làm tay, và danh sách giả định chưa xác minh.
