# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 10
- **Họ tên:** Nguyễn Thành Thịnh
- **Lớp:** CNTT2
- **Link repository:** https://github.com/thinhris12303-ux/...
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):** Gemini
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:**

## 4.7. Responsive mobile-first

> Chấm trực tiếp trên file rangxinh/css/style.css.

- [x] Ảnh co giãn
- [x] Khối thẻ 1 / 3 / 3 thẻ mỗi hàng
- [x] .hero xếp dọc dưới 768px, cùng hàng từ 768px
- [x] Chân trang xếp dọc dưới 1024px, cùng hàng từ 1024px

## 4.8. Phản biện CSS do AI viết (file ai_goi_y.css)

| Lỗi | Dòng mã gây lỗi | Hậu quả (ở bề rộng nào, thấy gì) | Cách sửa |
|---|---|---|---|
| 1 | `img { width: 100%; height: 300px; }` | Ở mọi bề rộng, ảnh bị cố định chiều cao `300px` và kéo giãn `100%` nên bị méo/vỡ tỉ lệ. | Sửa thành `img { max-width: 100%; height: auto; }`. |
| 2 | `@media (min-width: 768)` | Thiếu đơn vị `px` nên media query không có tác dụng; từ `768px` trở lên `.hero` vẫn xếp dọc và `.card` vẫn chỉ hiển thị 1 thẻ/hàng. | Sửa thành `@media (min-width: 768px)`. |
| 3 | `.card { flex-basis: 33.33%; }` | Từ `768px` trở lên, cộng thêm `gap: 1.25rem` của `.card-list` khiến tổng chiều rộng 3 thẻ vượt quá `100%`, làm thẻ thứ 3 bị rớt xuống hàng dưới (chỉ còn 2 thẻ/hàng). | Sửa thành `flex-basis: 31%;`. |

## 4.9. Kiểm chứng bằng DevTools

### Số đo trang chủ của bạn (DevTools, chế độ thiết bị)

| Bề rộng | Số thẻ trên hàng đầu | Chiều rộng thẻ đầu tiên (px) | Trang có cuộn ngang không |
|---|---|---|---|
| 390px | 1 | (nhập số width trong Computed) | Không |
| 768px | 3 | (nhập số width trong Computed) | Không |
| 1280px | 3 | (nhập số width trong Computed) | Không |

Nếu số đo khác yêu cầu ở Mục 4.7, ghi chỗ sai và nguyên nhân:

Không có sai lệch so với yêu cầu ở Mục 4.7.