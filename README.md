# Chiến dịch “Giữ lửa tình bạn” — Quy hoạch tuyến tính hai ẩn (Toán 12)

Bài thuyết trình web tương tác (11 slide, chuẩn 16:9, single-file HTML/CSS/JS không cần framework) phong cách **Bright Math Blueprint Atlas** (Bản vẽ Toán học tươi sáng & giấy ô li milimet) cho **Toán 12 — Chuyên đề 2, Bài 3** — lớp **12A12** (chuẩn hóa đơn vị: `nghìn đồng / .000đ`, `giờ`, `trận`, `đv NL`, `điểm`).

## Mở xem trực tiếp (GitHub Pages)
👉 **https://buinhatcuong.github.io/giu-lua-tinh-ban/**

## Điều khiển hiệu ứng theo nhịp thuyết trình (bấm mới chạy!)
Mặc định các hiệu ứng diễn giải sẽ **đứng yên chờ bạn bấm nút** với tốc độ chậm rãi, dễ theo dõi trên lớp:
- **Slide 4 (Hệ BPT):** Bắt đầu ở dạng gốc `15x + 10y ≤ 90` — bấm **`⇄ RÚT GỌN (CHIA 5)`** khi muốn biến đổi sang `3x + 2y ≤ 18`.
- **Slide 6 (Bản đồ OABC):** Bắt đầu trên lưới tọa độ sạch — bấm **`▶ VẼ TỪNG BƯỚC`** để tự vẽ thong thả (`d₁ → d₂ → miền OABC → 4 đỉnh`, 1,6s/bước), hoặc tự bấm lần lượt **`1 → 4`**.
- **Slide 7 (Bàn tác chiến):** Bắt đầu ở `O(0; 0)` — bấm **`▶ QUÉT TỰ ĐỘNG`** để quét mượt `4,5s` qua `O → A → C → B(4; 3)` kèm tia sáng vàng (hoặc kéo điểm/thanh trượt trực tiếp).
- **Slide 8 (So sánh 4 phương án):** So sánh rõ ràng nghĩa thực tế, phép tính điểm kèm thanh tỉ lệ, tiền & năng lượng — bấm **`▶ SO SÁNH LẦN LƯỢT`** (`1,55s/đỉnh`) hoặc bấm thẳng vào thẻ bất kỳ để chạy lại số & thanh điểm.
- **Slide 9 (Đại thắng):** Bấm **`✦ PHÁO SÁNG CHÚC MỪNG`** dưới `B(4; 3)` để bắn tia sáng vàng đúng lúc chốt bài, kèm sticker **`STONKS ↑ +17 ĐIỂM`**.
- **Meme TikTok Việt Nam cỡ lớn & TỰ BUNG theo nhịp (`M` / nút `MEME`):** 10 meme Việt Nam lưu trong `memes/` hiển thị to rõ trên Slide 3, 5, 7, 9, 10, 11 và **tự động bung phóng to 680px kèm thanh đếm ngược vàng** sau mỗi tình huống chốt:
  - **Slide 4:** Bấm `⇄ RÚT GỌN (CHIA 5)` → chờ `0,9s` → tự bung *“Ủa sao tự nhiên dễ hỉu?!”* (`2,9s`).
  - **Slide 6:** `▶ VẼ TỪNG BƯỚC` vẽ xong đủ 4 đỉnh → chờ `0,85s` → tự bung *“Ủa đỉnh nào max vậy?!”* (`3,0s`).
  - **Slide 7:** `▶ QUÉT TỰ ĐỘNG` chạm `B(4; 3) = 17` → chờ `0,95s` → tự bung *“Đỉnh nóc, kịch trần!”* (`3,4s`); kéo điểm **vượt miền nghiệm** → chờ `0,55s` → tự bung *“Cháy túi, sập nguồn!”* (`2,8s`).
  - **Slide 8:** `▶ SO SÁNH LẦN LƯỢT` chốt xong `B(4; 3)` → chờ `1,0s` → tự bung *“B(4; 3) vô địch — 17 điểm!”* (`3,2s`).
  - **Slide 9:** Sau khi số nhảy & pháo sáng nổ → tự bung *“Đỉnh nóc, kịch trần!”* (`3,1s`), hoặc bấm `✦ PHÁO SÁNG` (`0,65s → 3,2s`).
  - **Slide 10:** Chọn đáp án → bung thẻ phản ứng ngay giữa màn hình.
  - **Slide 11:** Sau khi thẻ cảm ơn ổn định → chờ `2,4s` → tự bung *“Vỗ tay cho 12A12!”* (`3,4s`).
  - Mở thủ công (bấm vào meme, **`⤢ BUNG MEME`**, nút **`MEME`**, hoặc phím **`M`**) sẽ giữ mở đến khi bạn bấm đóng / nhấn **`M`** hoặc **`Esc`**.
- **Số nhảy sinh động:** Số cuộn nối tiếp kèm nhún nhẹ + lóe sáng vàng khi chạm mốc, điểm Slide 7 bật nảy khi đổi, thanh điểm Slide 8 trượt lại khi bấm từng thẻ.
- **Slide 10 (Thử thách chiến thuật):** Bảng điểm `0/2 → 2/2`, đồng hồ đếm ngược `30s`, nút **Gợi ý**, **50/50**, **Làm lại**, nhãn `A/B/C/D`, giải thích chi tiết theo từng đáp án sai/đúng, đóng dấu `ĐÚNG RỒI ✓` và bắn tia sáng đúng tâm nút.
- **Chế độ tự động chuyển cả bài (`▶` trên góc phải hoặc phím `A`):** Khi bật lên mới tự chạy lần lượt mọi hiệu ứng + chuyển slide thong thả (8–11,5 giây/slide). Bấm thao tác bất kỳ sẽ dừng ngay.

## Phím tắt khi thuyết trình
- `→` / `↓` / `Space`: Slide tiếp · `←` / `↑`: Slide trước · `Home` / `End`: Đầu / Cuối
- `A`: Bật/tắt tự động chuyển cả bài · `M`: Bung/đóng meme lớn · `F`: Toàn màn hình
- `E` (hoặc rê góc trên trái): Sửa chữ trực tiếp (tự lưu `localStorage`)
- Thêm `?slide=6` hoặc `#slide=6` ở cuối URL để mở thẳng slide bất kỳ.
