# API của cổng mentor

Một địa chỉ duy nhất (URL `/exec` của ứng dụng web Apps Script). Mọi lệnh là `POST`, nội dung là JSON, gửi với `Content-Type: text/plain` (trình duyệt tự đặt khi body là chuỗi) để không cần bước kiểm tra CORS trước. Token đi trong nội dung gửi lên, không để trên URL.

`GET` trả về `{ "ok": true, "data": { "service": "sem-mentor-api", "status": "ok" } }` để kiểm tra sống, không có dữ liệu nào khác.

## Khuôn phản hồi

```json
{ "ok": true,  "data": { } }
{ "ok": false, "error": { "code": "SESSION_EXPIRED", "message": "Phiên đăng nhập đã hết hạn." } }
```

Mã lỗi: `INVALID_EMAIL`, `RATE_LIMITED`, `INVALID_CODE`, `LINK_INVALID`, `SESSION_EXPIRED`, `FORBIDDEN`, `NOT_FOUND`, `BAD_REQUEST`, `SERVER_ERROR`. Frontend dựa vào `code`; `message` là chữ tiếng Việt để hiển thị.

## Lệnh

### `requestLogin` (không cần token)
```json
{ "action": "requestLogin", "email": "mentor@gmail.com" }
```
```json
{ "ok": true, "data": { "message": "Nếu email có trong danh sách, chúng tôi đã gửi email đăng nhập. Email có hiệu lực 10 phút." } }
```
Trả lời giống nhau dù email có được phép hay không. Giới hạn 3 lần mỗi email trong 10 phút và 40 email mỗi giờ cho toàn hệ thống (`RATE_LIMITED`).

### `verifyCode` (không cần token)
```json
{ "action": "verifyCode", "email": "mentor@gmail.com", "code": "123456" }
```
```json
{ "ok": true, "data": { "token": "…", "expiresAt": "2026-12-24T01:00:00.000Z" } }
```
Sai thì `INVALID_CODE`. Sai 5 lần thì khóa (`RATE_LIMITED`).

### `redeemLink` (không cần token)
Dùng khi mentor bấm nút trong email (link dạng `https://…/#login=<64 ký tự hex>`). Frontend chỉ gọi lệnh này sau khi mentor bấm "Xác nhận đăng nhập".
```json
{ "action": "redeemLink", "linkToken": "<64 ký tự hex>" }
```
Phản hồi giống `verifyCode`. Link dùng một lần, hết hạn sau 10 phút (`LINK_INVALID`).

### `getMentees` (cần token)
```json
{ "action": "getMentees", "token": "…", "asMentor": "" }
```
```json
{ "ok": true, "data": {
  "me": "mentor@gmail.com",
  "role": "mentor",
  "view": { "mode": "mentor", "mentorNames": ["Linh Mon"] },
  "mentorList": [],
  "counts": { "Active": 3, "Bảo lưu": 0, "Hoàn thành": 5, "Hủy": 1 },
  "activePayment": { "unpaid": 1, "installment1": 2 },
  "mentees": [{
    "name": "Nguyễn An",
    "email": "a@x.com",
    "plan": "Gói Focus - GKS",
    "payment": "Đợt 1",
    "paymentGroup": "installment1",
    "status": "Active",
    "holdUntil": "",
    "cvUrl": "https://drive.google.com/…",
    "zalo": "0889141747",
    "registeredAt": "2026-01-05T02:00:00.000Z"
  }]
} }
```
- `payment`: thanh toán **cho mentor** (cột Payment của sheet). Ô trống hiện là `"Chưa thanh toán"`.
- `paymentGroup`: `unpaid` (trống), `installment1` (Đợt 1), `done` (Done/Thưởng), `other`.
- `status`: `Active`, `Bảo lưu`, `Hoàn thành`, `Hủy`.
- `registeredAt`: thời gian đăng ký (cột Timestamp của sheet) dạng ISO UTC; chuỗi rỗng nghĩa là mentee đăng ký trước khi cập nhật DB (coi là cũ nhất). Frontend sắp xếp và hiển thị theo giờ Việt Nam.
- `holdUntil`: chỉ có giá trị khi `status` là `Bảo lưu`.
- `cvUrl` lấy từ cột "Link CV" (cột R), `zalo` lấy từ cột "Zalo" (cột V). Link mạng xã hội của mentee không có trong API.
- `activePayment`: số mentee Active theo nhóm thanh toán (dùng cho chip lọc).
- Mentor chỉ nhận mentee của mình, không có `code`, không có số tiền, không có hình thức thanh toán của mentee.
- `role: "admin"` (email trong `ADMIN_EMAILS`):
  - `asMentor` trống: `view.mode = "all"`, toàn bộ mentee, mỗi mentee có thêm `code` và `mentorText`; `mentorList` là danh sách mentor để chọn.
  - `asMentor` là tên mentor: `view.mode = "impersonate"`, đúng dữ liệu mentor đó thấy (không có `code`). Tên không tồn tại thì `NOT_FOUND`.
  - Người không phải admin gửi `asMentor` thì bị bỏ qua.

### `getConsultations` (cần token)
Danh sách mentee gói "Tư vấn apply" kèm trạng thái mentor đã điền form feedback chưa, gom theo mentor. Dữ liệu lấy từ hai file Google Sheet riêng (file quản lý và file feedback, xem tab Config), không phải từ file mentee gói dài hạn.
```json
{ "action": "getConsultations", "token": "…", "asMentor": "" }
```
```json
{ "ok": true, "data": {
  "me": "mentor@example.com",
  "role": "mentor",
  "view": { "mode": "mentor", "mentorNames": ["Phương Ngọc"] },
  "mentorList": [],
  "since": "2026-11-03T02:28:45.000Z",
  "generatedAt": "2026-12-05T15:00:00.000Z",
  "counts": { "total": 2, "filled": 1, "missing": 1 },
  "groups": [{
    "mentor": "Phương Ngọc",
    "counts": { "total": 2, "filled": 1, "missing": 1 },
    "mentees": [{
      "name": "Nguyễn Văn A",
      "email": "mentee@example.com",
      "registeredAt": "2026-11-12T09:32:06.000Z",
      "callDate": "2026-11-19",
      "feedbackStatus": "Đã điền form feedback",
      "feedbackFilled": true,
      "feedbackAt": "2026-11-19T04:55:44.000Z"
    }]
  }]
} }
```
- Chỉ gồm mentee có gói chứa "tư vấn" (không phân biệt hoa thường và dấu) và đăng ký **sau** `since` (`CONSULT_SINCE` trong Config).
- `callDate`: `yyyy-MM-dd`, rỗng nếu chưa có ngày call. File nguồn chỉ ghi ngày/tháng nên năm được suy ra từ ngày gửi email; ngày bị Sheets đọc nhầm (gõ `05/12` thành 12/05) được đảo lại cho gần ngày gửi email nhất.
- `feedbackStatus`: `"Đã điền form feedback"` hoặc `"Chưa điền form feedback"`. Đã điền khi file feedback có dòng cùng email mentee, cùng mentor (so tên không dấu theo từng thành phần, hoặc theo email mentor) và gửi sau ngày đăng ký. Hai điều kiện sau có thể tắt bằng `CONSULT_REQUIRE_MENTOR` và `CONSULT_FEEDBACK_AFTER_REG`.
- Không khớp form feedback nhưng cột **Tình trạng báo cáo** (cột J) của file quản lý có ghi chú → mentor đã báo cáo cách khác (ví dụ qua email), team đã xử lý; coi như đã điền: `feedbackFilled: true`, `feedbackSource: "mgmt"`, `feedbackStatus: "Đã được team xử lý"`. Không trả nội dung ghi chú. Khớp form thì `feedbackSource: "form"`; chưa báo cáo thì `""`.
- Trong mỗi nhóm, mentee chưa điền xếp trước, sau đó mới nhất trước. `feedbackAt` rỗng khi chưa điền.
- Tên mentor được đưa về tên trong tab `Team mentor status`. Bí danh khai ở `MENTOR_ALIASES` (ví dụ `Mai Nguyen = Ngọc Mai`).
- Mentor chỉ nhận mentee của mình. Kết quả được lưu đệm khoảng 90 giây nên có thể trễ.
- `role: "admin"`: `asMentor` trống thì có đủ mọi mentor trong `groups`, thêm `unassigned` (mentee có tên mentor không nhận ra), `skippedNoDate` (số dòng bị bỏ vì không đọc được ngày đăng ký) và mỗi mentee có `mentorText` (tên mentor ghi trong file). `asMentor` là tên mentor thì xem như mentor đó.

### `getMentorTasks` (cần token)
"Việc cần làm" của mentor: Combo chờ điền/duyệt ngày thanh toán lần 2 + lịch rảnh đang chờ gửi (tab ẩn `_Scheduling`).
```json
{ "action": "getMentorTasks", "token": "…", "asMentor": "" }
```
```json
{ "ok": true, "data": {
  "combo": [{ "type": "combo", "maCombo": "CB-001", "mentor": "Linh Mon", "menteeName": "Nguyễn An",
    "plan": "Gói 5Uni Combo", "status": "Chờ mentor", "date": "", "dateKind": "Dự kiến", "n": 2, "m": 5, "updatedAt": "2026-12-20T01:00:00.000Z" }],
  "schedule": [{ "type": "schedule", "mentor": "Linh Mon", "mentee": "Trần Bình", "pkg": "Gói lẻ - Tư vấn apply", "overdue": false, "waitingHours": 3 }]
} }
```
- `combo`: dòng `Combo_Detail` ở trạng thái `Chờ mentor` hoặc `Dự kiến` (chưa duyệt gửi) của mentor đang đăng nhập.
- `schedule`: dòng `_Scheduling` nhóm `waiting_mentor` (chờ mentor gửi lịch rảnh cho mentee) — chỉ để biết còn việc, hành động thật nằm trong email team gửi mentor.
- Admin: `asMentor` trống trả toàn bộ mentor; `asMentor` là tên mentor thì xem đúng mentor đó (không có chế độ chỉnh sửa hộ — chỉ xem).

### `setInstallmentPlan` (cần token)
Mentor điền hoặc duyệt ngày dự kiến gửi yêu cầu thanh toán lần 2 cho một mã Combo.
```json
{ "action": "setInstallmentPlan", "token": "…", "payload": {
  "maCombo": "CB-001", "date": "2026-12-28", "dateKind": "Dự kiến", "approve": false,
  "ghiChuTienDo": "Mentee còn 2 trường chưa nộp luận", "updatedAt": "2026-12-20T01:00:00.000Z"
} }
```
- `approve: false` → lưu ngày, trạng thái chuyển `Dự kiến` (team chưa gửi). `approve: true` → trạng thái chuyển `Đã hẹn` (team sẽ gửi email đúng ngày này).
- `updatedAt`: giá trị nhận được từ `getMentorTasks` lúc tải trang — chặn ghi đè nếu người khác đã sửa trước đó (lỗi `BAD_REQUEST` với thông báo yêu cầu tải lại).
- Mentor chỉ sửa được Combo của mình; `FORBIDDEN` nếu không phải mentor phụ trách và không phải admin. `NOT_FOUND` nếu sai `maCombo`.

### `getComboCard` (cần token)
Chi tiết một mã Combo (dùng cho trang chi tiết nếu cần).
```json
{ "action": "getComboCard", "token": "…", "maCombo": "CB-001" }
```

### `getGuides` (cần token, chỉ admin)

```json
{ "action": "getGuides", "token": "…" }
```

Trả về danh sách link hướng dẫn: link mặc định trong `GuideView.gs` cộng các dòng của tab "Hướng dẫn" (cột Tên, Link, Ghi chú) trong file [SEM DB] Mentor. Chỉ link `https://`; trùng link chỉ giữ một.

```json
{ "ok": true, "data": { "me": "semscholars.team@gmail.com", "sheetTab": "Hướng dẫn",
  "guides": [ { "title": "Hướng dẫn quản lý: flow chọn mentor và lịch call", "url": "https://claude.ai/artifact/…", "note": "…" } ] } }
```

Không phải admin: lỗi `FORBIDDEN`.

### `getSchedule` (cần token, chỉ admin)
Lịch call của mentee gửi cho mentor qua trang chọn mentor (tab ẩn `_Scheduling` trong file "Quản lý team SEM"). Người không phải admin nhận lỗi `FORBIDDEN`. `semscholars.team@gmail.com` luôn là admin.
```json
{ "action": "getSchedule", "token": "…" }
```
Phản hồi:
```json
{
  "me": "semscholars.team@gmail.com", "overdueHours": 24, "keepDays": 60, "generatedAt": "2026-12-14T04:55:00.000Z",
  "counts": { "overdue": 1, "waiting_mentor": 3, "waiting_mentee": 1, "declined": 1, "booked": 1, "done": 0, "cancelled": 0 },
  "items": [{
    "mentee": "…", "menteeEmail": "…", "pkg": "Gói lẻ - Tư vấn apply", "mentor": "…", "mentorEmail": "…",
    "status": "Chờ mentor", "group": "waiting_mentor", "label": "Chờ mentor phản hồi",
    "minutes": 30, "createdAt": "ISO", "waitingSince": "ISO", "menteeSentAt": "", "callStart": "", "reschedFrom": "",
    "meet": "", "reason": "", "waitingHours": 40, "overdue": true, "reminders": 1, "remindedAt": "ISO",
    "manageUrl": "https://script.google.com/macros/s/…/exec?page=reschedule&t=…&k=…"
  }]
}
```
- `group`: `waiting_mentor` (chờ mentor gửi lịch, kể cả khi đổi lịch), `waiting_mentee` (mentor đã gửi lịch), `declined` (mentor từ chối), `booked` (đã chốt, giờ call chưa qua), `done` (giờ call đã qua), `cancelled` (đã hủy). Dòng "Đã thay thế" (đổi mentor) không trả về; `done`, `cancelled`, `declined` chỉ giữ `keepDays` ngày.
- `reminders`, `remindedAt`: số lần script đã email nhắc mentor (sau 24 và 48 giờ) và lần cuối; chỉ có ở `waiting_mentor`.
- `overdue`: chờ mentor quá `overdueHours` giờ (tính từ `waitingSince`). Danh sách đã sắp xếp: quá hạn trước.
- `manageUrl`: trang đổi lịch / hủy buổi call của script lịch call (có khóa). Rỗng khi không còn thao tác được. Frontend chỉ mở link khớp mẫu `script.google.com/macros/s/…/exec?page=reschedule&t=m…&k=…`.

### `logout`
Trả `{ "ok": true, "data": {} }`. Phiên được xóa phía trình duyệt. Muốn thu hồi mọi phiên, dùng menu **SEM Scholars > Đăng xuất mọi thiết bị** trong Google Sheet.

## Phiên đăng nhập
Token có dạng `payload.chữ ký` (HMAC-SHA256 với khóa bí mật chỉ nằm trong Script Properties), hiệu lực 30 ngày. Quyền được kiểm tra lại ở mỗi lần gọi: mentor bị xóa khỏi tab mentor sẽ mất quyền ngay dù token còn hạn.


#### Trường `formUrl` (getConsultations)

Mentee chưa điền feedback có thêm `formUrl`: link form feedback điền sẵn tên mentee, email mentee, tên mentor (và email mentor nếu là mentor đăng nhập). Chuỗi rỗng nếu chưa cấu hình `FEEDBACK_FORM_URL` trong tab Config. Chỉ nhận link `docs.google.com/forms/` hoặc `forms.gle`. Mentee đã điền không có trường này.
