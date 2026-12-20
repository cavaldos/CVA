# Đơn nguyên 4 — YA1*–YA5

## Bản khung bê tông không có cốt thép

Mở [DN4-Khung-be-tong.sc](DN4-Khung-be-tong.sc) trong SolidCraft. Bản riêng giữ hệ tọa độ gốc theo mm, từ cọc–đài đến mái, có dầm móng, cột, dầm, sàn, cầu thang, dốc và hố ga. Không thể hiện cốt thép, kèo, xà gồ thép, nẹp rãnh hoặc hai cọc thí nghiệm. 240 cọc kết cấu vẫn có trong nhóm **Phai_Coc**, ẩn ở góc xem mặc định. Mô hình gốc và các file chi tiết được giữ nguyên.

### Nền thấp hơn ±0,000

[Xem ảnh mặt bằng tô màu](DN4-Nen-am-tang-1.png). Trong SolidCraft, dùng **Named Selections → Sàn T1 và dốc · kiểm tra nền âm**, cô lập phần đã chọn, rồi mở **Named Views → 04 · Mặt bằng kiểm tra sàn tầng 1**. Màu cam và vàng làm nổi các vùng hạ cốt; dốc màu tím, sàn hầm xanh lục, dầm xanh lam, móng nâu.

| Màu | Mặt trên (m) | Vị trí và kết quả đối chiếu |
|---|---:|---|
| Sáng | ±0,000 | Sàn chính tầng 1 theo [KC-58](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-58_Mat-bang-ket-cau-san-tang-1-truc-ya1-truc-ya5.png). |
| Cam | −0,550 | Hai dải nối chữ L: phía YA1*–YA1, từ sau dầm ngang phụ giữa XA1–XA2 tới XA7, và toàn bề ngang phía XA7–XA8. Đã sửa theo mép hatch `1A65264` trong DXF KC-58, không lấy tim trục làm mép sàn. Hai phần lọt lòng **3.710 × 37.620** và **27.140 × 7.700 mm**, dày **250 mm**. |
| Vàng | −0,050 | Ô WC1 giữa XA6–XA7 / YA4–YA5, theo KC-58; đối chiếu tên phòng trên [KT-02](../../CVA-Ban-ve/21-Kien-truc/01-Mat-bang/KT-MB-T06_KT-02_Mat-bang-tang-1.png). Bản sàn **6.320 × 5.510 × 120 mm**, chừa lỗ **1.260 × 480 mm**. |
| Tím | −0,450 | Mốc tại rãnh **đầu dốc** theo [KC-28](../../CVA-Ban-ve/05-Tang-ham/KC-28_Duong-doc-va-ranh-thu-nuoc.png), không phải cao độ ngang của cả dốc. Cốt sân ngoài nhà trên KT-02 không được đưa vào khung BTCT. |
| Xanh lục | −3,600 | Sàn hầm dày **300 mm** theo [KC-25](../../CVA-Ban-ve/05-Tang-ham/KC-25_Ket-cau-san-ham-YA1p-YA5.png). |

Các dầm DK4.1-10, DK4.1-11 và D4.1-15 đã chỉnh đỉnh **−0,550 m** theo KC-151, KC-152, KC-155. Bổ sung ba dầm viền **D4.H-3, D4.H-4, D4.H-5** tiết diện **300 × 500 mm** cùng cốt theo [KC-155](../../CVA-Ban-ve/08-Dam/KC-155_Chi-tiet-dam-san.png). Độ dốc kế thừa đo được khoảng **15,16%**, trong khi [mặt cắt kiến trúc KT-tc-09](../../CVA-Ban-ve/21-Kien-truc/07-Tam-cap/KT-TC-T09_CHI-tiet-mat-cat-duong-doc.png) ghi **15,6%**; chưa thay đổi hình dốc hay xác nhận cấu tạo hoàn thiện.

| Cấu kiện trên tầng 1 | Cao độ mặt trên (m) | Tờ đối chiếu |
|---|---|---|
| Sàn tầng 2, 3, 4 | +4,200; +8,400; +12,900. Các ô hạ lần lượt +4,150; +8,350; +12,850 | KC-59–KC-61 |
| Sàn tum | +17,100 | KC-62 |
| Sàn mái và máng mái | +21,300 (bản dày 120/150 mm); máng +20,820 | KC-63 |

Đã mở lại file và kiểm tra **747 khối kín**; không phát hiện thể tích chồng giữa các bản sàn. Các cấu kiện để rời nên vẫn giao thể tích tại nhiều nút, ví dụ dầm–sàn và cọc–đài. Ngoài các vùng đã chỉnh và các mốc nêu trên, hình học kế thừa mô hình gốc, chưa xác minh từng cấu kiện hay từng lỗ mở theo toàn bộ hồ sơ. **Không dùng mô hình để thi công hoặc bóc khối lượng thuần.**

## Sơ đồ điện nước 3D — sơ bộ

[Mở mô hình SolidCraft](DN4-Dien-nuoc-So-bo.sc) · [Xem phối cảnh và chú giải màu](DN4-Dien-nuoc-So-bo.png). Mô hình dùng hệ tọa độ mm của [khung bê tông DN4](DN4-Khung-be-tong.sc); không sửa file nguồn. Khi mở, một số sàn, mái, dốc và hố ga được giữ lại để định vị, các cấu kiện còn lại chỉ ẩn hiển thị.

| Nhóm trong Browser | Nội dung thể hiện | Hồ sơ đối chiếu |
|---|---|---|
| **Cam — Cấp điện** | Tuyến vào ở hầm, đoạn thang cáp hầm lên tầng 1, các nhánh phân phối minh họa từ tầng 1 đến tum. Nhánh bếp ở tầng 3. | [Đ-02 tầng hầm](../../CVA-Ban-ve/22-Dien/02-He-thong-dien/D-ME-T02_Mat-bang-cap-dien-tang-ham.png), [Đ-04 tầng 1](../../CVA-Ban-ve/22-Dien/02-He-thong-dien/D-ME-T03_Mat-bang-cap-dien-tang-1.png), [Đ-06 tầng 3](../../CVA-Ban-ve/22-Dien/02-He-thong-dien/D-ME-T05_Mat-bang-cap-dien-tang-3.png), [Đ-08 tầng tum](../../CVA-Ban-ve/22-Dien/02-He-thong-dien/D-ME-T07_Mat-bang-cap-dien-cap-dien-tang-TUM.png) |
| **Lam — Cấp nước sinh hoạt** | Tuyến K từ phía bể qua cụm bơm về phía bồn, và tuyến C5 từ phía bồn cấp WC1 tầng 1–3, cấp hầm và nhánh bếp tầng 3. Chỉ thể hiện đầu chờ về phía bể/bồn, không dựng hệ bể/bồn toàn công trình. | [Nguyên lý cấp nước N-MB-T01](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T01_Mat-bang-va-so-do.png), [mặt bằng nước tầng 3 N-MB-T10](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T10_Mat-bang-va-so-do.png) |
| **Đỏ — Thoát thải và thông hơi** | Ống r5, p5 và h5 tại lõi WC1; nước rửa và nước xí tách tuyến; nhánh bếp có đầu chờ riêng về bể tách mỡ. | [Nguyên lý thoát N-MB-T02](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T02_Mat-bang-va-so-do.png), [mặt bằng nước tầng 1 N-MB-T12](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T12_Mat-bang-va-so-do.png) |
| **Lục — Thoát mưa và thu nước hầm** | Tuyến m5, m13, m14 từ mái/tum về đầu chờ ga mưa ngoài nhà. Đoạn thu nước chân dốc vào hố ga hầm KC-27 thể hiện riêng; chưa dựng tuyến xả sau hố ga. | [Mặt bằng mái N-MB-T03](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T03_Mat-bang-va-so-do.png), [mặt bằng hầm N-MB-T13](../../CVA-Ban-ve/26-Cap-thoat-nuoc/06-Mat-bang-va-so-do/N-MB-T13_Mat-bang-va-so-do.png), [chi tiết ga và rãnh hầm N-RH-T01](../../CVA-Ban-ve/26-Cap-thoat-nuoc/07-Be-va-ranh-tang-ham/N-RH-T01_Ga-va-ranh-tang-ham.png) |

Trong **Browser → MEP DN4**, bật/tắt từng hệ theo màu. Trong **Named Views**, chọn **05** (phối cảnh), **06** (mặt bằng tổng hợp) hoặc **07** (lõi WC1). Có thể bật lại các cấu kiện BTCT trong Browser, hoặc cô lập lại sơ đồ bằng **Named Selections → Điện nước + sàn tham chiếu**.

**Không dùng để thi công hoặc bóc khối lượng.** Vị trí nhánh, ký hiệu thiết bị, tiết diện và cao độ tuyến là minh họa; ảnh hồ sơ có thể thiếu XREF. Chưa kiểm tra va chạm toàn tuyến, độ dốc thi công, tính toán tải/cỡ cáp/ống, đấu nối ngoài nhà, tiếp địa hay hệ PCCC.

## Mô hình gốc và chi tiết cốt thép

Mở [Don-nguyen-04.sc](Don-nguyen-04.sc) bằng SolidCraft hoặc xem [ảnh tổng thể](Tong-the-DN4.png). Mô hình tách từ [`main.sc`](../main.sc), giữ hệ tọa độ gốc theo mm. Trong **Browser → Named Views**, chọn góc xem tổng thể, đài, cột, dầm hoặc hố ga. Khi cần xem thép mà bị cấu kiện khác che, mở file chi tiết tương ứng bên dưới.

| Chi tiết | Mô hình SolidCraft | Ảnh xem nhanh |
|---|---|---|
| **XA5–YA5 · Nối đài M4-1 với dầm móng** — lưới đáy, thép mũ, đai, thép chờ cột, thép đầu cọc và thép dầm móng DM4-1/DM4-4. | [Mô hình](01-Mong/DN4-Mong-XA5-YA5.sc) | [PNG](01-Mong/DN4-Mong-XA5-YA5.png) |
| **XA4–YA2 · Lồng thép đài M4-1 bổ sung** — lưới đáy, thép mũ và thanh bao quanh đài, đặt trên bố trí sáu cọc. | [Mô hình](01-Mong/DN4-M4-1-XA4-YA2.sc) | [PNG](01-Mong/DN4-M4-1-XA4-YA2.png) |
| **XA5–YA5 · Nút dầm–cột tầng 2** — thép trên/dưới, thép tăng cường gối, đai kép dầm DK4-1/DK4-7, thép dọc và đai cột C4-2. | [Mô hình](02-Dam-Cot/DN4-Nut-dam-cot-XA5-YA5.sc) | [PNG](02-Dam-Cot/DN4-Nut-dam-cot-XA5-YA5.png) |

Trong các góc cận cảnh, bê tông để trong suốt. Thép dọc dầm và cột có màu vàng–cam; đai và lưới/thép mũ đài có các tông xanh để dễ phân biệt. File chi tiết lọc những thanh nằm trong vùng xem, không phải mô hình toàn tuyến dầm hoặc toàn chiều cao cột.

## Phần bổ sung và phạm vi

- Bổ sung **lồng thép và bê tông lót** cho 5 đài đúng mã **M4-1**: XA2–YA5, XA4–YA2, XA5–YA2, XA6–YA5, XA7–YA5. Dùng lồng thép M4-1 từ `main.sc`, đối chiếu mã đài, kích thước bao và bố trí cọc. Mỗi lồng 52 thanh; đã kiểm tra đủ 8 lồng M4-1 nằm trong 8 đài tương ứng trên mô hình. Không sao chép sang các biến thể M4-1A/M4-1B hay nhân bản thép chờ cột và thép đầu cọc cho 5 vị trí mới.
- Các chi tiết cốt thép còn lại lấy từ `main.sc`. Những cấu kiện chưa có thép 3D ở nguồn, như phần lớn sàn, dầm, cột và cầu thang ngoài các cụm trên, chỉ có hình khối hiện có. Các cấu kiện thuộc Đơn nguyên 3 ở mép tiếp giáp không đưa sang file Đơn nguyên 4.
- Tờ đối chiếu: [KC-00C phân đơn nguyên](../../CVA-Ban-ve/01-Chung/KC-00C_Mat-bang-phan-giai-doan-du-an.png), [KC-09 mặt bằng móng](../../CVA-Ban-ve/03-Mong/KC-09_Mat-bang-mong-YA1p-YA5.png), [KC-17 chi tiết M4-1](../../CVA-Ban-ve/03-Mong/KC-17_Dai-M4-1-M4-1A-M4-1B.png), [KC-22 mặt bằng dầm móng](../../CVA-Ban-ve/04-Dam-tuong-mong/KC-22_Dam-mong-YA1p-YA5.png) và [KC-59 kết cấu sàn tầng 2](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-59_Mat-bang-ket-cau-san-tang-2-truc-ya1-truc-ya5.png).

Mô hình chỉ dùng để xem và đối chiếu; khi thi công phải dùng hồ sơ CAD được duyệt. Chưa xác nhận từng thanh về chiều dài cắt/uốn, nối chồng, neo, lớp bảo vệ hay va chạm tại nút.

## Toàn hầm ĐN4 — chỉ dùng giằng ngang 1.150 mm

[Bản SolidCraft](DN4-Ham-Giang-1150/DN4-Ham-Giang-1150.sc) · [Đối chiếu dầm 015_1](DN4-Ham-Giang-1150/Doi-chieu-015.png) · [Mặt bằng](DN4-Ham-Giang-1150/Mat-bang.png) · [Excel](DN4-Ham-Giang-1150/Vat-tu-DN4-Giang-1150.xlsx) · [Phạm vi và 106 vùng chờ](DN4-Ham-Giang-1150/README.md)

Bản này ưu tiên chống dầm trước khi bố trí lưới sàn. Đã dựng 923 chân, không dùng giằng bù. Chỉ dùng để đối chiếu hình học; **chưa chống kín toàn hầm, không dùng thi công**.

## Tầng hầm ĐN4 — 4 ô góc XA5–XA7 / YA3–YA5

[Bản SolidCraft 4 ô](DN4-He-chong-ham/DN4-Ham-4-o-XA5-XA7.sc) · [Phối cảnh](DN4-He-chong-ham/4-o-Phoi-canh.png) · [Giao dầm tại sàn hạ cốt](DN4-He-chong-ham/4-o-Giao-dam.png)

Sàn T1, dầm, cột, nền hầm và sàn hạ cốt vẫn hiện. Trong **Named Views**, chọn **03** để xem nút giao hoặc **04** để xem góc XA7–YA5. Tại nút giao chỉ giữ bê tông chung một lần. Bản 4 ô không thay file hoặc bảng vật tư toàn hầm.

- **Chống sàn:** 19 cụm, 134 chân. Cây đứng ghép **2.500 + 500 mm**, bước tim các nhịp **520–1.226 mm** (tùy phương và vị trí; xem sheet `Cum giao`).
- **Chống dầm:** 23 cụm, 188 chân, gồm 98 cây **2.500 mm** và 90 cây **2.700 mm**. Mỗi cụm có hai hàng trụ, giằng ngang hai phương tại ba cao độ và giằng chéo biên; không có chân đứng riêng. Chưa bố trí hai đoạn ở dầm `032_1` (giáp thang) và `015_1` (giáp giáo sàn hạ cốt); không tính chúng vào vật tư.
- **Màu cây đứng:** tím = **500 mm**; xanh lục = **2.500 mm**; đỏ san hô = **2.700 mm**. Mô phỏng ống Ø48 × 1,8 mm; quy cách thực tế chưa xác nhận. Giằng ngang sàn xanh lam, giằng ngang dầm cam.
- **Kích chân và kích U:** khoảng từ mặt kê đến đầu ống / từ đầu ống đến mặt tựa xà lần lượt **91–191 mm** mỗi đầu (nằm trong dải 50–200 mm). Phần ty lộ giữa đai ốc và bản kích trong mô hình **51–151 mm**. Không suy ra hành trình cho phép của kích L50 từ số đo này.
- [Excel có công thức](DN4-He-chong-ham/Vat-tu-4-o-XA5-XA7.xlsx) · [CSV vật tư](DN4-He-chong-ham/Vat-tu-4-o-XA5-XA7.csv) · [CSV quy đổi phôi xà gồ 1,5 / 3 m](DN4-He-chong-ham/Quy-doi-xa-go-4-o.csv). Excel có dữ liệu CAD, tọa độ/cao độ từng kích, bước tim từng cụm, quy đổi xà gồ và các đoạn chờ.

Đã mở lại mô hình và kiểm tra hình học: 4.694 khối kín, không phát hiện giao thể tích giáo–BTCT hoặc giữa các chi tiết giáo. **Chưa kiểm toán ổn định, tải trọng, nền kê, neo và hành trình kích; không dùng để đặt hàng hay thi công.**

## Tầng hầm ĐN4 — tách hệ chống sàn và chống dầm

[Mô hình SolidCraft](DN4-He-chong-ham/DN4-He-chong-ham.sc) · [Mặt bằng](DN4-He-chong-ham/Mat-bang.png) · [Nút dầm–sàn](DN4-He-chong-ham/Nut-dam-san.png) · [Tọa độ, thống kê và giới hạn](DN4-He-chong-ham/README.md)

Bản độc lập: 845 chân sàn màu xanh, 986 chân dầm màu cam, không dùng chung trụ. Còn 23 vùng chờ ngoài phạm vi dốc và thang. **Chưa tính duyệt, không dùng thi công.**

## Giáo nêm Đức Hòa — toàn tầng hầm Đơn nguyên 4 (bản lưới chung)

[Mô hình SolidCraft](DN4-Giao-nem-Duc-Hoa-Tang-ham.sc) · [Mặt bằng giáo tầng hầm](DN4-Giao-nem-Duc-Hoa-Tang-ham-Mat-bang.png) · [Phối cảnh toàn khung](DN4-Giao-nem-Duc-Hoa-Tang-ham-Phoi-canh.png) · [Thống kê và tọa độ từng vị trí](DN4-Giao-nem-Duc-Hoa-Tang-ham-Thong-ke.csv)

- Rải trên phần sàn hầm phẳng cốt **−3,600 m** bên dưới dầm–sàn tầng 1, phủ các khu của Đơn nguyên 4 thay vì chỉ hai ô mẫu. Chừa dốc, hai cụm cầu thang, nắp hố ga, cột/vách và lỗ mở theo hình học của [bản khung BTCT](DN4-Khung-be-tong.sc). Bước tim **1.226 mm** lấy theo hình học của [ô giáo Đức Hòa](../Giao-nem-Duc-Hoa/Giao-nem-Duc-Hoa.sc), không phải quy cách lắp đặt do nhà cung cấp xác nhận.
- **745 vị trí**, tạo thành **617 ô lưới kín**; **1.137 đoạn cây đứng** (12 × 2.000, 615 × 2.500, 118 × 2.700 và 392 × 500 mm), **4.079 thanh ngang 1.150 mm**, **745 kích chân L50** và **745 kích đầu L50**. Ô lưới dùng chung thanh và trụ, không phải 617 bộ giáo độc lập.
- Góc mở **00 · Toàn khung DN4 và giáo tầng hầm** hiển thị đủ các tầng, gồm dầm, cột, sàn và mái như bản khung nguồn (cọc móng vẫn ẩn theo mặc định). Chỉ tầng hầm có giáo. Trong **Browser**, bật/tắt nhóm **Giáo nêm Đức Hòa — tầng hầm** hoặc từng khu. Để xem riêng lưới giáo, bật mặt cắt **Tầng hầm DN4 · cắt tại Z +0,020 m**, ẩn sàn tầng 1 bằng **Named Selections**, rồi mở góc **Giáo hầm 02 · Mặt bằng rải giáo**.
- Mở lại kiểm tra **11.166 khối kín**; khối giáo không chồng hình bao 3D với phần BTCT. Khoảng hở **50–300 mm** từ đỉnh kích tới đáy BTCT theo mô hình, không phải hành trình kích. Chưa dựng xà gồ, ván khuôn, giằng chéo, neo hay lối tiếp cận; chưa kiểm tra nền kê, tải trọng, ổn định hoặc khả năng lắp ghép. **Chỉ dùng để xem và dự trù sơ bộ, không dùng để đặt hàng hay thi công.**

## Dàn giáo tầng hầm — hai ô XA5–XA6 / YA3–YA5

### Phương án hiện tại — khung chính cao 2,50 m

[Mô hình SolidCraft H2500](DN4-Giao-ham-2-o-H2500.sc) · [Mặt bằng ghi khoảng hở và phối cảnh](DN4-Giao-ham-2-o-H2500.png) · [Bảng đếm 64 vị trí CSV](DN4-Giao-ham-2-o-H2500-Thong-ke.csv)

- 64 khung chính 1.150 × 1.150 × 2.500 mm, giữ nguyên vị trí theo tâm: ô A 30, ô B 34. Mặt kê −3,600 m, đỉnh khung chính −1,100 m. Dải B01 qua trục YA4 120 mm, chỉ tính ở ô B. Khe 2 mm giữa các dải chưa xét dung sai thực tế.
- **Chưa chốt phần bù.** Dưới dầm còn 500 mm (23 vị trí), 600 mm (23) hoặc 750 mm (3). Dưới sàn còn 980 mm (15); nhóm 07 màu tím thử ghép DG-43 cao 900 mm, chỉ còn 80 mm. Tắt nhóm 07 để xem riêng 64 khung chính. Khoảng hở đo tới kết cấu thấp nhất trên hình bao từng khung, chưa trừ kích, xà gồ và ván khuôn. Chưa xác nhận tồn kho, khả năng lắp ghép, tải trọng hoặc ổn định. Chỉ dự trù sơ bộ, không dùng đặt hàng hoặc thi công.

### Phương án cũ để so sánh — ba tầng 0,90 m

[Mô hình SolidCraft](DN4-Giao-ham-2-o.sc) · [Mặt bằng đánh số và phối cảnh](DN4-Giao-ham-2-o.png) · [Bảng đếm theo vị trí CSV](DN4-Giao-ham-2-o-Thong-ke.csv)

- Dùng một cỡ [DG-43](../Dan-giao-16-mau.sc), phủ bì 1.150 × 1.150 × 900 mm. Ô A (YA3–YA4) 30 vị trí, ô B (YA4–YA5) 34 vị trí. Mỗi vị trí 3 tầng, tổng 192 khung. Dải B01 qua trục YA4 120 mm, tính một lần theo tâm ở ô B. Mã trên ảnh khớp cột **Vị trí** trong CSV; tọa độ theo `Don-nguyen-04.sc`.
- Mở **Named Views → 02 · Mặt bằng** và ẩn nhóm **03 · Dầm tầng 1** để nhìn rõ lưới. Nhóm **04 · Sàn tầng 1** ẩn mặc định. Hình bao cột, dầm và sàn lấy theo phạm vi hai ô trong mô hình gốc, đối chiếu [KC-33](../../CVA-Ban-ve/06-Cot/KC-33_Tang-ham-truc-ya1-truc-ya5-mat-bang-cot.png) và [KC-58](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-58_Mat-bang-ket-cau-san-tang-1-truc-ya1-truc-ya5.png).
- **Chỉ đếm khung sơ bộ, không dùng đặt hàng hoặc thi công.** Khe giữa dải chỉ 2 mm trên mô hình. Từ mặt kê −3,600 m đến đỉnh khung −0,900 m là 2,70 m. Còn hở 300–550 mm tới dầm và 780 mm tới sàn; đây không phải độ mở kích. Chưa tính kích, xà gồ, ván, giằng liên kết, lối đi và dung sai; chưa kiểm tra tải trọng, ổn định hay khả năng lắp dựng.

## Giáo nêm — cụm bốn ô tầng 1

- [Mô hình SolidCraft có ghi chú](DN4-Giao-nem-4-o-tang-1-Ghi-chu.sc) · [Bảng vật tư chi tiết CSV](DN4-Giao-nem-4-o-Vat-tu.csv) · [Phối cảnh có móng](DN4-Giao-nem-4-o-tang-1.png) · [Ảnh mặt bằng rải giáo](DN4-Giao-nem-4-o-mat-bang.png). [Bản SolidCraft chưa thêm ghi chú](DN4-Giao-nem-4-o-tang-1.sc) được giữ nguyên.
- Phạm vi **XA4–XA6 / YA3–YA5**, lấy bốn ô kết cấu liền kề, không dựng tường ngăn phòng. Giáo kê trên sàn tầng 1 **±0.000**, chống dầm–sàn tầng 2 **+4.200**. Hình khối bê tông lấy từ `Don-nguyen-04.sc` và cắt theo phạm vi ô mẫu; giữ cột, dầm–sàn hai tầng, 9 đài cọc, 6 đoạn dầm móng và 54 cọc. Không đưa cốt thép vào bản này. Các cọc được ẩn theo mặc định; bật nhóm **02 · Cọc BTCT** để xem đủ chiều dài.
- 179 vị trí cây đứng, ghép từ các đoạn **1.700 / 1.500 / 1.200 / 1.000 / 500 mm**. Xà gồ chính **50 × 100 mm**, xà gồ phụ **50 × 50 mm**; hình hộp thể hiện kích thước ngoài, chưa thể hiện chiều dày thành. Đo kiểm trong SolidCraft xác nhận các cỡ đoạn đứng và hai tiết diện hộp. Kiểm tra 3D không phát hiện giao cắt giữa giáo/ván khuôn và phần bê tông tham chiếu.
- Hồ sơ đối chiếu: [KC-09 mặt bằng móng](../../CVA-Ban-ve/03-Mong/KC-09_Mat-bang-mong-YA1p-YA5.png), [KC-22 dầm móng](../../CVA-Ban-ve/04-Dam-tuong-mong/KC-22_Dam-mong-YA1p-YA5.png), [KC-58 tầng 1](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-58_Mat-bang-ket-cau-san-tang-1-truc-ya1-truc-ya5.png) và [KC-59 tầng 2](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-59_Mat-bang-ket-cau-san-tang-2-truc-ya1-truc-ya5.png).

Bản SolidCraft có bốn ghi chú về cao độ, thống kê giáo, xà gồ–ván và móng. Chiều cao tầng **4,200 m** là từ mặt sàn kê giáo đến mặt sàn trên; khoảng từ sàn kê tới đáy sàn là **4,080 m**, tới đáy dầm là **3,600 m** hoặc **3,700 m**. CSV đếm theo hình học đã đo: **537 đoạn cây đứng**, **1.316 thanh ngang**, **48 giằng**, **179 bộ chân kích** và **179 bộ kích đầu**. Chiều dài thanh ngang và giằng là theo mô hình, không phải quy cách đặt hàng; tai nêm minh họa không tính thành bộ phụ kiện mua riêng.

**Số liệu dùng để dự trù sơ bộ cho đúng cụm bốn ô này, không dùng để đặt hàng hoặc thi công.** Chưa quy đổi cây thương phẩm, kg thép hay hao hụt; cần đối chiếu catalogue, chiều dày hộp, điều kiện chịu lực và ổn định trước khi chốt.

## Hai ô mẫu rải giáo Ringlock và giáo nêm

Hai phương án độc lập trên cùng một ô sàn tầng 2, **XA4–XA5 / YA3–YA4**, đối chiếu [KC-59](../../CVA-Ban-ve/07-Mat-bang-ket-cau/KC-59_Mat-bang-ket-cau-san-tang-2-truc-ya1-truc-ya5.png) và mô hình `Don-nguyen-04.sc`. Mỗi phương án có lưới 7 × 7 cây đứng; không rải hết Đơn nguyên 4.

| Phương án | Mô-đun ngang minh họa (mm) | SolidCraft | Ảnh xem nhanh |
|---|---|---|---|
| Ringlock | 600 và 1.200 | [Mô hình](DN4-O-mau-Ringlock.sc) | [PNG](DN4-O-mau-Ringlock.png) |
| Giáo nêm | 600, 900 và 1.200 | [Mô hình](DN4-O-mau-Giao-nem.sc) | [PNG](DN4-O-mau-Giao-nem.png) |

Bản mẫu giữ đúng tọa độ và hình bao bốn cột **C4-6, 600 × 400 mm** trong phạm vi tầng mẫu, không đưa cốt thép hoặc kết cấu thép từ mô hình gốc vào. Trong **Browser**, ẩn nhóm **Dầm và sàn tầng 2** và **Ván đáy và xà gồ** rồi chọn **Named Views → 02 · Mặt bằng lưới** để xem cách rải. Kiểm tra 3D cả hai mẫu không phát hiện giao cắt giữa phần giáo/ván khuôn và hình bao bê tông tham chiếu.

Bố trí tham khảo [video sxCAD](https://www.youtube.com/watch?v=evr7nbjxp9Q&t=212s). Các nút Ringlock và tai nêm được vẽ giản lược, chưa đối chiếu catalogue. **Chỉ để duyệt cách bố trí, không dùng để thi công hoặc bóc khối lượng**; chưa kiểm tra chịu lực, ổn định, cấu tạo liên kết và kích thước theo nhà cung cấp.

## Bản minh họa giáo chống bên trong nhà (trước khi rải mô-đun)

Mở [mô hình có giáo chống](DN4-Giao-chong-trong-nha.sc) hoặc [ảnh tổng thể](DN4-Giao-chong-trong-nha.png). Trong **Browser**, mở nhóm **GIÁO CHỐNG TRONG NHÀ — MINH HỌA** để bật/tắt từng tầng. Cây chống màu cam, thanh ngang và giằng màu xanh. Cọc móng chỉ được ẩn ở góc xem mặc định; file gốc không thay đổi.

Bản minh họa có 41 khung dưới sàn và 428 cây chống riêng dưới dầm, từ sàn hầm đến sàn tum, cộng nhóm chống dưới dầm mái. Không có giàn giáo ngoài nhà. Kiểm tra hình học trong SolidCraft không phát hiện giao cắt giữa giáo và mô hình kết cấu hiện trạng; các khung được đặt tránh vùng cầu thang, đường dốc và các lỗ mở đã xác định.

**Không dùng để thi công hoặc bóc khối lượng.** Vị trí, khoảng cách và tiết diện chỉ để minh họa; chưa kiểm tra tải trọng, ổn định, nền kê, liên kết hoặc trình tự lắp và tháo giáo.
