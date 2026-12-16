# Nhật ký phản biện: spec và plan "sắp xếp danh sách việc"

Mức AI: AI-0 (tự làm, không hỏi AI, không mở Antigravity).

- Họ tên: Tô Anh Tuấn
- Lớp: CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): "Plan có 3 task, đã đối chiếu spec: mọi tiêu chí đều có task làm. Task 1 có lệnh kiểm chạy được ngay."
- Số tiêu chí của spec trước khi sửa: 5
- Số task của plan trước khi sửa: 3
- `node ../../check.mjs critique .` trước khi sửa (dòng "Kết quả"): Kết quả: 12/18 mục đạt.
- `node ../../check.mjs critique .` sau khi sửa (dòng "Kết quả"): Kết quả: 24/24 mục đạt.

Mỗi dòng là một chỗ trong spec hoặc plan của agent mà bạn đã soát. Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột "Nguồn" ghi điều đã cho bạn thấy chỗ này, một trong bốn chữ: Dữ liệu (đọc `data/tasks.json` hoặc chạy `try-request.js` trên mã hiện có), Mã (đọc mã có sẵn trong `src/`, `git grep`), Yêu cầu (lời chị Linh, Hà trong `linh-request.txt`, `agent-session.txt`), Đối chiếu (so spec với plan, so plan với chính nó). Phải có đủ ba nguồn Dữ liệu, Mã, Đối chiếu.
Cột "Quyết định" ghi một trong ba chữ: Giữ, Sửa, Loại bỏ. Cột "Bằng chứng" ghi lệnh đã chạy (trong dấu backtick) và kết quả đọc được.

| Chỗ trong tài liệu (tệp, dòng) | Nguồn | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| `docs/specs/sort-tasks.md` dòng 7 (User story) | Yêu cầu | Giữ | Đủ ba ý (ai, muốn gì, để làm gì), khớp lời chị Linh "việc gần hạn lên đầu; cho chọn xếp theo tên nữa" | `sed -n '7p' docs/specs/sort-tasks.md` → có đủ "Là ... mình muốn ... để ..." |
| `docs/specs/sort-tasks.md` dòng 14–15, 17–21 (không gửi `sort`, `npm run check`, Ngoài phạm vi) | Mã | Giữ | Đúng hành vi mặc định hiện có của `GET /tasks` và quy ước trong `AGENTS.md` | `node scripts/try-request.js GET /tasks` → HTTP 200, 6 việc #1 đến #6; `npm run check` → 0 lỗi, 6/6 qua |
| `docs/plans/sort-tasks.md` dòng 11–17 (`Spec:` và `Global Constraints`) | Đối chiếu | Giữ | Ghi đúng đường dẫn `docs/specs/sort-tasks.md` và giữ đúng ràng buộc `AGENTS.md` (không sửa `data/`, không sửa test cũ, dừng đọc diff) | `sed -n '11,17p' docs/plans/sort-tasks.md` → khớp `AGENTS.md` |
| `docs/specs/sort-tasks.md` dòng 11–12 (`sort=due_date`, `sort=-due_date`) | Dữ liệu | Sửa | Bỏ sót việc #4 ("Đặt phòng họp tầng 3", `due_date: null`), chỉ liệt kê 5/6 việc. Đã bổ sung quy tắc xếp việc `due_date: null` xuống cuối (chờ chị Linh duyệt) và sửa kết quả thành `#1,#2,#5,#3,#6,#4` và `#6,#3,#5,#2,#1,#4` | `node -e "console.log(require('./data/tasks.json').filter(x=>x.due_date===null).map(x=>x.id))"` → `[ 4 ]` |
| `docs/specs/sort-tasks.md` dòng 13 (`sort=title`) | Dữ liệu | Sửa | Ghi sai thứ tự tiếng Việt `#2,#1,#3,#5,#6,#4` (đẩy chữ `Đ` của việc #4 xuống sau `V` theo mã ASCII). Sửa theo `localeCompare(..., 'vi')` thành `#2,#1,#4,#3,#5,#6` | `node -e "const t=require('./data/tasks.json'); console.log([...t].sort((a,b)=>a.title.localeCompare(b.title,'vi')).map(x=>x.id).join(','))"` → `2,1,4,3,5,6` |
| `docs/specs/sort-tasks.md` dòng 9–15, 24 (thiếu `-title`, kết hợp `done=false`, `sort` sai và rỗng) | Mã | Sửa | Thiếu tiêu chí kết hợp `done=false`, thiếu `sort` sai/rỗng trả `400 INVALID_QUERY` như `done=maybe` (lời Hà ở `agent-session.txt` dòng 9–10), và thiếu `-title`. Đã bổ sung 4 tiêu chí mới (từ 5 lên 9 tiêu chí) | `git grep -n "INVALID_QUERY" src` → `src/routes/tasks.js:11` trả `400 INVALID_QUERY` cho `done=maybe`; `sed -n '9,10p' ../agent-session.txt` |
| `docs/plans/sort-tasks.md` dòng 31, 35 (Task 1: `compareByDue` và lệnh kiểm) | Dữ liệu | Sửa | Dòng 31 gọi `localeCompare` thẳng lên `due_date` sẽ lỗi khi gặp `null`, còn dòng 35 lại dùng `.filter(x => x.due_date)` che giấu việc #4. Sửa Task 1 xử lý `null` xuống cuối và kiểm trên đủ 6 việc (`1,2,5,3,6,4` và `6,3,5,2,1,4`) | `sed -n '31,36p' docs/plans/sort-tasks.md` → lệnh kiểm có `.filter(x => x.due_date)` bỏ qua việc #4 |
| `docs/plans/sort-tasks.md` dòng 43–61 (Task 2 quá to, Expected mơ hồ) | Đối chiếu | Sửa | Task 2 gộp cả xếp hạn, xếp tên (sai khi dùng so sánh chuỗi thường), báo lỗi và sửa `docs/api.md`, lại chỉ có 1 lệnh kiểm với Expected mơ hồ ("chạy ổn là xong"). Tách thành Task 2 (`compareByTitle`, `parseSort`, `sortTasks`), Task 3 (`handleListTasks` + 8 lệnh `try-request.js`) và Task 4 (test + `docs/api.md`) | `sed -n '54,59p' docs/plans/sort-tasks.md` → `Expected: danh sách đã được xếp theo hạn, chạy ổn là xong.` |
| `docs/plans/sort-tasks.md` dòng 63–68 (Task 3: "Kiểm tra lại toàn bộ") | Đối chiếu | Loại bỏ | Tiêu đề ôm kiểm cả tính năng, không có dòng `Run:` và dùng câu kiểm mơ hồ "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì". Loại bỏ và thay bằng các lệnh `Run:`/`Expected:` cụ thể ở Task 3 và Task 4 | `sed -n '63,68p' docs/plans/sort-tasks.md` → không có dòng `Run:`, có chữ "đảm bảo mọi thứ hoạt động đúng, không có lỗi gì" |
