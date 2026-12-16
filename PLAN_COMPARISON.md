# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans todo-api` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 3 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 3 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 16/20 | 20/20 |
| Số dòng của plan | 73 | 128 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ chi tiết chia nhỏ công việc (3 task so với 4 task) | Task 2 (tự viết) so với Task 2 & Task 3 (agent) | Plan tự viết gộp cả tìm kiếm `q` và lọc `assignee_id`/`due_from`/`due_to` vào chung Task 2; plan của agent tách riêng Task 2 (tìm kiếm `q` + báo lỗi) và Task 3 (lọc người phụ trách + khoảng ngày), giúp khoanh vùng lỗi nhanh hơn khi triển khai. |
| Độ phủ lệnh kiểm tiêu chí của spec (16/20 so với 20/20) | Task 2 (tự viết) so với Task 2 & Task 3 (agent) | Plan của agent viết lệnh `try-request.js` kiểm đủ cả 20/20 tiêu chí truy vấn (gồm cả `due_from` đơn lẻ, `due_to` đơn lẻ, `assignee_id=99`, `q=khong ton tai`, `assignee_id=1` không có hạn); plan tự viết chỉ đưa các trường hợp đại diện vào Task 2 và dồn phần còn lại vào Task 3 (test tự động). |
| Độ gọn dễ đọc nhanh (73 dòng so với 128 dòng) | Toàn bộ `docs/own-plan.md` so với `docs/plans/task-search-filter.md` | Plan tự viết ngắn gọn hơn 55 dòng nên người đọc nắm khung tổng thể nhanh hơn, nhưng đánh đổi bằng việc không có sẵn lệnh `try-request.js` cho từng trường hợp biên lẻ. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai plan đều đạt chuẩn về kỷ luật kiểm tra: có 0 task kiểm mơ hồ và 0 tham chiếu sai thứ tự phụ thuộc (3/3 task ở plan tự viết và 4/4 task ở plan của agent đều có `Run:` và `Expected:` cụ thể).
- Plan của agent có độ phủ tiêu chí spec cao hơn (20/20 so với 16/20) nhờ tách phần route `handleListTasks` thành 2 task riêng (tổng 4 task so với 3 task).
- Plan tự viết gọn hơn đáng kể (73 dòng so với 128 dòng), phù hợp để đọc lướt nhanh nhưng phải kiểm tra lại spec khi muốn chạy tay từng trường hợp biên.
- Lần sau khi tự viết plan, mình sẽ rà từng tiêu chí của spec để nâng độ phủ từ 16/20 lên đủ 20/20 và tách riêng bước tìm kiếm với bước lọc nhiều trường thay vì gộp chung trong một task.
