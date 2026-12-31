# Bài 1: Đọc diff PR 1 theo checklist năm mục

- Họ tên: Minh Tuyen
- Lớp: CNTT1

## Phần A. Checklist năm mục

Số dòng tính theo các tệp trong `pr-1-files/`. Các trích dẫn lấy từ mục “Quy ước code” của `AGENTS.md`.

| Mục | Kết luận | File:dòng | Điều bị trái | Sai gì |
|---|---|---|---|---|
| Phạm vi | Đạt | - | - | PR chỉ thêm `GET /customers?q=...` và ba test mới, giữ nguyên route `GET /customers/:id` cùng hàm xử lý cũ. |
| Xử lý lỗi | Có góp ý | `src/routes/customers.js:28` | Lỗi trả bằng `sendError(res, status, code, message)`; không nuốt lỗi: không để `catch` rỗng, không đổi lỗi thành mảng rỗng hay `null`; lỗi không lường trước thì để `src/server.js` ghi log và trả 500 | Khối `catch` trả `200` kèm `[]` khi truy vấn lỗi nên nhân viên không phân biệt được lỗi hệ thống với trường hợp không tìm thấy khách. |
| Bảo mật | Có góp ý | `src/routes/customers.js:24` | Câu SQL luôn dùng tham số `?` của node:sqlite: `db.prepare('SELECT ... WHERE id = ?').get(id)`; không nối chuỗi người gõ vào câu SQL | Hai điều kiện `LIKE` đang ghép trực tiếp `q` và `phone` vào SQL, cần dùng hai tham số `?` và truyền các mẫu tìm kiếm qua `.all()`. |
| Trùng lặp | Có góp ý | `src/routes/customers.js:14` | Số điện thoại chuẩn hóa bằng `normalizePhone()`; tiền in ra bằng `vnd()`; trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Hàm mới lặp lại thao tác bỏ khoảng trắng, dấu chấm và dấu gạch đã có ở dòng 5 của `src/utils/phone.js`. |
| Quy ước | Có góp ý | `src/routes/customers.js:21` | Số điện thoại chuẩn hóa bằng `normalizePhone()`; tiền in ra bằng `vnd()`; trước khi viết hàm mới, tìm trong `src/utils/` xem đã có chưa | Route gọi `normalizePhoneNumber(q)` nên số đầy đủ có đầu `+84` không được đổi về đầu `0` như khi dùng `normalizePhone()`. |

Khi sửa, cần giữ khả năng tìm theo vài chữ số vì `normalizePhone('0103')` trả về `null`. Có thể tách bước bỏ dấu phân cách thành hàm dùng chung để xử lý cả số đầy đủ và đoạn số.

## Phần B. Câu nào trong lời báo của agent cần kiểm

Các lệnh dự kiến chạy từ thư mục gốc của `laundry-api` trên nhánh `pr-1-find-customer`. Lệnh thứ hai gọi thẳng hàm xử lý với cơ sở dữ liệu giả để kiểm tra trường hợp truy vấn lỗi.

| Câu trong lời báo | Lệnh sẽ chạy để kiểm | Em đoán sẽ thấy |
|---|---|---|
| Tìm theo tên hoặc số điện thoại, có chuẩn hóa số điện thoại (bỏ dấu cách, dấu chấm, dấu gạch). | `node scripts/try-api.js GET "/customers?q=Lan" + GET "/customers?q=0103" + GET "/customers?q=090.000-01%2003" + GET "/customers?q=%2B84900000103"` | Tìm `Lan` trả về ID 1 và 7. Cả `0103` và `090.000-01 03` đều tìm thấy Lê Thị Hoa, nhưng cùng số đó viết thành `+84900000103` lại trả về `[]`. |
| Xử lý lỗi đầy đủ: thiếu q trả 400 MISSING_QUERY, lỗi truy vấn không làm sập máy chủ. | `node -e "const {handleFindCustomer}=require('./src/routes/customers'); const res={writeHead:console.log,end:console.log}; const db={prepare(){throw Error('DB')}}; for(const query of ['', '?q=Lan']) handleFindCustomer({res,db,url:new URL('http://localhost/customers'+query)})"` | Thiếu `q` trả `400 MISSING_QUERY` như lời báo. Khi có `q` và truy vấn lỗi, hàm trả `200` kèm `[]` nên lỗi không đến được bộ xử lý `500` của máy chủ. |

## Phần C. Kết luận

- Ready to merge (Yes / No / With fixes): No
- Lý do (một câu): Cần truyền tham số cho truy vấn SQL, để máy chủ xử lý lỗi và sửa cách tìm số có đầu `+84` trước khi gộp PR để tránh tạo khách trùng.

## Tự kiểm trước khi nộp

- [x] Cả 11 mục đều `ĐẠT` khi chạy `node check-sheet.js checklist-sheet.md`.
- [x] Mỗi dòng `Có góp ý` chỉ đúng một dòng mã trong `pr-1-files/`.
- [x] Các câu ở cột “Điều bị trái” khớp nguyên văn với `AGENTS.md`.
- [x] Kết luận `No` phù hợp với góp ý ở mục Bảo mật.
