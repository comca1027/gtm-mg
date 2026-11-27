# Disclaimer

Trang đọc manga từ Google Drive, chạy trên GitHub Pages. Soạn ngày 27/11/2026.

## 1. Thông tin data

> (Note: Kiểm tra tại repo How to › GTM manga, không có tại bản public.)

## 2. How it works

Có ba phần tách biệt:

1. GitHub Pages chứa file `index.html` (code của trang)
2. Google Drive chứa các file PDF (manga).
3. API key (Google Cloud Console) cho phép GitHub Pages đọc folder Drive.

Khi mở trang, trình duyệt tải code từ GitHub để tái tạo trang web, sau đó hỏi thẳng Google Drive danh sách PDF và tải từng trang khi cuộn tới.

Dữ liệu không đi qua máy chủ nào khác, và không được lưu vào thiết bị hiện tại đang sử dụng. Thiết bị hiện tại chỉ nhớ tập và trang đọc gần nhất (mặc định của web cache).

Trang web truy cập dữ liệu drive sử dụng bộ đọc PDF (pdf.js) từ cdnjs theo thời gian thực, không lưu trữ dữ liệu thực tế. Nếu file hoặc folder bị xoá trên drive, trang web sẽ mất khả năng đọc.

## 3. Cách xây dựng & cập nhật web

### 3.1. Cập nhật input trên Google Drive

1. Tạo folder, upload các file PDF đặt tên theo format `Vol 1.pdf`, `Vol 2.pdf`, … Các file phải nằm trực tiếp trong folder, không nằm trong folder con. Trang web sắp xếp tập theo số thứ tự trong tên file.
2. Mặc định quyền truy cập hiện tại của Google Drive "Anyone with the link" (quyền Viewer) để bất kì thiết bị nào cũng có thể đọc được file PDF qua trang web.
3. Trong trường hợp Restrict folder, cần cấp quyền user đọc thông qua project trên Google Cloud. Khi đó, user khi truy cập web cần đăng nhập tài khoản google để đọc được file.

### 3.2. Cập nhật connector trên Google Cloud Console

1. Vào console.cloud.google.com, chọn project hiện tại (Wandesk)
2. Mở APIs & Services › Library, tìm Google Drive API, bấm Enable để cho phép truy cập Google Drive
3. Mở APIs & Services › Credentials › Create credentials › API key. Copy key (bắt đầu bằng `AIza`).
4. Bấm vào key để đặt hạn chế tiếp cận từ truy cập ngoài (vì key nằm trong code công khai):
   - Application restrictions: Websites, thêm `https://comca1027.github.io/*`.
     Trong trường hợp thay đổi username trên Github, cần cập nhật lại link mới tại đây.
   - API restrictions: Restrict key, chọn Google Drive API

### 3.3. Cấp quyền truy cập trên file index.html

Trong phần `<script>`, cập nhật lại API key và Folder ID tại 2 dòng sau:

```js
const API_KEY = '';
const FOLDER_ID = '1z4gTxbn2whT8P1iP4GpRMA2xQFKI-Po2';
```

### 3.4. Tạo website qua GitHub Pages

1. Tạo repository Public tên `gintama-manga`.
2. Upload `index.html` vào cấp ngoài cùng, chọn commit vào nhánh `main`.
3. Tạo page: Settings › Pages › Source: Deploy from a branch, Branch: `main`, thư mục `/ (root)` › Save.
4. Sau 1-2 phút cập nhật dữ liệu html, trang có thể truy cập qua link https://comca1027.github.io/gintama-manga/.

## 4. AI disclaimer

### 4.1. Phần mục AI được phép thực hiện

Claude thiết kế và viết code cho website (file `index.html`), kiểm tra JavaScript của code bằng công cụ trong môi trường của Claude code, và hướng dẫn setup trên Google Cloud.

### 4.2. Phần mục chặn AI tiếp cận

- Claude không được cấp quyền kết nối Google Drive trong quá trình build; không mở, đọc, tải hay xử lý các file PDF.
- Claude không nắm thông tin data của Project trên Google Cloud (bao gồm API key, Client ID và Client secret); không đăng nhập hay thao tác trên Google Cloud, Google Drive, GitHub.
- Bộ nhớ của Claude được tắt. Claude không nhớ về project này trong các cuộc trò chuyện tiếp theo. Thông tin về project này chỉ được lưu trữ thông qua tài liệu này.

> **Lưu ý:** ID folder nằm trong mã nguồn công khai của repo trên GitHub, nên người xem mã nguồn có thể mở folder trực tiếp trên Drive.

### 4.3. Lưu ý khi làm việc với AI trong lần tiếp

Trong trường hợp cần sự can thiệp của AI trong việc chỉnh sửa lại nội dung của website hoặc thay đổi luồng xử lý, cần thực hiện 2 bước sau trước khi đưa file cho AI:

1. Xoá dữ liệu về API key trên `index.html`; và
2. Xoá dữ liệu về thông tin data trên file readme này.

Một số thay đổi nhỏ (sửa trực tiếp trên file `index.html`):

| Mục đích | Vị trí cần sửa | Ghi chú |
|---|---|---|
| Folder manga | `const FOLDER_ID` | Gắn ID folder mới. Folder mới phải được chia sẻ "Anyone with the link", nếu Restrict cần thay đổi luồng xử lý trong Google Cloud |
| API key | `const API_KEY` | Gắn API key mới |
| Khoảng cách giữa các trang | `gap:5px` trong CSS `#pages` | |
| Màu nền | `--paper` trong `:root` | |
| Độ nét hình | `Math.min(window.devicePixelRatio \|\| 1, 2)` | Giảm xuống 1 để nhẹ và nhanh hơn, tăng lên 3 để nét hơn nhưng tốn bộ nhớ cache của thiết bị. |
| Số trang tải trước | dòng có `lo`, `hi`, `rlo`, `rhi` trong hàm `tick` | Tăng số để tải nhiều trang trước hơn, đổi lại tốn bộ nhớ và dữ liệu của thiết bị. |
| Thời gian toolbar tự ẩn | số `2500` trong hàm `showBarNow` | Đơn vị mili giây |
| Độ nhạy ẩn/hiện toolbar khi cuộn | `y > 80` và `Math.abs(d) > 6` trong hàm `onScroll` | |
| Chữ trên nút, tiêu đề | phần HTML ở đầu file | |
| Thêm hoặc xoá tập | Thêm hoặc xóa file PDF trong folder Drive | Trang tự đọc lại danh sách mỗi lần mở, không cần sửa code. Cần follow theo đúng quy tắc đặt tên vol hiện tại. Ví dụ: `Vol 12.pdf` |

## 5. Trường hợp cần hạn chế truy cập website/ project

### 5.1. Ngừng truy cập hoàn toàn

Để ngắt kết nối đến Google Drive, thực hiện 1 trong 2 phương án sau:

- Google Drive: Đổi quyền truy cập folder sang Restricted.
- Google Cloud Console: Credentials › bấm vào API key › Delete. Trang sẽ không đọc được nữa.

Trong trường hợp cần xoá cả project, thực hiện cả 2 bước sau:

- Xoá trang web trên Github:
  - Tắt trang nhưng giữ code: Settings › Pages › Unpublish site.
  - Xóa repository: Settings › kéo xuống Danger Zone › Delete this repository › nhập tên repository. Địa chỉ đọc ngừng hoạt động.
- Xoá project trên Google Cloud Console: Truy cập console.cloud.google.com › chọn project ở thanh trên cùng › IAM & Admin › Settings › Shut down › nhập mã project để xác nhận. Google giữ khoảng 30 ngày và có thể khôi phục ở IAM & Admin › Manage resources › Restore, sau đó xóa vĩnh viễn.

### 5.3. Hạn chế truy cập đến một số user cụ thể

1. Drive: đặt folder về Restricted, rồi Share folder với từng Gmail với quyền Viewer.
2. Cloud Console › Google Auth Platform › Get started (nếu chưa thiết lập): chọn External, điền tên app và email.
3. Google Auth Platform › Audience › Test users › Add users: thêm đúng các Gmail đã được chia sẻ. Giới hạn 100 người.
4. Google Auth Platform › Clients › Create client › Web application. Ở "Authorized JavaScript origins" thêm `https://comca1027.github.io` (không có `/gintama-manga/` ở cuối). Copy Client ID.
5. Sử dụng file index bản đăng nhập, gắn Client ID vào dòng `let CLIENT_ID = '';`, kiểm tra `FOLDER_ID`, rồi upload lên GitHub thay `index.html`. Bản này không dùng `API_KEY`.
6. Người đọc mở trang, bấm Connect Google Drive, đăng nhập. Google sẽ cảnh báo "chưa xác minh". Họ chọn Advanced rồi tiếp tục.
