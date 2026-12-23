## Lệnh

- `npm start` chạy API tại http://localhost:3000/devices.
- `npm test` chạy các bài test trên bản sao dữ liệu tạm.
- `npm run check` chạy test và kiểm tra tên. Phải qua lệnh này trước khi báo xong.

## Cấu trúc thư mục

- `src/server.js` khởi tạo máy chủ và chứa bảng `routes`.
- `src/routes/devices.js` chứa các hàm xử lý yêu cầu về thiết bị.
- `src/store/device_store.js` đọc và ghi sổ mượn `data/devices.json`.
- `src/lib/text.js` xử lý mã và tên. `src/lib/reply.js` đọc nội dung yêu cầu và trả JSON.
- `test/` chứa các bài test. `scripts/check_names.js` kiểm tra tên tệp, đường dẫn và hàm xử lý.

## Quy ước code

- Tên tệp dùng chữ thường, nối các từ bằng dấu gạch dưới như `device_store.js`. Tệp test thêm đuôi `.test.js` như `devices.test.js`.
- Đường dẫn API dùng chữ thường, nối các từ bằng dấu gạch ngang như `/device-groups`. Viết tham số bằng chữ thường như `/devices/:code/borrow`.
- Đặt tên hàm xử lý route bắt đầu bằng `on` rồi viết hoa chữ đầu mỗi từ như `onListDevices`. Đăng ký hàm trong bảng `routes` của `src/server.js`.
- Dùng lại `normalizeCode` để chuẩn hóa mã, `compareCode` để xếp LT-2 trước LT-10 và `sameName` để so sánh tên.
- Khi thành công, gọi `reply` để trả `{ "ok": true, "data": ... }`.
- Khi có lỗi, gọi `replyError` để trả `{ "ok": false, "code": ..., "message": ... }`.

## Không được làm

- Không sửa tay hoặc ghi dữ liệu thử vào `data/devices.json` vì đây là sổ mượn thật của nhóm.
- Không viết lại hàm có sẵn trong `src/lib/` vì các bản sao có thể xử lý cùng dữ liệu khác nhau.
- Không sửa `scripts/check_names.js` để bỏ qua lỗi vì cả nhóm dùng chung quy tắc này. Hãy sửa tên bị báo sai.
- Không cài thêm gói npm vì dự án chỉ dùng thư viện có sẵn của Node.js.
- Không tự commit vì Nam cần đọc diff trước khi commit.
