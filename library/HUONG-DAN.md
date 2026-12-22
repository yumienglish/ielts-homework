# Thư viện Yumi: kho tài liệu chung của cô và Linh

Trang dạng bảng giống Padlet. Mỗi **pack** là một cột, và cô cùng Linh đều đăng được file, link hoặc ghi chú vào đó. Bài đăng mặc định **thu gọn thành một dòng**. Bấm vào dòng đó để xem mô tả, tag và ảnh xem trước.

## Dữ liệu nằm ở đâu?

| Thứ gì | Lưu ở đâu |
|---|---|
| File tải lên (PDF, Word, ảnh, mp3…) | **Google Drive của cô**, thư mục `📚 Thư viện Yumi`. Mỗi pack là một thư mục con cùng tên |
| Danh sách bài đăng (tiêu đề, tag, mô tả, người đăng, ngày) | Google Sheet **`Thư viện Yumi – dữ liệu`** trong thư mục trên. Tab `PACKS` chứa danh sách pack, tab `ITEMS` chứa danh sách bài |
| Trang web | GitHub Pages, cùng chỗ với trang bài tập. Trang **không chứa dữ liệu**, chỉ đọc và ghi qua Apps Script |

- **Xóa một bài:** file được chuyển vào **Thùng rác Drive** và khôi phục được trong 30 ngày. Dòng của bài trong Sheet vẫn còn, chỉ bị đánh dấu ở cột "Đã xóa".
- **Không nên sửa tay** cột ID trong Sheet. Các cột khác như tiêu đề, tag hay mô tả thì sửa được, sau đó bấm 🔄 trên trang để cập nhật.

---

## A. Cài máy chủ (Google Apps Script), làm 1 lần, khoảng 5 phút

1. Đăng nhập Gmail **tqmai1996@gmail.com**, mở <https://script.google.com> và bấm **New project**. Đặt tên dự án là `Thư viện Yumi`.
   Đây là một dự án **riêng**, không dán chung với `BTVN` hay `Speaking`.
2. Xóa code mẫu, dán toàn bộ [`apps-script/Library.gs`](../apps-script/Library.gs) vào, rồi bấm 💾 **Save**.
3. Chọn hàm **`setup`** rồi bấm **▶ Run**. Google sẽ hỏi quyền: bấm **Review permissions → Advanced → Go to Thư viện Yumi (unsafe) → Allow**.
   Hộp thư sẽ nhận email **"Thư viện Yumi: cài đặt thành công ✅"**, kèm link thư mục Drive và link Sheet.
4. Bấm **Deploy → New deployment →** ⚙ **Web app**, rồi chọn:
   - **Execute as:** `Me`
   - **Who has access:** `Anyone`. Bắt buộc chọn mục này để trang gọi được máy chủ.
   - Bấm **Deploy** rồi **copy Web app URL**. URL kết thúc bằng `/exec`.
5. Mở [`library/app.js`](app.js) và sửa dòng 5:
   ```js
   const SCRIPT_URL = 'PASTE_APPS_SCRIPT_URL_HERE';
   ```
   Thay bằng URL vừa copy, giữ nguyên dấu nháy.

6. **Bật Lịch tuần tự động** (làm 1 lần): trong Apps Script, chọn hàm **`enableScheduleSync`** rồi bấm **▶ Run**. Google sẽ hỏi thêm quyền chạy hẹn giờ, cô bấm **Allow**. Script sẽ:
   - tìm file **Quản lý lớp học** trong Drive và **chỉ đọc** tab `Lop` (màu lớp) và `Lich` (ngày, giờ, mã lớp) — **không đọc giáo án, học phí hay danh sách học sinh**;
   - tạo bài **📅 Lịch dạy tuần** trên bảng Ghi chú, tô màu theo đúng màu lớp;
   - tự đồng bộ lại **6 tiếng một lần**.
   Nếu báo *không tìm thấy file*, mở file Quản lý lớp học, copy ID trong link (`/d/`**`ID`**`/edit`) và dán vào `QUAN_LY_SHEET_ID` ở đầu `Library.gs`.

7. **Bật báo Zalo khi Linh đăng tài liệu / bình luận mới** (tùy chọn, không gửi email): trong Apps Script của Thư viện Yumi, mở **⚙ Cài đặt dự án → Thuộc tính tập lệnh (Script Properties)** và thêm 2 dòng `ZALO_BOT_TOKEN` và `ZALO_CHAT_ID` (lấy từ `~/.claude/zalo/`). Sau đó chạy hàm **`testZaloNotify`** để kiểm tra. (Không bao giờ dán token vào Sheet Thư viện.)

> **Sửa `Library.gs` sau này:** vào **Deploy → Manage deployments → ✏️ → Version: New version → Deploy**. URL không đổi.
>
> **Sửa giao diện (`app.js`, `style.css`) sau này:** đổi số `?v=…` ở cuối hai dòng `style.css?v=…` và `app.js?v=…` trong `library/index.html` (ví dụ đổi thành ngày sửa). Nếu không đổi, trình duyệt có thể vẫn dùng bản cũ đã lưu tạm.

## B. Đăng trang

Push thư mục `d:\Syllabus` lên GitHub như các trang bài tập khác. Sau 1–2 phút trang sẽ có ở địa chỉ:
**<https://yumienglish.github.io/yumi-english/>**

Trang này **không** có link trong mục lục bài tập của học sinh, nên học sinh không thấy.
Gửi link cho Linh qua Zalo. Lần đầu vào, mỗi người bấm **Cô** hoặc **Linh**. Máy sẽ nhớ cho các lần sau. Muốn đổi người thì bấm 🔁 **Đổi người**.

> **Không có mã truy cập:** ai có link trang đều xem, đăng, sửa và xóa được. Chỉ gửi link cho người cần dùng. Nếu lỡ xóa nhầm, file vẫn nằm trong Thùng rác Drive 30 ngày, còn dòng dữ liệu vẫn nằm trong Sheet (xóa chữ `TRUE` ở cột "Đã xóa" là bài hiện lại).

---

## Cách dùng

- **Thêm bài:**
  - Bấm nút **＋ Thêm** góc dưới, hoặc **＋ Thêm** trong từng pack. Chọn 📄 File, 🔗 Link hoặc 📝 Ghi chú.
  - **Kéo thả file thẳng vào một pack** để tải lên nhanh. Có thể chọn nhiều file cùng lúc.
  - Mỗi file tối đa **20MB**. File lớn hơn, ví dụ video, thì tải lên Drive trước rồi dán link.
- **Xem nhanh:**
  - Mỗi bài chỉ hiện một dòng. Bấm vào **tên bài** để mở file, bấm vào **chỗ khác trên dòng** để xem mô tả, tag và ảnh.
  - Mỗi pack hiện 8 bài mới nhất, các bài còn lại nằm trong **▾ Xem thêm**.
  - Nút **▾ Mở hết** ở trên cùng mở tất cả các bài ra. Bấm lần nữa để thu gọn lại.
- **Tìm lại:**
  - Gõ vào ô tìm kiếm, **gõ không dấu cũng được** ("bai tap" vẫn tìm ra "Bài tập").
  - Gõ `#listening` để lọc theo tag, hoặc bấm vào một tag để lọc ngay.
  - Các chip phía trên lọc theo loại (Tài liệu, Ảnh, Audio, Link, Ghi chú) và theo người đăng.
- **Thả tim ❤️ và bình luận 💬:** mở một bài ra, bấm 🤍 để thả tim (bấm lại để bỏ). Gõ vào ô *Viết bình luận…* rồi nhấn **Enter** để gửi, **Shift+Enter** để xuống dòng. Bài nào có tim hoặc bình luận sẽ hiện số ❤️ và 💬 ngay trên dòng thu gọn. Mỗi người chỉ xóa được bình luận của chính mình (nút ✕).
- **Lịch dạy tuần 📅:** tự lấy từ web Quản lý lớp học (chỉ ngày, giờ, mã lớp), luôn hiện tuần hiện tại (Thứ Hai → Chủ nhật), có tô vàng ngày hôm nay. Tự cập nhật **6 tiếng/lần**, hoặc bấm **🔄 Đồng bộ** để cập nhật ngay.
- **Mở nhanh theo lớp từ Mia's Classroom:** thêm `?q=PET01` vào cuối link (nút **📚 Tài liệu lớp** trong Mia's Classroom tự mở đúng link này) để lọc sẵn tài liệu của lớp đó.
- **Tên tháng tự đổi:** gõ `{MONTH}` trong tiêu đề, ví dụ `Task {MONTH}` sẽ hiện thành *Task NOVEMBER*, sang tháng 12 tự thành *Task DECEMBER*.
- **Bút tô trên ghi chú 🖍️:** chọn bút vàng / hồng / xanh ở cuối thẻ ghi chú rồi bôi đen chữ để tô; 🧽 để bỏ màu.
- **Ô đánh dấu việc ☐:** trong ghi chú, gõ `☐` ở đầu dòng việc. Bấm vào ô khi làm xong → ô xanh ✔ và cuối dòng tự ghi ngày giờ + người đánh dấu (vd *✔ 22/12 15:10 · Linh*); bấm lại để bỏ. Dòng tiêu đề buổi có `━━` tự hiện tổng **✔ đã xong/tổng** của các ô bên dưới.
- **Ghi rõ lớp:** đặt mã lớp ở đầu tiêu đề và ngăn bằng ` · `, ví dụ `PET01 · Unit 6 Kahoot`. Mã lớp sẽ hiện thành nhãn có màu giống màu lớp bên lịch dạy.
- **Ghim 📌:** bài ghim luôn nằm đầu pack. Bật bằng cách bấm ✏️ **Sửa** rồi tick **Ghim**.
- **Màu bài:** chọn một trong 20 màu khi đăng, hoặc đổi màu sau bằng ✏️ **Sửa**. Ô gạch chéo nghĩa là không màu. Pack cũng dùng cùng bảng màu này.
- **Chuyển pack, sửa, xóa:** bấm ✏️ **Sửa** trên bài. Khi chuyển pack, file trong Drive cũng được chuyển sang thư mục mới.
- **Pack:**
  - Các pack xếp thành lưới, **mỗi hàng tối đa 4 pack**. Pack mới thêm vào sẽ nằm ở hàng dưới. Trên điện thoại, các pack xếp dọc.
  - Bấm **＋ Thêm pack mới** (ô cuối cùng) để tạo pack.
  - Bấm **⋯** trên đầu pack để đổi tên, emoji, màu hoặc dời thứ tự.
  - Chỉ xóa được pack khi pack đã trống.
- **Cập nhật:** khi một người đăng bài, người kia bấm 🔄 để thấy. Trang cũng tự tải lại khi quay lại tab sau hơn 1 phút.

## Lưu ý

- Ai có **link của một file** đều mở được file đó, giống Padlet. Vì vậy **không** đưa thông tin học phí hay dữ liệu nhạy cảm vào thư viện.
- File nằm trong Drive của cô nên dùng chung **15GB miễn phí** của tài khoản Google.
- Bài Lịch tuần chỉ chứa **ngày, giờ, mã lớp và màu lớp**. Thư viện không đọc học phí hay thông tin học sinh từ file Quản lý lớp học.
- Bình luận được lưu ở tab `COMMENTS` trong Sheet dữ liệu. Thả tim được lưu ở cột *Thả tim (ai)* của tab `ITEMS`.
