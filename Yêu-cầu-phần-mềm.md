## Phần mềm quản lý thư viện cần có các tính năng sau

### 1. Phân quyền người sử dụng

- 2 loại tài khoản: Admin và nhân viên

+ Tài khoản Admin: có thể tạo và xoá tài khoản nhân viên (chỉ có 1 tài khoản admin dành cho chủ shop)

+ Tài khoản Admin và nhân viên giống nhau, khác duy nhất là tài khoản Admin có chức năng thống kê báo cáo

### 2. Chức năng

- Đăng nhập vào tài khoản (tự phân loại được loại tài khoản là admin hay thủ thư)

- Tính năng quên mật khẩu, đổi mật khẩu, nhớ tài khoản (Nếu không đăng xuất thì lần đăng nhập tiếp theo không cần nhập username và password lại)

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

 App quản lý thư viện là một ứng dụng giúp người dùng quản lý các tài liệu, sách, báo, tạp chí, và các tài nguyên khác trong thư viện. Ứng dụng này cung cấp một giao diện dễ sử dụng để cho phép người dùng tìm kiếm, mượn, trả, và quản lý các tài liệu trong thư viện.

# Tính năng chính của app quản lý thư viện bao gồm:

* **Tìm kiếm tài liệu**: cho phép người dùng tìm kiếm các tài liệu trong thư viện bằng từ khóa, tác giả, hoặc tiêu đề.
* **Quản lý tài liệu**: cho phép người dùng thêm, sửa, và xóa các tài liệu trong thư viện.
* **Đăng ký mượn/trả tài liệu**: cho phép người dùng đăng ký mượn/trả tài liệu và cập nhật thông tin mượn/trả.
* **Thống kê**: cung cấp các báo cáo và thống kê về tình trạng tài liệu trong thư viện, số lượng tài liệu được mượn/trả, và các hoạt động khác của người dùng trong thư viện.

App quản lý thư viện giúp cho việc quản lý thư viện của người dùng trở nên dễ dàng hơn. Ứng dụng này cung cấp một cách tiện lợi và nhanh chóng để tìm kiếm tài liệu, quản lý mượn/trả tài liệu, và đưa ra các báo cáo về hoạt động của thư viện.

### 1. Tình năng tìm kiếm tài liệu: 
Tính năng Tìm kiếm tài liệu trong app quản lý thư viện cho phép người dùng tìm kiếm các tài liệu trong thư viện bằng các từ khóa, tác giả hoặc tiêu đề. Đây là tính năng quan trọng trong quản lý thư viện, giúp người dùng tiết kiệm thời gian và nỗ lực trong việc tìm kiếm các tài liệu cần thiết.

* Các tính năng chính của tính năng Tìm kiếm tài liệu trong app quản lý thư viện bao gồm:

1. **Tìm kiếm nhanh chóng**: Người dùng có thể nhập từ khóa, tên tác giả hoặc tiêu đề tài liệu vào ô tìm kiếm để tìm kiếm nhanh chóng các tài liệu trong thư viện. Tính năng này cho phép người dùng tìm kiếm và xem thông tin tài liệu nhanh chóng và thuận tiện.
2. **Tìm kiếm nâng cao**: Ngoài tìm kiếm nhanh chóng, tính năng Tìm kiếm tài liệu trong app quản lý thư viện cung cấp các tùy chọn tìm kiếm nâng cao để giúp người dùng tìm kiếm chính xác hơn. Người dùng có thể chọn các tiêu chí tìm kiếm bao gồm thể loại, tác giả, năm xuất bản, mô tả, v.v. để giới hạn kết quả tìm kiếm và tìm kiếm được các tài liệu phù hợp với nhu cầu của mình.
3. **Tìm kiếm dựa trên các từ đồng nghĩa và chính tả**: Tính năng Tìm kiếm tài liệu trong app quản lý thư viện cung cấp tính năng tìm kiếm dựa trên các từ đồng nghĩa và chính tả. Tức là nếu người dùng nhập một từ khóa bị sai chính tả hoặc các từ tương đương, tính năng này sẽ đề xuất các tài liệu liên quan đến từ khóa tương đương hoặc các từ bị sai chính tả, giúp người dùng tìm kiếm được các tài liệu một cách chính xác và hiệu quả hơn.
4. **Kết quả tìm kiếm đa dạng**: tính năng Tìm kiếm tài liệu trong app quản lý thư viện sẽ hiển thị kết quả tìm kiếm đa dạng, bao gồm các thông tin chi tiết về tài liệu như tác giả, tiêu đề, năm xuất bản, mô tả và trạng thái.

* Tính năng Tìm kiếm tài liệu trong app quản lý thư viện giúp người dùng tiết kiệm thời gian và nỗ lực trong việc tìm kiếm các tài liệu cần thiết. Các tính năng nâng cao của tính năng này giúp người dùng tìm kiếm chính xác hơn và tìm kiếm các tài liệu liên quan đến các từ khóa tương đương hoặc các từ bị viết sai chính tả.
### 2. Tình năng quản lý tài liệu: 
* Tính năng quản lý tài liệu của app quản lý thư viện là một trong những tính năng quan trọng và cơ bản nhất của ứng dụng. Tính năng này cho phép người dùng quản lý và sắp xếp các tài liệu trong thư viện của họ một cách dễ dàng và thuận tiện. Nó cung cấp cho người dùng nhiều công cụ và tính năng để quản lý các tài liệu trong thư viện của họ, bao gồm:

1. **Thêm tài liệu mới**: Người dùng có thể thêm các tài liệu mới vào thư viện bằng cách nhập thông tin về tác giả, tiêu đề, thể loại, năm xuất bản, v.v. Tính năng này cho phép người dùng quản lý các tài liệu của mình một cách hiệu quả và nhanh chóng.

2. **Chỉnh sửa thông tin tài liệu**: Nếu có bất kỳ thay đổi nào về thông tin tài liệu, người dùng có thể chỉnh sửa thông tin đó trong tính năng Quản lý tài liệu của app quản lý thư viện. Tính năng này giúp người dùng duy trì thông tin chính xác về các tài liệu trong thư viện của họ.

3. **Xóa tài liệu**: Người dùng có thể xóa các tài liệu không còn cần thiết trong thư viện của mình. Tính năng này giúp người dùng dễ dàng quản lý thư viện của họ và giữ cho thư viện của họ luôn được sạch sẽ và gọn gàng.

4. **Tự động lưu trữ thông tin tài liệu**: Tính năng Quản lý tài liệu trong app quản lý thư viện tự động lưu trữ thông tin về các tài liệu trong thư viện của người dùng. Điều này giúp người dùng dễ dàng truy cập vào thông tin về các tài liệu một cách nhanh chóng và thuận tiện.

5. **Tự động sắp xếp tài liệu**: Tính năng này cho phép app tự động sắp xếp các tài liệu trong thư viện của người dùng theo nhiều tiêu chí khác nhau, bao gồm thể loại, tác giả, năm xuất bản, v.v. Tính năng này giúp người dùng tìm kiếm và sắp xếp các tài liệu một cách dễ dàng và nhanh chóng.

6. **Quản lý mượn/trả tài liệu**: Tính năng quản lý tài liệu trong app quản lý thư viện cung cấp tính năng quản lý mượn và trả tài liệu. Người dùng có thể theo dõi các tài liệu đang được mượn, ngày trả dự kiến và thông tin liên quan khác.
* Tóm lại, tính năng quản lý tài liệu của app quản lý thư viện giúp người dùng quản lý các tài liệu trong thư viện của họ một cách hiệu quả và thuận tiện, đồng thời giúp đảm bảo các tài liệu tránh bị sai xót khi quản lý.
### 3. Tính năng đăng kí, mượn/trả tài liệu: 
* Tính năng đăng ký mượn/trả tài liệu trong app quản lý thư viện là một tính năng quan trọng giúp người dùng dễ dàng đăng ký mượn và trả các tài liệu trong thư viện của họ.

Tính năng này cho phép người dùng tìm kiếm tài liệu một cách nhanh chóng và đăng ký mượn tài liệu từ danh sách tài liệu được cung cấp. Khi người dùng đăng ký mượn tài liệu, họ sẽ được yêu cầu cung cấp thông tin liên lạc và thông tin về ngày mượn và ngày trả dự kiến.

Ngoài ra, tính năng Đăng ký mượn/trả tài liệu còn cung cấp các tính năng khác như:

1. **Kiểm tra tình trạng tài liệu**: Người dùng có thể kiểm tra tình trạng của tài liệu trước khi đăng ký mượn. Điều này giúp họ biết được tài liệu đó có sẵn để mượn hay không.

2. **Tự động nhắc nhở trả tài liệu**: App quản lý thư viện có thể tự động gửi thông báo nhắc nhở đến người dùng về ngày trả tài liệu dự kiến. Tính năng này giúp người dùng tránh quên trả tài liệu và tránh bị phạt phí trễ hạn.

3. **Quản lý lịch sử mượn/trả tài liệu**: Tính năng này cho phép người dùng xem lịch sử mượn/trả tài liệu của mình. Điều này giúp họ có thể theo dõi các tài liệu mình đã mượn và trả, và đảm bảo rằng họ sẽ không quên trả tài liệu.

* Tóm lại, tính năng đăng ký mượn/trả tài liệu giúp người dùng dễ dàng đăng ký mượn và trả các tài liệu trong thư viện của họ một cách thuận tiện và nhanh chóng. Nó cũng giúp người dùng quản lý các tài liệu của mình một cách hiệu quả và đảm bảo rằng họ sẽ trả tài liệu đúng hạn.

### 4. Tính năng thống kê: 
* Tính năng thống kê trong app quản lý thư viện là một tính năng quan trọng giúp người quản lý thư viện nắm bắt được thông tin về việc sử dụng tài liệu trong thư viện và đưa ra các quyết định quản lý hiệu quả hơn.

Các tính năng của tính năng thống kê trong app quản lý thư viện có thể bao gồm:

1. **Thống kê lượt mượn**: Tính năng này cung cấp thông tin về số lượt mượn của từng tài liệu trong thư viện trong một khoảng thời gian nhất định. Thông tin này giúp người quản lý thư viện biết được tài liệu nào được sử dụng nhiều và tài liệu nào ít được sử dụng hơn.

2. **Thống kê lượt truy cập**: Tính năng này cung cấp thông tin về số lượt truy cập vào các tài liệu trong thư viện trên app hoặc trên trang web. Thông tin này giúp người quản lý thư viện biết được tài liệu nào được quan tâm nhiều hơn và tài liệu nào ít được quan tâm.

3. **Thống kê tài liệu mới**: Tính năng này cung cấp thông tin về tài liệu mới được thêm vào thư viện trong một khoảng thời gian nhất định. Thông tin này giúp người quản lý thư viện biết được loại tài liệu mới nào được thêm vào thư viện và quyết định mua thêm tài liệu loại đó hoặc tăng số lượng tài liệu đó.

4. **Thống kê người dùng**: Tính năng này cung cấp thông tin về số lượt mượn của từng người dùng trong thư viện trong một khoảng thời gian nhất định. Thông tin này giúp người quản lý thư viện biết được người dùng nào sử dụng tài liệu nhiều nhất và có thể đưa ra các chương trình khuyến mãi hay các chính sách ưu đãi cho những người dùng đó.

5. **Thống kê chi phí**: Tính năng này cung cấp thông tin về chi phí để mua các tài liệu trong thư viện và các chi phí liên quan đến việc bảo trì, sửa chữa thư viện. Thông tin này giúp người quản lý thư viện quản lý chi phí hiệu quả hơn và tối ưu hóa chi phí cho các hoạt động của thư viện.

* Tóm lại, tính năng này giúp người quản lý thư viện quản lý chi phí hiệu quả hơn và tối ưu hóa chi phí cho các hoạt động của thư viện.

