# Giáo nêm — Đơn nguyên 4

Thư mục này đã bỏ tiền tố `DN4-` trong tên file để gọn và dễ mở rộng cho các tầng sau (`01-Ham/`, `02-Tang-1/`, `03-Tang-2/`, `04-Tang-3/`, `05-Tang-4/`, `06-Tum-Mai/`).

## Cấu trúc thư mục

| Đường dẫn | Vai trò |
|---|---|
| [`00-Mau-4-o-XA5-XA7/Ham-4-o-XA5-XA7.sc`](00-Mau-4-o-XA5-XA7/Ham-4-o-XA5-XA7.sc) | Bản mẫu 4 ô XA5–XA7 / YA3–YA5 đã duyệt làm chuẩn hình học. |
| [`01-Ham/Giao-nem-Ham.sc`](01-Ham/Giao-nem-Ham.sc) | Mô hình SolidCraft toàn tầng hầm theo đúng quy tắc mẫu 4 ô (1,91 MB). |
| [`01-Ham/Thong-ke-cum.csv`](01-Ham/Thong-ke-cum.csv) | Bảng chi tiết 241 cụm giáo (147 cụm D + 94 cụm S). |
| [`01-Ham/Tong-hop-vat-tu.csv`](01-Ham/Tong-hop-vat-tu.csv) | Tổng hợp vật tư giáo và quy đổi phôi xà gồ 1,5 / 3,0 m. |
| [`01-Ham/Cop-pha-Ham.csv`](01-Ham/Cop-pha-Ham.csv) | Chi tiết diện tích cốp pha từng cấu kiện tầng hầm (18 mm đáy / 12 mm thành & cột). |
| [`01-Ham/Thong-ke-Ham.xlsx`](01-Ham/Thong-ke-Ham.xlsx) | File Excel gộp 3 sheet (`Tong hop vat tu`, `Chi tiet cum`, `Cop pha Ham`). |
| [`01-Ham/anh/`](01-Ham/anh/) | 8 ảnh mặt bằng, phối cảnh, cận cảnh và đối chiếu cũ–mới. |
| [`02-Tang-1/Giao-nem-Tang-1.sc`](02-Tang-1/Giao-nem-Tang-1.sc) | Mô hình SolidCraft toàn tầng 1 → sàn tầng 2 (+4,200 / +4,150 m; 3,40 MB). |
| [`02-Tang-1/Thong-ke-cum.csv`](02-Tang-1/Thong-ke-cum.csv) | Bảng chi tiết 292 cụm giáo tầng 1 (178 cụm D + 114 cụm S). |
| [`02-Tang-1/Tong-hop-vat-tu.csv`](02-Tang-1/Tong-hop-vat-tu.csv) | Tổng hợp vật tư giáo tầng 1 và quy đổi phôi xà gồ 1,5 / 3,0 m. |
| [`02-Tang-1/Cop-pha-Tang-1.csv`](02-Tang-1/Cop-pha-Tang-1.csv) | Chi tiết diện tích cốp pha từng cấu kiện tầng 1 (18 mm đáy / 12 mm thành & cột). |
| [`02-Tang-1/Thong-ke-Tang-1.xlsx`](02-Tang-1/Thong-ke-Tang-1.xlsx) | File Excel gộp 3 sheet (`Tong hop vat tu`, `Chi tiet cum`, `Cop pha Tang 1`). |
| [`02-Tang-1/anh/`](02-Tang-1/anh/) | 8 ảnh mặt bằng, phối cảnh, dốc hầm, mái đón đông, dầm biên nam và sơ đồ lưới. |
| [`Tong-hop-cop-pha-Ham-va-Tang-1.csv`](Tong-hop-cop-pha-Ham-va-Tang-1.csv) | Tổng hợp cốp pha 12 mm & 18 mm cho hầm + tầng 1, quy đổi tấm 1.220 × 2.440 mm. |
| [`Tong-hop-cop-pha-Ham-va-Tang-1.xlsx`](Tong-hop-cop-pha-Ham-va-Tang-1.xlsx) | File Excel 2 sheet (`Tom tat 12mm va 18mm` và `Tong hop chi tiet`) cho hầm + tầng 1. |
| [`_luu-tru/`](_luu-tru/) | Các file lưu trữ cũ (phương án ép cứng giằng 1.150 mm và `.bak`), chỉ giữ để đối chiếu. |

*(Tất cả 7 file `.csv` đang dùng trong thư mục này được lưu dạng `UTF-8 BOM` phân cách bằng `;` để Excel vùng VN/EU tách cột khi mở trực tiếp; luôn dùng các file `.xlsx` nếu mở trên máy vùng US.)*

## Tóm tắt tầng hầm (`01-Ham/`)

- **2.294 vị trí chân chống** (`1.344` dầm + `950` sàn), `0` va chạm chân–chân (`min c/c = 175,0 mm`), `0` va chạm cột.
- **Giáo dầm `D`:** 2 hàng đối xứng tim dầm (`600 mm` với dầm 400; `500 mm` với dầm biên 300 trên dải đất dư ~10 cm; `555 mm` với dầm 220). Riêng `DamY_18` dịch về phía tây (`x ≤ 231.500 mm`) tránh dốc hầm `Doc_Ham_001`.
- **Giằng & phụ kiện:** giằng ngang theo nhịp thực `316–1.147 mm` (`8.612` thanh), giằng chéo biên Ø34 minh họa (`2.149` thanh), xà gồ chính 50×100 (`939` thanh), xà gồ phụ 50×50 (`1.347` thanh), ván đáy 18 mm trong mô hình (`1.138,66 m²`).
- **Cốp pha tổng hợp (`Tong-hop-vat-tu.csv` / `Thong-ke-Ham.xlsx`):** ván **18 mm** `1.350,57 m²` (`454 / 500` tấm `1220×2440`), ván **12 mm** `929,35 m²` (`313 / 344` tấm; chưa gồm thành biên bản nền hầm `45,73 m²` và vách hầm `VH1–VH7` dài `154,81 m` chưa dựng trong 3D).
- **Quy ước màu cây đứng:** tím `500 mm`, xanh dương `2.000 mm`, xanh lục `2.500 mm`, đỏ san hô `2.700 mm`. Giằng ngang `D` màu cam, `S` màu xanh lam.
- **Lưu ý thi công:** `Ho_ga_Nap` có 5 chân (`D095-Z-500` và `S057-Z-120`) đi qua vùng nắp ga; 77 chân hàng ngoài dầm biên đặt trên phần đất dư ~10 cm; mô hình chưa kiểm toán chịu lực, ổn định và hành trình kích thực tế.

## Ảnh xem nhanh (`01-Ham/anh/`)

1. [`01-Mat-bang.png`](01-Ham/anh/01-Mat-bang.png) — Mặt bằng toàn hầm
2. [`02-Phoi-canh.png`](01-Ham/anh/02-Phoi-canh.png) — Phối cảnh tổng thể
3. [`03-Vung-4-o-XA5-XA7.png`](01-Ham/anh/03-Vung-4-o-XA5-XA7.png) — Vùng 4 ô chuẩn XA5–XA7
4. [`04-Can-canh-Ha-cot.png`](01-Ham/anh/04-Can-canh-Ha-cot.png) — Khu hạ cốt −0,550 m và dầm biên
5. [`05-Can-canh-Doc-ham.png`](01-Ham/anh/05-Can-canh-Doc-ham.png) — Dốc hầm và `DamY_18`
6. [`06-Duoi-day.png`](01-Ham/anh/06-Duoi-day.png) — Góc nhìn từ dưới đáy
7. [`07-So-do-luoi.png`](01-Ham/anh/07-So-do-luoi.png) — Sơ đồ lưới kiểm toán 2D
8. [`08-So-sanh-cu-va-moi.png`](01-Ham/anh/08-So-sanh-cu-va-moi.png) — So sánh Demo | Bản cũ 1.150 mm | Bản mới

## Tóm tắt tầng 1 → sàn tầng 2 (`02-Tang-1/`)

- **2.320 vị trí chân chống** (`1.499` dầm + `821` sàn) trên `292` cụm (`178` D + `114` S); `0` va chạm chân–chân (`min c/c = 175,0 mm`), `0` va chạm cột, `0` va chạm đỉnh kích/xà gồ với dầm sâu phía trên; hành trình kích `56–191 mm` (`0` kê gỗ 100 mm).
- **Phân vùng cao độ kê giáo thực tế:**
  - `T1-0` (sàn chính `±0,000 m`): `1.515` chân
  - `RAMP` (trên dốc hầm `Mo_Doc_ham_001`, dốc 15,16%, làm tròn **lên** bội `20 mm` trong khoảng `−3.540..−460 mm`): `291` chân
  - `SAN-450` (sân ngoài phía đông/bắc `−0,450 m` theo `KT-02`, vẽ nền tham khảo màu be — **không** có trong `DN4-Khung-be-tong.sc`): `232` chân
  - `HA-550` (dải hạ cốt tây & nam `−0,550 m`): `203` chân
  - `WC1-50` (ô WC1 hạ cốt `−0,050 m`): `79` chân
- **Giằng & phụ kiện:** `4.764` đoạn cây đứng (`500`: `983`, `1.000`: `1.030`, `1.500`: `175`, `2.000`: `67`, `2.500`: `267`, `2.700`: `2.242`), `10.040` bát nêm, `12.522` giằng ngang (`129` thanh `~1.150 mm` + `12.393` thanh nhịp thực), `2.229` giằng chéo biên Ø34 minh họa, xà gồ chính 50×100 (`1.034` thanh, `1.418,0 md`), xà gồ phụ 50×50 (`1.457` thanh, `4.145,8 md`).
- **Cốp pha tổng hợp (`Tong-hop-vat-tu.csv` / `Thong-ke-Tang-1.xlsx`):** ván **18 mm** `1.099,86 m²` (`370 / 407` tấm `1220×2440`), ván **12 mm** `995,41 m²` (`335 / 368` tấm; chưa gồm cổ bậc cầu thang). Riêng phần ván đáy khung chính 18 mm trong mô hình là `1.022,29 m²` (`D`: `218,25 m²`, `S`: `804,04 m²`), khớp sát với `1.038,66 m²` ở [`Cop-pha-Tang-1.csv`](02-Tang-1/Cop-pha-Tang-1.csv) (lệch `16,37 m²` ~`1,6%` do bỏ qua 2 dầm trong lòng thang `KC59_029_1`/`030_1`, giao cột và khe dải sàn `< 450 mm`).
- **Lưu ý thi công & giới hạn:**
  - Hệ giáo trên dốc hầm (`291` chân) cao `4,5–7,6 m`, cần kê nêm gỗ bù dốc (`0–20 mm` do làm tròn lên) và **kiểm toán ổn định, giằng liên kết chéo/ngang riêng** trước khi thi công.
  - Hai dầm biên nam `KC59_023_1` / `KC59_024_1` (`220×400`) dính sát mặt nam `KC59_022_1` (`400×600`) nên được chống bằng **hàng chân đơn** tại `y = −59.000 mm` (cách hàng nam `KC59_022_1` `190 mm`) để không xuyên đỉnh U-head vào `KC59_022_1`; hiện trường cần **kẹp/giằng ngang liên kết vào tháp `KC59_022_1`**.
  - Các chân trên sân ngoài `−0,450 m` (`SAN-450`) cần đầm chặt và lót đế phân tải.
  - Mở `Giao-nem-Tang-1.sc` trong SolidCraft qua *File → Open*. **Mô hình chỉ kiểm tra hình học — chưa kiểm toán chịu lực, ổn định tổng thể và hành trình kích thực tế.**

## Ảnh xem nhanh (`02-Tang-1/anh/`)

1. [`01-Mat-bang.png`](02-Tang-1/anh/01-Mat-bang.png) — Mặt bằng toàn tầng 1 (khổ ngang)
2. [`02-Phoi-canh.png`](02-Tang-1/anh/02-Phoi-canh.png) — Phối cảnh tổng thể
3. [`03-Vung-4-o-XA5-XA7.png`](02-Tang-1/anh/03-Vung-4-o-XA5-XA7.png) — Vùng 4 ô XA5–XA7, WC1 & lỗ kỹ thuật `1340×480`
4. [`04-Can-canh-Doc-ham.png`](02-Tang-1/anh/04-Can-canh-Doc-ham.png) — Cận cảnh hệ giáo đứng trên dốc hầm 15,16%
5. [`05-Can-canh-Bien.png`](02-Tang-1/anh/05-Can-canh-Bien.png) — Cận cảnh mái đón đông `−0,450 m` & dốc hầm
6. [`06-Duoi-day.png`](02-Tang-1/anh/06-Duoi-day.png) — Góc nhìn từ dưới đáy
7. [`07-So-do-luoi.png`](02-Tang-1/anh/07-So-do-luoi.png) — Sơ đồ lưới kiểm toán 2D
8. [`08-Can-canh-Dam-bien-nam.png`](02-Tang-1/anh/08-Can-canh-Dam-bien-nam.png) — Cận cảnh dầm biên nam `KC59_023/024` & dải `−0,550 m`

## Làm cho các tầng sau

Dùng skill `.agents/skills/thiet-ke-giao-nem/` với cấu hình JSON riêng cho từng tầng (`T1`, `T2`, `T3`, `T4`, `Tum`, `Mái`).
