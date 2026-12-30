# Nhật ký làm việc với AI (giữ - sửa - loại bỏ)

Mức AI: AI-2 cho phần B (khối Liên hệ, biểu mẫu, chân trang) và phần C (Nâng cao). Mỗi đoạn mã AI viết mà bạn đưa vào trang là một dòng.
Quyết định chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Bằng chứng là thông báo của script, của trình kiểm W3C, hoặc số đo ở một bề rộng cụ thể
(ví dụ "390 px: ô nhập rộng 316 px, cao 47,6 px"). Cần ít nhất 3 dòng, trong đó ít nhất 1 dòng Sửa hoặc Loại bỏ.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| CSS `.contact-layout` chia 1 : 2 (`flex: 1` và `flex: 2`) từ 1024 px | Giữ | Đúng tỷ lệ thông tin - biểu mẫu theo bản thiết kế | 1280 px: hai cột nằm ngang, biểu mẫu rộng gấp đôi |
| CSS ô `input` và `textarea` có `min-height: 44px` và `width: 100%` | Sửa | Bổ sung `min-height: 160px` cho `textarea` để đạt chiều cao khung văn bản | 390 px: ô nhập cao >= 44 px, rộng hết khung biểu mẫu |
| Quy tắc `calc()` trong `flex-basis` của `.skill-item` và `.project-card` | Loại bỏ | Tránh thuộc tính chưa học trong phạm vi môn và đổi sang tỷ lệ phần trăm | `css/style.css` không còn `calc()`, không lỗi W3C CSS |
| `.project-card` dạng cột Flex và `.project-link` có `margin-top: auto` | Giữ | Giữ nút "Xem dự án" sát đáy và thẳng hàng giữa các thẻ cùng dòng | 768 px, 1024 px, 1280 px: hàng nút thẳng đáy |
| Khối `section.journey#hanh-trinh` chuyển 3 mốc sang hàng ngang từ 1024 px | Sửa | Thêm `border-left: 4px solid #0b6e65` đúng bản nâng cao | 390 px: 1 mốc/dòng; 1280 px: 3 mốc/hàng |

