# An Nhiên Spa – Website demo nâng cấp

Frontend tĩnh HTML/CSS/JavaScript, có thể triển khai trên Vercel (Framework Preset: Other, Build Command để trống, Output Directory `.`).

## Chạy thử
Mở `index.html` hoặc chạy local server trong thư mục dự án.

## Tài khoản demo
- Quản trị: `admin@annhienspa.vn` / `Admin@123`
- Nhân viên: `staff@annhienspa.vn` / `Staff@123`
- Khách hàng: tự đăng ký tại trang Đăng nhập.

Đăng nhập chỉ cần email và mật khẩu; vai trò được tự nhận diện theo tài khoản lưu trong dữ liệu demo.

## Nội dung đã bổ sung
- 6 sản phẩm mẫu và 5 dịch vụ spa mẫu.
- Ảnh minh họa SVG lưu cục bộ trong `assets/`, không phụ thuộc URL ảnh bên ngoài nên hạn chế lỗi ảnh.
- Đăng nhập tự nhận diện khách hàng/nhân viên/quản trị.
- Khu vực khách hàng và dashboard nhân viên/quản trị tách biệt.
- Đặt lịch có khoản cọc tham khảo 30%, voucher và chính sách hủy/hoàn tiền mẫu.
- Giỏ hàng, checkout demo, voucher campaign và vòng quay may mắn.
- Lượt quay và voucher được lưu vào dữ liệu demo và hiển thị trong dashboard nhân viên/quản trị trên cùng trình duyệt.
- Admin tạo nhân viên; Admin/nhân viên tạo tài khoản khách hàng.
- Thông tin liên hệ Quận 2/Thảo Điền là dữ liệu minh họa, không phải địa chỉ cơ sở đã xác minh.

## Cảnh báo rất quan trọng trước khi kinh doanh thật
Đây là **prototype frontend**, không phải hệ thống thương mại điện tử có bảo mật production. Tài khoản, mật khẩu, voucher, đơn hàng và lịch hẹn đang lưu trong `localStorage`; mật khẩu demo lưu dạng rõ; phân quyền chỉ mô phỏng phía trình duyệt. Dữ liệu không đồng bộ giữa các thiết bị/người dùng và không thể đảm bảo nhân viên/quản trị thấy lượt quay của khách ở thiết bị khác.

Không dùng để tiếp nhận dữ liệu cá nhân, đặt cọc hoặc thanh toán thật. Trước khi vận hành cần backend và cơ sở dữ liệu dùng chung (ví dụ Supabase), xác thực máy chủ, băm mật khẩu Argon2id/bcrypt, RBAC ở API, xác minh thanh toán từ nhà cung cấp, email/SMS, rate limit, chống CSRF/XSS/SQLi, nhật ký kiểm toán, sao lưu và kiểm thử bảo mật. Thanh toán online chưa được tích hợp; các phương thức thanh toán trong demo chỉ là lựa chọn mô phỏng.

Chính sách đặt cọc/hoàn tiền và thông tin liên hệ là nội dung mẫu; chủ cơ sở cần rà soát, thay bằng thông tin thật và xác nhận điều khoản trước khi công bố.
