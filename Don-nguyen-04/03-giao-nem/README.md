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
| [`02-Tang-1/Cop-pha-Tang-1.csv`](02-Tang-1/Cop-pha-Tang-1.csv) | Chi tiết diện tích cốp pha từng cấu kiện tầng 1 (chưa dựng file giáo `.sc` tầng 1). |
| [`Tong-hop-cop-pha-Ham-va-Tang-1.csv`](Tong-hop-cop-pha-Ham-va-Tang-1.csv) | Tổng hợp cốp pha 12 mm & 18 mm cho hầm + tầng 1, quy đổi tấm 1.220 × 2.440 mm. |
| [`01-Ham/anh/`](01-Ham/anh/) | 8 ảnh mặt bằng, phối cảnh, cận cảnh và đối chiếu cũ–mới. |
| [`_luu-tru/`](_luu-tru/) | Các file lưu trữ cũ (phương án ép cứng giằng 1.150 mm và `.bak`), chỉ giữ để đối chiếu. |

## Tóm tắt tầng hầm (`01-Ham/`)

- **2.294 vị trí chân chống** (`1.344` dầm + `950` sàn), `0` va chạm chân–chân (`min c/c = 175,0 mm`), `0` va chạm cột.
- **Giáo dầm `D`:** 2 hàng đối xứng tim dầm (`600 mm` với dầm 400; `500 mm` với dầm biên 300 trên dải đất dư ~10 cm; `555 mm` với dầm 220). Riêng `DamY_18` dịch về phía tây (`x ≤ 231.500 mm`) tránh dốc hầm `Doc_Ham_001`.
- **Giằng & phụ kiện:** giằng ngang theo nhịp thực `316–1.147 mm` (`8.612` thanh), giằng chéo biên Ø34 minh họa (`2.149` thanh), xà gồ chính 50×100 (`938` thanh), xà gồ phụ 50×50 (`1.347` thanh), ván đáy 18 mm (`1.143,82 m²`).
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

## Làm cho các tầng sau

Dùng skill `.agents/skills/thiet-ke-giao-nem/` với cấu hình JSON riêng cho từng tầng (`T1`, `T2`, `T3`, `T4`, `Tum`, `Mái`).
