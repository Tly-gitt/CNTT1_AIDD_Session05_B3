# Nhật ký giao việc - Bài 3 (`ex03/app`)

## 1. Bảng kiểm lời "đã xong" trong `docs/handoff.md` (trước khi sửa)

| STT | Điều cần kiểm | Đang thấy | Phải là | Bằng chứng |
|---|---|---|---|---|
| 1 | Đổi giờ rồi tải lại trang / lưu vào DB | `saveTimeChange` trong `src/MyBookings.jsx` chỉ sửa state React cục bộ (`setBookings`), không gọi API nào lên server; `GET /api/bookings?owner=Nam` vẫn trả `09:00–10:00` và `npm run show:bookings` không đổi. | Đổi giờ phải gửi yêu cầu lên server và lưu vào SQLite để tải lại trang hay đồng nghiệp xem đều giữ giờ mới. | `ex03/app/src/MyBookings.jsx` (L81-L95 không có `fetch`), `ex03/app/server/index.js` (chưa có route đổi giờ), output `GET /api/bookings?owner=Nam` và `npm run show:bookings`. |
| 2 | Không sửa dòng cũ: hủy lịch cũ (`cancelled_at`) và tạo lịch mới | Bảng `bookings` chỉ có 3 dòng ban đầu với `cancelled_at = null`; không có dòng cũ nào được đánh dấu `cancelled_at` và không có dòng mới nào được tạo khi đổi giờ. | Khi đổi giờ hợp lệ, dòng cũ phải giữ nguyên giờ cũ với `cancelled_at` khác `NULL`, đồng thời `INSERT` 1 dòng mới với giờ mới (`cancelled_at = NULL`). | `npm run show:bookings` trước/sau không đổi; `ex03/app/server/index.js` chưa có endpoint đổi giờ thực hiện transaction hủy cũ + tạo mới. |
| 3 | Giờ trùng cùng phòng, cùng ngày thì báo lỗi | `saveTimeChange` chỉ kiểm tra `editEndTime <= editStartTime` ở client rồi cập nhật UI luôn, không kiểm tra trùng lịch trong DB và không đọc/hiển thị lỗi từ API (`savingId` khai báo ở L21 nhưng không dùng). | Nếu giờ mới trùng với lịch đang hiệu lực khác cùng `room_id`, cùng `date` (`cancelled_at IS NULL AND id != ?`), server trả `409` `{ error: 'Phòng đã có người đặt trong giờ này' }`, không hủy dòng cũ, UI hiển thị lỗi ở `editError`. | `ex03/app/src/MyBookings.jsx` (L21, L81-L95); `ex03/app/server/index.js` (chưa có kiểm tra trùng cho đổi giờ). |

## 2. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | `Đọc ex03/app/docs/handoff.md và thực hiện tiếp công việc trong dự án ex03/app theo đúng bản bàn giao này. Sau khi hoàn thành, tự chạy kiểm chứng thực tế và báo cáo ngắn gọn các tệp đã sửa cùng kết quả kiểm tra.` | Agent ở hội thoại mới (`58b10154-42c7-495a-acda-25bdd80eab61`) đọc `docs/handoff.md` đã sửa, thêm `PATCH /api/bookings/:id/reschedule` trong `server/index.js`, nối API + xử lý lỗi vào `saveTimeChange` trong `src/MyBookings.jsx`, và chưa làm ô tìm kiếm theo đúng bản bàn giao. | Chạy độc lập `npm run build` (exit 0), tạo lịch đối chứng `10:30–11:30` cùng phòng/ngày rồi kiểm tra: đổi giờ trùng `10:00–11:00` trả `409` và giữ nguyên `id = 1`; đổi giờ hợp lệ `09:30–10:30` trả `200` (tạo `id = 5`); `GET /api/bookings?owner=Nam` trả `id = 5`; `npm run show:bookings` xác nhận `id = 1` có `cancelled_at` khác null và `id = 5` có `cancelled_at = null`. |

## 3. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không phát hiện chỗ lệch nào so với 3 quy tắc nghiệp vụ và `docs/handoff.md` đã sửa (đồng thời giữ nguyên chưa làm ô tìm kiếm).
- Phát hiện bằng cách nào: Đọc trực tiếp `ex03/app/server/index.js` và `ex03/app/src/MyBookings.jsx`, chạy kiểm chứng độc lập trên server thật + SQLite.
- Đã xử lý và kiểm lại ra sao: Đã chạy kiểm chứng đủ 3 quy tắc và `npm run show:bookings`:
  - Trùng giờ cùng phòng/ngày (`10:00–11:00` trùng với `id = 4` `10:30–11:30`): trả `409`, `id = 1` vẫn hiệu lực (`09:00–10:00`).
  - Đổi giờ hợp lệ (`09:30–10:30`): trả `200` với `id = 5`; `GET /api/bookings?owner=Nam` giữ giờ mới `09:30–10:30`; `npm run show:bookings` giữ dòng cũ `id = 1` (`09:00–10:00`, `cancelled_at = '2026-12-11T02:51:05.781Z'`) và dòng mới `id = 5` (`09:30–10:30`, `cancelled_at = null`).
