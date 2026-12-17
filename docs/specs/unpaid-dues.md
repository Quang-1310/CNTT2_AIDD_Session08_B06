# Spec: lệnh in người chưa nộp quỹ tháng

Ngày: 17/12/2026 · Người viết: agent (Antigravity, sau buổi hỏi đáp) · Người duyệt: Nam · Trạng thái: đã chốt sau hỏi đáp
Yêu cầu gốc của chị Linh: "Cuối tháng chị phải dò sổ xem ai chưa nộp quỹ. Thêm lệnh in ra ai chưa nộp quỹ tháng."

## User story
Là người giữ quỹ của nhóm, mình muốn chạy một lệnh riêng in ra danh sách các thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu, để nhắn nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận
Chạy ở thư mục `group-fund`, dữ liệu chỉ đọc là `data/ledger.json` và `data/members.json` hiện có, mức quỹ tháng `MONTHLY_DUES` là 100.000 đ. Mỗi tiêu chí nêu rõ lệnh, các dòng in ra đúng từng chữ và mã thoát.

1. Tháng có người chưa nộp đồng nào và người nộp thiếu (lệnh riêng `unpaid`; chỉ xét thành viên `active: true` theo thứ tự trong `data/members.json`; cộng dồn nhiều khoản nộp dương và chuẩn hóa tên bằng `samePerson` nên Bình đủ 100.000 đ; khoản chi âm không tính vào phần đã nộp của Linh; bỏ qua An vì `active: false`): `node src/app.js unpaid 2026-11` → in `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. Trường hợp biên mọi thành viên đang trong nhóm đã nộp đủ mức 100.000 đ: `node src/app.js unpaid 2026-10` → in `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. Trường hợp biên tháng chưa có khoản nộp nào trong sổ quỹ: `node src/app.js unpaid 2026-12` → in `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. Trường hợp biên tháng sai dạng YYYY-MM hoặc tháng ngoài 01..12 (đọc bằng `parseMonth`, in lỗi ra stderr): `node src/app.js unpaid 2026-13` → in `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
5. Trường hợp biên thiếu đối số tháng (in câu cách dùng ra stderr): `node src/app.js unpaid` → in `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
6. Chỉ đọc, không ghi hay sửa dữ liệu trong `data/` sau khi chạy các lệnh trên: `git status --short data/` → không in dòng nào → mã thoát 0.
7. Phần cũ không đổi (`total` in như trước, toàn bộ test hiện có qua hết): `node src/app.js total 2026-11` → in `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0; `npm test` → qua toàn bộ 6 test sẵn có cùng test mới → mã thoát 0.

## Ngoài phạm vi
- Tự gửi tin nhắn nhắc cho thành viên.
- Ghi hay sửa dữ liệu trong sổ quỹ (`data/ledger.json`, `data/members.json`).
- Chuyển tiền nộp dư sang tháng sau (ví dụ phần dư 50.000 đ của Linh ở tháng 11 không trừ cho tháng 12).
- Tính theo ngày vào nhóm hay ngày rời nhóm (chỉ xét trạng thái `active` tại thời điểm chạy lệnh).
- Giao diện web.

## Ràng buộc (từ AGENTS.md)
CommonJS; lệnh mới tính trong tệp riêng ở `src/`, `src/app.js` chỉ nối lệnh; dùng `parseMonth`, `monthLabel`, `vnd`, `samePerson` có sẵn; lỗi in bằng `console.error`, mã thoát 1; không sửa `data/`; không cài thêm gói npm; agent không tự commit.

## Các cách đã cân nhắc
- Chọn: lệnh riêng `unpaid` in ra màn hình. Nhỏ nhất, đúng việc nhắn nhắc.
- Bỏ: thêm vào lệnh `total`. Báo cáo thu chi dài thêm mà vẫn phải chọn tháng.
- Bỏ: tự gửi tin nhắn nhắc. Cần tài khoản nhắn tin, chị Linh không cần.

## Để người làm tự chọn
Tên hàm, tên tệp mới trong `src/`.
