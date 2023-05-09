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
+ B4: Kiểm tra xem maLoaiSach có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

## 1.1.2. Sửa thông tin loại sách
### 1.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/6903c858-8d64-488c-951f-87cece574854)
### 1.1.2.2 Mô tả luồng dữ liệu:
+ D1: maLoaiSach + thông tin chỉnh sửa
+ D2: Không có
+ D3: maLoaiSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
### 1.1.2.3 Thuật toán
+ B1: Nhập maLoaiSach muốn chỉnh sửa và chỉnh sửa thông tin loại sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach đã nhập có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

## 1.1.3. Xoá loại sách
### 1.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/e128cddf-4b6a-4440-9d55-1edea59bd8b5)
### 1.1.2.2 Mô tả luồng dữ liệu:
+ D1: maLoaiSach
+ D2: Không có
+ D3: maLoaiSach
+ D4: Không có
+ D5: Không có
+ D6: thông báo thành công hay không thành công
### 1.1.2.3 Thuật toán
+ B1: Nhập maLoaiSach xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach đã nhập có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

## 1.1.4. Lấy ra tất cả loại sách đã có
### 1.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/7b0150d1-0a36-489f-b4b0-adfebd1d1688)
### 1.1.2.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: maLoaiSach, tenLoaiSach, moTaSach,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
### 1.1.2.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

 