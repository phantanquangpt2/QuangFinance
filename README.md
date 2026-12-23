# Quang Finance Android

Ứng dụng Android ghi thu/chi cá nhân, chạy offline và lưu dữ liệu trên thiết bị bằng WebView localStorage.

## Build APK bằng GitHub Actions
1. Mở tab **Actions** của repository.
2. Chọn workflow **Build Quang Finance APK**.
3. Nhấn **Run workflow** (nhánh main).
4. Khi chạy xong, mở lần chạy thành công và tải artifact **Quang-Finance-debug-APK**.
5. Giải nén artifact ZIP trên Android, mở file APK và cho phép cài đặt từ nguồn này nếu Android hỏi.

## Lưu ý
- Đây là APK debug để cài thử, chưa phải bản phát hành ký số.
- Dữ liệu chỉ lưu cục bộ trên điện thoại. Xuất JSON định kỳ để sao lưu.
- Số dư khởi tạo trong bản mẫu cần được kiểm tra/chỉnh lại trước khi sử dụng thực tế.
