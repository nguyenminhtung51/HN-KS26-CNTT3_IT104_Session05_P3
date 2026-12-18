
- **Điều kiện đo trên trình duyệt (Chrome DevTools):** Tắt bộ nhớ đệm (*Disable cache*), bật giả lập mạng chậm **Slow 4G**, đo **2 lần** cho mỗi bản (cả 2 lần cho cùng kết quả về phông hiển thị, số tệp phông và thứ tự Waterfall).

## Bảng kết quả đo (Ý 1 & Ý 2)

| Bản | Phông của `h1` / đoạn văn / câu thơ | Số tệp phông | CSS của Google tải trước hay sau `style.css` |
|---|---|---|---|
| `ban-link` | `Merriweather` (mạng) / `Source Sans 3` (mạng) / `Source Sans 3` (mạng, nghiêng giả lập từ bản 400 thường) | 6 tệp `.woff2` | Tải **song song / trước khi `style.css` tải xong** (cùng được gọi từ `<head>` qua `<link>`) |
| `ban-import` | `Merriweather` (mạng) / `Source Sans 3` (mạng) / `Source Sans 3` (mạng, nghiêng giả lập từ bản 400 thường) | 6 tệp `.woff2` | Tải **sau khi `style.css` tải xong** (trình duyệt phải tải và phân tích xong `style.css` mới thấy `@import`) |
| `ban-import-sau` | `Georgia` (cục bộ) / `Arial` (cục bộ) / `Arial` (cục bộ, in nghiêng) | 0 tệp `.woff2` | **Không tải** (lệnh `@import` bị bỏ qua) |
| `ban-moi-kieu` | `Merriweather` (mạng) / `Source Sans 3` (mạng) / `Source Sans 3` (mạng, nghiêng thật) | 9 tệp `.woff2` | Tải **song song / trước khi `style.css` tải xong** (cùng được gọi từ `<head>` qua `<link>`) |

---

## Ý 3. Giải thích chỗ dự đoán lệch số đo & Thông báo của trình kiểm CSS

### 1. Chỗ dự đoán dễ lệch so với số đo thực tế
- **Số tệp phông nhiều hơn số phông khai báo (6 và 9 tệp thay vì 2 hoặc 3 tệp):** Khi đọc mã HTML/CSS, ta thường dự đoán trang chỉ dùng 2 phông (`Merriweather` và `Source Sans 3`) nên chỉ tải 2 tệp (hoặc 3 tệp với `ban-moi-kieu`). Tuy nhiên, trên thực tế đo được **6 tệp** ở `ban-link` / `ban-import` và **9 tệp** ở `ban-moi-kieu`. Nguyên nhân là Google Fonts chia mỗi kiểu chữ thành nhiều tập con theo dải ký tự (`unicode-range`), trong đó văn bản tiếng Việt trên trang sử dụng cả ký tự có dấu tiếng Việt và ký tự Latin mở rộng/cơ bản (`vietnamese`, `latin-ext`, `latin`), nên mỗi kiểu chữ được dùng sẽ kích hoạt tải **3 tệp `.woff2`** thay vì 1 tệp.
- **Sự khác biệt số tệp giữa `ban-link` (6 tệp) và `ban-moi-kieu` (9 tệp):** Dù `ban-moi-kieu` khai báo rất nhiều độ đậm (54 quy tắc `@font-face` trong `document.fonts`), trình duyệt chỉ tải những tệp thực sự được phần tử trên trang sử dụng. Điểm làm `ban-moi-kieu` tải thêm 3 tệp so với `ban-link` là câu thơ trong `blockquote` có `font-style: italic`:
  - Ở `ban-link` (chỉ nhúng `Source Sans 3:wght@400`), trình duyệt dùng luôn bản 400 thường để nghiêng giả lập nên không tải thêm tệp.
  - Ở `ban-moi-kieu` (nhúng cả `Source Sans 3:ital,wght@0,200..900;1,200..900`), trình duyệt tải thêm bộ phông nghiêng thật (*italic*, 3 tệp cho 3 subset).
- **Bản `ban-import-sau` không tải phông web nào (0 tệp):** Dù trong `css/style.css` có dòng `@import`, nhưng do đặt sau khối lệnh `body { ... }`, trình duyệt bỏ qua hoàn toàn quy tắc `@import` đó. Vì vậy Google CSS không được tải và trang rơi về phông dự phòng cục bộ trên máy (`Georgia` cho `h1` và `Arial` cho đoạn văn, câu thơ).

### 2. Thông báo của trình kiểm CSS (W3C CSS Validator) cho `ban-import-sau/css/style.css`

Kết quả khi kiểm tra nội dung `ban-import-sau/css/style.css` bằng W3C CSS Validator:

```text
W3C CSS Validator results for TextArea (CSS level 3 + SVG)
Sorry! We found the following errors (1)
URI : TextArea
8		@import are not allowed after any valid statement other than @charset and @import. @import url('https://fonts.googleapis.com/css2?family=Merriweather:wght@700&family=Source+Sans+3:wght@400&display=swap');
```

---

## Ý 4. Chọn một bản cho câu lạc bộ và hai lý do dựa trên số đo

- **Bản được chọn:** **`ban-link`**
- **Hai lý do dựa trên số đo:**
  1. **Không bị trễ chuỗi tải nối tiếp trên Waterfall:** Kết quả đo ở mạng chậm `Slow 4G` cho thấy `ban-link` bắt đầu tải CSS của Google **song song** với `css/style.css` ngay từ đầu (nhờ thẻ `<link>` và `preconnect` trong `<head>`), trong khi `ban-import` phải chờ `style.css` tải xong hoàn toàn rồi mới bắt đầu gửi yêu cầu lấy CSS của Google. Với người xem dùng mạng 3G chậm ở quê, việc tránh được một vòng chờ nối tiếp giúp chữ hiển thị nhanh hơn rõ rệt.
  2. **Tải ít tệp phông hơn nhưng vẫn đúng thiết kế:** `ban-link` chỉ tải **6 tệp `.woff2`** (đúng `Merriweather` đậm 700 cho tiêu đề và `Source Sans 3` thường 400 cho thân bài), ít hơn 3 tệp so với `ban-moi-kieu` (**9 tệp `.woff2`** do khai báo thừa nhiều độ đậm/nghiêng và kéo thêm bộ variable italic cho `blockquote`). Giảm số lượng tệp tải giúp tiết kiệm băng thông và giảm thời gian tải trang trên mạng di động chậm mà vẫn đảm bảo phông hiển thị đúng ý đồ của câu lạc bộ.
