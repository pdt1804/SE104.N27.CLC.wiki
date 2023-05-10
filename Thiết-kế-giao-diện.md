# A. UI dành cho Book rental App

Book rental App là app quản lý dành cho nhân viên cửa hàng và chủ cửa hàng (Admin)

## 1.User Control (Form) đăng nhập/đăng ký tài khoản thành viên
- Bao gồm 2 UC : * UC Đăng nhập (Login)
                 * UC Đăng ký tài khoản (Register)
### Đối với Tài khoản nhân viên:
* Việc lưu lại thông tin nhân viên là điều quan trọng, các nhân viên có thông tin đăng nhập khác nhau và được lưu lại trên database của hệ thống, giúp cho các nhân viên có thể dễ dàng tạo tài khoản và quản lý khách hàng và luồng sách thuận tiện cũng như theo dõi các thông tin về việc mượn/trả sách dễ dàng

* Form đăng nhập/đăng ký được tạo ra với nhiệm vụ giúp nhân viên mới đăng ký thông tin tài khoản mới và các nhân viên đã có tài khoản có thể truy cập vào hệ thống dễ dàng cũng như có thể quản lý các thông tin về việc mượn/trả sách của khách hàng, việc nhập sách, các chi phí và nhiều thông tin khác

### Đối với tài khoản Admin:
* Ngoài ra form đăng nhập/đăng ký cho phép người dùng đăng ký tài khoản Admin (chủ cửa hàng) với các đặc quyền cao hơn nhân viên, tuy nhiên để truy cập form đăng nhập Admin yêu cầu người dùng cung cấp mã ủy quyền, được tạo bởi hệ thống và được gửi đến email của chủ cửa hàng (Eamil này được khởi tạo trong database)


### 1.1.Các trường (Field) thông tin đăng nhập/đăng ký tài khoản

Các trường dành cho người dùng nhập thông tin cần thiết bao gồm các textbox cùng với các label hướng dẫn thông tin cần/nếu có tương ứng, các label được lồng vào các textbox, khi người dùng click vào textbox tương ứng, label hướng dẫn sẽ tự động bị ẩn đi để người dùng nhập các thông tin được yêu cầu

#### 1.1.1.Đối với UC đăng nhập
- Trường thông tin đăng nhập bao gồm 2 trường:
   * Tên tài khoản hoặc email đăng ký: trường này cho phép nhập tên tài khoản/email đã dùng để đăng ký tài khoản người dùng ở lần đăng ký trước, đây là trường bắt buộc nhập, nếu người dùng cố tình không nhập thông tin vào trường này, viền của textbox sẽ chuyển thành màu đỏ và một kí hiệu tam giác đỏ xuất hiện bên phải trong textbox khi người dùng chuyển qua trường thứ hai/click ra ngoài nhằm nhắc nhở người dùng đây là trường bắt buộc nhập thông tin

![Screenshot_1](https://github.com/ErikPham18/CNPM/assets/121101254/ec90d67d-a293-4cc2-a61b-dfa6a3460de8)

   * Mật khẩu: trường này cho phép người dùng nhập mật khẩu mà đã được thiết lập trong lần đăng ký/lần đổi mật khẩu trước,  đây là trường bắt buộc nhập, nếu người dùng cố tình không nhập thông tin vào trường này, viền của textbox sẽ chuyển thành màu đỏ khi người dùng chuyển qua trường khác/click ra ngoài textbox nhằm nhắc nhở người dùng đây là trường bắt buộc nhập thông tin

![Screenshot_22](https://github.com/ErikPham18/CNPM/assets/121101254/8a1af117-e65a-46b0-85b0-fffb5f2e4b80)







