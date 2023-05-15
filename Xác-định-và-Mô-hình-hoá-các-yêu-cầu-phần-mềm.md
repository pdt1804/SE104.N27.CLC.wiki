# 1. Khảo sát hiện trạng 
## 1.1 Hiện trạng tổ chức 
- Quản lý thư viện: Chịu trách nhiệm quản lý thư viện về mọi mặt.
- Thủ thư:
   + Chịu trách nhiệm quản lý các đầu sách trong thư viện, quản lý đọc giả, việc mượn trả sách của thư viện, quản lý phạt tiền nếu có sách trả trễ hoặc sách bị hư hỏng, mất.
   + Lập báo cáo, thống kê hàng tháng để báo cáo lên cấp trên.
- Đọc giả
   + Tra cứu thông tin và xem lịch sử mượn của bản thân.
## 1.2 Hiện trạng nghiệp vụ
- Nghiệp vụ Tiếp nhận sách mới.
- Nghiệp vụ Lập thẻ đọc giả.
- Nghiệp vụ Cho mượn sách.
- Nghiệp vụ Nhận trả sách
- Nghiệp vụ Lập phiếu thu tiền phạt.
- Nghiệp vụ Lập báo cáo thống kê.
- Nghiệp vụ Quản lý nhân viên thư viện.
- Nghiệp vụ Tra cứu sách
## 1.3 Hiện trạng tin học 
- Thư viện trường có trang bị máy tính để bàn.
- Đọc giả đều biết sử dụng máy tính.

# 2. Danh sách các yêu cầu phần mềm
## 2.1 Yêu cầu nghiệp vụ
- Lập thẻ đọc giả
- Tiếp nhận sách mới
- Tra cứu sách
- Cho mượn sách
- Nhận trả sách
- Lập báo cáo
- Lập phiếu thu (nếu có)
## 2.2 Yêu cầu chất lượng
## 2.3 Yêu cầu hệ thống
|STT|Nghiệp vụ|Quản lý|Thủ thư|
|-|-|-|-|
|1| Phân quyền người sử dụng|x||
|2| Quản lý người dùng|x||
|3| Thay đổi các quy đinh|x||
|4| Quản lý phiếu mượn trả sách|x|x|
|5| Quản lý đọc giả|x|x|
|6| Tra cứu sách|x|x|
|7| Lập báo cáo|x|x|
|8| Lập phiếu thu|x|x|

# 3. Mô hình hóa các yêu cầu phần mềm 
## 3.1 Quản lý tài khoản mượn sách (user) (Quản lý đọc giả) 
![image](https://github.com/ErikPham18/CNPM/assets/92604333/886fc829-b18b-4af7-87a1-c07b11d20283)
### 3.1.1. Thêm user
#### 3.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/cef8994c-acf7-41ad-998b-e9a6020959cb)
#### 3.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin tài khoản (các trường thuộc tính của table user)
+ D2: Không có
+ D3: idUser
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.1.1.3 Thuật toán
+ B1: Nhập thông tin tài khoản (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idUser của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem idUser có trùng với idUser của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

### 3.1.2. Sửa thông tin user
#### 3.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/8678cd9a-e29d-4e49-8c21-6457572ad3ac)
#### 3.1.2.2 Mô tả luồng dữ liệu:
+ D1: idUser + thông tin chỉnh sửa
+ D2: Không có
+ D3: idUser 
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.1.2.3 Thuật toán
+ B1: Nhập idUser muốn chỉnh sửa và chỉnh sửa thông tin tài khoản (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table User của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem idUser đã nhập có trùng với idUser của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

### 3.1.3. Xoá user
#### 3.1.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/440d5dfb-cd8a-47d6-98b2-93140a82ae4c)
#### 3.1.3.2 Mô tả luồng dữ liệu:
+ D1: idUser 
+ D2: Không có
+ D3: idUser 
+ D4: Xoá User chứa idUser 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.1.3.3 Thuật toán
+ B1: Nhập idUser xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table User của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem idUser đã nhập có trùng với idUser của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

### 3.1.4. Lấy ra tất cả user
#### 3.1.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/1ec82ace-1546-4d33-a52a-00d5261afa1c)
#### 3.1.4.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: idUser, tenUser, Sđt, địa chỉ, trạng thái,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
#### 3.1.4.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table User của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

## 3.2 Quản lý sách
![image](https://github.com/ErikPham18/CNPM/assets/92604333/ae166c88-79fc-4d68-902f-0a583928cfe3)
### 3.2.1 Quản lý thể loại
#### 3.2.1.1 Thêm loại sách
##### 3.2.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/e1dbabf5-001a-43d1-9b42-30a1d7638574)
##### 3.2.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin loại sách (các trường thuộc tính của table loại sách)
+ D2: Không có
+ D3: maLoaiSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.1.1.3 Thuật toán
+ B1: Nhập thông tin loại sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maLoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.1.2 Sửa thông tin loại sách
##### 3.2.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/6903c858-8d64-488c-951f-87cece574854)
##### 3.2.1.2.2 Mô tả luồng dữ liệu:
+ D1: maLoaiSach + thông tin chỉnh sửa
+ D2: Không có
+ D3: maLoaiSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.1.2.3 Thuật toán
+ B1: Nhập maLoaiSach muốn chỉnh sửa và chỉnh sửa thông tin loại sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach đã nhập có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.1.3 Xoá loại sách
##### 3.2.1.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/e128cddf-4b6a-4440-9d55-1edea59bd8b5)
##### 3.2.1.3.2 Mô tả luồng dữ liệu:
+ D1: maLoaiSach
+ D2: Không có
+ D3: maLoaiSach
+ D4: Xoá đối tượng chứa giá trị maLoaiSach
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.1.3.3 Thuật toán
+ B1: Nhập maLoaiSach xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maLoaiSach đã nhập có trùng với maLoaiSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.1.4 Lấy ra tất cả loại sách đã có
##### 3.2.1.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/7b0150d1-0a36-489f-b4b0-adfebd1d1688)
##### 3.2.1.4.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: maLoaiSach, tenLoaiSach, moTaSach,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.2.1.4.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table LoaiSach của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

### 3.2.2 Quản lý sách
#### 3.2.2.1 Thêm sách
##### 3.2.2.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/382776fe-023e-442e-9076-d8b2d10f0917)
##### 3.2.2.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin sách (các trường thuộc tính của table sách)
+ D2: Không có
+ D3: maSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.2.1.3 Thuật toán
+ B1: Nhập thông tin sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maSach có trùng với maSach của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.2.2 Sửa thông tin sách
##### 3.2.2.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/c70a8026-1d01-44c8-9df0-f3e493217d9d)
##### 3.2.2.2.2 Mô tả luồng dữ liệu:
+ D1: maSach + thông tin chỉnh sửa
+ D2: Không có
+ D3: maSach 
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.2.2.3 Thuật toán
+ B1: Nhập maSach muốn chỉnh sửa và chỉnh sửa thông tin sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table Sach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maSach đã nhập có trùng với maSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.2.3 Xoá sách
##### 3.2.2.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/5e608d53-ba29-4d6a-997b-a51aec66eecb)
##### 3.2.2.3.2 Mô tả luồng dữ liệu:
+ D1: maSach
+ D2: Không có
+ D3: maSach
+ D4: Xoá Sach chứa maSach
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.2.3.3 Thuật toán
+ B1: Nhập maSach xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table Sach của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem maSach đã nhập có trùng với maSach của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.2.2.4 Lấy ra tất cả sách đã có
##### 3.2.2.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/5f47b8cb-a130-4f80-a824-21aa7ba2ebb8)
##### 3.2.2.4.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: maSach, tenSach, maLoaiSach,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.2.2.4.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table Sach của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

## 3.3 Yêu cầu tìm kiếm sách

![image](https://github.com/ErikPham18/CNPM/assets/92604333/e151af17-31a3-4f6f-9903-ce5b1a35834f)

### 3.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/73617c48-9d41-4b73-b969-9ed4c1fa02b4)
### 3.3.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin sách cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
### 3.3.3 Thuật toán
+ B1: Chọn loại thông tin cần tìm (Loại sách hay sách, tìm theo trường dữ liệu nào)
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

### 3.4 Xử lí tất cả các đơn mượn sách từ người mượn ( Yêu cầu cho mượn sách)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/4a557feb-9922-4aa5-9f44-f780582eb498)
#### 3.4.1 Lấy tất cả các đơn chờ xử lí
##### 3.4.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/206daffd-7864-4fe0-a18c-182b7d646b2f)
##### 3.4.1.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: Lấy tất cả các đơn cần xử lí
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.4.1.1 Thuật toán
+ B1: Mở kết nối cơ sở dữ liệu
+ B2: Lấy tất cả đơn mượn đang chờ xử lí
+ B3: Trả về tất cả dữ liệu ở B2
+ B4: Đóng kết nối cơ sở dữ liệu
+ B5: Kết thúc
#### 3.4.2 Xử lí các đơn chờ xử lí
##### 3.4.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/0288c854-91e9-4ca1-ac80-d45f3ef591a3)
##### 3.4.2.2 Mô tả luồng dữ liệu:
+ D1: idUser, trangThai, maDon
+ D2: Không có
+ D3: DonMuonSach chứa maDon của D1
+ D4: Cập nhật trạng thái cho đối tượng DonMuonSach ở D3 và cập nhật trạng thái user chứa idUser sang chờ lấy sách
+ D5: Không có
+ D6: Thông báo thành công hay thất bại (thất bại khi trước đó đang mượn sách chưa trả)
##### 3.4.2.3 Thuật toán
+ B1: Chọn đơn mượn sách muốn xử lí sau khi load danh sách đơn chờ xử lí
+ B2: Bấm vào kiểm tra tài khoản mượn sách
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Kiểm tra xem trạng thái user, nếu trạng thái user là đang chờ xác nhận - chờ lấy sách - đang mượn sách, mượn thất bại và chuyển tới bước B8, nếu trạng thái là bình thường thì chuyển đến B5
+ B5: Thông báo tài khoản có thể mượn sách, ấn vào button duyệt đơn để đến B6 và B7
+ B6: Cập nhật trạng thái cho user sang chờ lấy sách
+ B7: Cập nhật trạng thái cho đối tượng DonMuonSach đang xử lí sang đã duyệt và chuyển đến B9
+ B8: Thông báo tài khoản chưa trả sách nên không được mượn thêm và bấm từ chối đơn
+ B9: Đóng kết nối cơ sở dữ liệu
+ B10: Kết thúc

### 3.5 Yêu cầu trả sách
![image](https://github.com/ErikPham18/CNPM/assets/92604333/1eccc93c-9d81-4739-8f5a-fc369f7c512d)
#### 3.5.1 Sơ đồ luồng dữ liệu
![image](https://github.com/ErikPham18/CNPM/assets/92604333/9ea94340-373b-456a-b14b-d2f5a0a58760)
#### 3.5.2 Mô tả luồng dữ liệu
+ D1: Mã sách được trả, ngày trả sách.
+ D2: Không có.
+ D3: Thông tin phiếu mượn mới nhất ứng với mã sách được trả và tổng nợ cũ của độc giả.
+ D4: D1 + D3 + Số ngày trễ + Tiền phạt + Tổng nợ mới của độc giả.
+ D5: D4
+ D6: Không có
#### 3.5.3 Thuật toán
+ B1: Nhận D1 từ người dùng.
+ B2: Kết nối cơ sở dữ liệu.
+ B3: Đọc D3 từ bộ nhớ phụ.
+ B4: Tính số ngày trả trễ, tính số tiền phạt, tính tổng nợ mới của độc giả.
+ B5: Lưu D4 xuống bộ nhớ phụ.
+ B6: Xuất D5 ra máy in.
+ B7: Đóng kết nối cơ sở dữ liệu.
+ B8: Kết thúc.
-	D1: Mã độc giả, số tiền thu
-	D2: Không có
-	D3: Thông tin độc giả (Họ tên, tổng nợ hiện tại)
-	D4: D1 + Họ tên độc giả + Tổng nợ còn lại
-	D5: D4
-	D6: Không có 
### 3.6 Thu tiền phạt (nếu có)
![image](https://github.com/ErikPham18/CNPM/assets/92604333/130251a0-b5c6-4ccb-9e69-e8b3f6b8ef5f)
#### 3.6.1 Sơ đồ luồng dữ liệu
![image](https://github.com/ErikPham18/CNPM/assets/92604333/edeb3525-d122-485c-b657-44f4cc61c76e)
#### 3.6.2 Mô tả luồng dữ liệu
+ D1: Mã độc giả, số tiền thu
+ D2: Không có
+ D3: Thông tin độc giả (Họ tên, tổng nợ hiện tại)
+ D4: D1 + Họ tên độc giả + Tổng nợ còn lại
+ D5: D4
+ D6: Không có 
#### 3.6.3 Thuật toán
+ B1: Nhận D1 từ người dùng
+ B2: Kết nối cơ sở dữ liệu
+ B3: Đọc D3 từ bộ nhớ phụ
+ B4: Nếu số tiền thu lớn hơn số tiền nợ hiện tại (D3), đến B8
+ B5: Tính tổng nợ còn lại
+ B6: Lưu D4 vào bộ nhớ phụ
+ B7: Xuất D5 ra máy in
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Kết thúc

### 3.7 Thống kê báo cáo
![image](https://github.com/ErikPham18/CNPM/assets/92604333/3f8fe1ef-5772-4629-a555-9a545eecf71e)

![image](https://github.com/ErikPham18/CNPM/assets/92604333/c258f21b-df43-4a02-a43e-c48f6438040d)
#### 3.7.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/4f38e72f-f40f-4bfb-9f94-50b0659dfd58)
#### 3.7.2 Mô tả luồng dữ liệu:
+ D1: Nhập tiêu chí để thống kê (chọn khoảng thời gian 1 ngày, 7 ngày, 1 tháng, từ lúc phần mềm hoạt động đến nay) và chọn tiêu chí (sách tồn kho, tất cả các đơn đã mượn sách, doanh thu, các quyển sách được thuê nhiều nhất)
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
#### 3.7.3 Thuật toán
+ B1: Nhập tiêu chí để thống kê (chọn khoảng thời gian 1 ngày, 7 ngày, 1 tháng, từ lúc phần mềm hoạt động đến nay) và chọn tiêu chí (sách tồn kho, tất cả các đơn đã mượn sách, doanh thu, các quyển sách được thuê nhiều nhất)
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy tất cả dữ liệu và xử lí dữ liệu thoả yêu cầu ở B1
+ B4: Trả về tất cả dữ liệu ở B3
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

## 3.8 Đăng nhập
### 3.8.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/82c492a2-246a-471c-91ff-6885d397c969)
### 3.8.2 Mô tả luồng dữ liệu:
+ D1: username, password
+ D2: Không có
+ D3: User có chứa username ở D1
+ D4: Không có
+ D5: Không có
+ D6: Thông báo đăng nhập thành công hoặc thất bại.
### 3.8.3 Thuật toán
+ B1: Nhập username và password
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy User có chứa username ở B1, nếu user không tồn tại, thông báo sai username chuyển đến bước B5
+ B4: Kiểm tra xem đối tượng ở B3 có trùng password với ở B1 không, nếu trùng thông báo đăng nhập thành công chuyển tới màn hình chính, nếu không thông báo sai mật khẩu
+ B5: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc

## 3.9 Quên mật khẩu
### 3.9.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/82c492a2-246a-471c-91ff-6885d397c969)
### 3.9.2 Mô tả luồng dữ liệu:
+ D1: username, sđt
+ D2: Không có
+ D3: User có chứa username ở D1
+ D4: Không có
+ D5: Không có
+ D6: Thông báo xác nhận thành công hay thất bại
### 3.9.3 Thuật toán
+ B1: Nhập username và sđt
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy User có chứa username ở B1, nếu user không tồn tại, thông báo sai username chuyển đến bước B5
+ B4: Kiểm tra xem đối tượng ở B3 có trùng sđt với ở B1 không, nếu trùng thông báo xác nhận thành công chuyển tới màn hình đổi mật khẩu, nếu không thông báo xác nhận không thành công
+ B5: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc

## 3.10 Tính năng đổi mật khẩu và nhớ tài khoán
### 3.10.1 Nhớ tài khoản
#### 3.10.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/a6697a90-df94-41f4-8466-f4149376dd20)
#### 3.10.1.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: username và password trong filesystem, User trong database
+ D4: Không có
+ D5: Không có
+ D6: Thành công trả về màn hình chính, không thành công (filesystem không chứa gì hết) trả về màn hình login
#### 3.10.1.3 Thuật toán
+ B1: Mở kết nối cơ sở dữ liệu và kết nối file
+ B2: Lấy username và password, nếu file rỗng thì chuyển đến màn hình login và chuyển tới B3 nếu lấy được username vá password trong file thì kiểm tra xem có tồn tại user trong database trùng username với password đã lấy hay không, nếu không trùng, xoá nội dung trong file và chuyển đến B3, nếu trùng chuyển đến màn hình chính với dữ liệu của user chứa username trong file
+ B3: Đóng kết nối cơ sở dữ liệu và kết nối file
+ B4: Kết thúc
### 3.10.2 Đổi mật khẩu
#### 3.10.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/ErikPham18/CNPM/assets/128351905/31b6b4d2-5ee8-4357-b174-3255e4dc1a96)
#### 3.10.2.2 Mô tả luồng dữ liệu:
+ D1: password và new password
+ D2: Không có
+ D3: user 
+ D4: cập nhật lại giá trị password thành giá trị new password
+ D5: Không có
+ D6: Thông báo đổi thành công/thất bại
#### 3.10.2.3 Thuật toán
+ B1: Nhập mật khẩu hiện tại và mật khẩu mới
+ B2: Mở kết nối cơ sở dữ liệu và kết nối file
+ B3: Lấy User hiện tại đang đăng nhập và kiểm tra password hiện tại đã nhập có trùng không, nếu không trùng chuyển tới B5
+ B4: Nếu trùng ở B3, cập nhật lại giá trị thuộc tính password bằng giá trị ở mật khẩu mới xuống database
+ B5: Thông báo đổi thành công/thất bại
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc







 