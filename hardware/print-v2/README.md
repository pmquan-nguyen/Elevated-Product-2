# In 3D: Elevated Smart Aquarium (bản 2 chi tiết)

Bản này thay cho 5 chi tiết P1–P5 cũ. Máy **treo lên mép bể**, không dán keo vào kính, không dùng vít.
Mới chỉ kiểm tra trên mô hình và phần mềm cắt lớp, **chưa in thử**. Nhờ người có chuyên môn xem lại thiết kế trước khi dùng.

| Số | Chi tiết | STL | Ảnh | Kích thước khi in (mm) | Nhựa | Thời gian in* | Số lượng |
|---|---|---|---|---|---|---|---|
| **P1** | Thân: móc treo mép bể, giá 2 đầu dò và hộp điện tử, liền một khối | `P1_body.stl` | [ảnh](P1_body.png) | 100,6 × 76,1 × 111,0 | ~115 g | ~10 giờ 40 phút | 1 |
| **P2** | Nắp trượt từ dưới lên, có cửa sổ LCD | `P2_lid.stl` | [ảnh](P2_lid.png) | 100,6 × 56,6 × 31,3 | ~19 g | ~2 giờ 5 phút | 1 |

- `aquarium_monitor_P1_P2.3mf`: cả 2 chi tiết trên một bàn in (chiếm khoảng 207 × 76 mm), đã kèm số vỏ và infill.
- `aquarium_monitor_assembly.step`: bản lắp ráp để xem hoặc sửa bằng CAD, gồm cả linh kiện và một mảnh kính bể. **Không dùng file này để in.**
- [Ảnh lắp ráp](assembly.png)

\* PrusaSlicer với cấu hình chung (không phải máy của nhóm), brim 5 mm. Cấu hình đó ước tính 119 g và 20 g gồm cả brim. Cắt lớp lại bằng cấu hình máy in của lab để có số đúng.

## Đo trước khi in

Các số dưới đây là **giả định**, trừ khi có ghi chú khác. Đo linh kiện thật bằng thước kẹp. Nếu khác, sửa kích thước trong mô hình rồi xuất lại file, **đừng phóng to hay thu nhỏ STL**.

| Kích thước | Đang dùng (mm) | Mô hình chỉnh được | Chi tiết |
|---|---|---|---|
| Độ dày thành bể tại mép | 6 | 4–19 | P1 |
| Đường kính thân đầu dò pH | 12 | 10–14 | P1 |
| Chiều dài đầu dò pH dưới nắp | 105 | 90–130 | P1 |
| Nắp đầu dò pH | phải rộng hơn 12,2, nếu không đầu dò sẽ lọt xuống | – | P1 |
| Đường kính ống inox DS18B20 | 6 | 5–8 | P1 |
| ESP32: dài × rộng | 52 × 28,5 | 46–58 × 24–29 | P1, P2 |
| Bo pH SEN0161: dài × rộng (số của hãng) | 43 × 32 | 40–46 × 30–36 | P1, P2 |
| Trục BNC cao hơn mặt bo pH | 6 | 4–9 | P1, P2 |
| Lỗ cho đầu BNC | 12 | 11–15 | P2 |
| Khung kim loại LCD, chiều cao | 7 | 5–9 | P1, P2 |
| Khe giữa 2 bo của LCD | 3 | 1–9 | P1, P2 |
| Cửa sổ cho khung LCD | 73 × 26,5 | 70–75 × 24–28 | P2 |
| Lỗ vít LCD (theo bản vẽ của hãng) | 75 × 31, chốt 2,8 | chốt 2,4–3,1 | P2 |
| Jack DC: rộng × dày × dài | 14 × 12 × 38 | 10–16 × 9–14 × 28–45 | P1, P2 |
| Lỗ cho đầu cắm nguồn | 11 | 9–11,5 | P2 |
| Đầu cáp micro USB: rộng × dày | 11,5 × 8 | 8–13 × 5–8 | P2 |
| Lỗ ốc siết cáp PG7 | 12,7 | chưa có tham số riêng | P2 |

Quan trọng nhất: mép bể, chiều dài ESP32, đầu BNC, khung LCD và jack DC. Mép bể cũng phải không có khung hay nắp vướng chỗ treo.

## Cài đặt in

| | P1 và P2 |
|---|---|
| Vật liệu | PETG |
| Đầu phun / lớp | 0,4 mm / 0,2 mm |
| Vỏ (perimeter) | 4 |
| Infill | 40 % (gyroid) |
| Lớp đặc trên / dưới | 5 / 5 |
| Support | **không** |
| Brim | 5 mm, nên bật: P1 cao 111 mm |
| Tư thế P1 | đã xoay sẵn: **mặt trên (nóc) úp xuống bàn** |
| Tư thế P2 | đã xoay sẵn: **mặt ngoài có 2 đường sóng úp xuống bàn** |
| Bàn in | mỗi chi tiết vừa bàn 180 × 180 mm; in cả hai cùng lúc bằng 3MF cần bàn rộng khoảng 220 mm trở lên |

- STL không mang theo cài đặt, phải nhập tay. 3MF có 4 vỏ và 40 % infill, nhưng **không** có brim và nhiệt độ. Dùng nhiệt độ ghi trên cuộn nhựa.
- Không đổi tư thế: xoay khác đi sẽ cần support và làm yếu chi tiết.

## Thứ tự nên in

1. In **P2 trước** (ngắn và ít nhựa hơn). Thử khung LCD, 4 chốt, đầu cắm nguồn, đầu USB và ốc PG7.
2. Nếu vừa và đã đo xong mép bể, ESP32, đầu dò, in **P1**.
3. Trượt nắp không vào thân. Nắp phải kêu tách ở 2 bên và kéo xuống được. Nếu kẹt, cạo hết gờ nhựa và brim.

Hộp **không chống nước**. Các ước tính độ bền giả định bản in tốt: nếu các lớp tách nhau hoặc hở, in lại, đừng treo lên bể.
