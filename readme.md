# readme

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

## 3. AI disclaimer

### 3.1. Phần mục AI được phép thực hiện

Claude thiết kế và viết code cho website (file `index.html`), kiểm tra JavaScript của code bằng công cụ trong môi trường của Claude code, và hướng dẫn setup trên Google Cloud.

### 3.2. Phần mục chặn AI tiếp cận

- Claude không được cấp quyền kết nối Google Drive trong quá trình build; không mở, đọc, tải hay xử lý các file PDF.
- Claude không nắm thông tin data của Project trên Google Cloud (bao gồm API key, Client ID và Client secret); không đăng nhập hay thao tác trên Google Cloud, Google Drive, GitHub.
- Bộ nhớ của Claude được tắt. Claude không nhớ về project này trong các cuộc trò chuyện tiếp theo. Thông tin về project này chỉ được lưu trữ thông qua tài liệu này.
