# Ứng dụng thử cài đặt cho Band 9

Đây là ứng dụng Xiaomi Vela tối giản, chỉ dùng để kiểm tra xem Smart Band 9 đã ghép nối có chấp nhận gói ứng dụng RPK bên thứ ba và có thể khởi chạy ứng dụng đó hay không.

## Dấu hiệu thử nghiệm thành công

1. Mi Fitness Mod thông báo cài đặt hoàn tất.
2. Vòng hiển thị tên **THỬ NGHIỆM BAND 9**.
3. Màn hình hiển thị trạng thái **ỨNG DỤNG ĐANG CHẠY**.
4. Chạm nút **KIỂM TRA CẢM ỨNG** làm bộ đếm tăng lên.

Ứng dụng không yêu cầu quyền sức khỏe, vị trí, mạng hoặc quyền trên điện thoại. Ứng dụng không đọc dữ liệu cá nhân, thay đổi cài đặt vòng hay sửa đổi phần mềm vòng.

## Đóng gói khi không có máy tính

Dự án sử dụng giao diện dòng lệnh AIoT-toolkit công khai, được ghim phiên bản trong phần phụ thuộc phát triển.

Chạy trong thư mục này:

```bash
npm install
npm run build
```

Lệnh biên dịch sẽ tạo gói RPK thử nghiệm. Quy trình GitHub Actions cũng tự chạy khi dự án mẫu thay đổi và tải gói lên với tên kết quả `Band9-Install-Test-RPK`.

Tải gói từ trang chạy GitHub Actions. RPK không phải APK Android; đây là gói ứng dụng dành cho vòng đeo tay.

## Cách thử cài đặt

Thiết bị mục tiêu: Mi Fitness 3.60.0i + Xiaomi Smart Band 9, phiên bản phần mềm 2.3.98.

1. Tải gói RPK từ kết quả GitHub Actions.
2. Mở Mi Fitness Mod và bảo đảm Band 9 đã ghép nối, đang kết nối.
3. Mở mục **Ứng dụng bên thứ ba** trong bản sửa đổi.
4. Chọn tệp RPK vừa tạo; kiểm tra mã gói là `vn.phamducanh.band9installtest`.
5. Xác nhận cài đặt và chờ trạng thái cuối cùng.
6. Mở ứng dụng trên vòng, kiểm tra nội dung màn hình và bộ đếm chạm.

Nếu cài đặt thất bại, hãy ghi lại chính xác trạng thái hoặc thông báo lỗi từ Mi Fitness Mod cùng mẫu thiết bị và phiên bản phần mềm hiển thị trong ứng dụng. Ứng dụng xuất hiện trong danh sách chưa chứng minh ứng dụng chạy được; cần mở trực tiếp trên vòng để xác nhận.

## Thông tin gói

- Mã gói: `vn.phamducanh.band9installtest`
- Tên hiển thị: Thử nghiệm Band 9
- Phiên bản: 1.0.0 (mã phiên bản 1)
- Thiết bị đích: đồng hồ Vela (`deviceTypeList: watch`)
- Chiều rộng thiết kế: 96 dp, dành cho màn hình Smart Band 9 rộng 192 px
