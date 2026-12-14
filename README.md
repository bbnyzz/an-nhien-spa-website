# An Nhiên Spa – Website starter for Vercel

Website responsive dạng frontend demo, dùng HTML/CSS/JavaScript thuần, có thể deploy static trên Vercel.

## Chạy thử
- Mở `index.html` trực tiếp hoặc chạy local server trong thư mục này.
- Không cần build command.
- Vercel: Import repository hoặc upload project; Framework Preset chọn `Other`, Build Command để trống, Output Directory `.`.

## Tài khoản demo
- Admin: `admin@annhienspa.vn` / `Admin@123`
- Nhân viên: `staff@annhienspa.vn` / `Staff@123`
- Khách hàng: đăng ký mới tại trang Đăng nhập.

## Những gì đã có trong bản demo
- Giao diện khách hàng: trang chủ, dịch vụ, sản phẩm, ưu đãi, giới thiệu, liên hệ.
- Đăng ký khách hàng; đăng nhập theo vai trò Customer / Staff / Admin.
- Tách dashboard nhân viên và quản trị; khách hàng không thấy nút quản trị.
- Đặt lịch demo, giỏ hàng, tạo đơn hàng demo, tài khoản khách hàng.
- Admin tạo tài khoản nhân viên; Admin và Staff tạo tài khoản khách hàng.
- Admin quản lý danh mục dịch vụ/sản phẩm mẫu, Staff/Admin xử lý lịch hẹn và đơn hàng.
- Dữ liệu demo lưu trong localStorage/sessionStorage của trình duyệt.

## Cảnh báo trước khi kinh doanh thật
Đây là frontend prototype. Không dùng tài khoản/mật khẩu demo hoặc localStorage để lưu dữ liệu khách hàng thật. Đăng nhập và phân quyền hiện chỉ mô phỏng phía trình duyệt, không an toàn trước người dùng có kỹ thuật. Cần triển khai backend/API có xác thực máy chủ, cơ sở dữ liệu, mật khẩu băm (Argon2id/bcrypt), RBAC ở server, xác minh giao dịch từ cổng thanh toán, email/SMS, chống CSRF/XSS/SQLi, rate limit, backup và nhật ký kiểm toán. Tích hợp cổng thanh toán và giao vận chưa được cấu hình. Thông tin địa chỉ, hotline, email và chính sách hiện là dữ liệu mẫu cần thay thế.

## Lưu ý dữ liệu
Dữ liệu demo nằm trong trình duyệt hiện tại. Có thể xóa bằng cách xóa Local Storage key `annhienSpa_v1` và `an_cart` trên trình duyệt.
