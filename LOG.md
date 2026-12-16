# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: AI-2 khi làm việc với agent (hỏi đáp, lập plan); AI-0 khi duyệt spec và plan.

- Họ tên: Tô Anh Tuấn
- Lớp: CNTT2
- Bản Antigravity (ghi như IDE hiển thị ở mục thông tin phiên bản; không thấy thì ghi "không thấy"): Antigravity IDE (mô hình Gemini 4 Neon Medium)
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): Request Review
- Ngày làm: 2026-12-16

## 1. Nhật ký brainstorm

Mỗi lượt agent nhắn một dòng. Cột 2 chép nguyên văn câu hỏi của agent (câu có dấu hỏi) hoặc tóm tắt điều agent đề xuất, trình bày lại. Cột 3 ghi một trong năm loại: Câu mở, Lựa chọn, Cách làm, Trình bày lại, Khác (lời của agent không thuộc bốn loại đầu, ví dụ báo đã ghi spec). Cột 4 chép câu các bạn đã gửi. Cột 5 ghi một trong bốn nguồn: Lời chị Linh, Lời Hà (chép từ `requester-notes.md`), Mình quyết (kèm lý do ngắn), Đồng ý đề xuất.

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
| --- | --- | --- | --- | --- |
| 1 | Đọc AGENTS.md, docs/api.md, src/routes/tasks.js, src/utils/input.js, src/utils/date.js, data/tasks.json. Hỏi: "Chị Linh và Hà cần tìm kiếm và lọc trên GET /tasks để phục vụ màn hình hay tình huống sử dụng nào?" | Câu mở | "Hà: App sắp có màn hình 'Việc của nhóm' với một ô tìm việc và mấy nút lọc. Mình chỉ gọi API theo bảng trong docs/api.md, tên tham số các bạn đặt, nhớ ghi vào bảng đó. Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó." | Lời Hà |
| 2 | Hỏi: "Ô tìm kiếm nên tìm trên trường nào (chỉ title hay cả tên người phụ trách), và cần xử lý chữ hoa/thường, tiếng Việt không dấu, khoảng trắng thừa thế nào? Đề xuất: tìm theo title, không phân biệt hoa thường, bỏ dấu tiếng Việt, gom khoảng trắng thừa." | Lựa chọn | "Hà: Ô tìm là tìm theo tên việc, gõ một phần tên là phải ra. Người dùng gõ trên điện thoại nên hay gõ không dấu ('dang nhap'), có lúc để Caps Lock, có lúc thừa dấu cách ở đầu, ở cuối hay giữa hai chữ. Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời chị Linh |
| 3 | Hỏi: "Cần lọc theo những tiêu chí nào, khi bật nhiều bộ lọc cùng lúc thì kết hợp kiểu AND hay OR, và việc chưa có hạn (due_date: null) xử lý sao khi lọc theo hạn?" | Lựa chọn | "Hà: Nút lọc gồm: theo người phụ trách (app có sẵn số của từng thành viên), xong hay chưa xong (cái này API đã có rồi), và theo hạn 'từ ngày ... đến ngày ...'. Người dùng hay bật nhiều nút cùng lúc, kết quả phải thỏa hết các nút đang bật. Chị Linh: Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời Hà |
| 4 | Hỏi: "Khi ô tìm gửi giá trị rỗng (q=), không có kết quả, hoặc app gửi nhầm tên tham số lạ thì API trả về gì? Đề xuất: q= rỗng trả đủ danh sách, không có kết quả trả 200 [], tham số lạ hoặc giá trị sai trả 400 INVALID_QUERY." | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm. Không tìm thấy gì thì trả mảng rỗng. App rẽ nhánh theo mã lỗi như bây giờ (done=maybe đang trả 400 INVALID_QUERY). Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |
| 5 | Hỏi: "Phản hồi JSON có giữ nguyên cấu trúc và thứ tự hiện tại không, hay có cần thêm sắp xếp/phân trang? Đề xuất: giữ nguyên mảng việc và thứ tự hiện có, chưa làm sắp xếp hay phân trang." | Lựa chọn | "Hà: Phản hồi giữ nguyên dạng như GET /tasks hiện nay (mảng việc, mỗi việc đủ các trường). Chị Linh: Lần này chưa cần sắp xếp hay chia trang. Thứ tự cứ như danh sách hiện nay." | Lời chị Linh |
| 6 | Đưa ra 2 cách làm: Cách 1 thêm các tham số snake_case `q`, `done`, `assignee_id`, `due_from`, `due_to` vào `GET /tasks`, tách hàm chuẩn hóa tiếng Việt vào `src/utils/input.js` và dùng lại `parseId`, `parseFlag`, `isValidDate`; Cách 2 tạo endpoint riêng `/tasks/search`. Đề xuất Cách 1. Hỏi: "Bạn chọn cách nào?" | Cách làm | "Chọn Cách 1 vì khớp yêu cầu mở rộng GET /tasks, dùng lại tiện ích có sẵn trong src/utils/ và giữ hợp đồng đơn giản cho app của Hà." | Đồng ý đề xuất |
| 7 | Trình bày lại thiết kế gồm tên tham số, quy tắc lọc, trường hợp biên (hoa/thường, không dấu kể cả đ/Đ, khoảng trắng thừa, rỗng, tham số lạ, ngày sai, due_from > due_to), và ngoài phạm vi. Hỏi: "Điều gì sai hoặc còn thiếu?" | Trình bày lại | "Đúng rồi. Ghi thêm rõ ràng due_from và due_to tính bao gồm cả hai ngày biên, và assignee_id hợp lệ nhưng không có việc thì trả 200 []." | Mình quyết (chốt rõ hai biên thường hay gây hiểu nhầm khi lập trình) |
| 8 | Báo đã ghi spec vào `docs/specs/task-search-filter.md` và dừng chờ duyệt. | Khác | (Chưa gửi câu duyệt; kiểm tra bằng check.mjs và đối chiếu requester-notes.md ở chặng 3.) | Mình quyết (dừng theo quy trình chặng 2 để commit nhật ký trước) |

## 2. Quyết định đã chốt

Mỗi quyết định một gạch đầu dòng, ghi kèm nguồn trong ngoặc (lời chị Linh, lời Hà, mình quyết, đề xuất của agent mình đồng ý). Ít nhất 5 quyết định.

- Mở rộng trực tiếp `GET /tasks` bằng các tham số truy vấn `snake_case`: `q`, `done`, `assignee_id`, `due_from`, `due_to` và cập nhật bảng trong `docs/api.md` khi triển khai (đề xuất của agent mình đồng ý, khớp yêu cầu của Hà và quy ước `AGENTS.md`).
- Tham số `q` chỉ tìm kiếm theo một phần tên việc (`title`), không tìm theo tên người phụ trách; không phân biệt chữ hoa/thường, không phân biệt dấu tiếng Việt (kể cả `đ`/`Đ`), bỏ khoảng trắng thừa ở đầu/cuối và gom nhiều dấu cách liên tiếp ở giữa (lời chị Linh, lời Hà).
- Khi `q` rỗng (`q=` hoặc toàn khoảng trắng) thì bỏ qua bộ lọc tìm kiếm và trả danh sách như chưa tìm (lời Hà).
- Bộ lọc hỗ trợ `assignee_id` (số nguyên dương), `done` (`true`/`false`), `due_from` và `due_to` (định dạng `YYYY-MM-DD`, tính bao gồm hai ngày biên); khi bật nhiều bộ lọc thì kết hợp theo điều kiện AND (lời Hà, mình quyết).
- Các việc chưa đặt hạn (`due_date: null`) bị loại khỏi kết quả khi bật `due_from` hoặc `due_to` (lời chị Linh).
- Gửi tham số không hỗ trợ (tham số lạ) hoặc giá trị sai định dạng (`assignee_id` không phải số nguyên dương, `done` không phải `true`/`false`, ngày không hợp lệ, `due_from > due_to`) đều trả `400` với mã lỗi `INVALID_QUERY` (lời Hà, đề xuất của agent mình đồng ý).
- Phản hồi giữ nguyên định dạng mảng JSON và thứ tự gốc của `GET /tasks`; khi không có việc nào khớp thì trả `200 []` (lời Hà, lời chị Linh).
- Chưa làm sắp xếp, phân trang và tìm kiếm theo tên người phụ trách trong đợt này (lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec <tệp spec>` lần đầu (bản agent viết): Kết quả: 7/7 mục đạt (21 tiêu chí, đủ 7/7 loại trường hợp biên).
- Điều đã sửa khi duyệt (nhờ agent sửa hay tự sửa tay, sửa gì): Tự đối chiếu toàn bộ với `requester-notes.md` và đếm tay kết quả từng tiêu chí trên `data/tasks.json` (#1–#6); xác nhận đủ 7 loại trường hợp biên, đúng mã lỗi `400 INVALID_QUERY`, và đúng phạm vi chị Linh chốt (loại việc `due_date: null` khi lọc theo hạn, chưa làm sắp xếp/phân trang/tìm theo tên người phụ trách).
- `node check.mjs spec <tệp spec>` sau khi sửa: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan <tệp plan>`: Kết quả: 7/7 mục đạt (4 task, độ phủ 20/20 tiêu chí của spec).
- Điều thấy khi đọc plan (task nào to, task nào thiếu lệnh kiểm, đã xử lý thế nào): Plan chia 4 task nhỏ theo đúng thứ tự phụ thuộc (Task 1 tiện ích → Task 2 tìm kiếm `q` và báo lỗi → Task 3 lọc `assignee_id`, `due_from`, `due_to` → Task 4 test và `docs/api.md`); mọi task đều có lệnh `Run:` trong backtick và `Expected:` cụ thể từng việc hoặc mã lỗi, không nhúng thân hàm viết sẵn và dừng chờ đọc diff theo `AGENTS.md`.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
| --- | --- | --- | --- |
| Brainstorm | 8 | 0 | Không |
| Plan | 1 | 0 | Không |
