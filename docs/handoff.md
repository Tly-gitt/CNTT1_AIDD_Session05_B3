# Bàn giao: đổi giờ lịch đặt phòng

## Trạng thái thực tế (đã kiểm lại)
- **Đã có:**
  - Giao diện nút `Đổi giờ` và form chỉnh sửa (`Từ`, `Đến`, `Lưu giờ`, `Đóng`) trong `src/MyBookings.jsx`, `npm run build` sạch.
  - DB `bookings` đã có cột `cancelled_at`; backend `server/index.js` đã hỗ trợ `GET /api/bookings` (lọc `cancelled_at IS NULL`), `POST /api/bookings` (kiểm tra trùng với `cancelled_at IS NULL`), và `PATCH /api/bookings/:id/cancel`.
- **Chưa xong (bản bàn giao trước ghi sai là đã xong):**
  - `saveTimeChange` trong `src/MyBookings.jsx` mới chỉ cập nhật state React cục bộ (`setBookings`), **không gọi API**, nên tải lại trang hoặc người khác xem sẽ quay về giờ cũ và `npm run show:bookings` không có thay đổi.
  - `server/index.js` **chưa có API đổi giờ** để lưu xuống SQLite.
  - Chưa thực hiện quy tắc hủy lịch cũ (`cancelled_at`) + tạo lịch mới trong DB, và chưa kiểm tra trùng giờ cùng phòng cùng ngày khi đổi giờ.

## Quyết định đã chốt & quy tắc nghiệp vụ bắt buộc
1. **Đổi giờ phải lưu vào cơ sở dữ liệu:** Sau khi đổi giờ, tải lại trang (`GET /api/bookings`) và `npm run show:bookings` phải phản ánh giờ mới.
2. **Không sửa dòng cũ — hủy cũ và tạo mới:**
   - Trong `server/index.js`, tạo endpoint `PATCH /api/bookings/:id/reschedule` nhận `{ startTime, endTime }`.
   - Kiểm tra dữ liệu hợp lệ (`startTime`, `endTime` đầy đủ và `endTime > startTime`; nếu sai trả `400` `{ error: 'Thông tin chưa hợp lệ' }`).
   - Tìm lịch `:id` đang hiệu lực (`cancelled_at IS NULL`); nếu không thấy trả `404` `{ error: 'Không tìm thấy' }`.
   - Thực hiện trong transaction SQLite (`BEGIN` ... `COMMIT` / `ROLLBACK`): đánh dấu hủy dòng cũ (`UPDATE bookings SET cancelled_at = ? WHERE id = ? AND cancelled_at IS NULL`) với `new Date().toISOString()` và `INSERT` dòng mới giữ nguyên `room_id`, `owner`, `title`, `date` cùng `start_time`, `end_time` mới (`cancelled_at` là `NULL`).
   - Trả HTTP `200` kèm object booking mới `{ id, roomId, roomName, owner, title, date, startTime, endTime }` (dùng `SELECT` join `rooms` theo `lastInsertRowid`).
3. **Giờ trùng cùng phòng, cùng ngày thì báo lỗi:**
   - Trước khi hủy dòng cũ và tạo dòng mới, kiểm tra trùng với các lịch đang hiệu lực **khác** (`SELECT id FROM bookings WHERE room_id = ? AND date = ? AND cancelled_at IS NULL AND id != ? AND start_time < ? AND end_time > ?`).
   - Nếu có trùng: **không** hủy lịch cũ, **không** tạo lịch mới, trả HTTP `409` `{ error: 'Phòng đã có người đặt trong giờ này' }`.
4. **Cập nhật UI (`src/MyBookings.jsx`):**
   - `saveTimeChange` dùng `savingId`, gọi `PATCH /api/bookings/${id}/reschedule`.
   - Nếu API trả lỗi (`!response.ok`), hiển thị `result.error` vào `editError` và giữ nguyên form + danh sách.
   - Nếu thành công, thay thế item cũ trong state `bookings` bằng booking mới trả về từ API (cập nhật đúng `id` mới) rồi đóng form.

## Việc tiếp theo
1. Hoàn thiện chức năng đổi giờ (backend + frontend) theo đúng phần **Quyết định đã chốt & quy tắc nghiệp vụ bắt buộc** ở trên, rồi tự kiểm chứng bằng `npm run build`, kiểm tra API và `npm run show:bookings`.
2. **Chưa làm ô tìm kiếm** ở lượt này (chỉ thực hiện ô tìm kiếm sau khi chức năng đổi giờ đã hoàn tất và được kiểm chứng).
