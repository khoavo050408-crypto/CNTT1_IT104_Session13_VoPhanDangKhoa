# Lựa chọn kỹ thuật và lý do

## 1. Cách dựng lưới dự án (1, 2, 4 thẻ mỗi dòng)

Mình dùng `display: flex`, `flex-wrap: wrap` và `flex` theo tỷ lệ phần trăm cho `.project-card` (`1 1 100%` ở khung gốc, `1 1 46%` từ 768 px, `1 1 22%` từ 1024 px). Lý do: quy định môn cấm CSS Grid và `float`, đồng thời không dùng `calc()` nên tỷ lệ phần trăm kết hợp `gap` giúp thẻ giãn kín hàng theo số lượng dự án. Mình kiểm bằng DevTools ở 390 px (1 thẻ/dòng), 768 px (2 thẻ/dòng) và 1280 px (4 thẻ/dòng).

## 2. Cách đặt điểm ngắt và thứ tự viết

Mình viết quy tắc gốc cho điện thoại 390 px trước, sau đó đặt đúng hai khối `@media (min-width: 768px)` và `@media (min-width: 1024px)` ở cuối `css/style.css`. Lý do: bám sát bản bàn giao thiết kế ưu tiên điện thoại trước, tránh `max-width` trong truy vấn và chỉ đổi bố cục ở hai mốc chuẩn. Mình kiểm bằng cách kéo bề rộng từ 320 px tới 1400 px.

## 3. Cách căn giữa vùng nội dung và giữ trang không cuộn ngang

Mình dùng `.container` với `width: 100%`, `max-width: 1152px`, `margin: 0 auto`, đệm ngang 16 px trên điện thoại và 32 px từ 768 px, kết hợp `box-sizing: border-box` và `max-width: 100%` cho `img`. Lý do: giữ vùng nội dung nằm giữa và không tràn ngang khi đổi kích thước. Mình kiểm qua DevTools Computed ở 1280 px và quét cuộn ngang từ 320 px tới 1400 px.
