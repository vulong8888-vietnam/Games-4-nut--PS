# Retro Player

Chơi game NES, Mega Drive, SNES, PS1, N64, PSP, Saturn, Sega CD, Game Boy từ file bạn tải về. Chạy bằng EmulatorJS.

## Build APK cho Galaxy S21 (kéo thả trên GitHub, dùng Windows)

1. Vào github.com, bấm **New repository**, đặt tên (ví dụ `retro-player`), chọn **Public**, bấm **Create repository**.
2. Giải nén file zip. Mở thư mục vừa giải nén, bấm Ctrl+A chọn **tất cả** file và thư mục, kéo thả vào trang GitHub (mục **uploading an existing file**), đợi tải xong, bấm **Commit changes**.
3. Vào tab **Actions**. Workflow **Build APK** tự chạy, mất 5 đến 10 phút, chờ dấu tick xanh. Nếu chưa chạy: chọn Build APK, bấm **Run workflow**.
4. Vào mục **Releases** bên phải trang repo, tải `retro-player.apk` về Galaxy S21.
5. Trên S21 mở file APK. Nếu máy hỏi, bật **Cho phép cài ứng dụng từ nguồn này** cho trình duyệt hoặc ứng dụng Files, rồi cài. App chạy trên Android 10 trở lên, S21 đủ điều kiện.

### Nếu tab Actions không có workflow nào
Thư mục `.github` chưa được tải lên. Bấm **Add file, Create new file**, ở ô tên gõ `.github/workflows/build-apk.yml`, mở file `build-apk.yml` trong thư mục này, copy toàn bộ nội dung dán vào, bấm **Commit changes**.

### Nếu bước đăng lên Releases báo lỗi 403
Settings, Actions, General, Workflow permissions, chọn **Read and write permissions**, rồi chạy lại workflow.

### Cập nhật bản mới
Kéo thả đè các file mới lên repo, workflow tự build lại APK. Cài đè APK mới lên app cũ (game và ô lưu được giữ lại nếu cài đè, không gỡ app trước).
