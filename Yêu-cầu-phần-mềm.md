### - Thiết kế 1 website dành cho client để họ có thể mua hàng .

### - Thiết kế 1 app desktop để chủ shop và nhân viên có thể cập nhật được các yêu đơn hàng, doanh thu, xuất/nhập sản phẩm trong kho của cửa hàng.

Phần mềm quản lý sản phẩm trong kho và bán hàng cần có các tính năng sau:

### 1. App desktop

+ Quản lý loại sản phẩm: cho phép người dùng thêm xoá sửa loại sản phẩm vào kho

+ Quản lý sản phẩm: cho phép người dùng thêm xoá sửa sản phẩm vào kho, nếu là sản phẩm mới sẽ tự tạo một đối tượng mới trong table, nếu là sản phẩm cũ đã có sẽ cộng thêm vào trường số lượng.

+ Tìm kiếm sản phẩm: cung cấp tính năng tìm kiếm sản phẩm dựa trên các thông tin liên quan như tên sản phẩm, mã sản phẩm, loại sản phẩm, số lượng, giá...

+ Xem tất cả sản phẩm đang có trong kho: xem tên sản phẩm, số lượng còn lại, hình ảnh sản phẩm, giá bán từng sản phẩm, giá nhập vào từng sản phẩm, tổng số lượng đã bán.

+ Quản lý thông tin sản phẩm: thông tin của đơn vị sản xuất sản phẩm (tên công ty, mã sản phẩm, tên sản phẩm, ngày hết hạn, địa chỉ công ty)

+ Thống kê báo cáo: cung cấp các thông tin thống kê tình trạng bán hàng như doanh số bán hàng theo ngày, tuần, tháng, sản phẩm còn tồn kho, sản phẩm nào được bán nhiều nhất trong loại sản phẩm, LỢI NHUẬN của tháng (Số tiền bán được trong cả tháng - số tiền nhập sản phẩm trong tháng)

### 2. Website

+ Quản lý tài khoản: cho phép người dùng tạo tài khoản (bao gồm: username là khoá chính và các thông tin của khách hàng), quên mật khẩu. 

+ Quản lý khách hàng và đơn hàng: cho phép khách hàng quản lý thông tin khách hàng (chỉnh sửa thông tin) và xem lịch sử đơn hàng đã đặt hàng trên website

+ Tính năng bảo mật và đăng nhập: tính năng nhớ mật khẩu (tự động đăng nhập nếu lần đăng nhập trước đó chưa đăng xuất).

+ Xem tất cả sản phẩm đang được bán (sản phẩm trong kho): xem tên sản phẩm, giá bán từng sản phẩm, tổng số lượng đã bán, hình ảnh sản phẩm.

+ Tìm kiếm sản phẩm: cung cấp tính năng tìm kiếm sản phẩm dựa trên các thông tin liên quan như tên sản phẩm, mã sản phẩm, danh mục sản phẩm, số lượng, giá..., hoặc tìm kiếm theo bộ lọc (lọc theo giá tiền, số lượng đã bán, loại sản phẩm)

+ Thêm, sửa, xoá các comment vào những sản phẩm.

+ Khi khách hàng muốn mua một sản phẩm, sẽ bấm thêm vào giỏ hàng và khi muốn mua hàng bấm vào nút mua ngay, thông tin các sản phẩm đang được lưu trong giỏ hàng sẽ hiện ra để người dùng xem lại và xác nhận sản phẩm và số lượng.

+ Khi đã đặt sản phẩm, đơn hàng sẽ ở trạng thái đang chờ giao, lúc này khách hàng có quyền huỷ sản phẩm. Nếu huỷ, sản phẩm sẽ được chuyển qua trạng thái đã huỷ đơn, nếu shipper đã lấy hàng để giao, sẽ chuyển qua trạng thái đang vận chuyển và khách hàng không còn quyền huỷ đơn nữa, khi khách hàng nhận sản phẩm thành công khách hàng sẽ bấm đã nhận (phải bấm vào nút này khi nhận đơn hàng để tránh tình trạng rủi ro không mong muốn xảy ra), lúc này trạng thái sẽ chuyển qua đã hoàn thành

+ Nếu có bất kỳ lỗi không mong muốn phát sinh, phải có một tính năng gửi thông báo đến chủ shop để xử lý vấn đề (Chăm sóc khách hàng)

### 3. Các yêu cầu khác

+ Thanh toán bằng tiền mặt khi nhận hàng 

+ Không tính tiền ship

+ Giao diện phải được thiết kế dễ sử dụng để phù hợp với nhu cầu của người dùng
 
+ Phải đảm bảo tính bảo mật cho khách hàng và tính đúng đắn cho sản phẩm