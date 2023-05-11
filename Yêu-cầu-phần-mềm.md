### - Thiết kế 1 website dành cho client để họ có thể mượn sách.

### - Thiết kế 1 app desktop để chủ shop và nhân viên có thể cập nhật được các yêu cầu mượn sách, doanh thu, xuất/nhập sách trong kho của cửa hàng.

Phần mềm quản lý thư viện cần có các tính năng sau:

### 1. App desktop

+ 2 loại tài khoản: Admin và nhân viên

+ Tài khoản Admin: có thể tạo và xoá tài khoản nhân viên (chỉ có 1 tài khoản admin dành cho chủ shop)

+ Tài khoản Admin và nhân viên giống nhau, khác duy nhất là tài khoản Admin có chức năng thống kê báo cáo

+ Quản lý thể loại sách: cho phép người dùng thêm xoá sửa thể loại sách vào kho

+ Quản lý sách: cho phép người quản lý thêm xoá sửa sách vào kho, nếu là sách mới sẽ tự tạo một đối tượng mới trong table, nếu là sách cũ đã có sẽ cộng thêm vào trường số lượng.

+ Quản lý tài khoản mượn sách: tạo tài khoản, sửa và xoá tài khoản và xem thông tin tất cả tài khoản mượn sách

+ Tìm kiếm sách: cung cấp tính năng tìm kiếm sách dựa trên các thông tin liên quan như tên sách, mã sách, thể loại sách, tên tác giả, giá cho thuê, còn trong kho,...

+ Xử lí tất cả các đơn mượn sách từ người mượn, nếu sách hết thì thông báo cho người mượn là sách hết, nếu sách còn thì thông báo là đã duyệt dơn để khách lên thư viện mượn sách và chuyển trạng thái tài khoản là chờ lấy sách

+ Thống kê báo cáo: cung cấp các thông tin thống kê tình trạng cho thuê sách như doanh số cho thuê theo ngày, tuần, tháng, sách còn tồn kho, sách nào được thuê nhiều nhất trong thể loại sách, doanh thu của tháng.

### 2. Website

+ Đăng nhập: đăng nhập bằng tài khoản được tạo ở App desktop (lên thư viện tạo tài khoản)

+ Quên mật khẩu: xác thực bằng chuỗi username và số điện thoại ở lần gần nhất cập nhật. 

+ Quản lý khách hàng và đơn cho thuê: cho phép khách hàng chỉnh sửa thông tin khách hàng (chỉnh sửa thông tin) và xem lịch sử đã thuê sách trên website

+ Tính năng đổi mật khẩu và nhớ tài khoản: tính năng nhớ tài khoản (tự động đăng nhập nếu lần đăng nhập trước đó chưa đăng xuất), tinh năng đổi mật khẩu nằm trong phần cài đặt giúp người dùng bảo mật hơn về vấn đề tài khoản.

+ Xem tất cả sách đang được cho thuê (sách trong kho): xem tên sách, thể loại, giá thuê từng sách, tổng số lượng đã thuê, hình ảnh sách.

+ Tìm kiếm sách: cung cấp tính năng tìm kiếm sách dựa trên các thông tin liên quan như tên sách, mã sách, tác giả hoặc tìm kiếm theo bộ lọc (thể loại sách, giá thuê, tổng số lần thuê)

+ Thêm, sửa, xoá các comment vào từng sách.

+ Nếu có bất kỳ lỗi không mong muốn phát sinh, phải có một tính năng gửi thông báo đến chủ shop để xử lý vấn đề (Chăm sóc khách hàng)

### 3. Các yêu cầu khác

+ Tài khoản phải được tạo trực tiếp ở thư viện để có thể xác minh CCCD, không hỗ trợ tạo online, CCCD là username

+ 1 tài khoản chỉ được mượn 1 quyển sách

+ Phải kiểm tra thông tin của người thuê sách trước khi cho mượn (đã có tài khoản hay chưa, nếu có thì phải có đủ thông tin số điện thoại, CCCD, địa chỉ) để tránh tình trạng trộm sách

+ Khách hàng lên thư viện để nhận sách sau khi đã thuê sách qua website hoặc lên trực tiếp

+ Thanh toán bằng tiền mặt khi nhận sách ở thư viện  

+ Giao diện phải được thiết kế dễ sử dụng để phù hợp với nhu cầu của người dùng
 
+ Phải đảm bảo tính bảo mật cho khách hàng và tính đúng đắn cho sách

+ Trạng thái tài khoản là: bình thường - đang chờ xác nhận - chờ lấy sách - đang mượn sách, đến khi trả sách sẽ quay về trạng thái bình thường

+ Trạng thái đơn là: chờ duyệt - đã duyệt - đã huỷ đơn (thoả yêu cầu mỗi tài khoản chỉ được mượn 1 quyển sách)
