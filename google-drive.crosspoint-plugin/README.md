# Google Drive Plugin for CrossPoint (reTerminal Sticky)

Browse and download books and documents directly from your Google Drive to your e-reader.

## Features
- **OAuth 2.0 Device Code Login (QR Code):** Simply scan the QR code on the E-ink screen with your phone to log in.
- **Silent Session Refresh:** Automatically refreshes tokens when expired without re-login.
- **Hierarchical Folder Navigation:** Tap any folder to open, press Back to navigate to parent folder.
- **Smart Book Filtering:** Shows only supported book files (`.epub`, `.pdf`, `.txt`, `.mobi`, `.cbz`) and folders.
- **Direct SD Download:** Books are saved to `/books/GoogleDrive/`.

---

## Cấu hình / Configuration

### 1. Thiết lập Google Cloud (Làm 1 lần duy nhất - Miễn phí)
1. Truy cập [Google Cloud Console](https://console.cloud.google.com/).
2. Tạo một Dự án mới (New Project), ví dụ đặt tên: `CrossPoint Reader`.
3. Vào **APIs & Services** > **Library**, tìm **Google Drive API** và nhấn **Enable**.
4. Vào **APIs & Services** > **OAuth consent screen**:
   - Chọn **External**, nhấn **Create**.
   - Điền App name và email của bạn, lưu lại.
   - Thêm Scope: `https://www.googleapis.com/auth/drive.readonly`.
   - Trong mục **Test users**, thêm địa chỉ Gmail của bạn.
5. Vào **APIs & Services** > **Credentials**:
   - Nhấn **Create Credentials** > **OAuth client ID**.
   - Application type: Chọn **TVs and Limited Input devices**.
   - Đặt tên và nhấn **Create**.
   - Bạn sẽ nhận được **Client ID** và **Client Secret**.

### 2. Thiết lập trên thẻ SD hoặc Web UI
1. Mở file `config.json` trong thư mục plugin này (`/.crosspoint/plugins/google-drive/config.json`).
2. Điền Client ID và Client Secret:
```json
{
  "client_id": "YOUR_CLIENT_ID.apps.googleusercontent.com",
  "client_secret": "YOUR_CLIENT_SECRET"
}
```
*(Bạn cũng có thể cấu hình qua Web UI của thiết bị tại mục Settings).*

---

## Hướng dẫn sử dụng
1. Bật Wi-Fi trên máy đọc sách.
2. Từ màn hình chính, vào **Plugins** > chọn **Google Drive**.
3. Màn hình sẽ hiện **Mã xác thực** và **Mã QR**:
   - Dùng điện thoại quét mã QR (hoặc truy cập google.com/device).
   - Nhập mã hiển thị trên màn hình E-ink.
   - Nhấn Cho phép (Allow).
4. Máy sẽ tự động tải danh sách thư mục và file sách trong Google Drive của bạn!
