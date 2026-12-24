# BỂ KHỔ 2.0 – Personal Finance Android

Ứng dụng Android quản lý tài chính cá nhân, chạy offline và lưu dữ liệu trên thiết bị bằng WebView localStorage.

## Có gì mới trong nhánh `feature/be-kho-2`
- Dashboard ưu tiên **tiền khả dụng** sau khi trừ khoản phải trả và tiền đã dành cho mục tiêu.
- Ghi thu/chi với danh mục và tài khoản.
- Nhập nhanh nhiều khoản bằng câu tự nhiên, xem trước rồi xác nhận.
- Quản lý nhiều tài khoản và chuyển tiền nội bộ.
- Thiết lập ngân sách tháng.
- Theo dõi khoản phải trả và mục tiêu tiết kiệm.
- Sao lưu JSON, xuất CSV và khôi phục JSON qua trình chọn file Android.
- Giữ cơ chế đọc dữ liệu `qf_state` cũ để nâng cấp cấu trúc mà không chủ động xóa giao dịch/số dư hiện có.

## Build APK thử nghiệm
1. Mở tab **Actions** của repository.
2. Chọn workflow **Build Quang Finance APK**.
3. Nhấn **Run workflow**.
4. Ở mục Branch, chọn `feature/be-kho-2`.
5. Khi chạy xong, mở lần chạy thành công và tải artifact **Be-Kho-2-Android-APK**.
6. Giải nén ZIP và cài APK trên Android.

## Lưu ý quan trọng trước khi cài
- Đây là APK debug để thử nghiệm, chưa phải bản phát hành ký số.
- **Không gỡ ứng dụng cũ hoặc xóa dữ liệu ứng dụng trước khi xác nhận đã sao lưu được dữ liệu.**
- Nếu Android báo không thể cập nhật do chữ ký khác, hãy dừng lại; không chọn gỡ ứng dụng cũ nếu dữ liệu chưa được sao lưu.
- Bản mới có chức năng sao lưu/khôi phục JSON dùng trình chọn file Android. Nên sao lưu ra một vị trí an toàn và thử khôi phục trước khi dùng làm dữ liệu chính.
- Số dư khởi tạo trong bản mẫu chỉ là dữ liệu mẫu. Hãy kiểm tra lại trước khi dùng thực tế.
- Ứng dụng chưa kết nối ngân hàng và không tự thực hiện thanh toán.
