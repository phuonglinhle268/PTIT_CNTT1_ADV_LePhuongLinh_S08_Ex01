# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: Lê Phương Linh
Lớp: PTIT_CNTT1_ADV

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua (lờ đi) các tham số query không biết và trả về toàn bộ danh sách việc (HTTP 200) như khi không truyền tham số.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Tiêu chí kiểm tra tìm kiếm theo chuỗi con (substring) trong `title` của việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Tiêu chí chuẩn hóa chuỗi tìm kiếm: không phân biệt hoa/thường, bỏ dấu tiếng Việt và bỏ khoảng trắng thừa ở đầu/cuối/giữa các từ khi so khớp. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Đưa tìm theo tên người phụ trách vào mục Ngoài phạm vi và quy định ô tìm chỉ so khớp trong `title`. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Tiêu chí cho các bộ lọc `assignee_id`, `done`, khoảng `due_date` và kết hợp nhiều điều kiện theo logic AND (phải thỏa đồng thời tất cả). |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Tiêu chí biên cho bộ lọc theo hạn: các việc có `due_date` là `null` bị loại khỏi kết quả khi lọc theo khoảng ngày hạn. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Tiêu chí xử lý giá trị rỗng (hoặc toàn khoảng trắng) của tham số tìm kiếm: coi như không tìm, trả về toàn bộ danh sách (vẫn áp dụng các bộ lọc khác nếu có). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Tiêu chí khi không có việc nào thỏa điều kiện: trả về HTTP 200 với mảng JSON rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Tiêu chí kiểm lỗi cho tham số query lạ/không hợp lệ: trả về HTTP 400 với mã lỗi `INVALID_QUERY` thay vì bỏ qua. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Tiêu chí giữ nguyên dạng phản hồi HTTP 200 là mảng các object việc đầy đủ trường như `GET /tasks` hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Đưa sắp xếp và chia trang vào mục Ngoài phạm vi, giữ nguyên thứ tự danh sách hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua hoàn toàn, không đưa vào spec vì là tin nhắn sinh hoạt nội bộ không liên quan đến tính năng. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query mới trên `GET /tasks` là gì (ví dụ: `q` hay `search` cho ô tìm, `assignee` hay `assignee_id` cho người phụ trách, `due_from`/`due_to` hay `from`/`to` cho khoảng ngày hạn)?
- Bộ lọc hạn "từ ngày ... đến ngày ..." có tính cả hai ngày đầu mút (`>=` và `<=`) không, định dạng ngày hợp lệ là gì (`YYYY-MM-DD`), và có cho phép chỉ truyền một đầu (chỉ ngày bắt đầu hoặc chỉ ngày kết thúc) hay không?
- Khi tham số lọc không hợp lệ về kiểu/giá trị (ví dụ `assignee` không phải số nguyên dương, `assignee` là ID không tồn tại trong `members.json`, hoặc `from > to`, hoặc sai định dạng ngày) thì server trả về HTTP 400 `INVALID_QUERY` hay trả mảng rỗng?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): ...

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
