# App "Tài chính" — hướng dẫn cho Claude khi cải tiến

PWA quản lý chi tiêu cá nhân. Ưu tiên số 1: **offline & riêng tư**, số 2: **tối giản**.

## Cấu trúc
- `index.html` — toàn bộ app (HTML + CSS + JS thuần, không framework, không build).
- `sw.js` — service worker, cache offline. Tên cache = phiên bản app.
- `manifest.json`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png` — cài như app (logo cún mặc vest từ 1.7.3).
- `ocr/` — Tesseract.js v6 chạy local (đọc ảnh giao dịch). `ocr/worker.min.js` đã vá 1 chỗ: `t.data` → `t.code` khi truyền ngôn ngữ dạng object. Dữ liệu tiếng Việt ở `ocr/lang/vie-traineddata-gz.b64.txt` (base64 của .gz).

## Quy tắc bắt buộc
1. Không thêm bất kỳ request mạng nào ra ngoài, không CDN, không analytics. Giữ thẻ CSP (`connect-src 'self' https://www.googleapis.com`). Ngoại lệ DUY NHẤT: đồng bộ Google Drive (`syncNow`), chỉ quyền `drive.appdata`, dữ liệu luôn mã hoá AES-GCM bằng mật khẩu đồng bộ trước khi tải lên — không bao giờ gửi dữ liệu chưa mã hoá. Service worker chỉ cache request cùng origin.
2. Dữ liệu: localStorage key `tc.v1` (`wv` = đã chạy thiết lập 2 ví mặc định Tiền mặt `w1` + BIDV `wbank`; từ 1.6.1 ví `wbank` tên cũ "Ngân hàng điện tử" tự đổi thành "BIDV" qua `fixBank()` trong `load()` và `merge()`) (cài đặt đồng bộ theo từng máy ở `tc.sync.*`), object `S` = {v,u,budget,budgets,wallets,cats,tx,del,rec,repo}. Mọi thay đổi schema phải **tương thích ngược** (migrate trong `load()`) và xử lý trong `merge()` (gộp file sao lưu theo id + `u`, xoá bằng tombstone `del`).
3. Giao dịch: `{id,t:'chi'|'thu'|'chuyen',a,c,w,w2?,n,d:'YYYY-MM-DD',c0,u,r?,p?}`. `p` (từ 1.9.0) = tên người vay/cho vay, chỉ ghi khi danh mục là Cho vay/Trả nợ/Thu nợ/Đi vay (theo tên đã đổi qua `cx`, hàm `debtSign`); `merge()` giữ `p`. Định kỳ sinh id cố định `${rec.id}_${date}` để không trùng khi gộp.
4. Không dùng alert/confirm/prompt — dùng `ask()` / `askPw()` có sẵn. Chuỗi hiển thị luôn qua `esc()`.
5. Giao diện tiếng Việt, mobile-first, tối giản; tôn trọng dark mode; tối đa 3 tab.
6. Mỗi lần thay đổi: tăng `APP_VER` trong index.html **và** tên cache `C` trong sw.js cho khớp (app sẽ hiện "Đã có bản cập nhật").
7. Bộ đọc giao dịch: `findAmount/findDate/findNote/guessCat/guessWallet/splitChunks/parseChunk`. Khi sửa cho định dạng mới, giữ đúng các định dạng cũ (SMS Techcombank/VCB, biên lai chuyển khoản, màn lịch sử nhiều dòng).
8. Kiểm tra trước khi commit: mở app bằng `python3 -m http.server`, thêm/sửa/xoá giao dịch, xuất–nhập sao lưu, không lỗi console.

9. Nhập số tiền (`parseAmt`): số trần < 100.000 hiểu là nghìn (50 → 50.000, 1200 → 1.200.000, 1,5 → 1.500); giữ nguyên khi có dấu chấm ngăn nghìn, ≥100.000, có đuôi đ/₫, hoặc là thừa số sau * /. Điền lại ô nhập luôn dùng `amtStr()` để số < 1.000 không bị nhân lên.
10. Quy trình giao bản: làm trực tiếp trên kho GitHub `mvk2210/taichinh` (không hỏi Kiên gửi file). Sau khi tự kiểm tra đạt (mục 8), commit và push thẳng lên `main` — GitHub Pages tự triển khai, app hiện "Đã có bản cập nhật". Trước khi push luôn `fetch` + `rebase` lên `origin/main`; nếu bản trên kho đã dùng cùng số phiên bản thì tăng tiếp `APP_VER` + cache `C`.
11. Ví mặc định khi tạo giao dịch mới (nhập tay, thêm nhanh từ ảnh/SMS khi không nhận ra ví) là **BIDV** (`wbank`, hàm `defW()`), tick sẵn nhưng người dùng vẫn chọn lại ví khác (Tiền mặt…) được. Không ép mọi giao dịch vào BIDV. Khi sửa luồng tạo giao dịch phải giữ hành vi này.
12. Cài đặt › Ví: ô số là **số dư hiện tại** (từ 1.8.2). Lưu thì suy ra `init` = số gõ − (số dư app tính − `init`); không tạo giao dịch điều chỉnh, schema không đổi.
13. Thống kê (1.9.0): chi theo danh mục gom theo nhóm (`catRows`), ngân sách nhóm tính cả mục con; có chế độ Năm (`sv`). Nhắc sao lưu (`backupDue`): 30 ngày, 90 ngày nếu bật đồng bộ, hoãn 7 ngày ở `tc.bkSnooze`. Lọc khoảng ngày ở `lf.a`/`lf.b`.
14. Hạn mức theo tháng (1.10.0): `S.bm` = {`YYYY-MM`: mức riêng đúng tháng đó, `YYYY-MM+`: mức chung từ tháng đó trở đi}, mỗi mục `{b: tổng, c: {danh mục: số}, u}` hoặc `{x:1,u}` = đã bỏ. Luôn đọc qua `bud(k)`, không đọc thẳng `S.budget`/`S.budgets` (chỉ còn là mức nền cho tháng trước khi có `bm`, giữ để tương thích). `merge()` gộp từng mục theo `u`. Chỉnh một tháng không được làm đổi tháng khác; "trở đi" không đổi tháng đã qua.
