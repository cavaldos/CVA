# Mô hình CVA theo đơn nguyên

Phân chia theo [KC-00C](../CVA-Ban-ve/01-Chung/KC-00C_Mat-bang-phan-giai-doan-du-an.png). File tổng gốc [main.sc](main.sc) được giữ nguyên.

## Tổng hợp khung bê tông 4 đơn nguyên

| Bản SolidCraft | Ảnh xem nhanh | Kết quả đo sau khi mở lại |
|---|---|---|
| [Có cọc](Tong-hop-4-Don-nguyen/CVA-4-DN-Co-coc.sc) | [Phối cảnh có cọc](Tong-hop-4-Don-nguyen/CVA-4-DN-Co-coc.png) | 2.669 khối kín, gồm 726 cọc kết cấu |
| [Không cọc](Tong-hop-4-Don-nguyen/CVA-4-DN-Khong-coc.sc) | [Phối cảnh](Tong-hop-4-Don-nguyen/CVA-4-DN-Khong-coc.png) · [Sáu hốc nhìn từ dưới đài M4-1](Tong-hop-4-Don-nguyen/CVA-4-DN-Day-dai-co-lo.png) | 1.943 khối kín, không có thân cọc; 726 hốc đầu cọc trên 213 đài |

Hai file mở độc lập, không có cốt thép chi tiết, khung thép mái, cửa hoặc tường xây. Giữ tọa độ gốc theo mm; Đơn nguyên 1–3 lấy từ `main.sc`, Đơn nguyên 4 lấy từ [bản khung đã đối chiếu nền âm](Don-nguyen-04/DN4-Khung-be-tong.sc), giữ nguyên hình học và màu. Số cọc trong bản có cọc: 474 cọc C1, 12 cọc thang máy và 240 cọc C2; không lấy cọc thí nghiệm. Trong **Named Views → 02 · Mặt bằng bốn đơn nguyên** có góc nhìn từ trên.

### Bản không cọc: hốc đầu cọc và dữ liệu tách đơn nguyên

- Đã bỏ độ trong suốt riêng của 12 khối bê tông ở Đơn nguyên 4, giữ màu. Mở **Named Views → 04 · XA5–YA5 · 6 hốc đầu cọc M4-1** để xem từ đáy đài.
- Mỗi hốc **300 × 300 mm, sâu 500 mm từ đáy đài**, lấy từ phần giao giữa đầu cọc và đài của bản có cọc. Ở 9 tấm bê tông lót có sẵn, 51 lỗ xuyên lót thêm **100 mm**: 3 tại XD9–YD1 và 48 tại tám đài M4-1 của Đơn nguyên 4. Không thêm tấm lót mới.
- [Bảng tọa độ 726 hốc (CSV)](Tong-hop-4-Don-nguyen/CVA-4-DN-Ho-coc.csv) ghi đơn nguyên, tên đài và cọc nguồn, số cọc mỗi đài, tọa độ tim, biên lỗ, cao độ và hình bao đài theo mm trong hệ tọa độ gốc. Timeline nhóm phép cắt theo đơn nguyên.

| Đơn nguyên | Đài | Hốc |
|---|---:|---:|
| ĐN1 | 57 | 162 |
| ĐN2 | 35 | 100 |
| ĐN3 | 67 | 224 |
| ĐN4 | 54 | 240 |
| **Tổng** | **213** | **726** |

Hai đài `Mo_Dai_C_5_7_M2-3` và `Mo_Dai_B_4_1_M3-3A` ở ranh ĐN2–ĐN3 chồng hình học trong nguồn. Hai hốc tương ứng `Mo_C1_2.14` và `Mo_C1_3.38` chỉ cắt đài thuộc đúng đơn nguyên; cô lập từng đài để xem hốc bị đài kia che. Hai dòng được đánh dấu trong CSV.

Đã mở lại và đo kiểm đủ 726 tim hốc, 51 lỗ qua lót và 1.943 khối kín; 1.721 khối ngoài đài và tấm lót giữ nguyên hình học, không phát sinh cặp giao thể tích mới. Bản có cọc giữ nguyên. Các kích thước hốc phản ánh **mô hình nguồn**, chưa xác nhận cấu tạo đầu cọc hoặc khe tiếp giáp theo toàn bộ hồ sơ CAD. **Không dùng mô hình thay hồ sơ thi công hoặc để bóc khối lượng thuần.**

## Bản riêng từng đơn nguyên

| Đơn nguyên | Trục | Mô hình chi tiết |
|---|---|---|
| [01](Don-nguyen-01/) | YD1–YD6 | Có trong bản tổng hợp; chưa có bản riêng |
| [02](Don-nguyen-02/) | YC1–YC7 | Có trong bản tổng hợp; chưa có bản riêng |
| [03](Don-nguyen-03/) | YB1–YB12 | Có trong bản tổng hợp; chưa có bản riêng |
| [04](Don-nguyen-04/) | YA1*–YA5 | Mô hình riêng, chi tiết móng và nút dầm–cột |
