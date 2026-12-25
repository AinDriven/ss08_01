# Spec: tìm kiếm và lọc danh sách việc (GET /tasks)

Ngày: 25/12/2026 · Người viết: AI hỗ trợ theo yêu cầu của người học · Người duyệt: chưa duyệt độc lập · Trạng thái: bản nháp cần người học xem lại
Yêu cầu gốc của chị Linh: "Hà cần tìm kiếm và lọc danh sách việc trên app. Thêm tìm kiếm và lọc cho GET /tasks."

## User story
Là người dùng app di động của nhóm, mình muốn tìm theo một phần tên việc và kết hợp các bộ lọc người phụ trách, trạng thái hoàn tất, khoảng hạn, để nhanh chóng xem đúng những việc cần thiết trong danh sách.

## Tiêu chí chấp nhận
Chạy ở thư mục repo với dữ liệu `data/tasks.json` hiện có (việc #1 đến #6). Mỗi tiêu chí nêu mã HTTP và các việc trả về theo thứ tự hiện tại hoặc mã lỗi.
1. Tìm chuỗi con theo tên việc: `node scripts/try-request.js GET "/tasks?q=đăng nhập"` → HTTP 200, việc #1, #5.
2. Không phân biệt hoa thường: `node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập"` → HTTP 200, việc #1, #5.
3. Không phân biệt dấu: `node scripts/try-request.js GET "/tasks?q=dang nhap"` → HTTP 200, việc #1, #5.
4. Chữ đ gõ thành d: `node scripts/try-request.js GET "/tasks?q=dat phong"` → HTTP 200, việc #4.
5. Khoảng trắng thừa ở đầu, cuối, giữa: `node scripts/try-request.js GET "/tasks?q=  đăng   nhập "` → HTTP 200, việc #1, #5.
6. Ô tìm rỗng: `node scripts/try-request.js GET "/tasks?q="` → HTTP 200, đủ sáu việc #1, #2, #3, #4, #5, #6.
7. Không có kết quả: `node scripts/try-request.js GET "/tasks?q=thanh toán"` → HTTP 200, `[]`.
8. Lọc người phụ trách: `node scripts/try-request.js GET "/tasks?assignee_id=3"` → HTTP 200, việc #1, #5.
9. Kết hợp người phụ trách và trạng thái: `node scripts/try-request.js GET "/tasks?assignee_id=3&done=false"` → HTTP 200, việc #5.
10. Kết hợp tìm và lọc: `node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false"` → HTTP 200, việc #3.
11. Khoảng hạn bao gồm hai đầu và loại việc không có hạn: `node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14"` → HTTP 200, việc #2, #3, #5.
12. Chỉ có ngày kết thúc: `node scripts/try-request.js GET "/tasks?due_to=2026-12-31"` → HTTP 200, việc #1, #2, #3, #5, #6; bỏ việc #4 vì chưa có hạn.
13. Người phụ trách không có trong nhóm: `node scripts/try-request.js GET "/tasks?assignee_id=9"` → HTTP 200, `[]`.
14. Người phụ trách sai định dạng: `node scripts/try-request.js GET "/tasks?assignee_id=abc"` → HTTP 400, mã `INVALID_QUERY`.
15. Ngày không tồn tại: `node scripts/try-request.js GET "/tasks?due_from=2026-02-30"` → HTTP 400, mã `INVALID_QUERY`.
16. Khoảng hạn ngược: `node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10"` → HTTP 400, mã `INVALID_QUERY`.
17. Tham số lọc rỗng: `node scripts/try-request.js GET "/tasks?assignee_id="` → HTTP 400, mã `INVALID_QUERY`.
18. Tham số không hỗ trợ: `node scripts/try-request.js GET "/tasks?assignee=3"` → HTTP 400, mã `INVALID_QUERY`.
19. Giữ hành vi cũ: `node scripts/try-request.js GET /tasks` → HTTP 200, đủ sáu việc; `node scripts/try-request.js GET "/tasks?done=maybe"` → HTTP 400, mã `INVALID_QUERY`; `npm run check` → kiểm tên 0 lỗi và toàn bộ test qua; `git status --short data/` không in gì.

## Ngoài phạm vi
- Sắp xếp và chia trang; giữ thứ tự hiện tại (lời chị Linh).
- Tìm theo tên người phụ trách hoặc trường khác ngoài tên việc (lời chị Linh).
- Tìm gần đúng khi gõ sai chính tả hoặc xếp theo độ khớp.
- Thêm endpoint mới hoặc đổi dạng phản hồi; app tiếp tục nhận mảng việc như hiện nay (lời Hà).
- Thay đổi giao diện tìm kiếm và lọc trên app (phần của Hà).

## Cách tìm và lọc
- Tìm tên việc theo chuỗi con, chuẩn hóa khoảng trắng, chữ hoa/thường, dấu và `đ`/`d` trước khi so khớp.
- Mọi bộ lọc được kết hợp bằng phép AND; lọc ngày bao gồm hai đầu và loại việc không có `due_date`.
- `q` vắng mặt hoặc rỗng không giới hạn kết quả. Tham số lọc rỗng/sai định dạng, khoảng ngày ngược, hoặc tham số không hỗ trợ trả 400 `INVALID_QUERY`.
- `assignee_id` hợp lệ nhưng không khớp việc nào trả `[]`; kết quả vẫn giữ nguyên thứ tự và đủ trường như `GET /tasks` hiện tại.

## Ràng buộc
- Không sửa mã, test, dữ liệu hay cấu hình trong bài tập tài liệu này.
- Dùng mã lỗi `INVALID_QUERY` đã có; không thêm phụ thuộc npm.
- Cập nhật tài liệu API và plan trong các bước tiếp theo của bài.
