# Plan: tìm kiếm và lọc GET /tasks

**Spec:** `docs/specs/task-search-filter.md`

> Bản plan do AI hỗ trợ soạn theo yêu cầu; cần người học đọc và duyệt. Chỉ mô tả công việc, không thực hiện thay đổi mã trong bài tập này.

## Ràng buộc chung

- Không sửa `data/`, test có sẵn, `package.json`, `scripts/` hoặc `tools/`; không cài gói.
- Dùng `sendError` với mã `INVALID_QUERY` cho query sai; giữ phản hồi dạng mảng và thứ tự gốc.
- Dùng lại các hàm trong `src/utils/` khi phù hợp; cập nhật dòng `GET /tasks` trong `docs/api.md`.
- Chạy lệnh từ gốc repo; sau mỗi task dừng để người giao việc đọc diff.

### Task 1: Chuẩn hóa tên việc để tìm kiếm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` trong `src/utils/input.js`.
- Produces: `foldText(text)` chuẩn hóa khoảng trắng, chữ hoa/thường, dấu tiếng Việt và `đ`/`d`.

- [ ] **Step 1:** Viết và xuất hàm `foldText`; chuỗi rỗng hoặc chỉ có khoảng trắng cho kết quả rỗng.
- [ ] **Step 2: Kiểm tra**

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify(['  ĐĂNG   Nhập ', 'Đặt phòng họp', '   '].map(foldText)))"`
Expected: `["dang nhap","dat phong hop",""]`.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và `pass 6`, `fail 0`.

### Task 2: Phân tích query và lọc danh sách

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` của Task 1; `parseId`, `parseFlag`, `isValidDate` trong các tiện ích hiện có.
- Produces: hàm phân tích `q`, `done`, `assignee_id`, `due_from`, `due_to`; hàm lọc trả các task khớp mọi điều kiện theo thứ tự gốc.

- [ ] **Step 1:** Từ chối tham số ngoài danh sách; kiểm định id, flag, ngày thật và khoảng ngày. `q` rỗng không giới hạn kết quả; tham số lọc rỗng và khoảng ngày ngược là lỗi.
- [ ] **Step 2:** Lọc theo `title`, `assignee_id`, `done`, và ngày hạn; ngày bao gồm hai đầu và bỏ task có `due_date` là `null`.
- [ ] **Step 3: Kiểm tra các truy vấn đại diện và biên**

Run: `node -e "const t=require('./data/tasks.json'); const {parseTaskFilter:p,filterTasks:f}=require('./src/utils/task-filter'); for(const s of ['q=dang nhap','q=dat phong','q=thanh toán','q=&done=false','assignee_id=3','assignee_id=3&done=false','q=bao cao&assignee_id=2&done=false','due_from=2026-12-10&due_to=2026-12-14','due_to=2026-12-31','assignee_id=9','assignee_id=abc','assignee_id=','due_from=2026-02-30','due_from=2026-12-14&due_to=2026-12-10','assignee=3']) { const r=p(new URLSearchParams(s)); console.log(s, '=>', r.error || f(t,r.filter).map(x=>x.id)); }"`
Expected: lần lượt `[1,5]`, `[4]`, `[]`, danh sách task chưa hoàn tất, `[1,5]`, `[5]`, `[3]`, `[2,3,5]`, `[1,2,3,5,6]`, `[]`, `INVALID_QUERY`, `INVALID_QUERY`, `INVALID_QUERY`, `INVALID_QUERY`, `INVALID_QUERY`.

Run: `git status --short data/`
Expected: không in gì.

### Task 3: Kết nối bộ lọc với GET /tasks

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: hàm query và lọc của Task 2.
- Produces: `GET /tasks` hỗ trợ năm query `q`, `done`, `assignee_id`, `due_from`, `due_to`; phản hồi và mã lỗi được mô tả trong tài liệu API.

- [ ] **Step 1:** Gọi parser trong `handleListTasks`; gửi 400 `INVALID_QUERY` nếu query không hợp lệ, nếu không thì lọc kết quả đọc từ store.
- [ ] **Step 2:** Cập nhật bảng API về quy tắc tìm, kết hợp bộ lọc, ngày, lỗi và dạng phản hồi.
- [ ] **Step 3: Kiểm endpoint và hành vi cũ**

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập"; node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"; node scripts/try-request.js GET "/tasks?q=dang nhap"; node scripts/try-request.js GET "/tasks?q=dat phong"; node scripts/try-request.js GET "/tasks?q=  đăng   nhập "; node scripts/try-request.js GET "/tasks?q="; node scripts/try-request.js GET "/tasks?q=thanh toán"; node scripts/try-request.js GET "/tasks?assignee_id=3"; node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"; node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"; node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"; node scripts/try-request.js GET "/tasks?due_to=2026-12-31"; node scripts/try-request.js GET "/tasks?assignee_id=9"; node scripts/try-request.js GET "/tasks?assignee_id=abc"; node scripts/try-request.js GET "/tasks?due_from=2026-02-30"; node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"; node scripts/try-request.js GET "/tasks?assignee_id="; node scripts/try-request.js GET "/tasks?assignee=3"; node scripts/try-request.js GET /tasks; node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: HTTP 200 với kết quả theo tiêu chí 1–13 và dữ liệu gốc; HTTP 400 `INVALID_QUERY` cho tiêu chí 14–18 và `done=maybe`; không sửa dữ liệu.

Run: `npm run check`
Expected: `Kiểm tên: 0 lỗi.` và `pass 6`, `fail 0`.
