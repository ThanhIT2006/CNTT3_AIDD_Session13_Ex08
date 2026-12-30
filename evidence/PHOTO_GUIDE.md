# Hướng dẫn chụp ảnh minh chứng (EX08)

Tất cả ảnh chụp lưu vào thư mục:

`ex08/app/evidence/`

Mở 2 cửa sổ terminal tại `ex08/app` khi cần chạy web:
- Terminal 1: `npm run server` (API cổng `5191`)
- Terminal 2: `npm run dev` (Web cổng `5190`, mở trình duyệt tại `http://localhost:5190`)

*(Lưu ý: Nếu cần chụp lại trạng thái trước khi sửa cho Ảnh 02, 03, 04, 05, hãy chạy trên bản commit trước sửa `7f2383c` hoặc dùng bản sao tạm để không làm mất dữ liệu trùng cũ trong `server/data.db` hiện tại).*

---

## Ảnh 01 – `01-incident-report.png`

- **Mở cửa sổ nào:** VS Code (hoặc trình đọc Markdown / terminal).
- **Thao tác / Lệnh:** Mở file `ex08/app/docs/incident.md` (hoặc chạy `cat docs/incident.md`).
- **Kết quả cần thấy:** Toàn bộ nội dung báo lỗi của lễ tân và anh Minh về ngày `29/03/2027` tại Phòng Sen lúc `09:00`.
- **Vùng cần chụp:** Toàn bộ nội dung `docs/incident.md`.
- **Đường dẫn lưu:** `ex08/app/evidence/01-incident-report.png`.

---

## Ảnh 02 – `02-original-reproduction.png`

- **Mở cửa sổ nào:** Trình duyệt mở `http://localhost:5190` (khi server chạy bản trước sửa `7f2383c`).
- **Thao tác:**
  1. Ở tab `Đặt phòng`, chọn `Phòng Sen`, nhập nội dung `Họp nhóm anh Minh`, ngày `29/03/2027`, giờ `09:00`–`10:00`, không tick lặp -> bấm `Đặt phòng`.
  2. Tiếp tục chọn `Phòng Sen`, nhập `Họp định kỳ chị Hà`, ngày `22/03/2027`, giờ `09:00`–`10:00`, tick `Lặp hằng tuần`, `4` tuần -> bấm `Đặt phòng`.
  3. Mở tab `Phòng họp`, chọn lọc ngày `29/03/2027`.
- **Kết quả cần thấy:** Giao diện không hiện hộp thoại hỏi trùng lịch mà đặt thành công (`Đã đặt 4 buổi hằng tuần`) hoặc thẻ `Phòng Sen` ngày `29/03/2027` hiển thị hai khung `09:00–10:00 đã đặt`.
- **Vùng cần chụp:** Form đặt phòng kèm thông báo thành công / thẻ Phòng Sen bị trùng ngày `29/03/2027`.
- **Đường dẫn lưu:** `ex08/app/evidence/02-original-reproduction.png`.

---

## Ảnh 03 – `03-overlaps-before.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app`.
- **Lệnh:**
  ```powershell
  node scripts/find-overlaps.js
  ```
- **Kết quả cần thấy:** Bảng kết quả liệt kê cặp trùng (`firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00`) và dòng `1 overlapping pair(s)`.
- **Vùng cần chụp:** Cửa sổ terminal hiển thị lệnh và bảng kết quả của `find-overlaps.js`.
- **Đường dẫn lưu:** `ex08/app/evidence/03-overlaps-before.png`.

---

## Ảnh 04 – `04-reverse-order-test.png`

- **Mở cửa sổ nào:** Trình duyệt mở `http://localhost:5190` (tab `Đặt phòng`).
- **Thao tác:** Đặt lịch lặp trước (ví dụ Phòng Trúc từ `07/06/2027`, `4` tuần, `09:00–10:00`), sau đó đặt lịch lẻ ngày `14/06/2027` (`09:00–10:00`) cùng phòng.
- **Kết quả cần thấy:** Giao diện báo lỗi màu đỏ `Phòng đã có người đặt trong giờ này` (chặn được lịch lẻ trùng với lịch lặp).
- **Vùng cần chụp:** Form `Đặt phòng` hiển thị thông báo lỗi `Phòng đã có người đặt trong giờ này`.
- **Đường dẫn lưu:** `ex08/app/evidence/04-reverse-order-test.png`.

---

## Ảnh 05 – `05-failing-tests.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app` (tại commit `7f2383c` — trước khi sửa `server/index.js`).
- **Lệnh:**
  ```powershell
  npm test
  ```
- **Kết quả cần thấy:** `tests 32`, `pass 29`, `fail 3` (các test `Case 1`, `Case 2`, `Case 3` thất bại với lỗi `201 !== 409`).
- **Vùng cần chụp:** Phần danh sách test thất bại và tổng kết của `npm test`.
- **Đường dẫn lưu:** `ex08/app/evidence/05-failing-tests.png`.

---

## Ảnh 06 – `06-first-commit.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app`.
- **Lệnh:**
  ```powershell
  git show --stat 7f2383c
  ```
- **Kết quả cần thấy:** Commit `7f2383c` với message `test: reproduce recurring booking overlap bug` và chỉ có file `tests/booking.api.test.js` được thay đổi.
- **Vùng cần chụp:** Output lệnh `git show --stat 7f2383c`.
- **Đường dẫn lưu:** `ex08/app/evidence/06-first-commit.png`.

---

## Ảnh 07 – `07-fixed-booking-validation.png`

- **Mở cửa sổ nào:** VS Code mở `server/index.js` hoặc terminal chạy diff của commit sửa lỗi.
- **Lệnh:**
  ```powershell
  git diff 7f2383c HEAD -- server/index.js
  ```
- **Kết quả cần thấy:** Đoạn sửa `clashStmt.get(room.id, candidateDate, endTime, startTime)` (dùng `candidateDate` thay `date`) và `runInTransaction` dùng `BEGIN IMMEDIATE`.
- **Vùng cần chụp:** Nội dung diff hoặc vùng code đã sửa trong `server/index.js`.
- **Đường dẫn lưu:** `ex08/app/evidence/07-fixed-booking-validation.png`.

---

## Ảnh 08 – `08-partial-recurring-conflict.png`

- **Mở cửa sổ nào:** Trình duyệt mở `http://localhost:5190` (đang chạy code sau sửa `HEAD`).
- **Thao tác:** Đặt 1 lịch lẻ (ví dụ Phòng Sen, ngày `13/09/2027`, `09:00–10:00`), sau đó đặt lịch lặp hằng tuần từ `06/09/2027` (`4` tuần, `09:00–10:00`) -> bấm `Đặt phòng`.
- **Kết quả cần thấy:** Modal **"Trùng lịch một số tuần"** hiện ra, liệt kê ngày bị trùng (`13/09/2027`), thông báo `Còn 3 tuần trống. Bạn có muốn đặt các tuần còn trống không?` cùng hai nút `Hủy thao tác` và `Đặt các tuần còn trống`.
- **Vùng cần chụp:** Toàn bộ hộp thoại xác nhận trùng lịch trên màn hình web.
- **Đường dẫn lưu:** `ex08/app/evidence/08-partial-recurring-conflict.png`.

---

## Ảnh 09 – `09-passing-tests.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app` (trên bản sau sửa `HEAD`).
- **Lệnh:**
  ```powershell
  npm test
  ```
- **Kết quả cần thấy:** Tất cả `tests 32`, `pass 32`, `fail 0`.
- **Vùng cần chụp:** Kết quả chạy test và dòng tổng kết `32` pass.
- **Đường dẫn lưu:** `ex08/app/evidence/09-passing-tests.png`.

---

## Ảnh 10 – `10-overlaps-after.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app`.
- **Lệnh:**
  ```powershell
  node scripts/find-overlaps.js
  ```
- **Kết quả cần thấy:** Chỉ hiển thị đúng 1 cặp trùng cũ (`firstId: 4`, `secondId: 6`, `date: '2027-03-29'`), không có cặp trùng mới phát sinh sau các thao tác kiểm tra sau sửa.
- **Vùng cần chụp:** Terminal hiển thị lệnh và bảng kết quả của `find-overlaps.js`.
- **Đường dẫn lưu:** `ex08/app/evidence/10-overlaps-after.png`.

---

## Ảnh 11 – `11-data-preservation.png`

- **Mở cửa sổ nào:** Trình duyệt tại tab `Phòng họp` (lọc ngày `29/03/2027`) hoặc terminal kiểm tra 2 bản ghi trùng cũ trong DB.
- **Lệnh (nếu dùng terminal):**
  ```powershell
  node -e "import('./server/db.js').then(({db}) => console.table(db.prepare(\"SELECT id, room_id, title, date, start_time, end_time, status FROM bookings WHERE date = '2027-03-29'\").all()))"
  ```
- **Kết quả cần thấy:** Cả hai bản ghi `id: 4` và `id: 6` ngày `2027-03-29` vẫn còn nguyên với `status: 'booked'`, không bị tự ý xóa hoặc hủy.
- **Vùng cần chụp:** Bảng dữ liệu hoặc màn hình web cho thấy cặp lịch cũ ngày `29/03/2027` vẫn được bảo toàn.
- **Đường dẫn lưu:** `ex08/app/evidence/11-data-preservation.png`.

---

## Ảnh 12 – `12-second-commit.png`

- **Mở cửa sổ nào:** Terminal tại `ex08/app`.
- **Lệnh:**
  ```powershell
  git log -n 3 --oneline --stat
  ```
- **Kết quả cần thấy:** Đủ hai commit riêng biệt theo thứ tự:
  1. `test: reproduce recurring booking overlap bug`
  2. `fix: prevent recurring booking overlaps`
- **Vùng cần chụp:** Kết quả lệnh `git log`.
- **Đường dẫn lưu:** `ex08/app/evidence/12-second-commit.png`.

---

## Ảnh 13 – `13-submission-files.png`

- **Mở cửa sổ nào:** Cây thư mục VS Code của `ex08/app` hoặc terminal.
- **Lệnh (nếu dùng terminal):**
  ```powershell
  ls answers.md, ai-log.md, docs/front-desk-guidance.md, evidence, evidence/PHOTO_GUIDE.md
  ```
- **Kết quả cần thấy:** Có đủ `answers.md`, `ai-log.md`, `docs/front-desk-guidance.md`, thư mục `evidence/` và `evidence/PHOTO_GUIDE.md`.
- **Vùng cần chụp:** Cây thư mục hoặc terminal hiển thị đầy đủ các file tài liệu nộp bài.
- **Đường dẫn lưu:** `ex08/app/evidence/13-submission-files.png`.
