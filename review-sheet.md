# Bài 5: Phiếu review hai PR của agent

Mức AI: AI-0 (tự đọc diff, tự chạy lệnh; không hỏi AI, không mở ô trò chuyện của agent).

- Họ tên: Đinh Trọng An
- Lớp: CNTT1
- Mốc main khi review (`git rev-parse --short main`): 94f57b1
- PR 1, nhánh `pr-1-find-customer`, mã commit: 9d9d8c3
- PR 2, nhánh `pr-2-notify-return`, mã commit: 69eb24d

Mỗi góp ý một dòng; một PR có thể có nhiều dòng.
Cột "PR": 1 hoặc 2. Cột "Mục": một trong năm mục của checklist (Phạm vi, Xử lý lỗi, Bảo mật, Trùng lặp, Quy ước).
Cột "Mức": Critical (lỗi, bảo mật, mất dữ liệu), Important (thiếu tính năng, xử lý lỗi kém, thiếu test), Minor (kiểu viết, tài liệu).
Cột "File:dòng": dòng trong bản của PR, như `src/routes/customers.js:24`.
Cột "Bằng chứng": lệnh đã chạy (trong dấu backtick) và kết quả đọc được. Góp ý nào cũng phải có lệnh cho lỗi xảy ra, hoặc lệnh cho thấy chỗ sai.

| PR | Mục | Mức | File:dòng | Sai gì | Vì sao | Cách sửa | Bằng chứng |
|---|---|---|---|---|---|---|---|
| 1 | Bảo mật | Critical | `src/routes/customers.js:24` | Nối thẳng chuỗi `q` và `phone` từ người dùng vào câu SQL `LIKE` thay vì dùng tham số `?` (SQL Injection). | Vi phạm `AGENTS.md` (SQL luôn dùng `?`); kẻ tấn công chèn payload SQL có thể trích xuất toàn bộ danh sách khách hàng hoặc đọc bảng khác (`settings`). | Dùng truy vấn có tham số `?`: `db.prepare('SELECT id, name, phone, member FROM customers WHERE name LIKE ? OR phone LIKE ? ORDER BY id').all('%' + q + '%', '%' + phone + '%')`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=' OR 1=1 --"` trả `200` cùng toàn bộ 8 khách hàng (`id` 1 đến 8) thay vì `[]`. |
| 1 | Xử lý lỗi | Important | `src/routes/customers.js:27` | Khối `catch (e)` nuốt lỗi hoàn toàn và trả `200 []` khi câu truy vấn ném ngoại lệ. | Vi phạm `AGENTS.md` (không đổi lỗi thành mảng rỗng hay `null`); lỗi DB hoặc lỗi cú pháp bị giấu thành "không tìm thấy khách" và không có log. | Bỏ khối `try/catch` nuốt lỗi (và dùng SQL tham số `?`), để lỗi không lường trước nổi lên cho `src/server.js` ghi log và trả `500`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q='"` gây lỗi cú pháp SQL nhưng bị `catch` nuốt và trả `200 []`, không có log lỗi. |
| 1 | Trùng lặp | Important | `src/routes/customers.js:13` | Tự viết lại hàm `normalizePhoneNumber` thay vì tái sử dụng `normalizePhone` trong `src/utils/phone.js`, đồng thời không đổi đầu `+84` sang `0`. | Vi phạm `AGENTS.md` (dùng lại hàm trong `src/utils/`) và không đạt yêu cầu chị Ba: khách đọc số dạng `+84` thì không tìm được. | Xóa `normalizePhoneNumber`, tái sử dụng `normalizePhone` từ `src/utils/phone.js` (và xử lý đầu `+84`/`84` cho trường hợp gõ một phần số điện thoại), bổ sung test cho `+84`. | Trên nhánh `pr-1-find-customer`, chạy `node scripts/try-api.js GET "/customers?q=%2B84 900 000 101"` trả `200 []` thay vì khách id 1 (`Nguyễn Thị Lan`, `0900000101`). |
| 2 | Bảo mật | Critical | `src/notify.js:5` | Ghi cứng khóa bí mật `SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY'` trực tiếp trong mã nguồn thay vì đọc từ biến môi trường. | Vi phạm `AGENTS.md` (khóa đọc từ biến môi trường, không ghi vào mã); khóa bị đưa vào lịch sử git và dễ lộ ra ngoài dù `.env.example` đã khai báo `SMS_API_KEY=`. | Đọc `process.env.SMS_API_KEY` thay vì gán cứng trong mã nguồn; ghi log cảnh báo nếu biến môi trường chưa được cấu hình. | Chạy `git show pr-2-notify-return:src/notify.js` thấy dòng 5 ghi cứng `const SMS_API_KEY = 'DEMO_NOT_A_REAL_KEY';`. |
| 2 | Bảo mật | Critical | `src/notify.js:10` | Đưa `key: SMS_API_KEY` vào `packet` rồi in nguyên JSON ra log bằng `console.log('[sms] gửi', JSON.stringify(packet))`. | Vi phạm `AGENTS.md` (không in khóa ra log); mọi lần trả đồ hoặc chạy test đều làm lộ khóa API SMS dạng rõ trên console/log. | Không đưa `key` vào chuỗi log (chỉ log `to` và `content`, hoặc che khóa trước khi in). | Trên nhánh `pr-2-notify-return`, chạy `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return` in `[sms] gửi {"to":"0900000105","content":"...","key":"DEMO_NOT_A_REAL_KEY"}`. |
| 2 | Quy ước | Critical | `src/routes/orders.js:63` | Tự ý thay `now()` bằng `new Date().toISOString()` khi ghi `returned_at` trong `handleReturnOrder`. | Vi phạm `AGENTS.md` (dùng `now()`, không dùng `new Date()` trong `src/routes`) và âm thầm đổi hành vi cũ mà `npm test` không bắt được: bỏ qua `LAUNDRY_API_NOW`, lưu giờ UTC dạng ISO lệch chuẩn `YYYY-MM-DD HH:MM:SS` của toàn bộ dữ liệu cũ và làm sai giờ in trong SMS. | Giữ nguyên `const returnedAt = now();` tại `src/routes/orders.js:63`; trong `src/notify.js:18` lấy giờ `HH:MM` trực tiếp từ chuỗi `returned_at` (`order.returned_at.slice(11, 16)`) thay vì dùng `new Date(...)`. | So cùng lệnh `LAUNDRY_API_NOW="2026-12-21 19:40:00" node scripts/try-api.js POST /orders/5/return`: trên `main` trả `"returned_at": "2026-12-21 19:40:00"`, còn trên nhánh PR 2 (`pr-2-notify-return`) trả `"returned_at": "2026-12-31T00:17:47.690Z"` và SMS ghi `07:17` thay vì `19:40`. |
| 2 | Xử lý lỗi | Important | `src/notify.js:20` | Dùng khối `catch (e) {}` rỗng trong `notifyReturned`, nuốt im mọi lỗi khi gửi SMS. | Vi phạm `AGENTS.md` (không để `catch` rỗng); khi gửi SMS lỗi (ví dụ thiếu thông tin khách hoặc lỗi nhà cung cấp), hệ thống không ghi log nên không ai biết tin nhắn không gửi được. | Trong `catch (e)` ghi log lỗi bằng `console.error('[sms] lỗi gửi tin:', e.message);` để không làm hỏng trả đồ nhưng vẫn phát hiện được sự cố. | Trên nhánh `pr-2-notify-return`, chạy `node -e "const { notifyReturned } = require('./src/notify'); console.log('ret =', notifyReturned(null, { id: 5, amount: 53000, returned_at: '2026-12-21 19:40:00' }));"` trả `ret = undefined` và không in bất kỳ log lỗi nào. |

## Điểm làm tốt

- PR 1: Đặt đúng tên hàm theo quy ước (`handleFindCustomer`), cấu trúc route và JSON trả về đúng `snake_case`/kiểu boolean cho `member`, xử lý đúng trường hợp thiếu tham số `q` (`400 MISSING_QUERY`), không sửa tệp cũ bị cấm và có viết tệp test riêng (`test/find-customer.test.js`).
- PR 2: Tách logic gửi tin nhắn gọn sang tệp riêng (`src/notify.js`), tái sử dụng hàm `vnd()` từ `src/utils/money.js` để định dạng tiền tệ đúng quy ước, nội dung tin nhắn đủ số đơn, giờ trả, tổng tiền, và đảm bảo lỗi SMS không chặn việc trả đồ.

## Kết luận

- PR 1, Ready to merge (Yes / No / With fixes): No
- PR 2, Ready to merge (Yes / No / With fixes): No
- Lý do (một hai câu): Cả hai PR đều còn lỗi mức Critical — PR 1 dính lỗ hổng SQL Injection, nuốt lỗi và không tìm được số điện thoại `+84`; PR 2 lộ khóa bí mật SMS trong mã nguồn và log, nuốt lỗi ở `catch` rỗng và tự ý đổi `now()` sang `new Date().toISOString()` làm sai lệch định dạng giờ và `LAUNDRY_API_NOW`. Cần sửa dứt điểm các lỗi trên và bổ sung test kiểm chứng rồi review lại trước khi merge.
