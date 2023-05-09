# 1. Desktop
## 1.1 Quản lý thể loại sách
## 1.1.1. Thêm loại sách
### 1.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/e1dbabf5-001a-43d1-9b42-30a1d7638574)
### 1.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin loại sách (các trường thuộc tính của table loại sách)
+ D2: Không có
+ D3: maLoaiSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
### 1.1.1.3 Thuật toán
+ B1: Nhập thông tin loại sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maLoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu sai chuyển tới B6
+ B5: Nếu đúng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc



 