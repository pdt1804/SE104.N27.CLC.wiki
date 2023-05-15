# A. UI dành cho ứng dụng quản lý thư viện

Ứng dụng quản lý thư viện là ứng dụng dùng để quản lý việc mượn sách và trả sách.
Ứng dụng được sử dụng dành cho nhân viên (thủ thư) và chủ thư viện (Admin)

## 1.User Control (Form) đăng nhập/đăng ký tài khoản thành viên
- Bao gồm 2 UC :
  * UC Đăng nhập (Login) (Dành cho cả Admin và nhân viên)
  * UC Đăng ký tài khoản (Register) 
    + Dành cho Nhân viên
    + Dành cho chủ cửa hàng (Admin)
### Đối với Tài khoản nhân viên:
* Việc lưu lại thông tin nhân viên là điều quan trọng, các nhân viên có thông tin đăng nhập khác nhau và được lưu lại trên database của hệ thống, giúp cho các nhân viên có thể dễ dàng tạo tài khoản và quản lý khách hàng và luồng nhập mua sách... thuận tiện cũng như theo dõi các thông tin về việc mượn/trả sách dễ dàng

* Form đăng nhập/đăng ký được tạo ra với nhiệm vụ giúp nhân viên mới đăng ký thông tin tài khoản mới và các nhân viên đã có tài khoản có thể truy cập vào hệ thống dễ dàng cũng như có thể quản lý các thông tin về việc mượn/trả sách của khách hàng, việc nhập sách, các chi phí và nhiều thông tin khác

### Đối với tài khoản Admin:
* Ngoài ra form đăng nhập/đăng ký cho phép người dùng đăng ký tài khoản Admin (chủ cửa hàng) với các đặc quyền cao hơn nhân viên, tuy nhiên để truy cập form đăng nhập Admin yêu cầu người dùng cung cấp mã ủy quyền, được tạo bởi hệ thống và được gửi đến email của chủ cửa hàng (Eamil này được khởi tạo trong database)

### 1.1.Các trường (Field) thông tin đăng nhập/đăng ký tài khoản

Các trường dành cho người dùng nhập thông tin cần thiết bao gồm các textbox cùng với các label hướng dẫn thông tin cần/nếu có tương ứng, các label được lồng vào các textbox, khi người dùng click vào textbox tương ứng, label hướng dẫn sẽ tự động bị ẩn đi để người dùng nhập các thông tin được yêu cầu

#### 1.1.1.Đối với UC đăng nhập
- Trường thông tin đăng nhập bao gồm 2 trường:
   * Tên tài khoản hoặc email đăng ký: trường này cho phép nhập tên tài khoản/email đã dùng để đăng ký tài khoản người dùng ở lần đăng ký trước, đây là trường bắt buộc nhập, nếu người dùng cố tình không nhập thông tin vào trường này, viền của textbox sẽ chuyển thành màu đỏ và một kí hiệu tam giác đỏ xuất hiện bên phải trong textbox khi người dùng chuyển qua trường thứ hai/click ra ngoài nhằm nhắc nhở người dùng đây là trường bắt buộc nhập thông tin

![Screenshot_1](https://github.com/ErikPham18/CNPM/assets/121101254/ec90d67d-a293-4cc2-a61b-dfa6a3460de8)

   * Mật khẩu: trường này cho phép người dùng nhập mật khẩu mà đã được thiết lập trong lần đăng ký/lần đổi mật khẩu trước, các nội dung người dùng nhập vào trường này sẽ tự động được chuyển thành ký hiệu "*",  đây là trường bắt buộc nhập, nếu người dùng cố tình không nhập thông tin vào trường này, viền của textbox sẽ chuyển thành màu đỏ khi người dùng chuyển qua trường khác/click ra ngoài textbox nhằm nhắc nhở người dùng đây là trường bắt buộc nhập thông tin

![Screenshot_22](https://github.com/ErikPham18/CNPM/assets/121101254/8a1af117-e65a-46b0-85b0-fffb5f2e4b80)

#### 1.1.2.Đối với UC đăng ký tài khoản
- UC đăng ký tài khoản của cả Admin và nhân viên có các trường giống nhau, bao gồm:
   * Họ và tên: trường này yêu cầu người dùng nhập tên đầy đủ của nhân viên, theo thứ tự Họ + tên đệm(nếu có) + tên, đây là trường bắt buộc nhập
   * Điện thoại: trường này yêu cầu nhập số điện thoại của nhân viên nhằm liên lạc trong trường hợp cần thiết, trường này là bắt buộc  
   * Tên đăng nhập: trường này yêu cầu nhập tên đăng nhập, không bắt buộc, nếu trường tên đăng nhập bị bỏ trống, hệ thống sẽ lấy số điện thoại làm tên đăng nhập mặc định
   * Địa chỉ email: trường này yêu cầu người dùng nhập địa chỉ email. Địa chỉ email này sẽ được sử dụng để liên lạc và gửi thông tin liên quan đến công việc cho nhân viên, đồng thời email này cũng là email khôi để gửi mã xác nhận đổi mật khẩu sau này, đây là trường bắt buộc nhập
   * Điện thoại: trường này yêu cầu nhập số điện thoại của nhân viên nhằm liên lạc trong trường hợp cần thiết, trường này là bắt buộc 
   * Địa chỉ: trường này yêu cầu nhập địa chỉ nhà riêng của nhân viên, đây là trường bắt buộc
   * Giới tính: trường giới tính là hai checkbox "Nam" và "Nữ", người dùng lựa chọn checkbox đúng với giới tính, nội dung ghi vào cơ sở dữ liệu là nội dung của checkbox tương ứng, đây là trường bắt buộc chọn
   * Số chứng minh nhân dân/CCCD: yêu cầu nhập số chứng minh nhân dân hoặc số căn cước công dân của nhân viên để xác định danh tính và đăng ký các dịch vụ liên quan, đây là trường bắt buộc 
   * Mật khẩu: trường này yêu cầu nhập mật khẩu sử dụng để đăng nhập vào hệ thống về sau. Mật khẩu này nên được bảo mật và chỉ được biết đến bởi nhân viên.Mật khẩu phải bao gồm chữ thường, chữ hoa và số, nếu người dùng nhập mật khẩu thiếu các phần bao gồm kia, viền textbox sẽ đổi thành màu đỏ, các chú thích về việc đặt mật khẩu sẽ đi kèm với label nằm lồng trong trường đặt mật khẩu, các nội dung người dùng nhập vào trường này sẽ tự động được chuyển thành ký hiệu "*" 
   * Xác nhận mật khẩu: trường này yêu cầu nhập lại mật khẩu để xác nhận rằng người dùng đã nhập đúng mật khẩu mong muốn, các nội dung người dùng nhập vào trường này sẽ tự động được chuyển thành ký hiệu "*" , trường này là bắt buộc
- Các trường mang tính bắt buộc yêu cầu người dùng phải nhập thông tin vào, nếu người dùng cố tình để trống, viền của textbox sẽ chuyển đỏ để thông báo hoặc 1 cửa sổ thông báo cần nhập sẽ hiện ra
- Đối với UC đăng ký tài khoản Admin (Chủ cửa hàng) sẽ chỉ có thể đăng ký 1 lần (chỉ có 1 chủ cửa hàng tại 1 thời điểm), khi nhấn đăng ký tài khoản với vai trò admin trên form Register, hệ thống sẽ kiểm tra database, nếu đã có 1 tài khoản Admin tồn tại trong hệ thống, form đăng ký admin sẽ không hiện lên đồng thời cửa sổ thông báo Admin đã tồn tại sẽ xuất hiện để thông báo, nếu chưa có tài khoản Admin trong hệ thống, thì form yêu cầu nhập mã xác thực (được khởi tạo bởi hệ thống và được gửi đến email Admin) sẽ xuất hiện, nếu nhập đúng mã thì form đăng ký tài khoản Amin sẽ xuất hiện, nếu sai mã cửa sổ báo lỗi mã xác thực sai sẽ xuất hiện và yêu cầu nhập lại

### 1.2.Các Element thực hiện chức năng trên UC đăng nhập/đăng ký tài khoản
#### 1.2.1.Đối với UC Login:
##### 1.2.1.1.Đối với UC Login dành cho nhân viên 
(Đây là UC mặc định sẽ xuất hiện đầu tiên khi mở ứng dụng)
   * Button Hiện mật khẩu: button này giúp người dùng có thể xem được nội dung đang nhập trong ô mật khẩu, bằng cách chuyển các kí hiệu "*" khi người dùng nhập nội dung vào ô thành các kí tự chữ/sô/kí hiệu, button nằm bên phải trường mật khẩu, hình vuông và có kí hiệu con mắt
   * LinkLabel Quên mật khẩu: linklabel này nằm bên dưới trường nhập mật khẩu, nhằm chuyển người dùng tới Form Recover Password khi người dùng click vào    (trong trường hợp người dùng quên mật khẩu)
   * Button Đăng nhập: Buttton này sẽ chuyển người dùng đến Trang chủ của ứng dụng khi click vào trong trường hợp mọi thông tin trong 2 trường Email và Password là chính xác với dữ liệu lưu tại Database, trong trường hợp một trong hai trường trên bị sai, khi nhấn vào button này một cửa sổ thông báo người dùng đã nhập sai thông tin đăng nhập sẽ hiện ra
   * LinkLabel Quản trị viên: LinkLabel này sẽ chuyển người dùng đến UC Login dành cho Admin khi click vào (trong trường hợp người đăng nhập là quản trị viên/chủ cửa hàng)
   * Button Thoát: Buttton sẽ thực hiện đóng ứng dụng khi người dùng click vào 
   * Button Đăng ký: khi click vào, button này sẽ chuyển người dùng đến UC Đăng ký tài khoản (mặc định sẽ chuyển tới UC đăng ký tài khoản nhân viên)

##### 1.2.1.2.Đối với UC Login dành cho Admin
   * Các Element chức năng trong UC này giống với các Element trong UC Login dành cho nhân viên, bao gồm: Button Hiện mật khẩu, Button Đăng nhập, Button Thoát, Button Đăng ký, LinkLabel Quên mật khẩu
   * LinkLabel Nhân viên: LinkLabel này sẽ chuyển người dùng trở lại UC Login dành cho nhân viên
   * Đối với Button Đăng ký: Button này sẽ không chuyển người dùng đến giao diện đăng ký dành cho Admin mà trước tiên sẽ chuyển người dùng đến Form nhập mã xác nhận quyền đăng ký tài khoản Admin, nhằm đảm bảo tài khoản Admin không thể được đăng ký tùy ý bởi nhân viên

#### 1.2.2.Đối với UC Register:
##### 1.2.2.1.UC Register dành cho nhân viên
   * Button Hiện mật khẩu: Button này giúp người dùng có thể xem được nội dung đang nhập trong ô mật khẩu, bằng cách chuyển các kí hiệu "*" khi người dùng nhập nội dung vào ô thành các kí tự chữ/sô/kí hiệu, button nằm bên phải trường mật khẩu và xác nhận mật khẩu, hình vuông và có kí hiệu con mắt
   * Button Chọn ảnh: Button này khi nhấn vào sẽ mở FileDialog của máy tính giúp người dùng truy cập vào các thư mục và chọn 1 file ảnh dùng làm ảnh đại diện cho tài khoản đang đăng ký
   * PictureBox hiển thị ảnh đại diện: pictureBox này sẽ hiển thị ảnh được người dùng chọn từ thư mục trên máy tính, ảnh này sẽ được sử dụng như ảnh đại diện dành cho nhân viên
   * Button Đăng ký: Sau khi hoàn tất việc nhập các thông tin bắt buộc và thêm ảnh thành công, ấn vào button này sẽ thực hiện việc lưu tài khản người dùng xuống cơ sở dữ liệu
hoàn tất việc đăng ký tài khoản mới, trong trường hợp một trong các trường thông tin bắt buộc vẫn còn bị bỏ trống, khi nhấn vào button này sẽ hiện ra cửa sổ báo lỗi chưa nhập đủ thông tin
   * Button Hủy: Hủy việc đăng ký tài khoản mới đồng thời tắt UC Đăng ký tài khoản và chuyển người dùng về UC Login

##### 1.2.2.2.UC Register dành cho Admin
###### Form Xác nhận ủy quyền
Form xác nhận ủy quyền xuất hiện khi người dùng bấm vào nút Đăng ký tài khoản trong UC Login dành cho Admin, nhằm đảm bảo việc đăng ký có sự cho phép/thuộc về chủ cửa hàng mà không phải một nhân viên bất kì có thể tùy ý đăng ký tài khoản Admin
- Các trường và Element chức năng trong Form này bao gồm:
   * Trường mã xác nhận: trường này yêu cầu người dùng nhập mã xác nhận ủy quyền đăng ký, mã xác nhận được tạo ngẫu nhiên và được gửi đến Email của chủ cửa hàng, Email này được khai báo trong cơ sở dữ liệu của ứng dụng, Email của Admin có thể được thay đổi khi người dùng truy cập được vào UC Register dành cho Admin và đăng ký 1 email khác
   * Button Xác nhận: Xác nhận mã được nhập vào là đúng/sai, nếu đúng sẽ chuyển người dùng đến UC Register dành cho Admin, nếu sai cửa sổ thông báo bạn đã nhập sai mã sẽ xuất hiện yêu cầu người dùng nhập lại
   * Button gửi lại mã: Trong trường hợp người dùng không nhận được mã xác nhận được gửi tới email, khi nhấn vào button này, hệ thống sẽ tạo một mã xác nhận mới đồng thời hủy hiệu lực của mã xác nhận cũ và gửi lại vào email của chủ cửa hàng
   * Button Hủy: Hủy việc nhập mã xác nhận đồng thời tắt Form Xác nhận ủy quyền và chuyển người dùng về UC Login 
###### Các Element chức năng
   * Button Hiện mật khẩu: Button này giúp người dùng có thể xem được nội dung đang nhập trong ô mật khẩu, bằng cách chuyển các kí hiệu "*" khi người dùng nhập nội dung vào ô thành các kí tự chữ/sô/kí hiệu, button nằm bên phải trường mật khẩu và xác nhận mật khẩu, hình vuông và có kí hiệu con mắt
   * Button Chọn ảnh: Button này khi nhấn vào sẽ mở FileDialog của máy tính giúp người dùng truy cập vào các thư mục và chọn 1 file ảnh dùng làm ảnh đại diện cho tài khoản đang đăng ký
   * PictureBox hiển thị ảnh đại diện: pictureBox này sẽ hiển thị ảnh được người dùng chọn từ thư mục trên máy tính, ảnh này sẽ được sử dụng như ảnh đại diện dành cho nhân viên
   * Button Đăng ký: Sau khi hoàn tất việc nhập các thông tin bắt buộc và thêm ảnh thành công, ấn vào button này sẽ thực hiện việc lưu tài khản người dùng xuống cơ sở dữ liệu, hoàn tất việc đăng ký tài khoản mới, trong trường hợp một trong các trường thông tin bắt buộc vẫn còn bị bỏ trống, khi nhấn vào button này sẽ hiện ra cửa sổ báo lỗi chưa nhập đủ thông tin
   * Button Hủy: Hủy việc đăng ký tài khoản mới đồng thời tắt UC Đăng ký tài khoản và chuyển người dùng về UC Login

### 1.3.UC Đổi mật khẩu
UC Đổi mật khẩu được tạo nhằm giúp người dùng đổi lại mật khẩu mới trong trường hợp người dùng đã quên mất mật khẩu hiện tại
#### Form lấy mã xác nhận
Form này xuất hiện khi người dùng nhấn vào LinkLabel Quên mật khẩu, nhằm xác nhận người đang cố đăng nhập vào tài khoản là chủ thực sự của tài khoản, bằng cách tạo và gửi mã xác nhận vào email đã dùng để đăng ký tài khoản
- Các trường và Element chức năng trong Form này bao gồm:
   * Trường Nhập Email: yêu cầu người dùng nhập email đã dùng để đăng ký tài khoản trước đây
   * Trường Mã xác nhận: trường này yêu cầu người dùng nhập mã xác nhận, mã xác nhận được tạo ngẫu nhiên và được gửi đến Email đăng ký của nhân viên
   * Button Xác nhận: Trước tiên kiểm tra Email người dùng nhập có khớp với một trong các Email được lưu trong cơ sở dữ liệu không, nếu sai thì cửa sổ thông báo Email không tồn tại sẽ xuất hiện và yêu cầu nhập lại, nếu đúng sẽ tiếp tục xác nhận mã được nhập vào là đúng/sai, nếu đúng sẽ chuyển người dùng đến UC Đổi mật khẩu, nếu sai cửa sổ thông báo bạn đã nhập sai mã sẽ xuất hiện yêu cầu người dùng nhập lại
   * Button gửi lại mã: Trong trường hợp người dùng không nhận được mã xác nhận được gửi tới email, khi nhấn vào button này, hệ thống sẽ tạo một mã xác nhận mới đồng thời hủy hiệu lực của mã xác nhận cũ và gửi lại vào email 
   * Button Hủy: Hủy việc nhập mã xác nhận đồng thời tắt Form Lấy mã xác nhận và chuyển người dùng về UC Login 
#### Các Element chức năng
   * Trường Nhập mật khẩu mới: yêu cầu người dùng nhập mật khẩu mới, tối thiểu 8 ký tự, các kí tự được nhập vào trường này sẽ tự động chuyển thành dấu "*" nhằm bảo mật thông tin
   * Trường Xác nhận mật khẩu: yêu cầu người dùng nhập lại mật khẩu vừa nhập ở trên để chắc chắn đây là mật khẩu mong muốn của người dùng
   * Button Hiện mật khẩu: Button này giúp người dùng có thể xem được nội dung đang nhập trong ô mật khẩu, bằng cách chuyển các kí hiệu "*" khi người dùng nhập nội dung vào ô thành các kí tự chữ/sô/kí hiệu, button nằm bên phải trường Nhập mật khẩu mới và Xác nhận mật khẩu, hình vuông và có kí hiệu con mắt
   * Button Đổi mật khẩu: khi nhấn vào, button sẽ khiểm tra hai trường mật khẩu bên trên, nếu nội dung hai trường giống nhau, cửa sổ thông báo đổi mật khẩu thành công sẽ xuất hiện, UC Đổi mật khẩu sẽ đóng và đưa người dùng về UC Login, nếu hai nội dung không khớp nhau, cửa sổ báo lỗi mật khẩu xác nhận không khớp sẽ xuất hiện và yêu cầu nhập lại
   * Button Hủy: hủy yêu cầu đổi mật khẩu, đóng UC Đổi mật khẩu và đưa người dùng về UC Login

## 2.User Control Home 
- User Control Home đóng vai trò là bộ khung của app, nơi đặt Menu bar chứa các button điều hướng người dùng đến User Control tính năng tướng ứng và vùng hiển thị giao diện của các User Control đảm nhiệm các chức năng của app 
- Được chia thành 2 phần bởi 2 Panel
   + Panel bên phải được thiết kế thành thanh menu của App, giúp dễ dàng điều hướng người dùng đến giao diện tính năng mong muốn cũng như quay lại các giao diện trước đây 
   + Panel bên trái là nơi hiển thị giao diện của các User Control thực hiện các chức năng tương ứng được liệt kê trong thanh menu
- Thanh menu của App đặt bên trái của UC Home, là một danh sách các button trỏ đến các UC tính năng của App, nhằm tạo sự thuận tiện cho người dùng trong việc sử dụng các tính năng của App và cũng là bản tóm tắt các tính năng đang được hỗ trợ
- User Control dành cho Admin và nhân viên có một vài tính năng khác nhau
### 2.1.UC Home dành cho tài khoản nhân viên
#### 2.1.1.Menu Bar
##### Các thành phần và Element của Menu Bar:
   * Logo ứng dụng: logo ứng dụng là 1 picturebox hiển thị ảnh được dùng làm logo thương hiệu của ứng dụng, được đặt phía trên cùng của thanh menu (phía trên bên trái trong UC Home), ngoài việc hiển thị logo của app, khi người dùng click vào picturebox này, panel bên phải sẽ chuyển về giao diện màn hình chờ (màn hình khóa) của app
   * Button Dashboard: button này sẽ hiển thị giao diện của UC Dashboard ở panel bên phải của UC Home khi người dùng click vào, UC này hiển thị các thông tin quản lý cơ bản như: các nhà cung cấp sách, doanh thu và lợi nhuận (chỉ hiển thị số, không chi tiết), số lượng sách đang mượn và các biểu đồ thống kê doanh thu theo thời gian 
   * Button Quản lý sách: button này sẽ hiển thị giao diện của UC Quản lý sách lên Home, UC này hiển thị các danh mục sách được phân chia thành từng loại sách khác nhau như tiểu thuyết, truyện tranh, sách kinh tế, sách văn học... khi người dùng nhấp vào từng danh mục sẽ hiển thị danh sách các quyển sách thuộc loại đó.
   * Button Quản lý thuê sách: button này sẽ hiển thị giao diện của UC Quản lý thuê sách lên Home, UC này hiển thị thông tin về các cuốn sách mà người dùng đang mượn như tên sách, ngày mượn, hạn trả sách, số tiền cọc và số tiền phải trả khi trả sách muộn...
   * Button Lịch sử mượn sách: button này sẽ hiển thị giao diện của UC Lịch sử mượn sách, UC này hiển thị danh sách các sách mà khách hàng cụ thể đã mượn trong quá khứ, bao gồm cả thông tin về sách đã trả và sách chưa trả.
   * Button Quản lý khách hàng: button này sẽ hiển thị giao diện của UC Quản ký khách hàng, UC này cho phép người dùng quản lý thông tin về khách hàng của mình, bao gồm tên khách hàng, địa chỉ, số điện thoại, email và lịch sử số lần mượn sách.
   * Button Cài đặt: button này sẽ hiển thị giao diện của UC Cài đặt, UC này cho phép người dùng tùy chỉnh các thiết lập ứng dụng như đổi mật khẩu, cập nhật thông tin cá nhân
   * Button Chấm công: button này sẽ hiển thị giao diện của UC Chấm công, UC này hiển thị các thông tin người dùng về thời gian đăng nhập app, thời gian làm việc trên app trong ngày, lịch làm việc trong tuần và thống kê về số ngày làm việc của người dùng theo tuần trở lên
   * Button Trợ giúp/Hỗ trợ: button này sẽ hiển thị giao diện của UC Trợ giúp/Hỗ trợ, UC này cung cấp các thông tin hỗ trợ và hướng dẫn sử dụng ứng dụng cho nhân viên, bao gồm cả hướng dẫn quản lý sách, đơn hàng, khách hàng và các thông tin về việc thống kê và phân tích dữ liệu kinh doanh.
   * Button Thoát: button thực hiện việc thoát UC Home nhưng không đóng ứng dụng mà chỉ kết thúc và lưu phiên làm việc của nhân viên trên ứng dụng và chuyển trở lại giao diện Đăng nhập
##### 2.2.Panel hiển thị các User Control chức năng
- Hiển thị giao diện của các User Control thực hiện các chức năng tương ứng được liệt kê trong thanh menu, bằng cách này người dùng có thể dễ dàng sử dụng các tính năng trên User Control muốn chọn và chuyển qua các User Control khác khi cần bằng cách bấm vào button tính năng tương ứng trên thanh menu của app, bởi vì thanh menu và User Control tính năng luôn nằm cùng lúc trên User Control Home
### 2.2.UC Home dành cho tài khoản Admin
#### 2.2.1.Menu Bar
##### Các thành phần và Element của Menu Bar:
   * Logo ứng dụng: logo ứng dụng là 1 picturebox hiển thị ảnh được dùng làm logo thương hiệu của ứng dụng, được đặt phía trên cùng của thanh menu (phía trên bên trái trong UC Home), ngoài việc hiển thị logo của app, khi người dùng click vào picturebox này, panel bên phải sẽ chuyển về giao diện màn hình chờ (màn hình khóa) của app
   * Button Dashboard: button này sẽ hiển thị giao diện của UC Dashboard ở panel bên phải của UC Home khi người dùng click vào, UC này hiển thị các thông tin quản lý cơ bản như: các nhà cung cấp sách, doanh thu và lợi nhuận (chỉ hiển thị số, không chi tiết), số lượng sách đang mượn và các biểu đồ thống kê doanh thu theo thời gian, ngoài ra còn hiển thị số lượng nhân viên
   * Button Quản lý sách: button này sẽ hiển thị giao diện của UC Quản lý sách lên Home, UC này hiển thị các danh mục sách được phân chia thành từng loại sách khác nhau như tiểu thuyết, truyện tranh, sách kinh tế, sách văn học... khi người dùng nhấp vào từng danh mục sẽ hiển thị danh sách các quyển sách thuộc loại đó.
   * Button Sách đang mượn: button này sẽ hiển thị giao diện của UC Sách đang mượn lên Home, UC này hiển thị thông tin về các cuốn sách mà người dùng đang mượn như tên sách, ngày mượn, hạn trả sách, số tiền cọc và số tiền phải trả khi trả sách muộn...
   * Button Lịch sử mượn sách: button này sẽ hiển thị giao diện của UC Lịch sử mượn sách, UC này hiển thị danh sách các sách mà khách hàng cụ thể đã mượn trong quá khứ, bao gồm cả thông tin về sách đã trả và sách chưa trả.
   * Button Quản lý khách hàng: button này sẽ hiển thị giao diện của UC Quản ký khách hàng, UC này cho phép người dùng quản lý thông tin về khách hàng của mình, bao gồm tên khách hàng, địa chỉ, số điện thoại, email và lịch sử số lần mượn sách.
   * Button Quản lý nhân viên: button này sẽ hiển thị giao diện của UC Quản ký nhân viên, UC này cho phép người dùng quản lý thông tin về nhân viên của mình, bao gồm tên nhân viên, địa chỉ, số điện thoại, email, lịch sử đăng nhập, lịch làm việc và số ngày nghỉ phép...
   * Button Cài đặt: button này sẽ hiển thị giao diện của UC Cài đặt, UC này cho phép người dùng tùy chỉnh các thiết lập ứng dụng như đổi mật khẩu, cập nhật thông tin cá nhân
   * Button Trợ giúp/Hỗ trợ: button này sẽ hiển thị giao diện của UC Trợ giúp/Hỗ trợ, UC này cung cấp các thông tin hỗ trợ và hướng dẫn sử dụng ứng dụng cho nhân viên, bao gồm cả hướng dẫn quản lý sách, đơn hàng, khách hàng và các thông tin về việc thống kê và phân tích dữ liệu kinh doanh.
   * Button Thoát: button thực hiện việc thoát UC Home nhưng không đóng ứng dụng mà chỉ kết thúc và lưu phiên làm việc của nhân viên trên ứng dụng và chuyển trở lại giao diện Đăng nhập

## 3.User Control Dashboard
### Tổng quan
- Hiển thị các thông tin quản lý cơ bản và các thông kê dưới dạng biểu đồ cho doanh thu, lợi nhuận cho thuê sách theo thời gian có thể tùy chỉnh
- Cung cấp cái nhìn tổng quan về việc kinh doanh sách hiện tại và quá khứ, số sách đang cho thuê, số sách trong kho, cách sách được đặt nhiều nhất trong khoảng thời gian tháng
- Các dữ liệu hiển thị trên trang Dashboard chỉ đơn giản là các con số thống kê tổng thể cho các mục đang xét, không có thông tin chi tiết, các chi tiết liên quan đến các số liệu hiển thị trên Dashboard có thể được kiểm tra và tính toán trên các UC khác
- Giao diện và chức năng trên UC Dashboard đối với tài khoản Admin và Nhân viên tương đối giống nhau, các hiển thị chỉ có ở tài khoản admin sẽ có chú thích khi liệt kê dưới đây
### Các chức năng cụ thể
#### 1.Số đơn trong ngày
- Hiển thị tổng các đơn đặt mượn sách trong một ngày cụ thể, có thể tùy chỉnh ngày và ngày hiển thị mặc định là ngày hiện tại trên lịch
- Cụm hiển thị này bao gồm các Element:
  * Panel tổng bao bên ngoài toàn bộ cụm element để giới hạn phạm vi hiển thị và tạo tính thẩm mỹ
  * PictureBox hiển thị ảnh minh họa cho nội dung đang hiển thị
  * Label chú thích thông số đang hiển thị "Số đơn trong ngày"
  * Label hiển thị số đơn: label này lấy dữ liệu về tổng số đơn trong ngày cụ thể thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện

![image](https://github.com/ErikPham18/CNPM/assets/121101254/60821dc5-e079-4d61-be73-f2666526cc4a)

#### 2.Tổng doanh thu
- Hiển thị tổng doanh thu từ việc cho thuê sách trong một khoảng thời gian cụ thể, có thể tùy chỉnh thời gian, mặc định sẽ hiển thị tổng doanh thu trong ngày hiện tại, thông tin hiển thị chỉ là con số cụ thể, không có chi tiết doanh thu
- Cụm hiển thị này bao gồm các Element:
  * Panel tổng bao bên ngoài toàn bộ cụm element để giới hạn phạm vi hiển thị và tạo tính thẩm mỹ
  * PictureBox hiển thị ảnh minh họa cho nội dung đang hiển thị
  * Label chú thích thông số đang hiển thị "Tổng doanh thu"
  * Label hiển thị số đơn: label này lấy dữ liệu về tổng số đơn trong ngày cụ thể thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện

![image](https://github.com/ErikPham18/CNPM/assets/121101254/045f5793-b7b1-4e92-a148-f08161a731da)

#### 3.Tổng số sách đang cho thuê
- Hiển thị tổng số sách đang được cho thuê trong một khoảng thời gian cụ thể, có thể tùy chỉnh theo mong muốn, thời gian hiển thị mặc định là ngày hiện tại theo lịch, nội dung hiển thị chỉ gồm con số, không có thống kê chi tiết
- Cụm hiển thị này bao gồm các Element:
  * Panel tổng bao bên ngoài toàn bộ cụm element để giới hạn phạm vi hiển thị và tạo tính thẩm mỹ
  * PictureBox hiển thị ảnh minh họa cho nội dung đang hiển thị
  * Label chú thích thông số đang hiển thị "Tổng số sach đang thuê"
  * Label hiển thị số đơn: label này lấy dữ liệu về tổng số đơn trong ngày cụ thể thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện

![image](https://github.com/ErikPham18/CNPM/assets/121101254/c60d230d-2596-482b-a4a7-0c79734e279d)

#### 4.Cụm chỉnh thời gian
- Cho phép người dùng chỉnh thời gian thành các khoảng mong muốn để xem được các thông số thống kê trong dashboard
- Việc chỉnh thời gian làm thay đổi toàn bộ thông số hiển thị trên Dashboard
- Thời gian hiển thị mặc định luôn là ngày hiện tại trong lịch
- Cụm điều chỉnh này bao gồm các Element:
  * DateTimePicker StartDay: dùng để chọn ngày bắt đầu mong muốn điều chỉnh, các điều chỉnh đi kèm tháng và năm tương ứng
  * Label StartDay: được đặt phía trên DateTimePicker StartDay để ẩn đi element này nhằm tạo tính thẩm mỹ và màu sắc cho giao diện, thông tin hiển thị trên label thay đổi theo thông tin thời gian được chọn bởi DateTimePicker bên dưới
  * DateTimePicker EndDay: dùng để chọn ngày kết thúc mong muốn điều chỉnh, các điều chỉnh đi kèm tháng và năm tương ứng
  * Label EndDay: được đặt phía trên DateTimePicker EndDay để ẩn đi element này nhằm tạo tính thẩm mỹ và màu sắc cho giao diện, thông tin hiển thị trên label thay đổi theo thông tin thời gian được chọn bởi DateTimePicker bên dưới

![image](https://github.com/ErikPham18/CNPM/assets/121101254/f3c52cf3-402f-490e-aa55-58f2b8a38983)

  * Button Hôm nay: điều chỉnh thời gian trở về ngày hiện tại trong lịch khi click vào
  * Button Tuần trước: điều chỉnh thời gian thành khoảng thời gian của một tuần trước tính từ ngày hiện tại
  * Button Tháng trước: điều chỉnh thời gian thành khoảng thời gian của một tháng trước tính từ ngày hiện tại
  * Button Tháng này: điều chỉnh thời gian thành khoảng thời gian của tháng này tính từ ngày hiện tại
- Các button trên tự dộng điều chỉnh ngày tháng khi nhấn vào, nên 2 trường điều chỉnh StartDay và EndDay sẽ không xuất hiện khi nhấn vào các button này
  * Button Tùy chỉnh: khi nhấn vào button này, 2 trường StartDay và EndDay và button OK sẽ xuất hiện,cho phép người dùng tùy ý điều chỉnh thời gian
  * Button OK: xác nhận việc tùy chỉnh thời gian đã hoàn tất và thay đổi toàn bộ thông số Dashboard theo thời gian đã chỉnh

![image](https://github.com/ErikPham18/CNPM/assets/121101254/f6dba8f2-7d90-43fa-af37-f4de07ac65c1)

#### 5.Biểu đồ doanh thu
- Hiển thị trạng thái biến động của doanh thu trong đoạn thời gian (theo giờ trong ngày, theo ngày trong tuần/tháng/khoảng thời gian > 24h)
- Có thể tùy chỉnh hiển thị biến động theo thời gian mong muốn, mặc định là theo giờ trong ngày hiện tại 
- Element chức năng   
  * Chart Area (biểu đồ miền) doanh thu với dạng mặt phẳng tọa độ 2 trục, trục dọc hiển thị doanh thu bằng tiền (VNĐ), trục ngang hiển thị mốc thời gian (giờ/ngày)
#### 6.Cụm hiển thị thông tin thống kê
- Hiển thị thông tin tổng quan về tổng số khách hàng, tổng đơn vị cung cấp sách, tổng số sách cửa hàng đang sở hữu
- Thông tin hiển thị là con số tổng thể, không có báo cáo chi tiết
- Element chức năng   
  * Panel tổng bao bên ngoài toàn bộ cụm element để giới hạn phạm vi hiển thị và tạo tính thẩm mỹ
  * PictureBox hiển thị ảnh minh họa cho nội dung đang hiển thị, gồm 3 picturebox cho 3 trường thông tin
  * Label chú thích thông số đang hiển thị "Tổng số khách hàng"
  * Label chú thích "Tổng đơn vị cung cấp sách"
  * Label chú thích "Tổng số sách"
  * Label hiển thị Tổng số khách hàng: label này lấy dữ liệu về tổng số khách hàng trong ngày cụ thể thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện
  * Label hiển thị Tổng đơn vị cung cấp sách: label này lấy dữ liệu về đơn vị cung cấp sách tính đến hiện tại thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện
  * Label hiển thị Tổng số sách: label này lấy dữ liệu về tổng số sách cửa hàng đang sở hữu tính đến hiện tại thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện
#### 7.Tổng số nhân viên (Admin)
- Hiển thị tổng số nhân viên của cửa hàng
- Cụm hiển thị này bao gồm các Element:
  * Panel tổng bao bên ngoài toàn bộ cụm element để giới hạn phạm vi hiển thị và tạo tính thẩm mỹ
  * PictureBox hiển thị ảnh minh họa cho nội dung đang hiển thị
  * Label chú thích thông số đang hiển thị "Tổng số nhân viên"
  * Label hiển thị số đơn: label này lấy dữ liệu về tổng số nhân viên cụ thể thông qua proceduce thống kê trong cơ sở dữ liệu và hiển thị nó lên giao diện

## 4.User Control Quản lý sách
### 4.1.Tổng quan
- Hiển thị các danh mục các sách cửa hàng đang sở hữu, được phân theo 3 chế độ hiển thị: Sách - Thể loại - Tác giả
- Có thể thực hiện việc tìm kiếm sách theo tên sách, mã sách, thể loại và tác giả
- Có thể thêm, xóa, sửa tất cả thông tin chi tiết của sách
### 4.2.Các chức năng cụ thể
#### 4.2.1.List thông tin sách 
- List thông tin sách hiển thị tất cả các sách mà cửa hàng sở hữu dưới dạng hình ảnh bìa sách và tên sách cùng tên tác giả
- Các thông tin chi tiết như mã sách, thể loại, tình trạng sách, tình trạng thuê sẽ xuất hiện ở UC Chi tiết sách khi người dùng click vào một bìa sách bất kỳ
##### 1.1.UC Chi tiết sách
  + Cung cấp thông tin chi tiết của một cuốn sách bất kì
  + Xuất hiện khi người dùng ấn vào ảnh bìa sách trên List thông tin sách
- Các trường thông tin hiển thị và element 
###### Các trường hiển thị thông tin
- Là tập hợp các element: 
  + Panel bao bên ngoài toàn bộ element của 1 trường nhằm giới hạn phạm vi và tạo tính thẩm mỹ 
  + Label chú thích tên trường thông tin đang hiển thị
  + Label hiển thị thông tin (tên, mã sách...)
###### Thông tin chi tiết
  * Tên sách: hiển thị tên của sách được chọn trong list sách
  * Mã sách: hiển thị thông tin mã sách, mã sách dùng để phân biệt các cuốn sách với nhau, mỗi sách có 1 mã khác nhau
  * Thể loại: hiển thị thể loại mà sách thuộc về, mỗi sách có thể có 1 hoặc nhiều thể loại
  * Tác giả: hiển thị tên tác giả/các tác giả đã viết ra sách
  * Giá cho thuê: hiển thị giá cho thuê của sách
  * Tình trạng cho thuê: hiển thị tình trạng sách đang cho thuê hay không
  * PictureBox Ảnh bìa sách: hiển thị ảnh bìa của sách, được chọn từ thư mục trên máy
  * Button xóa sách: xóa sách đang hiển thị khỏi cơ sở dữ liệu và thoát khỏi UC Thông tin chi tiết

![image](https://github.com/ErikPham18/CNPM/assets/121101254/581e17d7-6c50-4946-9f0c-7fb89a6561aa)

##### 1.2.Panel hiển thị list sách
- Hiển thị danh sách các sách cửa hàng đang có dạng ảnh bìa và tên sách, tác giả
- Mỗi hàng hiển thị 5 bìa sách và có thể cuộn để theo dõi
###### UC Sách:
 + Dùng để hiển thị bìa sách lên Panel hiển thị list sách
 + Bao gồm các element:
   * PictureBox bìa sách: hiển thị ảnh bìa của sách lên giao diện, dạng hình chữ nhật đứng
   * Label tên sách: hiển thị tên của sách
   * Label Tác giả: hiển thị tên các tác giả viết sách
##### 1.3.Chức năng thêm sách
- Dùng để thêm 1 cuốn sách mới vào hệ thống 
- Khi ấn vào button Thêm sách, UC Thêm sách sẽ xuất hiện cho phép thực hiện việc thêm các thông tin sách
###### UC Thêm sách
- Cho phép thực hiện việc thêm sách vào hệ thống 
- Các trường thông tin sách cần nhập là các label chú thích tên trường và textbox để nhập thông tin, bao gồm:
  * Mã sách: được tạo tự động bởi hệ thống khi UC này xuất hiện, không thể chỉnh sửa hay thay đổi
  * Tên sách: nhập tên sách
  * Tác giả: tên các tác giả viết ra sách
  * Thể loại sách
  * Ngày nhập: ngày nhập sách về cửa hàng
  * Giá cho thuê: giá cho thuê sách (VNĐ) 
- Các element chức năng:
  * Button Ok: hoàn tất việc thêm sách và đóng UC
  * Button Hủy: hủy việc thêm sách và đóng UC
  
#### 4.2.2.List thể loại sách
- List thể loại sách hiển thị tất cả các thể loại của các sách mà cửa hàng sở hữu 
- Các sách có thể có nhiều thể loại và 2 thể loại khác nhau có thể có chung một sách
##### DatagridView hiển thị thể loại
###### Chức năng
- Hiển thị thông tin thể loại sách dưới dạng danh sách các hàng, các thông tin về thể loại bao gồm:
  + Mã thể loại: dùng phân biệt các thể loại với nhau, mỗi thể loại có 1 mã khác nhau
  + Tên thể loại sách: có nhiều thể loại sách khác nhau theo nhiều lĩnh vực và mục đích sử dụng (kinh tế, khoa học, tiểu thuyết, truyện tranh...)
  + Số lượng sách: số sách thuộc về thể loại đó
  + Button chỉnh sửa (Edit): hiển thị UC Chi tiết thể loại, cho phép người dùng sửa thông tin thể loại sách
###### UC Chi tiết thể loại
- Hiển thị thông tin chi tiết thể loại sách và cho phép người dùng chỉnh sửa các thông tin thể loại
- Bao gồm các trường:
  * Mã thể loại: mã thể loại là trường được tạo tự động bởi hệ thống, không thể tự chỉnh sửa
  * Tên thể loại: cho phép đọc và chỉnh sửa tên thể loại trên textbox
  * Số lượng sách: hiển thị số lượng sách thuộc thể loại đang chọn, số lượng được tính toán tự động bởi ứng dụng khi một cuốn sách mới được thêm vào, không thể chỉnh sửa
  * Button Ok: hoàn tất việc chỉnh sửa thể loại sách và đóng UC
  * Button Hủy: hủy việc chỉnh sửa tên thể loại và đóng UC
##### Chức năng thêm thể loại
- Cho phép thêm các thể loại mới
- khi nhấn vào button thêm thể loại, UC Thêm thể loại sẽ xuất hiện
###### UC Thêm thể loại
- Các trường thông tin cần nhập là nhóm label mô tả tên trường thông tin và textbox nhập thông tin, bao gồm:
  * Mã thể loại sách: được tạo tự động bởi hệ thống khi UC này xuất hiện, không thể chỉnh sửa hay thay đổi
  * Tên thể loại: cho phép nhập tên thể loại
  * Mô tả: mô tả về thể loại đang thêm (nếu có)
- Element chức năng:
  * Button Ok: hoàn tất việc thêm thể loại sách và đóng UC
  * Button Hủy: hủy việc thêm thể loại và đóng UC
#### 4.2.3.Thanh tìm kiếm
- cho phép tìm sách cụ thể theo tên, mã sách hoặc thể loại
- Các trường và Element bao gồm:
  * Textbox nhập mã/tên sách: nhập mã sách hoặc tên sách hoặc thể loại cần tìm vào trường này để thực hiện tìm kiếm
  * Button OK: xác nhận nhập xong và bắt đầu tìm kiếm trong List các sách, nếu đúng tên hoặc có sách, List bên dưới sẽ chỉ hiển thị duy nhất 1 sách mà người dùng đang tìm, nếu không có/ sai mã, list bên dưới sẽ trống và thông báo không có sách đang tìm/mã sai

## 5.User Control Quản lý thuê sách 
- UC này hiển thị thông tin về các cuốn sách mà người dùng đang mượn như tên sách, ngày mượn, hạn trả sách, số tiền cọc và số tiền phải trả khi trả sách muộn... 
### 5.1.List Sách đang cho thuê
- Là 1 Panel hiển thị danh sách các sách hiện đang được cho thuê theo hàng, mỗi hàng là thông tin của 1 sách đang cho thuê
- Các thông tin hiển thị bao gồm ảnh bìa sách và tên sách đang được thuê
- Thông tin sách là 1 UC bao gồm các trường:
  * PictureBox ảnh bìa sách
  * Label tên sách
  * Label tên tác giả
#### UC Chi tiết sách đang thuê
- Hiển thị các thông tin chi tiết của cuốn sách đang cho thuê, các thông tin bao gồm:
  * PictureBox ảnh bìa sách
  * Mã sách: mã của sách đang cho thuê
  * Tên sách: tên của sách đang cho thuê
  * Giá thuê
  * Ngày thuê: ngày mà khách hàng đến thuê sách
  * Hạn trả sách: hạn khách phải hoản trả sách cho cửa hàng
  * Mã khách thuê: Mã của khách hàng đang thuê
  * Tên khách thuê
- Button close: đóng UC Chi tiết và quay trở lại giao diện UC quản lý sách
### 5.2.Chức năng Refresh
- Là một button thực hiện việc tải lại List Sách đang cho thuê, nhằm cập nhật lại thông tin các sách đang cho thuê tính đến hiện tại
### 5.3.Thanh tìm kiếm
- cho phép tìm sách đang được cho thuê (các sách chưa được thuê sẽ không hiển thị dù có nhập đúng mã hoặc tên sách lưu trên hệ thống
- Các trường và Element bao gồm:
  * Textbox nhập mã/tên sách: nhập mã sách hoặc tên sách cần tìm vào trường này để thực hiện tìm kiếm
  * Button OK: xác nhận nhập xong và bắt đầu tìm kiếm trong List các sách đang cho thuê, nếu đúng tên hoặc có sách, List bên dưới sẽ chỉ hiển thị duy nhất 1 sách mà người dùng đang tìm, nếu không có/ sai mã, list bên dưới sẽ trống và thông báo không có sách đang tìm/mã sai

## 6.User Control Lịch sử mượn sách
- UC này hiển thị danh sách các sách mà khách hàng cụ thể đã mượn trong quá khứ và hiện tại, bao gồm cả thông tin về sách đã trả và sách chưa trả. 
### 6.1.Thanh tìm kiếm 
- Dùng để tìm kiếm khách hàng theo tên và mã khách hàng đang thuê sách
- Các trường và Element bao gồm:
  * Textbox nhập mã/tên khách: nhập mã khách hàng hoặc tên khách hàng cần tìm vào trường này để thực hiện tìm kiếm
  * Button OK: xác nhận nhập xong và bắt đầu tìm kiếm, nếu đúng tên hoặc có sách, List bên dưới sẽ chỉ hiển thị duy nhất thông tin 1 khách mà người dùng đang tìm, nếu không có/ sai mã, list bên dưới sẽ trống và thông báo không có khách đang tìm/mã sai
### 6.2.Chi tiết lịch sử mượn sách
- Hiển thị chi tiết lịch sử mượn trả sách của khách hàng được chọn ra bằng thanh tìm kiếm bên trên
- Các trường thông tin hiển thị bao gồm:
#### 6.2.1.Thông tin khách hàng đang tra lịch sử
- Xuất hiện phía dưới thanh tìm kiếm sau khi có kết quả tìm kiếm
- Hiển thị thông tin khách hàng cần tra cứu lịch sử, nội dung bao gồm các lable thông tin:
  * Mã khách hàng cần tra lịch sử
  * Tên khách hàng cần tra lịch sử
#### 6.2.2.List lịch sử mượn sách
- Hiển thị lịch sử mượn sách, trạng thái mượn, thời gian mượn sách và các thông tin khác
- Là một DatagridView bao gồm các trường thông tin hiển thị ở mỗi dòng:
  * Ngày mượn: ngày khách hàng bắt đầu đăng ký mượn sách
  * Ngày trả: ngày khách hàng tới trả sách, không phải là hạn trả sách
  * Mã sách mà khách hàng đã mượn
  * Tên sách mà khách hàng đã mượn
  * Giá thuê sách
  * Tình trạng phạt trả muộn: có/không phạt 
  * Tình trạng cho thuê: đã trả sách hay vẫn đang thuê

## 7.User Control Quản lý khách hàng
- UC này cho phép người dùng quản lý thông tin chi tiết về khách hàng đã và đang thuê sách
- Đồng thời KHÔNG cho phép việc thêm mới khách hàng, sửa hoặc xóa thông tin khách hàng, việc thêm mới hay không được thực hiện trực tiếp bởi khách hàng tại thời điểm khách đăng ký tài khoản/chỉnh sửa thông tin trên Web Book Rental 
### 7.1.List thông tin khách hàng 
- List thông tin khách hàng hiển thị tất cả các khách hàng dưới dạng ảnh đại diện và tên khách hàng
- Các thông tin chi tiết như mã khách hàng, email, sđt sẽ được hiển thị bởi UC chi tiết khách hàng khi click vào ảnh đại diện trên List khách hàng
- KHÔNG cho phép xóa / chỉnh sửa thông tin khách hàng
##### 7.1.1.UC Chi tiết khách hàng
  + Cung cấp thông tin chi tiết của một khách hàng bất kì
  + Xuất hiện khi người dùng ấn vào ảnh đại diện trên List thông tin khách hàng
- Các trường thông tin hiển thị và element 
###### Các trường hiển thị thông tin
- Là tập hợp các element: 
  + Panel bao bên ngoài toàn bộ element của 1 trường nhằm giới hạn phạm vi và tạo tính thẩm mỹ 
  + Label chú thích tên trường thông tin đang hiển thị
  + Label hiển thị thông tin (tên, mã khách hàng...)
###### Thông tin chi tiết khách hàng
  * Tên khách: hiển thị tên của khách hàng được chọn trong list,mỗi khách có 1 mã khác nhau
  * User name: nickname của khách hàng đặt, khác với tên đầy đủ
  * Giới tính: nam/nữ
  * Địa chỉ cụ thể của khách hàng để phục vụ việc chuyển sách
  * Số CMND/CCCD của khách hàng nhằm đảm bảo sự tin cậy trong việc cho thuê sách
  * Email: Email khách hàng đã dùng để đăng ký tài khoản 
  * Mật khẩu: mật khẩu của tài khoản khách hàng đã đăng ký
  * Tình trạng thuê: hiển thị tình trạng khách có đang thuê sách hay không
  * Số lần thuê sách: hiển thị số lần khách đã thuê sách từ trước đến nay (chi tiết từng lần có thể tra cứu trong UC Lịch sử thuê)
  * PictureBox Ảnh đại diện: hiển thị ảnh đại diện của khách, ảnh được lưu vào cơ sở dữ liệu khi khách chọn ảnh đăng kí tài khoản trên web
  * Button Back: thoát UC Thông tin chi tiết
##### 7.1.2.Thanh tìm kiếm khách hàng
- Dùng để tìm kiếm khách hàng theo tên và mã khách hàng đang thuê sách
- Các trường và Element bao gồm:
  * Textbox nhập mã/tên khách: nhập mã khách hàng hoặc tên khách hàng cần tìm vào trường này để thực hiện tìm kiếm
  * Button OK: xác nhận nhập xong và bắt đầu tìm kiếm, nếu đúng tên hoặc có khách, List bên dưới sẽ chỉ hiển thị duy nhất thông tin 1 khách mà người dùng đang tìm, nếu không có/ sai mã, list bên dưới sẽ trống và thông báo không có khách đang tìm/mã sai
##### 7.1.2.List thông tin khách hàng
- Là 1 Panel hiển thị danh sách các tài khoản khách hàng theo hàng, mỗi hàng là thông tin của 1 tài khoản khách hàng
- Các thông tin hiển thị bao gồm ảnh đại diện và tên khách hàng (Nickname/username)
- Thông tin khách hàng là 1 UC bao gồm các trường:
  * PictureBox ảnh đại diện
  * Label user name
 - Khi click vào ảnh đại diện, UC thông tin chi tiết khách hàng sẽ xuất hiện

## 8.User Control Quản lý nhân viên (Admin)
### 8.1.Tổng quan
- UC này cho phép người dùng quản lý thông tin về nhân viên của mình, bao gồm tên nhân viên, địa chỉ, số điện thoại, email, lịch sử đăng nhập, lịch làm việc và số ngày nghỉ phép...
- Cho phép việc xóa nhân viên khỏi hệ thống 
- Không cho phép việc thêm/sửa thông tin nhân viên, việc thêm/sửa thông tin của từng nhân viên chỉ có thể thực hiện khi đăng ký/đăng nhập với tư cách nhân viên và đến UC Cài đặt
- Là UC chỉ xuất hiện giao diện Home khi người dùng đăng nhập với tư cách quản trị viên
### 8.2.List thông tin nhân viên
- List thông tin nhân viên hiển thị tất cả các khách hàng dưới dạng ảnh đại diện và tên nhân viên
- Các thông tin chi tiết như mã nhân viên, email, sđt sẽ được hiển thị bởi UC chi tiết nhân viên khi click vào ảnh đại diện trên List nhân viên
- KHÔNG cho phép chỉnh sửa thông tin nhân viên
##### 8.2.1.UC Chi tiết nhân viên
  + Cung cấp thông tin chi tiết của một nhân viên bất kì
  + Xuất hiện khi người dùng ấn vào ảnh đại diện trên List thông tin nhân viên
- Các trường thông tin hiển thị và element 
###### Các trường hiển thị thông tin
- Là tập hợp các element: 
  + Panel bao bên ngoài toàn bộ element của 1 trường nhằm giới hạn phạm vi và tạo tính thẩm mỹ 
  + Label chú thích tên trường thông tin đang hiển thị
  + Label hiển thị thông tin (tên, mã nhân viên...)
###### Thông tin chi tiết nhân viên
  * Tên nhân viên: hiển thị tên của nhân viên được chọn trong list,mỗi nhân viên có 1 mã khác nhau
  * User name: nickname của nhân viên đặt, khác với tên đầy đủ
  * Giới tính: nam/nữ
  * Địa chỉ cụ thể của nhân viên
  * Số CMND/CCCD của nhân viên để định danh và đăng ký các dịch vụ phúc lợi
  * Email: Email nhân viên đã dùng để đăng ký tài khoản 
  * Mật khẩu: mật khẩu của tài khoản nhân viên đã đăng ký
  * PictureBox Ảnh đại diện: hiển thị ảnh đại diện của nhân viên, ảnh được lưu vào cơ sở dữ liệu khi nhân viên chọn ảnh đăng kí tài khoản
  * Button xóa: xóa tài khoản nhân viên khỏi hệ thống
  * Button Back: thoát UC Thông tin chi tiết
##### 8.2.2.Thanh tìm kiếm nhân viên
- Dùng để tìm kiếm nhân viên theo tên và mã nhân viên
- Các trường và Element bao gồm:
  * Textbox nhập mã/tên nhân viên: nhập mã hân viênn hoặc tên nhân viên cần tìm vào trường này để thực hiện tìm kiếm
  * Button OK: xác nhận nhập xong và bắt đầu tìm kiếm, nếu đúng tên hoặc có nhân viên, List bên dưới sẽ chỉ hiển thị duy nhất thông tin 1 nhân viên mà người dùng đang tìm, nếu không có/ sai mã, list bên dưới sẽ trống và thông báo không có nhân viên đang tìm/mã sai
##### 8.2.3.List thông tin nhân viên
- Là 1 Panel hiển thị danh sách các tài khoản nhân viên theo hàng, mỗi hàng là thông tin của 1 tài khoản nhân viên
- Các thông tin hiển thị bao gồm ảnh đại diện và tên nhân viên (Nickname/username)
- Thông tin nhân viên là 1 UC bao gồm các trường:
  * PictureBox ảnh đại diện
  * Label user name
  * LinkLabel Tổng quan làm việc: hiển thị UC tổng quan làm việc của nhân viên tương ứng
 - Khi click vào ảnh đại diện, UC thông tin chi tiết nhân viên sẽ xuất hiện
### 8.3.UC Tổng quan làm việc
#### Vai trò
- Cho phép theo dõi thông tin làm việc của nhân, bao gồm lịch sử đăng nhập, lịch làm việc...nhằm mục đích chấm công
- Đây là thống kê ghi nhận bởi ứng dụng, KHÔNG thể sửa hoặc xóa thông tin
- Xuất hiện khi click vào label Tổng quan làm việc của từng nhân viên hiển thị trên list thông tin nhân viên
#### Các trường thông tin
##### 1.Cụm hiển thị thông tin
- Là tập hợp các trường thông tin gồm các label chú thích thông tin và label hiển thị thông thông tin tương ứng
  + Bao gồm các trường:
    * Mã nhân viên
    * Tên nhân viên 
    * Bảng lịch làm việc trong tuần
    * Tổng ngày làm việc trong tháng hiện tại 
    * Số ngày nghỉ phép
##### 2.Lịch sử đăng nhập
- Hiển thị lịch sử đăng nhập ứng dụng chi tiết theo ngày giờ bằng DatagridView
- Các thông tin hiển thị bao gồm:
  * Ngày đăng nhập 
  * Thời điểm đăng nhập (trong ngày)
  * Thời gian làm việc trên tài khoản (theo giờ trong ngày)
  * Thời điểm thoát ứng dụng

## 9.User Control Chấm công (Nhân viên) 
### 9.1.Tổng quan
- Hiển thị các thông tin người dùng về thời gian đăng nhập app, thời gian làm việc trên app trong ngày, lịch làm việc trong tuần và thống kê về số ngày làm việc của người dùng theo tuần trở lên 
- Giúp nhân viên theo dõi thời gian làm việc của mình trên app 
- Các thông số được thống kê trong UC này được ghi lại tự dộng bởi hệ thống, KHÔNG thể xóa/chỉnh sửa
- Khi người dùng đăng nhâp/thoát phiên làm việc, hệ thống sẽ tự động lưu lại thông tin phiên làm việc và hiển thị các thay đổi tại UC này
- Là UC chỉ xuất hiện giao diện Home khi người dùng đăng nhập với tư cách nhân viên
### 9.2.Các thông tin hiển thị
#### 9.2.1.Lịch sử đăng nhập
- Hiển thị lịch sử đăng nhập ứng dụng chi tiết của người dùng theo ngày giờ bằng DatagridView
- Các thông tin hiển thị bao gồm:
  * Ngày đăng nhập 
  * Thời điểm đăng nhập (trong ngày)
  * Thời gian làm việc trên tài khoản (theo giờ trong ngày)
  * Thời điểm thoát ứng dụng
#### 9.2.2.Cụm hiển thị thông tin
- Là tập hợp các trường thông tin gồm các label chú thích thông tin và label hiển thị thông thông tin tương ứng
  + Bao gồm các trường:
    * Bảng lịch làm việc trong tuần
    * Tổng ngày làm việc trong tháng hiện tại 
    * Số ngày nghỉ phép trong tháng

## 10.User Control Cài đặt
### 10.1.Tổng quan
- Cho phép người dùng tùy chỉnh các thiết lập ứng dụng và trên tài khoản cá nhân như đổi mật khẩu, cập nhật thông tin cá nhân...
- Các thay đổi trên UC này sẽ được áp dụng từ lần đăng nhập tiếp theo
- Ứng dụng chỉ thay đổi đối với từng tài khoản, không phải tất cả
### 10.2.Cập nhật thông tin cá nhân 
#### Các trường thông tin cá nhân của người dùng 
  * Mã nhân viên/Admin 
  * Tên nhân viên/Admin
  * Chức vụ của nhân viên
  * Email đăng ký: dùng để đổi mật khẩu khi cần
  * Số điện thoại người dùng
  * Ảnh đại diện người dùng
#### Các element chức năng
  * Button chọn ảnh: chọn ảnh đại diện cho người dùng bằng cách mở FileDialog để truy cập thư mục ảnh trên máy
  * Button cập nhật thông tin: kiểm tra các trường thông tin vừa nhập đã hợp lệ chưa, nếu hợp lệ, lập tức cập nhật thông tin người dùng và cửa sổ thông báo cập nhật thành công sẽ xuất hiện, nếu không hợp lệ, cửa sổ báo lỗi thông tin sẽ xuất hiện và yêu cầu nhập lại
### 10.3.Đổi mật khẩu
- Cho phép việc đổi mật khẩu cho tài khoản người dúng
#### Các trường thông tin
  * User name: nhập user name hiện tại 
  * Mật khẩu: nhập mật khẩu hiện tại
#### Element chức năng
  * Button Đổi mật khẩu: kiểm tra các thông tin vừa nhập là đúng hay sai, nếu đúng sẽ chuyển người dùng đến Form Lấy mã xác nhận để gửi mã xác nhận đổi mật khẩu, nếu không hợp lệ, cửa sổ báo lỗi thông tin sẽ xuất hiện và yêu cầu nhập lại

![image](https://github.com/ErikPham18/CNPM/assets/121101254/707e16ef-9bc2-4613-85ca-136189cc2627)


#### Form lấy mã xác nhận
- Form này xuất hiện khi người dùng nhấn vào button Đổi mật khẩu, nhằm xác nhận người đang cố đổi mật khẩu tài khoản là chủ thực sự của tài khoản, bằng cách tạo và gửi mã xác nhận vào email đã dùng để đăng ký tài khoản
- Các trường và Element chức năng trong Form này bao gồm:
   * Trường Nhập Email: yêu cầu người dùng nhập email đã dùng để đăng ký tài khoản trước đây
   * Trường Mã xác nhận: trường này yêu cầu người dùng nhập mã xác nhận, mã xác nhận được tạo ngẫu nhiên và được gửi đến Email đăng ký của nhân viên
   * Button Xác nhận: Trước tiên kiểm tra Email người dùng nhập có khớp với một trong các Email được lưu trong cơ sở dữ liệu không, nếu sai thì cửa sổ thông báo Email không tồn tại sẽ xuất hiện và yêu cầu nhập lại, nếu đúng sẽ tiếp tục xác nhận mã được nhập vào là đúng/sai, nếu đúng sẽ chuyển người dùng đến UC Đổi mật khẩu, nếu sai cửa sổ thông báo bạn đã nhập sai mã sẽ xuất hiện yêu cầu người dùng nhập lại
   * Button gửi lại mã: Trong trường hợp người dùng không nhận được mã xác nhận được gửi tới email, khi nhấn vào button này, hệ thống sẽ tạo một mã xác nhận mới đồng thời hủy hiệu lực của mã xác nhận cũ và gửi lại vào email 
   * Button Hủy: Hủy việc nhập mã xác nhận đồng thời tắt Form Lấy mã xác nhận và chuyển người dùng về UC Cài đặt
- Sau khi hoàn tất nhập mã xác nhận, người dùng sẽ được chuyển đến UC Đổi mật khẩu

![image](https://github.com/ErikPham18/CNPM/assets/121101254/9d675c17-e8cf-43a0-80fe-6bfe5d4ae905)

#### Sơ đồ liên kết các màn hình:
![image](https://github.com/pdt1804/CNPM/assets/128351905/5aede727-976b-413e-b23a-12dc14146804)




  









 
