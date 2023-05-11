### SƠ ĐỒ USECASE

### 1. Sơ đồ USECASE tổng quát

![image](https://github.com/ErikPham18/CNPM/assets/92604333/2ba36af7-8fbc-41cf-bd10-46adf4172829)

### 2. USECASE Quản lý độc giả

![image](https://github.com/ErikPham18/CNPM/assets/92604333/b5ef3ade-05b2-4edb-be55-811fa087b3ac)



### 2. USECASE Quản lý sách

![image](https://github.com/ErikPham18/CNPM/assets/92604333/1075b9cc-e3a4-4783-94e8-ac171843ddf8)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/eb7075dc-bd68-4fe5-bb4c-f7b80f90eea2)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/65e3e3c5-b428-498b-b55e-b7d5f91aab3b)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/6125b759-9232-4e10-ae96-d47665951805)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/c1b5ced7-b83e-4b5d-909d-8c75e64fd3aa)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/af137cde-1206-4c78-b95e-5582dcae7e27)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/826cbe49-2f66-4a57-9ef2-c196acc1eef4)


### USECASE:
I. Tài khoản:
> 1. Admin:
> > * Tên: Tạo tài khoản: 
> > * Mô tả: Chủ cửa hàng muốn có một tài khoản Admin để quản lý thư viện.

> > > > Bước 1: Chủ cửa hàng liên hệ với người tạo ra app.

> > > > Bước 2: Chờ phản hồi.

> > > > Bước 3: Kết thúc.

> > * Kết quả mong đợi: Có được tài khoản Admin để quản lý.

> 2. Nhân viên:
> > * Tên: Tạo tài khoản: 
> > * Mô tả: Nhân viên cửa hàng muốn có một tài khoản để quản lý thư viện.

> > > > Bước 1: Nhân viên đến cửa hàng.

> > > > Bước 2: Liên hệ đến chủ cửa hàng.

> > > > Bước 3: Chờ phản hồi.

> > > > Bước 4: Kết thúc.

> > * Kết quả mong đợi: Có được tài khoản nhân viên quản lý để quản lý để quản lý thư viện.

> > * Tên: Xóa tài khoản: 
> > * Mô tả: Nhân viên cửa hàng muốn nghỉ việc.

> > > > Bước 1: Nhân viên đến cửa hàng.

> > > > Bước 2: Liên hệ đến chủ cửa hàng.

> > > > Bước 3: Chờ phản hồi.

> > > > Bước 4: Kết thúc.

> > * Kết quả mong đợi: Được xóa tài khoản nhân viên quản lý để quản lý.

> 3. Khách hàng:
> > * Tên: Tạo tài khoản: 
> > * Mô tả: Khách hàng muốn có một tài khoản để mượn sách của thư viện.

> > > > Bước 1: Khách hàng đến cửa hàng.

> > > > Bước 2: Liên hệ nhân viên.

> > > > Bước 3: Làm các thủ tục đăng kí(cung cấp cccd, tạo tài khoản, mật khẩu).

> > > > Bước 4: Chờ phản hồi.

> > > > Bước 5: Kết thúc.

> > * Kết quả mong đợi: Có được tài khoản khách hàng để mượn sách từ thư viện.

> > * Tên: Xóa tài khoản: 
> > * Mô tả: Khách hàng không mượn sách nữa nên muốn xóa tài khoản.

> > > > Bước 1: Khách hàng đến cửa hàng.

> > > > Bước 2: Liên hệ đến nhân viên.

> > > > Bước 3: Chờ phản hồi.

> > > > Bước 4: Kết thúc.

> > * Kết quả mong đợi: Được xóa tài khách hàng.

II. Quản lý: 
> 1. Quản lý khách hàng(đọc giả):

> > 1.1. Admin:

> > > 1.1.1. Quản lý loại đọc giả: 

> > > * Tên: Tìm kiếm: 
> > > * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin loại đọc giả trong database.

> > > > > Bước 1: Quản lý truy cập vào trang web của cửa hàng.

> > > > > Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

> > > > > Bước 3: Chọn danh mục quản lý loại đọc giả.

> > > > > Bước 4: Tìm kiếm thông tin loại đọc giả trong thanh tìm kiếm bằng cách nhập chính xác tên loại đọc giả.

> > > > > Bước 5: Kết thúc.

> > > * Kết quả mong đợi: Tìm được thông tin về loại đọc giả.

> > > * Tên: Thêm loại đọc giả: 
> > > * Mô tả: Quản lý của cửa hàng muốn thêm thông tin loại đọc giả mới vào trong database.

> > > > > Bước 1: Quản lý truy cập vào trang web của cửa hàng.

> > > > > Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

> > > > > Bước 3: Chọn danh mục quản lý loại đọc giả.

> > > > > Bước 4: Click vào phần tạo để tạo thông tin loại đọc giả.

> > > > > Bước 5: Nhập thông tin chi tiết về loại đọc giả muốn thêm, trong trường hợp thông tin bị trùng với loại đọc giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

> > > > > Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

> > > > > Bước 7: Ô thông báo xác nhận muốn thêm loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng k quyết định là sẽ thêm loại đọc giả thì ấn hủy.

> > > > > Bước 8: Kết thúc.

> > > * Kết quả mong đợi: Thêm thành công loại đọc giả mới.

> > > * Tên: Xóa loại đọc giả: 
> > > * Mô tả: Quản lý của cửa hàng muốn xóa thông tin loại đọc giả đã có sẵn trong database.

> > > > > Bước 1: Quản lý truy cập vào trang web của cửa hàng.

> > > > > Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

> > > > > Bước 3: Chọn danh mục quản lý loại đọc giả.

> > > > > Bước 4: Click loại đọc giả cần xóa.

> > > > > Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

> > > > > Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

> > > > > Bước 7: Ô thông báo xác nhận muốn xóa loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa loại đọc giả thì ấn hủy.

> > > > > Bước 8: Kết thúc.

> > > * Kết quả mong đợi: Xóa thành công loại đọc giả đã có sẵn.
***
