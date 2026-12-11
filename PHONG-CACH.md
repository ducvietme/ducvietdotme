# Phong cách giao diện ducviet.me (lấy cảm hứng từ lam.work)

Mọi màu và kích thước nằm ở đầu thẻ <style> trong index.html (khối :root). Đổi ở đó là cả trang đổi theo.

## Màu
| Tên | Mã | Dùng cho |
|---|---|---|
| --bg | #f9fafb | Nền trang (có lưới ô 24px rất mờ) |
| --paper | #ffffff | Nền thẻ |
| --ink | #0a0a0a | Chữ chính, viền, khối đen |
| --ink-soft | #3a3a3a | Chữ đoạn văn |
| --ink-muted | #5f5f5f | Chữ phụ, chân trang |
| --red | #c80000 | Điểm nhấn: bóng đổ, chữ nổi bật, nhãn mục |
| --accent | #ffd43b | Vàng: chữ trên nút đen, hiệu ứng khi rê chuột |

## Chữ
- Tiêu đề, nút, nhãn: VT323 (chữ pixel, có tiếng Việt), viết HOA.
- Đoạn văn: Be Vietnam Pro 400/500/700.
- Font tự chứa trong thư mục fonts/, không gọi Google Fonts (tải nhanh hơn).

## Khối mẫu
- Viền: 3px đen, không bo góc.
- Bóng đổ cứng, không mờ: 6–8px đen hoặc đỏ. Rê chuột: khối nhích lên 3px, bóng dài ra và đổi màu.
- Thẻ có 2 kiểu: nền trắng (.card) và nền đen (.card.alt).
- Vạch ngăn cách răng cưa đen đỏ: <div class="dither"></div>
- Nhãn mục: <p class="label px">Tên mục</p> rồi <h2 class="section-title px">...</h2>
- Thêm class "px" cho chữ nào muốn kiểu pixel.

## Thêm nội dung mới
Copy một khối <section> có sẵn, đặt sau vạch .dither, đổi chữ là xong.
