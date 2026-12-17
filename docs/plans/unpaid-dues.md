# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt (`docs/specs/unpaid-dues.md`). Mỗi bước có ô đánh dấu (`- [ ]`); làm xong một task thì dừng để Nam đọc diff và tự commit (agent không tự commit).

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng kèm số tiền còn thiếu để chị Linh nhắn nhắc riêng.

**Architecture:** Tách phần tính toán sang `src/dues.js` với hàm `unpaidLines(entries, members, month)` trả về `string[]` (tái sử dụng `MONTHLY_DUES`, `entriesOfMonth`, `monthLabel`, `vnd`, `samePerson`). `src/app.js` chỉ đọc đối số, gọi `parseMonth`, gọi `unpaidLines`, in kết quả và đặt mã thoát. Không sửa `data/`.

**Tech Stack:** Node 22, CommonJS (`require`, `module.exports`), `node:test` + `node:assert` (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS; dùng lại `parseMonth`, `monthLabel`, `vnd`, `samePerson`, `MONTHLY_DUES`, `entriesOfMonth`, `loadEntries`, `loadMembers`, không viết hàm thay thế.
- Tính toán đặt trong `src/dues.js`; `src/app.js` chỉ đọc đối số, gọi hàm, in kết quả và đặt mã thoát.
- Lỗi dòng lệnh in bằng `console.error`, mã thoát 1.
- Không sửa `data/`; không cài thêm gói npm; agent không tự commit (dừng sau mỗi task để Nam đọc diff).
- `npm test` phải qua hết sau mỗi task.

---

### Task 1: Tạo `src/dues.js` và unit test cho logic tính người chưa nộp đủ

**Files:**
- Create: `src/dues.js`
- Test: `test/dues.test.js`

**Interfaces:**
- Consumes: `MONTHLY_DUES`, `entriesOfMonth` (`src/ledger.js`), `monthLabel` (`src/month.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Viết unit test trong `test/dues.test.js`**

Kiểm tra `unpaidLines(loadEntries(), loadMembers(), parseMonth(...))` cho ba tháng trong dữ liệu hiện có:
- `2026-11`: chỉ xét thành viên `active: true` theo thứ tự trong `members.json` (bỏ qua An `active: false`); cộng dồn các khoản dương và so tên qua `samePerson` (Bình đủ `100.000 đ`); bỏ qua khoản chi âm của Linh (`-120000`); trả về 3 dòng: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, `- Nam: còn thiếu 100.000 đ`, `- Hà: còn thiếu 50.000 đ`.
- `2026-10`: mọi thành viên đang trong nhóm đã nộp đủ → trả về `['Tháng 10/2026: mọi người đã nộp đủ.']`.
- `2026-12`: chưa có khoản nộp dương nào → trả về `['Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.']`.

- [ ] **Step 2: Viết `src/dues.js` xuất `unpaidLines`**

1. Gọi `entriesOfMonth(entries, month)` rồi lọc chỉ giữ các khoản nộp dương (`e.amount > 0`), bỏ qua khoản chi âm.
2. Nếu không có khoản nộp dương nào trong tháng thì trả về `[\`Tháng \${monthLabel(month)} chưa có khoản nộp nào trong sổ quỹ.\`]`.
3. Lọc thành viên `member.active === true` theo đúng thứ tự mảng `members`; với mỗi thành viên, cộng tổng `e.amount` của các khoản nộp dương có `samePerson(e.name, member.name)` rồi tính `missing = MONTHLY_DUES - paid`; giữ lại các thành viên có `missing > 0`.
4. Nếu không có thành viên nào thiếu thì trả về `[\`Tháng \${monthLabel(month)}: mọi người đã nộp đủ.\`]`.
5. Ngược lại trả về mảng gồm dòng đầu `` `Tháng ${monthLabel(month)}: ${unpaid.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` `` và các dòng `` `- ${u.name}: còn thiếu ${vnd(u.missing)}` ``.

- [ ] **Step 3: Chạy kiểm thử đơn vị và dừng để Nam đọc diff**

Run: `npm test`
Expected: qua toàn bộ 9 subtest (6 test cũ trong `test/*.test.js` và 3 test mới trong `test/dues.test.js`), 0 fail, mã thoát 0.

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` cho các tháng hợp lệ

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`), `unpaidLines` (`src/dues.js`).
- Produces: nhánh `command === 'unpaid'` trong `main(args)` của `src/app.js` xử lý tháng hợp lệ và cập nhật danh sách lệnh ở thông báo lệnh không có thành `Các lệnh: total, unpaid`.

- [ ] **Step 1: Thêm nhánh `unpaid` cho tháng hợp lệ trong `src/app.js`**

Import `loadMembers` từ `./ledger` và `unpaidLines` từ `./dues`. Trong `main(args)`, khi `command === 'unpaid'` và `parseMonth(monthText)` trả về `month` hợp lệ, gọi `unpaidLines(loadEntries(), loadMembers(), month)`, in từng dòng bằng `console.log`, trả về `0`.

- [ ] **Step 2: Kiểm thử CLI trên ba tháng trong sổ thật và dừng để Nam đọc diff**

Run: `node src/app.js unpaid 2026-11`
Expected:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```
Mã thoát 0.

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.` (mã thoát 0)

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` (mã thoát 0)

Run: `npm test`
Expected: qua toàn bộ 9 subtest, 0 fail, mã thoát 0.

---

### Task 3: Bổ sung xử lý lỗi thiếu tháng hoặc tháng sai dạng và kiểm tra hồi quy

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` (`src/month.js`).
- Produces: nhánh kiểm tra `monthText === undefined` và `!month` cho lệnh `unpaid` trong `src/app.js` (in bằng `console.error`, trả về mã thoát `1`).

- [ ] **Step 1: Thêm kiểm tra thiếu tháng và tháng sai dạng vào nhánh `unpaid` của `src/app.js`**

Giống nhánh `total`:
- Nếu `monthText === undefined`, gọi `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>')` và trả `1`.
- Nếu `!month`, gọi `console.error(\`Tháng không hợp lệ: \${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`)` và trả `1`.

- [ ] **Step 2: Kiểm thử các trường hợp lỗi, hồi quy phần cũ, trạng thái `data/`, rồi dừng để Nam đọc diff**

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` (in ra stderr, mã thoát 1)

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>` (in ra stderr, mã thoát 1)

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` (mã thoát 0)

Run: `npm test`
Expected: qua toàn bộ 9 subtest, 0 fail, mã thoát 0.

Run: `git status --short data/`
Expected: không in dòng nào ra màn hình, mã thoát 0.
