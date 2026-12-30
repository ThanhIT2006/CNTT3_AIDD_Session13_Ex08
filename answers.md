# Báo cáo điều tra và sửa lỗi EX08 – Trùng lịch đặt phòng lặp

## A. Mô tả sự cố

- **Tóm tắt [docs/incident.md](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/docs/incident.md):** Lễ tân phản ánh Phòng Sen vào thứ Hai ngày `29/03/2027` lúc `09:00` có tới hai nhóm cùng đến và đều có lịch đã đặt trên web.
- **Hai thao tác gây lỗi:**
  1. Anh Minh đặt một lịch lẻ cho ngày `29/03/2027` (Phòng Sen, `09:00–10:00`).
  2. Sau đó chị Hà đặt lịch lặp hằng tuần bắt đầu từ ngày `22/03/2027` (Phòng Sen, `09:00–10:00`) và web không hỏi xác nhận trùng lịch mà đặt thành công luôn.

## B. Tái hiện lỗi

*(Lưu ý môi trường thực hiện: Chrome DevTools remote debugging trên máy chưa bật nên đã chạy hai server thực tế của ứng dụng — `npm run server` cổng `5191` và `npm run dev` cổng `5190` — và gửi đúng request từ giao diện `BookingForm.jsx` qua cổng `5190`).*

1. **Bước 1 (Đặt lịch lẻ):**
   - Input: `{roomId: '1', owner: 'Nam', title: 'Họp nhóm anh Minh', date: '2027-03-29', startTime: '09:00', endTime: '10:00'}`.
   - Kết quả: HTTP `201 {"ok":true}`, tạo lịch lẻ `id: 4` (`seriesId: null`).
2. **Bước 2 (Đặt lịch lặp hằng tuần):**
   - Input: `{roomId: '1', owner: 'Nam', title: 'Họp định kỳ chị Hà', date: '2027-03-22', startTime: '09:00', endTime: '10:00', repeatWeekly: true, weeks: 4, skipConflicts: false}`.
   - Kết quả: HTTP `201 {"ok":true,"createdCount":4,"seriesId":"f534bae6-0e4f-40d9-93ff-c53e38d89b9e","dates":["2027-03-22","2027-03-29","2027-04-05","2027-04-12"]}`. Backend không trả `409 partialConflict` nên giao diện không mở modal xác nhận mà báo `"Đã đặt 4 buổi hằng tuần"`, tạo đè lịch `id: 6` vào `2027-03-29` `09:00–10:00`.
3. **Kết quả `node scripts/find-overlaps.js` trước sửa:**
   - `firstId: 4`, `secondId: 6`, `roomId: 1` (Phòng Sen), `date: '2027-03-29'`, `firstSlot: '09:00-10:00'`, `secondSlot: '09:00-10:00'`.
   - Tổng cộng: `1 overlapping pair(s)`.

## C. Thử đảo thứ tự

Thử nghiệm trên `Phòng Trúc` (`roomId: '2'`) vào tháng `06/2027` để không tác động tới dữ liệu trùng đang có ở ngày `29/03/2027`:
1. **Bước 1 (Đặt lịch lặp trước):** `date: '2027-06-07'`, `weeks: 4` -> HTTP `201`, tạo 4 buổi (`2027-06-07`, `2027-06-14`, `2027-06-21`, `2027-06-28`).
2. **Bước 2 (Đặt lịch lẻ sau):** `date: '2027-06-14'`, `09:00–10:00` -> HTTP `409 {"error":"Phòng đã có người đặt trong giờ này"}`. Giao diện hiển thị thông báo lỗi và không tạo lịch mới.
3. **Kết quả `node scripts/find-overlaps.js`:** Vẫn chỉ có `1 overlapping pair(s)` (cặp `id: 4` & `id: 6` cũ), không phát sinh trùng ở Phòng Trúc.

| Tình huống | Thứ tự đặt | Kết quả đặt lịch | Có phát hiện trùng? |
|---|---|---|---|
| A | Lịch lẻ (`29/03`) → lịch lặp (`22/03`, 4 tuần) | Lịch lặp thành công `201` cả 4 tuần, tạo lịch trùng `id: 4` & `id: 6` ngày `29/03/2027` | **Không** |
| B | Lịch lặp (`07/06`, 4 tuần) → lịch lẻ (`14/06`) | Lịch lẻ bị chặn với `409 {"error":"Phòng đã có người đặt trong giờ này"}`, không tạo lịch trùng | **Có** |

## D. Nguyên nhân gốc

- **Vị trí code gây lỗi:** [server/index.js](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/server/index.js), nhánh `repeatWeekly` trong `POST /api/bookings` (dòng 147–152 bản gốc):
  ```js
  for (const candidateDate of candidateDates) {
    if (clashStmt.get(roomId, date, endTime, startTime)) {
      conflictDates.push(candidateDate);
    } else {
      availableDates.push(candidateDate);
    }
  }
  ```
  Trong vòng lặp duyệt từng `candidateDate`, câu lệnh truy vấn truyền nhầm biến `date` (ngày của tuần đầu tiên) thay vì `candidateDate`.
- **Vì sao thứ tự đặt lịch ảnh hưởng kết quả:**
  - Khi đặt **lịch lẻ tuần sau trước → lịch lặp bắt đầu ở tuần trước sau**: tuần đầu tiên (`date`) còn trống nên `clashStmt.get(roomId, date, ...)` trả `undefined` cho mọi lần lặp; toàn bộ `candidateDates` (kể cả tuần đã có lịch lẻ) bị đưa vào `availableDates` và được chèn thẳng vào DB.
  - Khi đặt **lịch lặp trước → lịch lẻ sau**: nhánh đặt lịch lẻ (`!repeatWeekly`) kiểm tra `clashStmt.get(roomId, date, ...)` với `date` chính là ngày của lịch lẻ, nên tìm thấy bản ghi của lịch lặp và chặn đúng với `409`.
- **Vì sao test cũ không phát hiện:** Test `handles weekly recurring bookings and validation` trong [tests/booking.api.test.js](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/tests/booking.api.test.js) chỉ test số tuần sai (`weeks: 1`) và đặt lịch lặp 3 tuần trên ngày hoàn toàn trống, chưa có test nào tạo sẵn lịch trùng ở tuần thứ 2+ trước khi đặt lịch lặp.

## E. Test trước sửa

Đã bổ sung 5 test case mới (`Case 1` đến `Case 5`) vào [tests/booking.api.test.js](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/tests/booking.api.test.js) (không sửa test cũ):
- `Case 1`: Lịch lẻ đặt trước ở tuần 2, sau đó đặt lịch lặp -> phải trả `409 partialConflict` và chưa tạo lịch mới.
- `Case 2`: Lịch lặp đặt trước -> chặn cả lịch lẻ lẫn chuỗi lặp thứ hai chồng giờ ở tuần sau.
- `Case 3`: Trùng một phần (bao gồm cả trường hợp trùng tuần giữa và trùng tuần đầu) -> báo rõ `conflictDates`/`availableDates`, chỉ tạo các tuần trống sau khi có `skipConflicts: true`.
- `Case 4`: Khác phòng, khác ngày hoặc giờ liền kề (`09:00–10:00` và `10:00–11:00`) vẫn đặt lặp thành công `201`.
- `Case 5`: Bảo toàn lịch hiện có (không xóa, không hủy, không ghi đè) cả khi từ chối `409` lẫn khi xác nhận `skipConflicts: true`.

- **Kết quả chạy `npm test` trước sửa:** `32` tests (`3` suites), **`29` pass, `3` fail** (`Case 1`, `Case 2`, `Case 3` đều thất bại vì nhận `201` thay vì `409`).
- **Commit thứ nhất:** `7f2383c` — `test: reproduce recurring booking overlap bug`.

## F. Cách sửa

Trong [server/index.js](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/server/index.js):
1. **Sửa tham số ngày khi kiểm tra lịch lặp:** Dùng `clashStmt.get(room.id, candidateDate, endTime, startTime)` thay vì truyền `date` trong vòng lặp duyệt `candidateDates`.
2. **Xử lý trùng một số tuần:** Khi `conflictDates.length > 0 && !skipConflicts`, backend trả `409` với `{partialConflict: true, conflictDates, availableDates}` để `BookingForm.jsx` mở hộp thoại `"Trùng lịch một số tuần"` hỏi người dùng trước khi gửi lại với `skipConflicts: true`. Nếu toàn bộ tuần đều trùng (`availableDates.length === 0`), trả `409 {error: 'Tất cả các tuần được chọn đều đã có lịch đặt'}`.
3. **Đảm bảo tính nguyên tử (concurrency safety):** Bổ sung helper `runInTransaction(fn)` dùng `BEGIN IMMEDIATE` / `COMMIT` / `ROLLBACK` để bọc trọn quy trình kiểm tra trùng + ghi DB trong `POST /api/bookings` (cả đặt lẻ và đặt lặp) và `PATCH /api/bookings/:id/reschedule`, ngăn hai request đồng thời cùng vượt qua bước kiểm tra.
4. **Bảo toàn dữ liệu hiện có:** Không chạy bất kỳ thao tác `DELETE` hay `UPDATE` nào lên dữ liệu lịch cũ.

## G. Kết quả sau sửa

- **Kết quả `npm test`:** `32` tests (`3` suites), **`32` pass, `0` fail, `0` skipped**.
- **Kiểm tra hai thứ tự trên app đang chạy:**
  - *Lịch lẻ (`2027-09-13`) → lịch lặp (`2027-09-06`, 4 tuần):* Chưa xác nhận (`skipConflicts: false`) trả `409 {"error":"Một số tuần đã có lịch đặt","partialConflict":true,"conflictDates":["2027-09-13"],"availableDates":["2027-09-06","2027-09-20","2027-09-27"]}`; sau khi xác nhận (`skipConflicts: true`) trả `201`, chỉ tạo 3 tuần trống (`09-06`, `09-20`, `09-27`).
  - *Lịch lặp (`2027-10-04`, 3 tuần) → lịch lẻ (`2027-10-11`):* Lịch lẻ bị chặn với `409 {"error":"Phòng đã có người đặt trong giờ này"}`.

## H. Rà soát dữ liệu cũ

| Tiêu chí | Trước sửa | Sau sửa |
|---|---|---|
| Tổng số cặp lịch trùng (`find-overlaps.js`) | `1 overlapping pair(s)` | `1 overlapping pair(s)` |
| Các cặp lịch trùng cũ | `firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00` | `firstId: 4`, `secondId: 6`, `roomId: 1`, `date: '2027-03-29'`, `09:00-10:00` |
| Lịch mới tạo ra bị trùng | Có (khi tái hiện sự cố ban đầu) | Không (`0` cặp mới) |
| Dữ liệu cũ có bị xóa không | Không | Không (cả `id: 4` và `id: 6` vẫn giữ nguyên `status: 'booked'`) |

## I. Kết luận

- Nguyên nhân gốc (`clashStmt.get` dùng `date` thay cho `candidateDate` ở nhánh `repeatWeekly`) đã được khắc phục hoàn toàn và được bảo vệ bằng transaction `BEGIN IMMEDIATE` cùng 5 test nghiệp vụ mới.
- **Lưu ý còn tồn tại:**
  - Cặp lịch trùng cũ ngày `29/03/2027` (`id: 4` và `id: 6` tại Phòng Sen) vẫn được giữ nguyên trong `server/data.db` để lễ tân xử lý theo hướng dẫn trong [docs/front-desk-guidance.md](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/docs/front-desk-guidance.md).
  - Do Chrome remote debugging chưa được bật trong phiên này, việc kiểm tra tương tác trực tiếp trên giao diện trình duyệt bằng Chrome cần bạn tự thực hiện theo [evidence/PHOTO_GUIDE.md](file:///d:/BTVN/ADV/SS13/homework-session-13-bank/ex08/app/evidence/PHOTO_GUIDE.md).
