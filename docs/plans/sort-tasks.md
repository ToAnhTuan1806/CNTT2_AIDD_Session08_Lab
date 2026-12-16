# Sắp xếp danh sách việc Implementation Plan

> Plan lập từ spec đã duyệt (đã phản biện và sửa). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để đọc diff, chưa sang task sau.

**Goal:** `GET /tasks` nhận tham số `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp được với `done`, xử lý việc `due_date: null` xuống cuối và trả `400 INVALID_QUERY` khi `sort` sai hoặc rỗng.

**Architecture:** Thêm `src/utils/sort.js` chứa `parseSort`, `compareByDue`, `compareByTitle` và `sortTasks`; `handleListTasks` trong `src/routes/tasks.js` kiểm tra `sort`, lọc `done` rồi sắp xếp trên bản sao mảng trước khi trả.

**Tech Stack:** Node 22, CommonJS, `node:http`, không gói npm.

**Spec:** `docs/specs/sort-tasks.md`

## Global Constraints

- Tham số snake_case; lỗi qua `sendError` với mã có sẵn (`INVALID_QUERY`).
- Tệp mới trong `src/` viết thường nối gạch ngang; `src/routes/*.js` chỉ xuất hàm `handle...`.
- Không sửa `data/`, test có sẵn; không cài gói npm; không commit, xong mỗi task dừng để Nam đọc diff.

---

### Task 1: Hàm so sánh theo hạn xử lý `due_date: null`

**Files:**
- Create: `src/utils/sort.js`

**Interfaces:**
- Produces: `compareByDue(a, b, desc = false) -> number`: so sánh hai việc theo `due_date` (`YYYY-MM-DD`); việc có `due_date === null` luôn đứng cuối ở cả chiều xuôi và chiều ngược; cùng hạn thì so theo `id` tăng dần.

- [ ] **Step 1: Viết `compareByDue(a, b, desc = false)` trong `src/utils/sort.js`**

Xử lý trước trường hợp một trong hai hoặc cả hai có `due_date === null` (luôn đẩy `null` xuống cuối; nếu cả hai `null` thì so `a.id - b.id`), sau đó so chuỗi `YYYY-MM-DD` (nhân `-1` khi `desc = true`) và hòa theo `a.id - b.id`.

- [ ] **Step 2: Kiểm trên đủ 6 việc (gồm cả việc #4 có `due_date: null`)**

Run: `node -e "const { compareByDue } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log([...t].sort((a,b) => compareByDue(a,b,false)).map(x => x.id).join(',')); console.log([...t].sort((a,b) => compareByDue(a,b,true)).map(x => x.id).join(','));"`
Expected: Dòng 1 in `1,2,5,3,6,4`; dòng 2 in `6,3,5,2,1,4`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, `pass 6`, `fail 0`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 2: Hàm so sánh tên tiếng Việt và phân tích tham số `sort`

**Files:**
- Modify: `src/utils/sort.js`

**Interfaces:**
- Consumes: `compareByDue` từ Task 1 (`src/utils/sort.js`).
- Produces: `compareByTitle(a, b, desc = false) -> number` (dùng `localeCompare(..., 'vi')`, hòa theo `id`); `parseSort(value) -> { field, desc } | null` (chỉ nhận `due_date`, `-due_date`, `title`, `-title`; giá trị khác hoặc rỗng trả `null`); `sortTasks(tasks, spec) -> Array` (trả mảng mới đã xếp, không làm biến đổi mảng gốc).

- [ ] **Step 1: Viết `compareByTitle`, `parseSort` và `sortTasks` trong `src/utils/sort.js`**

Dùng `a.title.localeCompare(b.title, 'vi')` để chữ `Đ` đứng sau `D` và trước `G`.

- [ ] **Step 2: Kiểm trên đủ 6 việc và các giá trị `sort` sai/rỗng**

Run: `node -e "const { parseSort, sortTasks } = require('./src/utils/sort'); const t = require('./data/tasks.json'); console.log(sortTasks(t, parseSort('title')).map(x => x.id).join(',')); console.log(sortTasks(t, parseSort('-title')).map(x => x.id).join(',')); console.log(parseSort('priority'), parseSort(''));"`
Expected: Dòng 1 in `2,1,4,3,5,6`; dòng 2 in `6,5,3,4,1,2`; dòng 3 in `null null`.

- [ ] **Step 3: Dừng để Nam đọc diff** (không commit)

### Task 3: Tích hợp `sort` vào `handleListTasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseSort`, `sortTasks` từ Task 2 (`src/utils/sort.js`); `sendError`, `sendJson` (`src/utils/http.js`).
- Produces: `handleListTasks` hỗ trợ `sort` (`due_date`, `-due_date`, `title`, `-title`), kết hợp được với `done`, trả `400 INVALID_QUERY` khi `sort` sai hoặc rỗng.

- [ ] **Step 1: Trong `handleListTasks`, nếu `query.has('sort')` thì gọi `parseSort(query.get('sort'))`; nếu `null` trả `sendError(res, 400, 'INVALID_QUERY', ...)`**
- [ ] **Step 2: Sau bước lọc `done`, gọi `tasks = sortTasks(tasks, sortSpec)` nếu có `sortSpec`**
- [ ] **Step 3: Kiểm từng tiêu chí của spec bằng `scripts/try-request.js`**

Run: `node scripts/try-request.js GET "/tasks?sort=due_date"`
Expected: HTTP 200, mảng 6 việc theo thứ tự: #1, #2, #5, #3, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=-due_date"`
Expected: HTTP 200, mảng 6 việc theo thứ tự: #6, #3, #5, #2, #1, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=title"`
Expected: HTTP 200, mảng 6 việc theo thứ tự: #2, #1, #4, #3, #5, #6.

Run: `node scripts/try-request.js GET "/tasks?sort=-title"`
Expected: HTTP 200, mảng 6 việc theo thứ tự: #6, #5, #3, #4, #1, #2.

Run: `node scripts/try-request.js GET "/tasks?done=false&sort=due_date"`
Expected: HTTP 200, mảng 5 việc theo thứ tự: #2, #5, #3, #6, #4.

Run: `node scripts/try-request.js GET "/tasks?sort=priority"`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET "/tasks?sort="`
Expected: HTTP 400, mã lỗi `INVALID_QUERY`.

Run: `node scripts/try-request.js GET /tasks`
Expected: HTTP 200, mảng 6 việc theo thứ tự gốc: #1, #2, #3, #4, #5, #6.

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)

### Task 4: Thêm bộ test cho sắp xếp và cập nhật `docs/api.md`

**Files:**
- Create: `test/tasks-sort.test.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `handleListTasks` từ Task 3 (`src/routes/tasks.js`); `startApp` từ `test/test-helpers.js`.
- Produces: bộ test riêng cho sắp xếp `GET /tasks` và dòng `GET /tasks` cập nhật trong `docs/api.md`.

- [ ] **Step 1: Tạo `test/tasks-sort.test.js` (không sửa test cũ) kiểm tra `due_date`, `-due_date` (gồm `due_date: null`), `title`, `-title` (tiếng Việt `Đ`), kết hợp `done=false`, không gửi `sort`, và `400 INVALID_QUERY` khi `sort` sai hoặc rỗng**
- [ ] **Step 2: Cập nhật dòng `GET /tasks` trong `docs/api.md` bổ sung tham số `?sort=due_date|-due_date|title|-title`**
- [ ] **Step 3: Chạy `npm run check` và kiểm tra `data/` không đổi**

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test cũ (6/6) và test mới qua hết (`fail 0`).

Run: `git status --short data/`
Expected: Không in gì.

- [ ] **Step 4: Dừng để Nam đọc diff** (không commit)
