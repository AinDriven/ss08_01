# Nhật ký: từ ý tưởng đến plan cho tính năng tìm kiếm và lọc

Mức AI: Có AI hỗ trợ soạn tài liệu. Đây không phải bản ghi một phiên Antigravity thật; Antigravity không khả dụng trong môi trường làm việc này. Các câu hỏi dưới đây là câu hỏi gợi ý được dựng từ đề bài để ghi rõ cách hiểu, không được xem là lời agent đã thực sự hỏi.

- Họ tên: chưa cung cấp
- Lớp: chưa cung cấp
- Bản Antigravity: không truy cập được trong môi trường này
- Preset quyền đang dùng (Request Review, Auto hoặc Turbo): không áp dụng; không chạy Antigravity
- Ngày làm: 25/12/2026

## 1. Nhật ký brainstorm (bản câu hỏi gợi ý, không phải transcript)

| Lượt | Agent hỏi hoặc đề xuất | Loại | Mình trả lời | Nguồn câu trả lời |
|---|---|---|---|---|
| 1 | Câu hỏi gợi ý: "Hà dùng chức năng tìm kiếm và lọc trên màn hình nào, và cần tìm nội dung gì?" | Câu mở | "Hà: App sắp có màn hình "Việc của nhóm" với một ô tìm việc và mấy nút lọc." | Lời Hà |
| 2 | Câu hỏi gợi ý: "Ô tìm có tìm theo tên người phụ trách không? Việc gõ không dấu hoặc viết hoa thì nên xử lý thế nào?" | Lựa chọn | "Chị Linh: Ô tìm chỉ tìm trong tên việc thôi. Tìm theo tên người phụ trách thì để lần sau." | Lời chị Linh |
| 3 | Câu hỏi gợi ý: "Khi bật nhiều bộ lọc cùng lúc, hoặc xóa hết chữ trong ô tìm, kết quả nên như thế nào?" | Lựa chọn | "Hà: Khi người dùng xóa hết chữ trong ô tìm, app vẫn gửi tham số tìm với giá trị rỗng. Lúc đó hiện cả danh sách như chưa tìm." | Lời Hà |
| 4 | Câu hỏi gợi ý: "Nên thêm tham số vào `GET /tasks`, tạo endpoint mới hay để app tự lọc?" | Cách làm | "Cách 1." | Mình quyết (giữ API hiện có; `done` đã lọc ở `GET /tasks`) |
| 5 | Câu hỏi gợi ý: "Bạn xác nhận lọc theo hạn phải loại việc chưa đặt hạn chứ?" | Trình bày lại | "Chị Linh: Sáng thứ Hai chị họp nhóm, chị cần xem việc của từng người có hạn trong tuần đó. Việc chưa đặt hạn thì không tính là việc có hạn trong tuần." | Lời chị Linh |
| 6 | Câu hỏi gợi ý: "Tham số không hiểu có nên bị bỏ qua để trả toàn danh sách không?" | Lựa chọn | "Hà: Hôm trước mình gõ nhầm tên tham số, server lờ đi, trả đủ cả danh sách, mình tưởng đã lọc. Gửi tham số mà server không hiểu thì báo lỗi giúp mình." | Lời Hà |

## 2. Quyết định đã chốt

- Thêm tìm kiếm và bộ lọc vào `GET /tasks`, không tạo endpoint mới (mình quyết; route hiện có đã nhận `done`).
- Ô tìm chỉ dò trong tên việc, không dò tên người phụ trách (lời chị Linh).
- Tìm chuỗi con, không phân biệt chữ hoa/thường, dấu tiếng Việt, khoảng trắng thừa; chuẩn hóa `đ` thành `d` (lời Hà về cách gõ trên điện thoại).
- Bộ lọc gồm người phụ trách, trạng thái `done`, và khoảng hạn; nhiều bộ lọc đồng thời phải cùng thỏa (lời Hà).
- Khoảng hạn bao gồm hai đầu và bỏ các việc chưa có hạn (lời chị Linh).
- `q` rỗng tương đương không tìm, còn tham số lọc rỗng hoặc không được hỗ trợ trả 400 `INVALID_QUERY` (lời Hà và hành vi `done` hiện có).
- Thành viên không tồn tại trả mảng rỗng; khoảng ngày ngược là lỗi đầu vào (quyết định thiết kế được kiểm bằng spec và dữ liệu hiện có).
- Giữ nguyên dạng phản hồi là mảng việc, thứ tự danh sách, và không làm sắp xếp hay phân trang (lời Hà và lời chị Linh).

## 3. Duyệt spec

- Tên tệp spec: `docs/specs/task-search-filter.md`
- `node check.mjs spec docs/specs/task-search-filter.md`: Kết quả: 7/7 mục đạt (bản nháp do AI hỗ trợ soạn; không có bản agent Antigravity để ghi kết quả riêng)
- Đối chiếu: so tiêu chí với `requester-notes.md`, `data/tasks.json` và route hiện tại; ghi rõ ngày biên, id #1-#6, kết quả rỗng, tham số lỗi và giữ mảng phản hồi. Người học cần tự duyệt nội dung trước khi nộp.
- Điều đã sửa khi duyệt: không có phiên agent; tạo bản nháp từ tài liệu được cung cấp và rà từng trường hợp theo dữ liệu fixture.
- `node check.mjs spec docs/specs/task-search-filter.md` sau rà soát: Kết quả: 7/7 mục đạt.

## 4. Lập plan

- Tên tệp plan: `docs/plans/task-search-filter.md`
- `node check.mjs plan docs/plans/task-search-filter.md docs/specs/task-search-filter.md`: Kết quả: 7/7 mục đạt; có lệnh kiểm cho 19/19 tiêu chí.
- Điều thấy khi đọc plan: plan tách chuẩn hóa, phân tích/lọc và kết nối endpoint thành ba task. Task kết nối có nhiều truy vấn endpoint, nhưng là bước tích hợp riêng sau hai tiện ích và có kết quả mong đợi cụ thể. Plan do AI hỗ trợ soạn, không phải output agent Antigravity.

## 5. Số liệu

| Phần | Lượt gửi cho agent | Lần từ chối xin quyền | Agent có sửa src/ hay test/ không |
|---|---|---|---|
| Brainstorm | 0 (không dùng agent Antigravity) | 0 | Không |
| Plan | 0 (không dùng agent Antigravity) | 0 | Không |
