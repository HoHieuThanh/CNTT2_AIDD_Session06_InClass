# Quy ước device-api

## Lệnh
- Mở API ở cổng 3000; xem danh sách tại http://localhost:3000/devices: `npm start`
- Chạy toàn bộ kiểm thử: `npm test`
- Chạy kiểm thử và kiểm tên theo quy ước nhóm: `npm run check`

## Cấu trúc thư mục
- `src/lib/text.js`: hàm chuẩn hóa và so sánh mã dùng chung.
- `src/lib/reply.js`: hàm trả kết quả, trả lỗi và đọc thân yêu cầu.
- `src/routes/devices.js`: các hàm xử lý route thiết bị.
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị.
- `scripts/check_names.js`: kiểm tên tệp, đường dẫn route và hàm xử lý.
- `test/start_server.js`: mở API cho test bằng bản sao dữ liệu tạm.

## Quy ước code
- Tên tệp JavaScript viết chữ thường, các từ nối bằng dấu gạch dưới, ví dụ `device_store.js` và `devices.test.js`.
- Đường dẫn route viết chữ thường, các từ nối bằng dấu gạch ngang, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt trong `src/routes/devices.js`, tên bắt đầu bằng `on` như `onListDevices`, rồi khai báo trong bảng routes ở `src/server.js`.
- Chuẩn hóa mã và xếp mã bằng `normalizeCode` và `compareCode` trong `src/lib/text.js`.
- Trả thành công bằng `reply` với `{ "ok": true, "data": ... }`; trả lỗi bằng `replyError` với `{ "ok": false, "code", "message" }` trong `src/lib/reply.js`.

## Không được làm
- Không sửa tay `data/devices.json` hoặc để test ghi vào tệp này (đây là sổ mượn thật; test dùng bản sao tạm).
- Không sửa `scripts/check_names.js` để bỏ qua lỗi tên (đây là luật kiểm tên chung của nhóm).
- Không cài thêm gói npm (repo dùng Node thuần).
- Không tự commit thay Nam (Nam đọc diff trước khi commit).
