# Plan: Tìm kiếm và lọc danh sách việc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa chuỗi tìm kiếm và kiểm tra tham số truy vấn

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (đã có trong `src/utils/input.js`); `isValidDate` (đã có trong `src/utils/date.js`)
- Produces: `normalizeSearchText(text)` (chuẩn hóa chữ thường, bỏ dấu tiếng Việt kể cả `đ`/`Đ`, bỏ khoảng trắng đầu/cuối và gom khoảng trắng liên tiếp ở giữa); `parseTaskQuery(query)` (nhận `URLSearchParams`, kiểm tra danh sách tham số hợp lệ `{ q, done, assignee_id, due_from, due_to }`, trả `{ q, done, assigneeId, dueFrom, dueTo }` hoặc `{ error: string }`)

- [ ] **Step 1:** Thêm hàm `normalizeSearchText(text)` vào `src/utils/input.js` (dùng `normalize('NFD')`, bỏ dấu kết hợp `[\u0300-\u036f]`, thay `đ`/`Đ` thành `d`, chuyển chữ thường, `trim()`, gom `\s+` thành `' '`).
- [ ] **Step 2:** Thêm hàm `parseTaskQuery(query)` vào `src/utils/input.js`:
  - Từ chối bất kỳ khóa nào ngoài `{ q, done, assignee_id, due_from, due_to }`.
  - Với `q`: dùng `normalizeSearchText`; nếu rỗng thì đặt `q = null` (bỏ qua lọc).
  - Với `done`: dùng `parseFlag`; nếu `undefined` trả lỗi.
  - Với `assignee_id`: dùng `parseId`; nếu `null` trả lỗi.
  - Với `due_from`, `due_to`: dùng `isValidDate`; nếu sai hoặc `due_from > due_to` trả lỗi.
- [ ] **Step 3:** Export `normalizeSearchText` và `parseTaskQuery` từ `src/utils/input.js`.
- [ ] **Step 4:** Kiểm tra bằng Node CLI với chữ có dấu, `đ`/`Đ`, hoa/thường, khoảng trắng thừa, tham số lạ và ngày sai.

Run: `node -e "const { normalizeSearchText, parseTaskQuery } = require('./src/utils/input'); console.log(normalizeSearchText('  Đặt   Phòng  '), parseTaskQuery(new URLSearchParams('status=open')).error ? 'ERR' : 'OK', parseTaskQuery(new URLSearchParams('due_from=2026-12-20&due_to=2026-12-10')).error ? 'ERR' : 'OK');"`
Expected: In ra `dat phong ERR ERR`.

### Task 2: Tích hợp tìm kiếm theo `q` và báo lỗi truy vấn trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskQuery` từ Task 1 (`src/utils/input.js`); `sendJson`, `sendError` (`src/utils/http.js`)
- Produces: `handleListTasks` kiểm tra toàn bộ tham số qua `parseTaskQuery`, trả `400 INVALID_QUERY` khi lỗi và lọc theo `q` và `done`

- [ ] **Step 1:** Trong `handleListTasks` (`src/routes/tasks.js`), gọi `parseTaskQuery(query)`. Nếu có `error`, gọi `sendError(res, 400, 'INVALID_QUERY', parsed.error)` và kết thúc.
- [ ] **Step 2:** Áp dụng lọc `done` (khi `parsed.done !== null`) và lọc `q` (khi `parsed.q !== null`: so khớp `normalizeSearchText(task.title).includes(parsed.q)`), giữ nguyên thứ tự mảng gốc.
- [ ] **Step 3:** Kiểm tra các tiêu chí tìm kiếm và lỗi đầu vào bằng `scripts/try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"`
Expected: HTTP 200, mảng 2 việc: #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, mảng 1 việc: #5.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, mảng 2 việc: #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=dat phong"`
Expected: HTTP 200, mảng 1 việc: #4.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, mảng 2 việc: #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, mảng đủ 6 việc: #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?q=khong ton tai"`
Expected: HTTP 200, `[]` (mảng rỗng).

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap&done=false"`
Expected: HTTP 200, mảng 1 việc: #5.

Run: `node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Bổ sung lọc `assignee_id`, `due_from`, `due_to` và kết hợp nhiều bộ lọc

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: kết quả `parseTaskQuery` từ Task 1 và bước lọc `q`/`done` trong `handleListTasks` từ Task 2
- Produces: `handleListTasks` hỗ trợ đủ bộ lọc `assignee_id`, `due_from`, `due_to` kết hợp AND với `q` và `done`

- [ ] **Step 1:** Trong `handleListTasks`, thêm lọc theo `assigneeId`: giữ các việc có `t.assignee_id === parsed.assigneeId`.
- [ ] **Step 2:** Thêm lọc theo `dueFrom` và `dueTo`: khi bật ít nhất một trong hai, loại các việc có `t.due_date === null`, giữ các việc thỏa `t.due_date >= parsed.dueFrom` (nếu có) và `t.due_date <= parsed.dueTo` (nếu có).
- [ ] **Step 3:** Kiểm tra toàn bộ tiêu chí lọc đơn lẻ, kết hợp nhiều bộ lọc và lỗi tham số ngày/người phụ trách.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2"`
Expected: HTTP 200, mảng 2 việc: #2, #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=99"`
Expected: HTTP 200, `[]` (mảng rỗng).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, mảng 3 việc: #2, #3, #5 (loại #4 vì `due_date: null`).

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14"`
Expected: HTTP 200, mảng 2 việc: #3, #6.

Run: `node scripts/try-request.js GET "/tasks?due_to=2026-12-10"`
Expected: HTTP 200, mảng 2 việc: #1, #2.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20&done=false"`
Expected: HTTP 200, mảng 1 việc: #3.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=1&due_from=2026-12-01&due_to=2026-12-31"`
Expected: HTTP 200, `[]` (mảng rỗng vì #4 chưa đặt hạn).

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 4: Thêm bộ test tự động, cập nhật `docs/api.md` và kiểm tra tổng thể

**Files:**
- Create: `test/tasks-search-filter.test.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` hoàn chỉnh từ Task 3; `startApp` từ `test/test-helpers.js`
- Produces: bộ test riêng cho tìm kiếm và lọc `GET /tasks`; tài liệu hợp đồng API cập nhật trong `docs/api.md`

- [ ] **Step 1:** Tạo tệp mới `test/tasks-search-filter.test.js` (giữ nguyên các tệp test cũ theo `AGENTS.md`) phủ đủ các tiêu chí của `docs/specs/task-search-filter.md`.
- [ ] **Step 2:** Cập nhật dòng `GET /tasks` trong `docs/api.md` liệt kê đầy đủ tham số `q`, `done`, `assignee_id`, `due_from`, `due_to` và quy tắc trả `400 INVALID_QUERY` khi tham số lạ hoặc sai giá trị.
- [ ] **Step 3:** Chạy `npm run check` để xác nhận quy ước đặt tên và toàn bộ test cũ + mới đều qua; dừng lại để người giao việc đọc diff và tự commit theo `AGENTS.md`.

Run: `npm run check`
Expected: Mã thoát 0, kiểm tên 0 lỗi, toàn bộ test cũ (6/6) và test mới qua hết.
