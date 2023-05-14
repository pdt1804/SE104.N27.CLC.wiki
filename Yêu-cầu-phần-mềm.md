## Phần mềm quản lý thư viện cần có các tính năng sau

### 1. Phân quyền người sử dụng

- 2 loại tài khoản: Admin và nhân viên

+ Tài khoản Admin: có thể tạo và xoá tài khoản nhân viên (chỉ có 1 tài khoản admin dành cho chủ shop)

+ Tài khoản Admin và nhân viên giống nhau, khác duy nhất là tài khoản Admin có chức năng thống kê báo cáo

### 2. Chức năng

- Quản lý thể loại sách: cho phép người dùng thêm xoá sửa thể loại sách vào kho

- Quản lý sách: cho phép người quản lý thêm xoá sửa sách vào kho, nếu là sách mới sẽ tự tạo một đối tượng mới trong table, nếu là sách cũ đã có sẽ cộng thêm vào trường số lượng.

- Quản lý tài khoản mượn sách: tạo tài khoản, sửa và xoá tài khoản và xem thông tin tất cả tài khoản mượn sách

- Tìm kiếm sách: cung cấp tính năng tìm kiếm sách dựa trên các thông tin liên quan như tên sách, mã sách, thể loại sách, tên tác giả, giá cho thuê, còn trong kho,...

- Xử lí tất cả các đơn mượn sách từ người mượn, nếu sách hết thì thông báo cho người mượn là sách hết, nếu sách còn thì thông báo là đã duyệt dơn để khách lên thư viện mượn sách và chuyển trạng thái tài khoản là chờ lấy sách

- Thống kê báo cáo: cung cấp các thông tin thống kê tình trạng cho thuê sách như doanh số cho thuê theo ngày, tuần, tháng, sách còn tồn kho, sách nào được thuê nhiều nhất trong thể loại sách, doanh thu của tháng.

### 3. Các yêu cầu khác

- Tài khoản phải được tạo trực tiếp ở thư viện.

- Phải kiểm tra thông tin của người thuê sách trước khi cho mượn (đã có tài khoản hay chưa, nếu có thì phải có đủ thông tin số điện thoại, CCCD, địa chỉ) để tránh tình trạng trộm sách

- Khách hàng lên thư viện để nhận sách sau khi đã thuê sách tại quầy.

- Thanh toán bằng tiền mặt khi nhận sách ở thư viện  

- Giao diện phải được thiết kế dễ sử dụng để phù hợp với nhu cầu của người dùng
 
- Phải đảm bảo tính bảo mật cho khách hàng và tính đúng đắn cho sách

- Trạng thái tài khoản là: bình thường - đang chờ xác nhận - chờ lấy sách - đang mượn sách, đến khi trả sách sẽ quay về trạng thái bình thường

- Trạng thái đơn là: chờ duyệt - đã duyệt - đã huỷ đơn (thoả yêu cầu mỗi tài khoản chỉ được mượn 1 quyển sách)

## Chi tiết các chức năng của phần mềm quản lý thư viện: 

 App quản lý thư viện là một ứng dụng giúp người dùng quản lý các tài liệu, sách, báo, tạp chí, và các tài nguyên khác trong thư viện của họ. Ứng dụng này cung cấp một giao diện dễ sử dụng để cho phép người dùng tìm kiếm, mượn, trả, và quản lý các tài liệu trong thư viện của họ.

# Tính năng chính của app quản lý thư viện bao gồm:

* **Tìm kiếm tài liệu**: cho phép người dùng tìm kiếm các tài liệu trong thư viện bằng từ khóa, tác giả, hoặc tiêu đề.
* **Quản lý tài liệu**: cho phép người dùng thêm, sửa, và xóa các tài liệu trong thư viện.
* **Đăng ký mượn/trả tài liệu**: cho phép người dùng đăng ký mượn/trả tài liệu và cập nhật thông tin mượn/trả.
* **Thống kê**: cung cấp các báo cáo và thống kê về tình trạng tài liệu trong thư viện, số lượng tài liệu được mượn/trả, và các hoạt động khác của người dùng trong thư viện.
App quản lý thư viện giúp cho việc quản lý thư viện của người dùng trở nên dễ dàng hơn. Ứng dụng này cung cấp một cách tiện lợi và nhanh chóng để tìm kiếm tài liệu, quản lý mượn/trả tài liệu, và đưa ra các báo cáo về hoạt động của thư viện.
