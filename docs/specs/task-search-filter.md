# Spec: Tìm kiếm và lọc danh sách việc trên GET /tasks

Ngày: 2026-12-16 · Người viết: Agent (đã đối chiếu bởi sinh viên) · Người duyệt: Sinh viên AIDD · Trạng thái: Đã duyệt
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story

Là chị Linh (quản lý nhóm) và Hà (lập trình viên app), mình muốn tìm kiếm theo tên việc và lọc danh sách việc theo người phụ trách, trạng thái hoàn thành và khoảng ngày hạn trên `GET /tasks`, để màn hình "Việc của nhóm" trên app tìm nhanh việc cần xem và chị Linh lọc được việc của từng thành viên có hạn trong tuần khi họp sáng thứ Hai.

## Thiết kế tham số truy vấn

Route `GET /tasks` hỗ trợ các tham số `snake_case` sau (tất cả đều tùy chọn, kết hợp theo điều kiện AND):

- `q`: tìm một phần trong `title` (không phân biệt hoa/thường, không phân biệt dấu tiếng Việt kể cả `đ`/`Đ`, bỏ khoảng trắng đầu/cuối và gom nhiều khoảng trắng liên tiếp ở giữa). Nếu `q` rỗng (`q=`) hoặc chỉ có khoảng trắng thì bỏ qua bộ lọc tìm kiếm.
- `done`: `true` hoặc `false` (giữ nguyên hành vi hiện có; giá trị khác trả `400 INVALID_QUERY`).
- `assignee_id`: số nguyên dương (dùng `parseId`). Giá trị không phải số nguyên dương trả `400 INVALID_QUERY`; số nguyên dương không có việc nào khớp trả `200 []`.
- `due_from`, `due_to`: ngày hợp lệ dạng `YYYY-MM-DD` (dùng `isValidDate`), so sánh bao gồm cả ngày biên (`due_date >= due_from`, `due_date <= due_to`). Việc có `due_date: null` bị loại khi bật `due_from` hoặc `due_to`. Ngày sai định dạng/không có thật hoặc `due_from > due_to` trả `400 INVALID_QUERY`.
- Tham số lạ (không thuộc `{ q, done, assignee_id, due_from, due_to }`): trả `400 INVALID_QUERY`.
- Phản hồi: giữ nguyên mảng JSON các việc và thứ tự gốc; không khớp việc nào trả `200 []`.

## Tiêu chí chấp nhận

Chạy ở thư mục repo `todo-api`, dữ liệu là `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí: lệnh → mã HTTP → các việc trả về (hoặc mã lỗi).

1. `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, trả 2 việc: #1, #5 (theo đúng thứ tự gốc).
2. `node scripts/try-request.js GET "/tasks?q=ANDROID"` → HTTP 200, trả 1 việc: #5 (không phân biệt chữ hoa, chữ thường).
3. `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, trả 2 việc: #1, #5 (gõ không dấu tiếng Việt, gồm cả chữ `đ`).
4. `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, trả 1 việc: #4 (gõ không dấu với chữ `Đ` đầu câu).
5. `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "` → HTTP 200, trả 2 việc: #1, #5 (bỏ khoảng trắng thừa ở đầu, cuối và giữa hai chữ).
6. `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, trả đủ 6 việc: #1, #2, #3, #4, #5, #6 (tham số rỗng xem như chưa tìm).
7. `node scripts/try-request.js GET "/tasks?q=khong ton tai"` → HTTP 200, `[]` (mảng rỗng khi không có kết quả).
8. `node scripts/try-request.js GET "/tasks?assignee_id=2"` → HTTP 200, trả 2 việc: #2, #3.
9. `node scripts/try-request.js GET "/tasks?assignee_id=99"` → HTTP 200, `[]` (mảng rỗng khi thành viên không có việc nào).
10. `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, trả 3 việc: #2, #3, #5 (bao gồm hai ngày biên; loại #4 vì `due_date: null`).
11. `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"` → HTTP 200, trả 2 việc: #3, #6 (chỉ có `due_from`, loại #4 vì chưa có hạn).
12. `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"` → HTTP 200, trả 2 việc: #1, #2 (chỉ có `due_to`, loại #4 vì chưa có hạn).
13. `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"` → HTTP 200, trả 1 việc: #5 (kết hợp nhiều bộ lọc: tìm không dấu + trạng thái chưa xong).
14. `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20&done=false"` → HTTP 200, trả 1 việc: #3 (kết hợp người phụ trách + khoảng ngày + trạng thái).
15. `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"` → HTTP 200, `[]` (mảng rỗng vì việc #4 của thành viên #1 chưa có hạn).
16. `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã lỗi `INVALID_QUERY`.
17. `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã lỗi `INVALID_QUERY` (ngày không có thật).
18. `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"` → HTTP 400, mã lỗi `INVALID_QUERY` (`due_from` lớn hơn `due_to`).
19. `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã lỗi `INVALID_QUERY` (giữ nguyên kiểm tra lỗi của `done`).
20. `node scripts/try-request.js GET "/tasks?status=open"` → HTTP 400, mã lỗi `INVALID_QUERY` (tham số lạ không hỗ trợ).
21. `npm run check` → mã thoát 0, kiểm tên 0 lỗi và toàn bộ test cũ (6/6) qua hết.

## Ngoài phạm vi

- Tìm kiếm theo tên người phụ trách (chị Linh chốt để lần sau; `q` chỉ tìm trên `title`).
- Sắp xếp danh sách việc theo hạn hay theo tên (chị Linh chốt lần này chưa làm, giữ nguyên thứ tự hiện có).
- Phân trang (`page`, `limit`) danh sách việc.
- Xây dựng giao diện màn hình "Việc của nhóm" trên ứng dụng di động (việc của Hà).
- Thêm mã lỗi mới ngoài danh sách đã có trong `docs/api.md` hoặc sửa dữ liệu thật trong `data/tasks.json`.
