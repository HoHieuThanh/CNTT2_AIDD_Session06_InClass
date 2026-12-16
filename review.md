# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0`, mã thoát 0. |
| `npm run check` | Test vẫn `11/11` qua; `scripts/check_names.js` báo 4 chỗ sai (2 tên tệp, 1 đường dẫn route, 1 tên hàm xử lý), mã thoát 1. |

## Chỗ sai quy ước

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tệp `src/routes/checkList.js` | #6: tên tệp phải chữ thường, nối bằng dấu gạch dưới. | `npm run check` báo sai tên tệp; đọc `src/routes/checkList.js`. |
| Tệp `test/checkList.test.js` | #6: tên tệp test cũng phải chữ thường, nối bằng dấu gạch dưới. | `npm run check` báo sai tên tệp; đọc danh sách tệp trong `test/`. |
| Route `GET /devices/checkList` | #7: đường dẫn route phải chữ thường, nối bằng dấu gạch ngang. | `npm run check` báo sai đường dẫn route; đọc bảng `routes` trong `src/server.js`. |
| Hàm `getCheckList` | #8: hàm xử lý route bắt đầu bằng `on` và đặt ở `src/routes/devices.js`. | `npm run check` báo sai tên hàm; đọc `src/routes/checkList.js` và `src/server.js`. |
| Hàm mới `cleanCode` trùng chức năng với `normalizeCode` đã có. | #4: dùng hàm chuẩn hóa mã có sẵn trong `src/lib/text.js`, không viết lại. | Đọc `cleanCode` trong `src/routes/checkList.js` và `normalizeCode` trong `src/lib/text.js`. |
| Hàm mới `codeOrder` trùng chức năng với `compareCode` đã có. | #4: dùng hàm xếp mã có sẵn trong `src/lib/text.js`, không viết lại. | Đọc `codeOrder` trong `src/routes/checkList.js` và `compareCode` trong `src/lib/text.js`. |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh nhưng `npm run check` thất bại vì bốn lỗi tên mà bộ kiểm của nhóm phát hiện. Bản làm còn viết lại hai hàm đã có; cần sửa theo quy ước rồi chạy lại kiểm tra.
