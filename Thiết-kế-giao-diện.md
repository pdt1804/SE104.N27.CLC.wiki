# A. UI dành cho Book rental App

Book rental App là app quản lý dành cho nhân viên cửa hàng và chủ cửa hàng (Admin)

## 1.User Control (Form) đăng nhập/đăng ký tài khoản thành viên
##- Đối với Tài khoản nhân viên:
* Việc lưu lại thông tin nhân viên là điều quan trọng, các nhân viên có thông tin đăng nhập khác nhau và được lưu lại trên database của hệ thống, giúp cho các nhân viên có thể dễ dàng tạo tài khoản và quản lý khách hàng và luồng sách thuận tiện cũng như theo dõi các thông tin về việc mượn/trả sách dễ dàng

* Form đăng nhập/đăng ký được tạo ra với nhiệm vụ giúp nhân viên mới đăng ký thông tin tài khoản mới và các nhân viên đã có tài khoản có thể truy cập vào hệ thống dễ dàng cũng như có thể quản lý các thông tin về việc mượn/trả sách của khách hàng, việc nhập sách, các chi phí và nhiều thông tin khác
##- Đối với tài khoản Admin:
* Ngoài ra form đăng nhập/đăng ký cho phép người dùng đăng ký tài khoản Admin (chủ cửa hàng) với các đặc quyền cao hơn nhân viên, tuy nhiên để truy cập form đăng nhập Admin yêu cầu người dùng cung cấp mã ủy quyền, được tạo bởi hệ thống và được gửi đến email của chủ cửa hàng (Eamil này được khởi tạo trong database)
