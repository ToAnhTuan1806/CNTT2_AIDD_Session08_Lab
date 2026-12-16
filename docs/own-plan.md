# Plan tự viết: Tìm kiếm và lọc danh sách việc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa chuỗi tiếng Việt và kiểm tra tham số truy vấn

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` trong `src/utils/input.js`; `isValidDate` trong `src/utils/date.js`
- Produces: `normalizeSearchText(text)` (chuẩn hóa chữ thường, bỏ dấu tiếng Việt kể cả `đ`/`Đ`, gom khoảng trắng thừa); `parseTaskListQuery(query)` (trả `{ q, done, assigneeId, dueFrom, dueTo }` hoặc `{ error }` nếu có tham số lạ, giá trị sai hoặc `due_from > due_to`)

- [ ] **Step 1:** Thêm `normalizeSearchText(text)` vào `src/utils/input.js` dùng `normalize('NFD')`, bỏ dấu kết hợp, đổi `đ`/`Đ` thành `d`, chuyển chữ thường, `trim()` và gom `\s+` thành một dấu cách.
- [ ] **Step 2:** Thêm `parseTaskListQuery(query)` kiểm tra tập tham số cho phép `{ q, done, assignee_id, due_from, due_to }`; dùng lại `parseFlag`, `parseId`, `isValidDate`; kiểm tra `due_from <= due_to`.
- [ ] **Step 3:** Kiểm tra hàm mới bằng Node CLI.

Run: `node -e "const i = require('./src/utils/input'); console.log(i.normalizeSearchText('  Đăng   Nhập  '), i.normalizeSearchText('Đặt phòng'));"`
Expected: In ra `dang nhap dat phong`.

### Task 2: Áp dụng tìm kiếm và lọc trong `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `normalizeSearchText`, `parseTaskListQuery` từ Task 1 (`src/utils/input.js`)
- Produces: `handleListTasks` hỗ trợ `q`, `done`, `assignee_id`, `due_from`, `due_to` kết hợp AND và trả `400 INVALID_QUERY` khi truy vấn lỗi

- [ ] **Step 1:** Gọi `parseTaskListQuery(query)` ở đầu `handleListTasks`; nếu có lỗi gọi `sendError(res, 400, 'INVALID_QUERY', ...)`.
- [ ] **Step 2:** Lọc lần lượt theo `q` (khi khác rỗng), `done`, `assignee_id`, `due_from` và `due_to` (loại việc có `due_date === null` khi có `due_from` hoặc `due_to`), giữ nguyên thứ tự gốc.
- [ ] **Step 3:** Kiểm tra các truy vấn chính bằng `scripts/try-request.js`.

Run: `node scripts/try-request.js GET "/tasks?q=dang nhap"`
Expected: HTTP 200, mảng 2 việc: #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập  "`
Expected: HTTP 200, mảng 2 việc: #1, #5.

Run: `node scripts/try-request.js GET "/tasks?q=ANDROID"`
Expected: HTTP 200, mảng 1 việc: #5.

Run: `node scripts/try-request.js GET "/tasks?q="`
Expected: HTTP 200, mảng đủ 6 việc: #1, #2, #3, #4, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=2&due_from=2026-12-14&due_to=2026-12-20&done=false"`
Expected: HTTP 200, mảng 1 việc: #3.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"`
Expected: HTTP 200, mảng 3 việc: #2, #3, #5 (không có #4).

Run: `node scripts/try-request.js GET "/tasks?status=open"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?due_from=2026-12-20&due_to=2026-12-10"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

### Task 3: Thêm test tự động và cập nhật `docs/api.md`

**Files:**
- Create: `test/tasks-search-filter.test.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` từ Task 2 (`src/routes/tasks.js`), `startApp` trong `test/test-helpers.js`
- Produces: bộ test riêng cho tìm kiếm/lọc và dòng `GET /tasks` cập nhật trong `docs/api.md`

- [ ] **Step 1:** Tạo `test/tasks-search-filter.test.js` (không sửa test cũ theo `AGENTS.md`) kiểm tra tìm kiếm không dấu, hoa/thường, khoảng trắng thừa, rỗng, lọc người phụ trách, lọc khoảng ngày (loại `due_date: null`), kết hợp nhiều bộ lọc, và các trường hợp `400 INVALID_QUERY` (`assignee_id=abc`, `due_from=2026-02-30`, `done=maybe`, `status=open`).
- [ ] **Step 2:** Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi rõ các tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.
- [ ] **Step 3:** Chạy `npm run check` và dừng để người giao việc đọc diff rồi tự commit.

Run: `npm run check`
Expected: Mã thoát 0, kiểm tên 0 lỗi, tất cả test cũ và test mới qua hết.
