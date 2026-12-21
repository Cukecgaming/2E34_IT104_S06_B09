# Nhật ký sử dụng AI - Phần mở rộng (S06-B09)

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Cấu trúc `<section id="luu-y">` chứa `<h2>` và `<ul class="note-card">` với 3 thẻ `<li>` | Giữ | Đúng yêu cầu đặt sau mục "Cảm nhận của khóa trước", dùng thẻ ngữ nghĩa và danh sách không thứ tự, không dùng `div` | Trình kiểm W3C báo không lỗi, không cảnh báo |
| Quy tắc `.note-card` (`background-color: #fbeee6; color: #2b2220; padding: 18px 24px; border-left: 5px solid #9e2a2b; border-radius: 10px;`) | Giữ | Tên lớp đúng quy ước, dùng màu trong bảng màu thiết kế và chỉ dùng thuộc tính trong phạm vi bài học | Script `kiem_tra.py`: mục "Chỉ dùng thuộc tính, đơn vị, bộ chọn đã học" đạt; DevTools đo tương phản `#2b2220` trên `#fbeee6` đạt 13,66 : 1 (≥ 4,5 : 1) |
| Thuộc tính `margin-top: 16px;` và `list-style-position: inside;` (nếu AI sinh kèm để canh lề thẻ lưu ý) | Loại bỏ | Đề bài cấm dùng `margin` và các thuộc tính CSS ngoài phạm vi Session 02, 04, 06 | Script `kiem_tra.py` báo vi phạm danh sách thuộc tính bị cấm; sau khi xóa khỏi `css/style.css` thì chạy đạt 100% |

## Câu lệnh đã gửi cho AI

> Hãy viết thêm mục "Lưu ý khi trả áo" đặt ngay sau mục "Cảm nhận của khóa trước" cho trang Áo Tốt Nghiệp Hoa Phượng. Mục này gồm một tiêu đề mục `h2` và một thẻ lưu ý dùng lớp `note-card` chứa danh sách không thứ tự gồm 3 lưu ý (hạn trả, giặt hay không, mất mũ). Chỉ dùng HTML ngữ nghĩa, không dùng `div`, CSS chỉ dùng màu trong bảng màu (`#fffaf5`, `#2b2220`, `#9e2a2b`, `#fbeee6`) và chỉ dùng các thuộc tính `padding`, `border-left`, `border-radius`, `background-color`, `color`; không dùng `margin`, `display`, `!important` hay bộ chọn theo `id`.