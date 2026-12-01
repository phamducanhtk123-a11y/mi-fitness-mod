# Mi Fitness Mod

Bản sửa đổi không chính thức của **Mi Fitness 3.60.0i** dành cho vòng đeo tay và đồng hồ Xiaomi. Dự án hỗ trợ giao diện tiếng Việt, kiến trúc arm64-v8a và armeabi-v7a.

- [Tải bản phát hành mới nhất](https://github.com/rbntermit/mi-fitness-mod/releases/latest)
- [Xem tất cả phiên bản](https://github.com/rbntermit/mi-fitness-mod/releases)

## Tính năng

- Tự điền thủ công thời gian của báo thức hệ thống gần nhất trên điện thoại khi thêm báo thức cho vòng đeo tay.
- Cài mặt đồng hồ và ứng dụng cho thiết bị tương thích từ tệp trên điện thoại.
- Cài chương trình cơ sở từ tệp, kèm kiểm tra mẫu thiết bị, phiên bản, nhánh phát hành và mức pin.
- Giảm thông báo trùng lặp và đồng bộ chế độ Không làm phiền.
- Tạm dừng chuyển tiếp thông báo ứng dụng khi điện thoại bật chế độ Không làm phiền. Mặc định tắt.
- Tạm dừng màn hình luôn bật (AOD) khi điện thoại bật Không làm phiền trên một số phiên bản phần mềm toàn cầu của Smart Band 10. Mặc định tắt.
- Bản 10: thêm tùy chọn bỏ biểu tượng cảm xúc trong thông báo và chuyển thông báo thành CHỮ IN HOA. Cả hai mặc định tắt.
- Việt hóa mục thẻ NFC và làm mới danh sách thẻ khi quay lại màn hình.
- Ghi nhật ký ứng dụng, thiết bị và các bước đăng nhập; hỗ trợ lưu và chia sẻ nhật ký.
- Kiểm tra và cập nhật bản sửa đổi ngay trong ứng dụng. Tự kiểm tra khi mở ứng dụng tối đa mỗi 6 giờ; có thể kiểm tra thủ công bất cứ lúc nào.
- Ẩn quảng cáo và thành phần giao diện thừa, đặt vị trí thời tiết thủ công và chọn ngôn ngữ cho vòng đeo tay.
- Tắt tính bước chân từ điện thoại trên điện thoại Xiaomi.
- Tắt thống kê Firebase; không ghi thông tin bí mật của phiên đăng nhập vào nhật ký.

Tính khả dụng phụ thuộc vào mẫu thiết bị và phiên bản phần mềm. Bản sửa đổi không thể bổ sung phần cứng còn thiếu và không đảm bảo những chức năng mà thiết bị không hỗ trợ.

## Thay đổi theo phiên bản

### Bản 18
- Trong màn hình tạo báo thức mới trên vòng, thêm nút **Lấy giờ báo thức gần nhất từ điện thoại**. Đường dẫn: Thiết bị → Ứng dụng cài sẵn → Báo thức → Thêm.
- Nếu ngày báo thức khác nhau, Mi Fitness hiển thị cả hai ngày và cho phép chọn **Chỉ lấy giờ**.
- Sau khi lấy giờ, có thể thiết lập **Lặp lại** và bật **Đánh thức thông minh** nếu vòng hỗ trợ. Lưu báo thức bằng dấu tích.

### Bản 17
- Trong khi chờ đăng nhập Tài khoản Xiaomi, có thể mở nhật ký các bước hoặc đóng màn hình đăng nhập. Nhật ký lưu các bước và thời điểm thực hiện.
- Nếu không chuẩn bị được mặt đồng hồ từ tệp, ứng dụng hiển thị mã lỗi. Nếu truyền RPK thất bại, ứng dụng gợi ý kiểm tra đúng mẫu thiết bị.

### Bản 16
- Sau hai lần thiết bị từ chối đọc AOD, bản sửa đổi ngừng gửi yêu cầu lặp lại trên phiên bản phần mềm đó và hiển thị lý do trong cài đặt. Sau khi cập nhật phần mềm vòng, ứng dụng sẽ kiểm tra lại.
- Khi Google từ chối kiểm tra điều kiện, nhật ký liên kết Wear OS lưu nhóm lỗi nếu có. Nội dung ngoại lệ, dữ liệu tài khoản và mã định danh không được ghi vào nhật ký.

### Bản 15
- **Thiết bị → Khác → Cài đặt → Tắt màn hình luôn bật khi Không làm phiền**. Tùy chọn dành cho Smart Band 10 bản toàn cầu; tạm tắt AOD khi điện thoại bật Không làm phiền và khôi phục chế độ cùng lịch trước đó sau khi tắt Không làm phiền hoặc khi kết nối lại.

### Bản 14
- **Thiết bị → Khác → Cài đặt → Không chuyển tiếp thông báo khi Không làm phiền**. Khi điện thoại bật chế độ này, thông báo ứng dụng mới chỉ nằm trên điện thoại và không được gửi bù sau đó. Cuộc gọi và báo thức vẫn xử lý theo cơ chế gốc.

### Bản 13
- Đồng bộ Không làm phiền đơn giản phản hồi sự kiện hệ thống Android khi chế độ thay đổi.
- Khi bật đồng bộ gốc trong cài đặt vòng, chế độ đơn giản sẽ gửi lại trạng thái hiện tại của điện thoại. Nhật ký có thêm sự kiện và bộ lọc Android để hỗ trợ tìm lỗi.

### Bản 12
- Nếu bước kiểm tra điều kiện Google khi thiết lập Wear OS thất bại, Mi Fitness hiển thị thông báo và đề nghị mở nhật ký hoặc thoát thiết lập.
- Nhật ký lưu kết quả cửa sổ Google và mã lỗi kiểm tra đồng ý nếu SDK cung cấp.

### Bản 11
- Nhật ký lưu ảnh chụp trạng thái Wear OS mới nhất khi bắt đầu ghi và khi lưu 15 phút gần nhất.
- Nhật ký phân biệt trạng thái chờ danh sách đồng hồ, lỗi SDK, danh sách trống và trường hợp đồng hồ đã lưu không xuất hiện trong danh sách Google. Không đưa mã định danh vào phần tổng hợp.
- Bổ sung chẩn đoán cho Watch 5; chưa tuyên bố đã sửa lỗi kết nối và đồng bộ.

### Bản 10
- Thêm **Thông báo không có biểu tượng cảm xúc** và **Thông báo viết hoa** tại **Thiết bị → Khác → Cài đặt**. Cả hai mặc định tắt.
- Cài đặt áp dụng cho thông báo mới mà không cần khởi động lại ứng dụng.
- Xử lý tiêu đề, nội dung và thông báo nhiều phần; hỗ trợ emoji tổ hợp, cờ và tông màu da. Thông tin nhạc và thông báo trên màn hình điện thoại không bị thay đổi.

### Bản 9
- Với một lỗi đọc mặt đồng hồ hiện tại cụ thể trên Band 9 Pro, ứng dụng thử lấy lại thông tin qua danh sách đầy đủ. Các lỗi đồng bộ khác vẫn được hiển thị.
- Sửa danh sách mặt đồng hồ phân trang để giữ lại toàn bộ trang đã nhận.
- Nếu không có quyền truy cập tác vụ MIUI, lỗi đọc sẽ không khiến ứng dụng gửi danh sách trống sang thiết bị.
- Kiểm tra cập nhật bản sửa đổi khi mở ứng dụng mỗi 6 giờ thay vì mỗi ngày.
- Bổ sung chẩn đoán Xiaomi Watch 5.

### Bản 8
- Sửa việc gửi trạng thái Không làm phiền đơn giản cho thiết bị không hỗ trợ đồng bộ quy tắc.
- Sửa xử lý xác nhận và lỗi Không làm phiền; phản hồi cũ không ghi đè trạng thái mới.

## Cài đặt và cập nhật

Tải APK đã đóng gói từ mục Releases. Nếu cài đè lên bản sửa đổi trước đó có cùng chữ ký, ứng dụng sẽ cập nhật mà không cần gỡ và giữ nguyên dữ liệu.

Từ Band 6 trở lên, có thể cập nhật trong ứng dụng tại **Thiết bị → Khác → Cập nhật bản sửa đổi**. Người dùng chủ động tải xuống và Android yêu cầu xác nhận trước khi cài đặt. Tệp và chữ ký APK được kiểm tra trước khi cài.

Không thể cài bản sửa đổi đè lên Mi Fitness chính thức vì chữ ký khác nhau. Khi chuyển lần đầu, cần gỡ ứng dụng chính thức; dữ liệu cục bộ của ứng dụng đó sẽ bị xóa.

## Giới hạn đã biết

- Đồng bộ và mục mặt đồng hồ của Xiaomi Watch 5 hiện chưa được khắc phục.
- Đồng bộ Không làm phiền đơn giản cần bật công tắc riêng và mặc định đang tắt; khả năng sử dụng tùy mẫu thiết bị.
- Máy ghi âm tích hợp của Smart Band 11 trên phần mềm toàn cầu hiện chưa được khôi phục.
- NFC phụ thuộc phần cứng và phần mềm. Không tuyên bố hỗ trợ khóa cửa cho Smart Band 10 Pro.
- Tùy chọn **Không tính bước chân từ điện thoại** chỉ hoạt động trên điện thoại Xiaomi.
- Các mục **Hồ sơ**, **Tập luyện**, **Sức khỏe/Giấc ngủ** lấy từ APK và không được cập nhật từ máy chủ Xiaomi.

## Phần mềm vòng đeo tay

Việc chuyển Smart Band 11 từ phần mềm Trung Quốc sang bản toàn cầu đã được nhiều người dùng kiểm tra. Không thể quay lại bản Trung Quốc bằng bản sửa đổi này. Sau khi chuyển, cập nhật hệ thống thông thường cho vòng đó sẽ bị khóa; các lần cập nhật tiếp theo phải thực hiện bằng tệp trong màn hình **Phần mềm vòng đeo tay**.

Cài nhầm phần mềm có thể làm hỏng thiết bị. Các bước kiểm tra của bản sửa đổi không loại bỏ được rủi ro này.

## Báo lỗi và góp ý

Khi gặp sự cố, hãy cung cấp mẫu thiết bị, phiên bản phần mềm vòng và số bản dựng của bản sửa đổi. Nhật ký nằm tại **Thiết bị → Khác → Nhật ký ứng dụng**. Hãy kiểm tra và che thông tin cá nhân trước khi gửi; chỉ gửi nhật ký qua tin nhắn riêng.

## Cảm ơn

Cảm ơn **Firemoon**, **PerezChilli**, **bugreporter**, **Stranger21ufa**, **Antonbeard** và **Antidote** vì các bản sửa đổi, sửa lỗi, bản dịch và nghiên cứu.

Dự án không liên kết với Xiaomi.

## Kiểm tra cài ứng dụng Vela trên Smart Band 9

Mục **Thiết bị → Ứng dụng bên thứ ba** nằm trong bản vá `02-rpk-third-party-apps`. Chức năng này chọn và kiểm tra tệp RPK, chuyển tệp qua quy trình cài đặt của Mi Fitness, theo dõi trạng thái truyền và cài đặt, liệt kê ứng dụng trên vòng và chỉ hiện nút gỡ với ứng dụng mà phần mềm vòng báo là có thể gỡ.

Ứng dụng Vela thử nghiệm tối giản nằm trong `samples/band9-install-test/`. Dùng Xiaomi AIoT-IDE để đóng gói thành RPK. Ứng dụng thử nghiệm không yêu cầu quyền sức khỏe, vị trí hay mạng; màn hình và bộ đếm chạm giúp xác nhận cả việc cài đặt lẫn khởi chạy.

**Lưu ý:** mã nguồn trình cài RPK đã có trong kho mã. Việc tạo ứng dụng mẫu không chứng minh Band 9 với phần mềm 2.3.98 chấp nhận RPK. Cần tạo RPK bằng AIoT-IDE và thử trên vòng thật với Mi Fitness 3.60.0i. Nếu phần mềm vòng từ chối hoặc ứng dụng không khởi chạy, hãy lưu mã trạng thái và nhật ký để xác định giới hạn tương thích. Dự án không sửa đổi phần mềm vòng.
