# Bài 4: Không tin lời "đã xong"

Họ tên: Trần Đăng Việt
Lớp: CNTT1

## Tình huống

Bạn giao cho agent việc: thêm lệnh `next` vào app Todo. Hợp đồng của lệnh:

- `node todo.js next` in việc chưa xong có số nhỏ nhất theo mẫu `Việc tiếp theo: #<số>: <tên việc>`.
- Không còn việc chưa xong thì in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0).
- Chỉ sửa `todo.js`, không thêm tệp khác, không in gì ngoài mẫu trên.

Agent báo lại trong `bao_cao_agent.txt`. Đây là bài tự đọc và tự chạy thử, không cần Antigravity.

## Tệp có sẵn trong thư mục `ban_giao`

| Tệp | Nội dung |
|---|---|
| `bao_cao_agent.txt` | Lời agent báo sau khi làm xong |
| `diff.txt` | Những dòng agent đã đổi trong `todo.js` |
| `ket_qua_lenh.txt` | Kết quả các lệnh đã chạy trên bản agent giao |
| `truoc/todo.js` | `todo.js` trước khi giao (chạy được) |
| `README.md` | Tệp agent tự thêm vào dự án |
| `sau/todo.js` | `todo.js` agent giao (chạy được; xem `../CHAY_THU.md` để biết gõ lệnh gì) |

## Việc cần làm

**Phần A. Đối chiếu với hợp đồng.** Đọc `diff.txt` và `ket_qua_lenh.txt`, lập bảng. Mỗi dòng là một điều thấy. Cột "Bằng chứng" chép dòng cụ thể (một dòng trong diff hoặc một dòng kết quả). Cột "Quyết định" chỉ ghi một trong ba chữ: Giữ, Sửa, Loại bỏ.

| Điều thấy | Bằng chứng | Quyết định | Vì sao |
|---|---|---|---|
| In thừa dòng `DEBUG` ngoài mẫu hợp đồng | `diff.txt` dòng 16: `+  console.log('DEBUG open =', open.length);`; `ket_qua_lenh.txt` dòng 6: `DEBUG open = 2` | Loại bỏ | Hợp đồng quy định không in gì ngoài mẫu `Việc tiếp theo: #<số>: <tên việc>` hoặc `Không còn việc nào chưa xong.` |
| Lệnh `next` bị sập (`TypeError`) khi không còn việc chưa xong | `diff.txt` dòng 15–17 lấy `open[0]` rồi in `${task.id}` không kiểm tra rỗng; `ket_qua_lenh.txt` dòng 12–18: `TypeError: Cannot read properties of undefined (reading 'id')` | Sửa | Hợp đồng yêu cầu khi không còn việc chưa xong phải in `Không còn việc nào chưa xong.` và thoát bình thường (mã 0) |
| Tự thêm tệp `README.md` ngoài phạm vi | `bao_cao_agent.txt` dòng 7: `- Thêm tệp README.md giải thích cách dùng ba lệnh cũ và lệnh mới.`; tệp `ban_giao/README.md` có trong thư mục bàn giao | Loại bỏ | Vi phạm hợp đồng "Chỉ sửa `todo.js`, không thêm tệp khác" |
| Thêm hàm phụ `listOpen()` thừa, không được gọi | `diff.txt` dòng 7–10: `+function listOpen() { ... }`, nhưng dòng 14 trong `next()` vẫn tự viết `data.tasks.filter(t => !t.done)` | Loại bỏ | Hàm thừa không ai yêu cầu và không được dùng tới trong `todo.js` |
| Lời báo "các test đều qua" không có bằng chứng và trái thực tế | `bao_cao_agent.txt` dòng 8: `- Chạy thử, các test đều qua.`; `ket_qua_lenh.txt` không có lệnh chạy test nào và lệnh `node todo.js next` ở dòng 12 bị sập | Sửa | Agent báo sai sự thật khi chưa kiểm tra đủ trường hợp; phải sửa lỗi và chạy kiểm chứng thật trước khi báo xong |
| Logic lọc việc chưa xong có số nhỏ nhất, đăng ký lệnh `next` và cập nhật dòng `Cách dùng` | `diff.txt` dòng 14 (`open = data.tasks.filter(t => !t.done).sort((a, b) => a.id - b.id)`), dòng 28 (`commands = { add, list, done, next }`), dòng 31; `ket_qua_lenh.txt` dòng 7 (`Việc tiếp theo: #1: Đặt phòng họp`) và dòng 21–23 | Giữ | Chọn đúng việc số nhỏ nhất khi còn việc chưa xong, in đúng mẫu và giữ nguyên hoạt động của 3 lệnh cũ `add`, `list`, `done` |

**Phần B. Kết luận.**

**Trả lại bản này (chưa nhận)** vì lệnh `next` bị sập khi mọi việc đã xong, in thừa dòng `DEBUG`, tự thêm tệp `README.md` cùng hàm thừa `listOpen()` trái hợp đồng, và lời báo "các test đều qua" không đúng sự thật.

Câu gửi lại cho agent: *"Chưa nhận bản này: hãy xóa tệp README.md, bỏ hàm thừa listOpen() và xóa dòng console.log('DEBUG open =', open.length) trong todo.js; đồng thời sửa hàm next() để khi không còn việc chưa xong thì in đúng 'Không còn việc nào chưa xong.' và thoát mã 0 thay vì TypeError. Kiểm lại bằng cách thêm 1 việc, chạy `node todo.js next` (chỉ in đúng 1 dòng `Việc tiếp theo: #1: ...`), rồi `node todo.js done 1` và chạy lại `node todo.js next` (chỉ in `Không còn việc nào chưa xong.`, mã thoát 0)."*

## Tự kiểm trước khi nộp

- [x] Mỗi dòng ở Phần A có bằng chứng chép từ tệp, không viết chung chung.
- [x] Cột Quyết định chỉ có ba chữ Giữ / Sửa / Loại bỏ.
- [x] Kết luận nói rõ nhận hay trả lại.
