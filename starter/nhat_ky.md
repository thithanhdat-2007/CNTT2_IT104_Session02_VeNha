# Nhật ký giữ - sửa - loại bỏ: phần mở rộng "Câu hỏi thường gặp"

Chỉ làm tệp này nếu bạn làm phần mở rộng (mục 6 của đề). Đặt tệp cạnh `index.html`, trong thư mục `starter`.
Mỗi dòng là một đoạn mã do AI viết mà bạn đã soát. Ít nhất 3 dòng, trong đó ít nhất 1 dòng "Sửa" hoặc "Loại bỏ" nếu AI viết điều không hợp phạm vi của buổi (nếu không thấy điều phải sửa, ghi rõ bạn đã kiểm bằng cách nào).
Cột bằng chứng ghi điều công cụ báo hoặc số đo bạn đọc được: tên mục của script, thông báo của trình kiểm W3C, điều thấy ở Thẻ Elements.

| Đoạn mã AI viết | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| Tiêu đề của mục "Câu hỏi thường gặp" | Giữ | Cùng cấp với mục "Đăng ký" | Script: mục "Dàn ý của trang khớp với đề" đạt |
| Thẻ `<section>` bọc cả mục "Câu hỏi thường gặp" | Loại bỏ | `<section>` là thẻ bố cục ngữ nghĩa, buổi này chưa học | Script báo mục "Chỉ dùng thẻ đã học ở buổi này" chưa đạt: "`<section>` ở dòng 95 chưa học ở buổi này." Sau khi bỏ thẻ, script báo 35/35 mục đạt |
| Mỗi câu hỏi viết bằng `<details>` và `<summary>` | Sửa | Mục 6 của đề yêu cầu mỗi câu hỏi là một mục con kèm một đoạn trả lời, nên đổi thành `<h3>` và `<p>` | Sau khi sửa, script báo mục "Đúng một h1, cấp tiêu đề không nhảy bậc" và "Dàn ý của trang khớp với đề" đạt |
| Ba đoạn trả lời trong `<p>` | Giữ | Mỗi câu trả lời là một đoạn văn, nội dung lấy từ trang | W3C báo "The document validates according to the specified schema(s).", không có lỗi hay cảnh báo |

## Câu lệnh đã gửi cho AI

Thêm vào index.html mục "Câu hỏi thường gặp" đặt sau mục "Đăng ký" và trước đường kẻ ngang cuối trang, gồm 3 câu hỏi về giải chạy, mỗi câu hỏi là một mục con kèm một đoạn trả lời. Chỉ dùng HTML đã học ở Session 01.
