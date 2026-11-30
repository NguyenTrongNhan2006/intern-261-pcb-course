# Placement Y1/Y2 · BLOCKED

Board b48be31. Bước 0: KiCad 10.0.8, refill, parity 0, 4 thermal / 107 warnings / 117 unconnected. BOM 113/113.

| PA | Ref | Tâm X/Y (mm) | Góc KiCad | Khoảng cách thẳng pad 1/2 đến oscillator (mm) | Track/via lạ | Mép đồng nhỏ nhất (mm) | Pad SMD net lạ bị phủ kín |
|---|---|---|---:|---|---:|---:|---|
| A | Y1 | 135.5/98.0 | +90° | 19.39/15.46 | 89 | 11.00 | C13.1, U1.72, U1.73, U1.75, U1.76 |
| A | Y2 | 128.5/98.5 | +90° | 25.97/23.41 | 82 | 4.00 | D4.2, D5.2, D6.2, D7.2, R17.1, R17.2, R18.1, R29.2, R30.2, R31.2 |
| B | Y1 | 128.5/98.0 | +90° | 25.13/22.25 | 86 | 4.00 | C35.1, D4.2, D5.2, D6.2, D7.2, R17.1, R17.2, R18.1, R29.2, R30.2, R31.2 |
| B | Y2 | 135.5/98.0 | +90° | 19.78/16.51 | 92 | 11.00 | C13.1, U1.72, U1.73, U1.75, U1.76 |

**Fact.** Cả hai PA giải phóng 10 pad cũ, hai đường thẳng tâm pad trong từng oscillator không cắt nhau. Điểm khảo sát cách nhau 0,5 mm, xoay theo bước 45°. Xét courtyard B.Cu của các footprint cố định và kích thước bbox + margin; loại bốn tụ được phép dời khỏi tập vật cản. Cách này cho phép đánh giá cả trường hợp bố trí lại toàn bộ tụ. Bảng ghi cận dưới chiều dài theo XY, không phải độ dài route. Mỗi track/via được đếm theo từng vùng mà nó giao.

**Inference.** Các pad SMD net lạ bị bao kín tạo xung đột mới dù gỡ hết track lạ. Cả hai PA trượt kiểm tra; không áp dụng hoặc chuyển qua bước 2–7.

**Assumption.** Lưới khảo sát đại diện cho các vị trí thử, không chứng minh vô nghiệm cho mọi tọa độ/góc liên tục. Stackup nhà máy chưa xác nhận.
