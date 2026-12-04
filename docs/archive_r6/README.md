# archive_r6 — báo cáo DRC không còn khớp layout hiện tại

Các file trong thư mục này được tạo từ những phiên bản `STM32F407_DEVKIT.kicad_pcb` **cũ hơn** bản trên `main` (`hardware/STM32F407_DEVKIT.kicad_pcb`) (commit `34fe291`, "reset main with clean 4-layer PCB layout"). Giữ lại để truy vết lịch sử, **không dùng để đánh giá layout hiện tại**.

| File | Tạo từ | Nội dung |
|---|---|---|
| `DRC_Parity.rpt` / `.json` | Layout R6 gốc, KiCad 10.0.8, 2026-11-25 | 0 vi phạm DRC, 4 unconnected (`/EN_U9` ×2, `/OLED_DC`, `/DC_O`), 0 lỗi parity |
| `Open_connections.csv` | Trích từ `DRC_Parity.rpt` | Toạ độ 4 kết nối hở của layout R6 gốc |
| `DRC_v1.json` | PCB rework v1 (commit `e7dd0ef`), KiCad 10.0.5, 2026-11-29 | 29 vi phạm (20 dangling warning, 9 error), 86 unconnected |

Layout trên `main` chưa có báo cáo DRC mới. Chạy lại DRC trong KiCad 10.0.8 (Inspect → Design Rules Checker, bật *Refill all zones* và *Test for parity*) rồi lưu báo cáo mới vào `docs/reports/`.
