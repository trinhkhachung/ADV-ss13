# Biên bản review

Phạm vi review: `ex04/app` — đối chiếu 8 phát hiện trong `docs/agent-review.md` với mã nguồn và kiểm thử thực tế trên server (`http://localhost:5191`).
Ngày review: 2026-12-30

| # | Phát hiện | Mức agent xếp | Đã kiểm bằng cách nào | Phân loại | Quyết định và lý do |
|---|---|---|---|---|---|
| 1 | `POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên, một nội dung dài vài MB vẫn được lưu. | Cao | Đọc `server/index.js` (`for await (const chunk of request) raw += chunk` không giới hạn byte) và gửi thử `POST /api/bookings` với `title` dài 3 MB (`3.145.728` ký tự); server trả `201` và lưu đủ `3145728` ký tự vào SQLite. | đã xác nhận | **Chọn sửa mục này.** Đây là lỗi mức Cao duy nhất được xác nhận: không giới hạn kích thước request body dễ gây cạn bộ nhớ tiến trình Node.js và phình CSDL, không xung đột với `AGENTS.md` hay các test hiện có. |
| 2 | Đặt lặp hằng tuần với `weeks` bằng 100 sẽ tạo ra 100 lịch. | Cao | Đọc `server/index.js` (`!Number.isInteger(weeks) || weeks < 2 || weeks > 12`) và gửi thử `POST /api/bookings` với `repeatWeekly: true, weeks: 100`; server trả `400` (`Số tuần lặp phải là số nguyên từ 2 đến 12`). | sai | Không sửa. Server đã chặn từ `weeks < 2` hoặc `weeks > 12`. |
| 3 | `GET /api/bookings?owner=...` ghép thẳng tên vào câu SQL, bị SQL injection. | Cao | Đọc `server/index.js` (`WHERE b.owner = ? ... .all(owner)` dùng prepared statement có tham số) và gửi thử `GET /api/bookings?owner=' OR '1'='1`; server trả `200` với mảng rỗng (`0` dòng), không lộ dữ liệu. | sai | Không sửa. Truy vấn đã được tham số hóa an toàn. |
| 4 | Ai cũng hủy được lịch của người khác, không kiểm tra quyền. | Cao | Gửi thử `PATCH /api/bookings/3/cancel` lên lịch của `Hà` (`id: 3`); server trả `200` và đổi sang `cancelled`. Tuy nhiên `AGENTS.md` mục 6 quy định rõ ứng dụng không có màn đăng nhập. | tùy bối cảnh | Giữ nguyên trong giai đoạn hiện tại. Chỉ bổ sung kiểm tra quyền khi sản phẩm có cơ chế đăng nhập/xác thực người dùng. |
| 5 | Màn `Lịch của tôi` không có nút đổi giờ dù API đổi giờ đã có. | Trung bình | Kiểm tra `src/MyBookingsView.jsx` (chỉ có nút `Hủy lịch`), `server/index.js` (đã có `PATCH /api/bookings/:id/reschedule`), và `docs/reschedule-plan.md` (Task 4 `Nút đổi giờ trên màn Lịch của tôi` ghi rõ `Chưa làm, để đợt sau`). | đúng nhưng đã biết | Giữ nguyên theo kế hoạch trong `docs/reschedule-plan.md`, làm ở đợt sau. |
| 6 | Đặt được lịch cho một ngày đã qua. | Trung bình | Đọc `server/index.js` (chỉ kiểm tra định dạng/tồn tại của ngày, không so với ngày hiện tại) và gửi thử `POST /api/bookings` với `date: "2020-01-01"`; server trả `201`. Lưu ý 3 test hiện có trong `tests/booking.api.test.js` đang dùng `POST /api/bookings` với ngày quá khứ (`localIsoDate(-1)`, `-2`, `-7`) để tạo dữ liệu mẫu test hủy/đổi giờ. | đã xác nhận | Chưa sửa trong đợt này (giữ nguyên phạm vi). Mức Trung bình và cần điều chỉnh cách tạo dữ liệu test trong `tests/booking.api.test.js` trước khi chặn ngày quá khứ ở API. |
| 7 | Hủy một lịch đã hủy vẫn trả `200`. | Thấp | Gửi thử `PATCH /api/bookings/6/cancel` hai lần liên tiếp cho cùng một lịch tương lai; lần 1 trả `200` (`cancelledIds: [6]`), lần 2 vẫn trả `200` (`cancelledIds: []`) do nhánh `if (existing.status === 'booked')` chỉ bỏ qua cập nhật. | đã xác nhận | Giữ nguyên trong đợt này (mức Thấp, hành vi idempotent không làm hỏng dữ liệu, ưu tiên sửa lỗi #1 mức Cao trước). |
| 8 | Gửi `roomId` không tồn tại vẫn trả `201`, tạo ra lịch không thuộc phòng nào. | Cao | Đọc `server/index.js` (`SELECT id FROM rooms WHERE id = ?`, trả `400` nếu không thấy) và gửi thử `POST /api/bookings` với `roomId: 9999`; server trả `400` (`Thông tin chưa hợp lệ`), test `rejects a room that does not exist` cũng đã có trong `tests/safety.api.test.js`. | sai | Không sửa. Server đã kiểm tra `roomId` tồn tại và từ chối bằng `400`. |

Phân loại: đã xác nhận / đúng nhưng đã biết / tùy bối cảnh / chưa kiểm / sai.

## Lỗi đã xác nhận đáng sửa nhất

- **Mục chọn sửa:** **#1** (`POST /api/bookings` không giới hạn kích thước dữ liệu gửi lên).
- **Lý do:**
  1. Trong các phát hiện được xếp mức **Cao**, #2, #3 và #8 đều là **sai**, #4 là **tùy bối cảnh** (`AGENTS.md` không có đăng nhập), chỉ còn **#1** là lỗi **đã xác nhận** ở mức Cao.
  2. Không giới hạn kích thước body cho phép client gửi payload nhiều MB (đã tái hiện với 3 MB) gây tốn RAM và phình kích thước SQLite (`server/data.db`).
  3. Khắc phục gọn bằng giới hạn kích thước payload đầu vào (và giới hạn độ dài hợp lý / từ chối `413` khi vượt ngưỡng), không làm vỡ bất kỳ test hoặc quy tắc `AGENTS.md` nào hiện có.
