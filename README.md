# Chiến dịch “Giữ lửa tình bạn” — Quy hoạch tuyến tính hai ẩn (Toán 12)

Bài thuyết trình web tương tác (11 slide, chuẩn 16:9, single-file HTML/CSS/JS không cần framework) phong cách **Bright Math Blueprint Atlas** (Bản vẽ Toán học tươi sáng & giấy ô li milimet) cho **Toán 12 — Chuyên đề 2, Bài 3** — lớp **12A12** (chuẩn hóa đơn vị: `nghìn đồng / .000đ`, `giờ`, `trận`, `đv NL`, `điểm`).

## Mở xem trực tiếp (GitHub Pages)
👉 **https://buinhatcuong.github.io/giu-lua-tinh-ban/**

## Hiệu ứng tự động & tối ưu hóa 60fps
- **Tự động trình diễn trong từng slide (không cần bấm nút):**
  - **Slide 4:** Tự hiện dạng gốc (`15x + 10y ≤ 90`) rồi tự rút gọn có hiệu ứng nhấn sáng sang `3x + 2y ≤ 18`.
  - **Slide 6:** Tự dựng lần lượt từng bước `d₁` → `d₂` → tô `MIỀN NGHIỆM OABC` → bật 4 đỉnh & radar `B(4; 3)`.
  - **Slide 7:** Tự quét mượt đường mục tiêu `2x + 3y = k` (`0 → 17` bằng `requestAnimationFrame`) rồi chốt đỉnh `B(4; 3)` kèm tia sáng vàng.
  - **Slide 8:** Tự chạy đèn spotlight lần lượt qua 4 đỉnh `O → A → C → B(4; 3)`.
  - **Slide 9:** Vòng thước đo góc xoay chậm quanh ngôi sao `B(4; 3)` + vòng tia sáng vàng tỏa ra.
  - **Slide 10 (Thử thách chiến thuật):** Bảng điểm `0/2 → 2/2`, đồng hồ đếm ngược `30s`, nút **Gợi ý**, **50/50**, **Làm lại**, nhãn `A/B/C/D`, giải thích chi tiết theo từng đáp án sai/đúng, hiệu ứng rung/nảy, đóng dấu `ĐÚNG RỒI ✓` và bắn tia sáng đúng tâm nút!
  - *(Chạm bất kỳ nút, thanh trượt hay kéo điểm nào sẽ nhường quyền điều khiển ngay lập tức cho người thuyết trình.)*
- **Chế độ tự động chuyển cả bài (`▶` trên góc phải hoặc phím `A`):** Tự chuyển slide theo thời lượng riêng cho từng slide, kèm thanh đếm ngược vàng mượt ở cạnh trên timeline. Tự dừng khi người thuyết trình thao tác.
- **Tối ưu hiệu năng GPU:** Bỏ `filter: blur` trên slide 1920×1080, chỉ bật `will-change` khi đang chuyển cảnh, `contain: layout style` cho từng slide, tự tạm dừng animation ngoài màn hình, canvas hạt `+`/`○` tự **ngủ** trên slide sáng khi không có tia sáng, timeline chạy bằng `transform: scaleX / translate3d` thay cho `width/left`.

## Phím tắt khi thuyết trình
- `→` / `↓` / `Space`: Slide tiếp · `←` / `↑`: Slide trước · `Home` / `End`: Đầu / Cuối
- `A`: Bật/tắt tự động chuyển slide · `F`: Toàn màn hình
- `E` (hoặc rê góc trên trái): Sửa chữ trực tiếp (tự lưu `localStorage`)
- Thêm `?slide=6` hoặc `#slide=6` ở cuối URL để mở thẳng slide bất kỳ.
