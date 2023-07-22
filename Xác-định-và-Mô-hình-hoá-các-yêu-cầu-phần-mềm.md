# 1. Khảo sát hiện trạng 
## 1.1 Hiện trạng tổ chức 
- Quản lý thư viện: Chịu trách nhiệm quản lý thư viện về mọi mặt.
- Thủ thư:
   + Chịu trách nhiệm quản lý các đầu sách trong thư viện, quản lý đọc giả, việc mượn trả sách của thư viện, quản lý phạt tiền nếu có sách trả trễ hoặc sách bị hư hỏng, mất.
   + Lập báo cáo, thống kê hàng tháng để báo cáo lên cấp trên.
- Đọc giả
   + Tra cứu thông tin và xem lịch sử mượn của bản thân.
## 1.2 Hiện trạng nghiệp vụ
- Nghiệp vụ Quản lý sách
- Nghiệp vụ Quản lý độc giả
- Nghiệp vụ Quản lý mượn trả sách
- Nghiệp vụ Quản lý phiếu thu
- Nghiệp vụ Lập báo cáo thống kê.
- Nghiệp vụ Quản lý nhân viên thư viện.
## 1.3 Hiện trạng tin học 
- Thư viện trường có trang bị máy tính để bàn.
- Đọc giả đều biết sử dụng máy tính.

# 2. Danh sách các yêu cầu phần mềm
## 2.1 Các yêu cầu ban đầu của từng nhóm đối tượng
### 2.1.1 Đối với độc giả
- Mỗi độc giả chỉ được mượn một số lượng sách nhất định (ràng buộc được thêm ở tính năng thêm phiếu mượn/trả) và trong khoảng thời gian nhất định
+ Việc truy cập dữ liệu phải được thực hiện một cách nhanh chóng, chính xác. Các thao tác phải thuận lợi, đơn giản. Độc giả có thể tra cứu sách trong thư viện cũng như xem được các phiếu mượn của bản thân.
+ Giao diện giữa người dùng và máy phải được thiết kế thân thiện, gọn và có tính thống nhất.
### 2.1.2 Đối với người làm trong thư viện
+  Đảm bảo việc quản lý thông tin là chính xác và đầy đủ. 
+  Việc mượn trả tài liệu trở nên dễ dàng hơn, bỏ bớt được các khâu viết phiếu, tra cứu thủ công chậm chạp như trước kia. 
+  Giúp tiết kiệm được nhiều thời gian hơn cho cả độc giả và người quản lý trong các hoạt động mang tính thủ tục. 
+  Việc quản lý quá trình mượn trả sách trở nên dễ dàng hơn, người quản lý chỉ cần sử dụng một máy tính có kết nối vào cơ sở dữ liệu là có thể lấy ra các thông tin cần thiết. 
### Từ các yêu cầu trên. Thông qua các phân tích và tìm hiểu rút ra một số yêu cầu như sau
## 2.2 Yêu cầu nghiệp vụ
### 2.2.1 Đối với người làm trong thư viện
![image](https://github.com/pdt1804/CNPM/assets/92604333/958d9fbb-5eb3-466d-baac-f516d107c968)

- Quản lý độc giả
  + Quản lý loại độc giả: Thêm/Xóa/Sửa/Tìm kiếm
  + Quản lý độc giả: Thêm/Xóa/Sửa/Tìm kiếm
- Quản lý sách
  + Quản lý tựa sách: Thêm/Xóa/Sửa/Tìm kiếm
  + Quản lý sách: Thêm sách mới/ Thêm sách đã có/ Tìm kiếm
  + Quản lý cuốn sách: Tìm kiếm/ **Nghiệp vụ thêm cuốn sách sẽ được tích hợp vào trong nghiệp vụ thêm sách**
  + Quản lý tác giả: Thêm/Xóa/Sửa/Tìm kiếm
  + Quản lý thể loại sách: Thêm/Xóa/Sửa/Tìm kiếm
  + Quản lý phiếu nhập sách: Tìm kiếm/ **Nghiệp vụ thêm phiếu nhập sách sẽ được tích hợp vào trong nghiệp vụ thêm sách để hiển thị tổng tiền của phiếu và sau khi thêm thành công sẽ hỏi người dùng muốn in phiếu nhập sách hay không**
- Quản lý phiếu mượn trả
  + Cho mượn sách: Thêm phiếu mượn/Thay đổi trạng thái phiếu
  + Nhận trả sách: Thay đổi trạng thái phiếu mượn
  + Lập phiếu thu: Thêm phiếu thu/In phiếu thu 
- Quản lý báo cáo 
  + Báo cáo sách trả trễ: Thêm/In báo cáo
  + Báo cáo sách mượn theo thể loại: Thêm/Xóa/In báo cáo
- Quản lý người dùng
  + Quản lý người dùng: Thêm/Xóa/Sửa/Tìm kiếm
  + Quản lý nhóm người dùng: Thêm/Xóa/Sửa/Tìm kiếm/Phân quyền cho nhóm người dùng
- Quản lý các quy định của thư viện: Sửa
### 2.2.2 Đối với độc giả (Chỉ ở mức độ xem không có bất kỳ quyền thêm/xóa/sửa)
- Quản lý phiếu mượn cá nhân (yêu cầu hiển thị các phiếu mượn)
- Tra cứu sách trong thư viện
### 2.2.3 Các yêu cầu chung: Độc giả và người làm trong thư viện quản lý tài khoản cá nhân để thực hiện một số nghiệp vụ sau
- Đăng nhập vào ứng dụng.
- Thực hiện đổi mật khẩu sau khi đăng nhập thành công
- Quên mật khẩu
## 2.3 Yêu cầu chất lượng
### 2.3.1 Yêu cầu tiến hóa
- Thay đổi quy định số tuổi tối thiểu - tối đa của độc giả
- Thay đổi thời gian sử dụng thẻ độc giả
- Thay đổi quy định tính tiền phạt
- Thay đổi khoảng cách năm xuất bản
- Thay đổi số lượng sách mượn tối đa và số ngày mượn tối đa
- Thay đổi quy định lập phiếu thu tiền phạt (Có thu quá số tiền nợ hay không?)
- Thay đổi danh sách các nhóm người dùng cũng như phân quyền cho từng nhóm.
+ Một nhóm người dùng có thể mang vai trò vừa là người làm trong thư viện và độc giả
### 2.3.2 Yêu cầu tương thích
- Lập phiếu thu tiền phạt
- Lập phiếu nhập sách (nghiệp vụ thêm sách)
- Lập phiếu báo cáo.

**Xuất ra tập tin PDF và có thể in** 
## 2.4 Yêu cầu hệ thống
### 2.4.1 Yêu cầu bảo mật
Hệ thống mặc định chia người làm trong thư viện thành hai nhóm người dùng: quản lý và thủ thư. Mỗi nhóm người dùng sẽ có các quyền hạn sau
![image](https://github.com/pdt1804/CNPM/assets/92604333/1175a45d-0824-4ff3-b991-8c720a6ab838)
### 2.4.2 Yêu cầu an toàn
- Nghiệp vụ xóa: Tựa sách, độc giả, loại độc giả, người dùng, nhóm người dùng
- Không cho phép xóa đầu sách: Còn đang chứa phiếu mượn
- Không cho phép xóa độc giả và loại độc giả còn chứa các đối tượng đang tham chiếu
- Không cho phép xóa nhóm người dùng đang có người dùng
- Không cho phép xóa người dùng với vai trò độc giả và  không xóa người dùng "admin"
- Không cho phép phân quyền và quản lý người dùng đối với các nhóm người dùng không được cấp quyền

## 2.5 Các sơ đồ thuật toán được lưu: [Tại đây](https://drive.google.com/drive/u/0/folders/18Nb5ow4eOlCZzXFN1Rl_bVmb7KcuCkvF)
# 3. Mô hình hóa các yêu cầu phần mềm 
## 3.1 Quản lý độc giả 
### 3.1.1 Quản lý độc giả 
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/3e5d1946-904c-40e6-a85c-eaf4d1b1b6ca)
![image](https://github.com/pdt1804/CNPM/assets/92604333/682899cd-1cfc-425e-8285-732756ae6238)
![image](https://github.com/pdt1804/CNPM/assets/92604333/ee96569e-d32b-49f1-ae0b-1ba83105b640)
#### 3.1.1.1 Thêm độc giả
##### 3.1.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/904e4503-f1e5-4da6-91f4-8a656601b7d9)
##### 3.1.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin đôc giả (các trường thuộc tính của table user)
+ D2: Không có
+ D3: idDG
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.1.1.3 Thuật toán
+ B1: Nhập thông tin độc giả (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu độc giả của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem tính đúng đắn của dữ liệu và sự trùng lặp của thông tin vừa nhập với các thanh ghi đã lấy trong databas, nếu trùng hoặc sai chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.1.1.2. Sửa thông tin độc giả
##### 3.1.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/20276538-b252-45b1-828a-df5d8e311677)
##### 3.1.1.2.2 Mô tả luồng dữ liệu:
+ D1: idDG + thông tin chỉnh sửa
+ D2: Không có
+ D3: idDG
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.1.2.3 Thuật toán
+ B1: Chọn độc giả muốn chỉnh sửa và nhập thông tin chỉnh sửa (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu độc giả của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem tính đúng đắn của dữ liệu nếu sai chuyển tới B6
+ B5: Nếu không sai thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.1.1.3. Xoá độc giả
##### 3.1.1.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/107a679b-bef1-47d7-836d-37144c07b87f)
##### 3.1.1.3.2 Mô tả luồng dữ liệu:
+ D1: idDG 
+ D2: Không có
+ D3: idDG 
+ D4: Xoá DG chứa idDG 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.1.3.3 Thuật toán
+ B1: Nhập idDG xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu độc giả của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem tính đúng đắn của dữ liệu nếu sai chuyển tới B6
+ B5: Nếu đúng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.1.1.4. Lấy ra tất cả độc giả (Yêu cầu về hiển thị)
##### 3.1.1.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/dd8889b6-bd8c-4c06-ad15-713c34952a62)
##### 3.1.1.4.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: idDG , tenDG, Sđt, địa chỉ, trạng thái,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.1.1.4.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table DG của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2
#### 3.1.1.5. Tìm kiếm độc giả
##### 3.1.1.5.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/bce044c6-7922-4eb3-857d-d81005f01d83)
##### 3.1.1.5.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin độc giả cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.1.1.5.3 Thuật toán
+ B1: Chọn loại thông tin cần tìm 
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

### 3.1.2 Quản lý loại độc giả 
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/6aadb3a9-151c-42e8-8a17-8167fbf5b8b0)
![image](https://github.com/pdt1804/CNPM/assets/92604333/e4d94f8d-2f4a-47e7-95c5-774b668e7392)
![image](https://github.com/pdt1804/CNPM/assets/92604333/320ea880-7968-4ac7-bd1b-9ec0db5d1476)
#### 3.1.2.1 Thêm loại độc giả
##### 3.1.2.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/7c9ca8e3-3b0b-481b-834f-1c265820cdef)
##### 3.1.2.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin loại đôc giả 
+ D2: Không có
+ D3: idLDG
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.2.1.3 Thuật toán
+ B1: Nhập thông tin loại độc giả  từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idLDG của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.1.2.2. Sửa thông tin loại độc giả
##### 3.1.2.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/755e90d5-b4a8-425b-9c5f-d3cc06fb41e2)
##### 3.1.2.2.2 Mô tả luồng dữ liệu:
+ D1: idLDG + thông tin chỉnh sửa
+ D2: Không có
+ D3: idLDG
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.2.2.3 Thuật toán
+ B1: Chọn loại độc giả muốn chỉnh sửa và nhập thông tin chỉnh sửa (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu loại độc giả của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem tính đúng đắn của dữ liệu nếu sai chuyển tới B6
+ B5: Nếu không sai thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.1.2.3. Xoá loại độc giả
##### 3.1.2.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/4afc4931-553e-43c6-9b16-4d2c9a9dc323)
##### 3.1.2.3.2 Mô tả luồng dữ liệu:
+ D1: idLDG 
+ D2: Không có
+ D3: idLDG 
+ D4: Xoá DG chứa idDG 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.1.2.3.3 Thuật toán
+ B1: Chọn loại độc giả cần xóa
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table LDG của tất cả các thanh ghi trong table độc giả
+ B4: Kiểm tra xem tính đúng đắn của dữ liệu nếu sai chuyển tới B6
+ B5: Nếu đúng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.1.2.4. Lấy ra tất cả loại độc giả(Yêu cầu hiển thị)
##### 3.1.2.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/e9452d5b-4657-4e0c-87d6-51643fdeb1dc)
##### 3.1.2.4.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: Các trường dữ liệu trong bảng loại độc giả
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.1.2.4.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table LDG của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2
#### 3.1.2.5. Tìm kiếm loại độc giả
##### 3.1.2.5.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/3bda8b65-6f0f-4bb1-a3bb-5cc67f45f6f9)
##### 3.1.2.5.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin loại độc giả cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.1.1.5.3 Thuật toán
+ B1: Chọn loại thông tin cần tìm 
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

## 3.2 Quản lý sách
### 3.2.1 Quản lý sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/2ed45743-6477-4d96-ae94-549ef9532df8)
![image](https://github.com/pdt1804/CNPM/assets/92604333/327159ae-48ec-4acf-bf8c-364bb916a4b7)
#### 3.2.1.1 Quản lý sách
##### 3.2.1.1.1 Thêm sách
###### 3.2.1.1.1.1 Thêm sách mới
###### 3.2.1.1.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/b0bca807-2ec3-4518-83ef-99e1a859c255)
###### 3.2.1.1.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin sách (các trường thuộc tính của table sách)
+ D2: Không có
+ D3: maSach + maPhieunhap
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
###### 3.2.1.1.1.1.3 Thuật toán
+ B1: Nhập thông tin sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu vừa nhập, nếu sai chuyển xuống B8
+ B5: Nếu không trùng thì lưu dữ liệu xuống database
+ B6: Kiểm tra người dùng có muốn in phiếu, nếu không chuyển xuống B8
+ B7: Nếu có in phiếu nhập sách
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Thông báo thêm thành công/thất bại và kết thúc
###### 3.2.1.1.1.2 Thêm sách đã có
###### 3.2.1.1.1.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/b0bca807-2ec3-4518-83ef-99e1a859c255)
###### 3.2.1.1.1.2.2 Mô tả luồng dữ liệu
+ D1: Nhập số lượng sách thêm.
+ D2: Không có
+ D3: maSach
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
###### 3.2.1.1.1.2.3 Thuật toán
+ B1: Chọn sách đã có và nhập số lượng sách cần thêm
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu vừa nhập, nếu sai chuyển xuống B8
+ B5: Nếu không trùng thì lưu dữ liệu xuống database
+ B6: Kiểm tra người dùng có muốn in phiếu, nếu không chuyển xuống B8
+ B7: Nếu có in phiếu nhập sách
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Thông báo thêm thành công/thất bại và kết thúc
##### 3.2.1.1.2 Lấy ra tất cả sách đã có (Yêu cầu về hiển thị)
###### 3.2.1.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/735305e7-c13e-4a24-bbc8-cf3a939f08cf)
###### 3.2.1.1.2.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: maSach, tenSach, maLoaiSach,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
###### 3.2.1.1.2.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table Sach của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

##### 3.2.1.1.3 Tìm kiếm sách
###### 3.2.1.1.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/a7479931-7bce-4d8a-8902-e65a1e3a85cd)
###### 3.2.1.1.3.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin sách cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
###### 3.2.1.1.3.3 Thuật toán
+ B1: Chọn loại thông tin cần tìm (Loại sách hay sách, tìm theo trường dữ liệu nào)
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

### 3.2.2 Quản lý Tựa sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/2717d6d6-4efb-4305-b151-50d86fe6f377)
![image](https://github.com/pdt1804/CNPM/assets/92604333/4d345fb9-2f21-41df-a1c6-e75aa99f2606)
![image](https://github.com/pdt1804/CNPM/assets/92604333/4225956f-443b-41fe-8322-ba29969da8e9)
#### 3.2.2.1 Thêm Tựa sách mới
##### 3.2.2.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/6cfdf013-2c15-4034-8473-25156b2e7fe5)
##### 3.2.1.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin Tựa sách
+ D2: Không có
+ D3: maTuaSach
+ D4: D1
+ D5: Không có
+ D6: Thông báo thành công hay không thành công
##### 3.2.1.1.3 Thuật toán
+ B1: Nhập thông tin tựa sách 
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maTuaSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTuaSach có trùng với maTuaSach của các thanh ghi đã lấy trong database hay không và kiểm tra tính đúng đắn của dữ liệu, nếu trùng hoặc sai chuyển tới B6
+ B5: Nếu đúng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.2.2 Chỉnh sửa Tựa sách
##### 3.2.2.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/f9083ba4-fc1c-40b1-a812-4e454ee4ee2b)
##### 3.2.2.2.2 Mô tả luồng dữ liệu:
+ D1: maTuaSach + thông tin chỉnh sửa
+ D2: Không có
+ D3: maTuaSach 
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.2.2.3 Thuật toán
+ B1: Nhập maTuaSach muốn chỉnh sửa và chỉnh sửa thông tin tựa sách 
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table TuaSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTuaSach đã nhập có trùng với maTuaSach của các thanh ghi đã lấy trong database hay không và kiểm tra tính đúng đắn của dữ liệu, nếu không trùng hoặc sai chuyển tới B6
+ B5: Nếu trùng (đúng) thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.2.3 Xóa Tựa sách
##### 3.2.2.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/f1f4a20e-0f29-417a-8588-f011f0189143)
##### 3.2.2.3.2 Mô tả luồng dữ liệu:
+ D1: matuaSach
+ D2: Không có
+ D3: maTuaSach
+ D4: Xoá TuaSach chứa maTuaSach
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.2.3.3 Thuật toán
+ B1: Nhập maTuaSach xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table Sach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTuaSach đã nhập có trùng với maTuaSach của các thanh ghi đã lấy trong database hay không và kiểm tra các ràng buộc liên quan, nếu không trùng hoặc gặp ràng buộc chuyển tới B6
+ B5: Nếu trùng (đúng) thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.2.4 Tìm kiếm tựa sách
##### 3.2.2.4.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/ea77c5b6-922e-49ed-9212-d81213239cc6)
##### 3.2.2.4.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin tựa sách cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.2.2.4.3 Thuật toán
+ B1: Chọn loại thông tin cần tìm
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
#### 3.2.2.5 Lấy ra tất cả Tựa sách (Yêu cầu hiển thị)
##### 3.2.2.5.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/e1f209f0-3b8b-4b59-9501-f1e176d0a1e0)
##### 3.2.2.5.2 Mô tả luồng dữ liệu:
+ D1: Không có
+ D2: Không có
+ D3: maTuaSach, tenTuaSach,.... (Các trường dữ liệu trong table) 
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.2.2.5.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table TuaSach của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

### 3.2.3 Quản lý Cuốn sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/b0589a5a-5d74-4e88-94dc-c2d5d43037b4)
![image](https://github.com/pdt1804/CNPM/assets/92604333/bdcf8636-3ceb-4c34-a5cd-8a2f3b8b777f)
#### 3.2.3.1 Tìm kiếm Cuốn sách
##### 3.2.3.1.1 Sơ đồ luồng dữ liệu 
![image](https://github.com/pdt1804/CNPM/assets/92604333/26c4fed4-38d8-4841-95d9-d82ac8673651)
##### 3.2.3.1.2 Mô tả luồng dữ liệu 
+ D1: Nhập thông tin Cuốn sách cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.2.3.1.3 Thuật toán 
+ B1: Chọn loại thông tin cần tìm
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
#### 3.2.3.2 Thêm cuốn sách: Đã được tích hợp vào trong thêm sách

### 3.2.4 Quản lý Tác giả sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/0aa048a0-8510-4341-8ebf-65dd37f4bd0a)
![image](https://github.com/pdt1804/CNPM/assets/92604333/a042d922-fe85-42b7-8566-0be24ba253fb)
![image](https://github.com/pdt1804/CNPM/assets/92604333/ae0e472c-9187-460c-bd0c-8a077b5c1826)

#### 3.2.4.1 Thêm Tác giả
##### 3.2.4.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/c7d67cba-9ca9-42d7-a1b7-829e66c1b2d4)
##### 3.2.4.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Tác giả
+ D2: Không có
+ D3: maTacgia
+ D4: D1
+ D5: Không có
+ D6: Thông báo thành công hay không thành công
##### 3.2.4.1.3 Thuật toán
+ B1: Nhập thông tin tác giả
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maTacgia của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTacgia có trùng với maTacgia của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.4.2 Chỉnh sửa thông tin tác giả
##### 3.2.4.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/72984405-8dc2-4081-a3da-29454e7af30b)
##### 3.2.4.2.2 Mô tả luồng dữ liệu
+ D1: maTacGia + thông tin chỉnh sửa
+ D2: Không có
+ D3: maTacGia 
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.4.2.3 Thuật toán
+ B1: Nhập maTacGia muốn chỉnh sửa và chỉnh sửa thông tin tựa sách 
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table maTacGia của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTacGia đã nhập có trùng với maTacGia của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.4.3 Xóa tác giả
##### 3.2.4.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/536bc61a-fdb1-4bc4-b2c9-bcac8babd90e)
##### 3.2.4.3.2 Mô tả luồng dữ liệu
+ D1: maTacGia 
+ D2: Không có
+ D3: maTacGia 
+ D4: Xoá TacGiachứa maTacGia 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.4.3.3 Thuật toán
+ B1: Nhập maTacGia xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table TacGia của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTacGia đã nhập có trùng với maTacGia của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.4.4 Tìm kiếm tác giả
##### 3.2.4.4.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/1c3e3a0e-4898-47cb-8f65-142712356cff)
##### 3.2.4.4.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Tác giả cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.2.4.4.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B4: Trả về tất cả dữ liệu ở B3
+ B5: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc
#### 3.2.4.5 Lấy ra tất cả tác giả(Yêu cầu về hiển thị)
##### 3.2.4.5.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/b58c3d6e-e80c-4343-b766-125d026c38e2)
##### 3.2.4.5.2 Mô tả luồng dữ liệu
+ D1: Không có
+ D2: Không có
+ D3: maTacGia, TenTacgia
+ D4: Không có
+ D5: Không có
+ D6: Xuất ra tất cả các thanh ghi ở D3
##### 3.2.4.5.3 Thuật toán
+ B1: Thiết lập kết nối với cơ sở dữ liệu
+ B2: Lấy tất cả các dữ liệu trong table TacGia của tất cả các thanh ghi trong table
+ B3: Đóng kết nối cơ sở dữ liệu
+ B4: Xuất ra màn hình tất cả thanh ghi đã lấy trong B2

### 3.2.5 Quản lý Thể loại sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/b9153ff9-402d-4cde-a62b-c558ad5c7c85)
![image](https://github.com/pdt1804/CNPM/assets/92604333/e8fffed4-41d7-49a9-89ca-1a88dfbeb1d0)
![image](https://github.com/pdt1804/CNPM/assets/92604333/d160c9db-ea46-43ea-ae9b-2d44fd963c0a)
#### 3.2.5.1 Thêm Thể loại
##### 3.2.5.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/9a8e0ead-ef6c-47a2-9c53-22b8b24980f3)
##### 3.2.5.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Thể loại
+ D2: Không có
+ D3: maTheloai
+ D4: D1
+ D5: Không có
+ D6: Thông báo thành công hay không thành công
##### 3.2.4.1.3 Thuật toán
+ B1: Nhập thông tin tác giả
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maTheloai của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTheloai có trùng với maTheloaicủa các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.5.2 Chỉnh sửa Thể loại
##### 3.2.5.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/27bcd387-5b70-4fb6-b690-84b040e6e202)
##### 3.2.5.2.2 Mô tả luồng dữ liệu
+ D1: maTheloai + thông tin chỉnh sửa
+ D2: Không có
+ D3: maTheloai 
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.5.2.3 Thuật toán
+ B1: Nhập maTheloai muốn chỉnh sửa và chỉnh sửa thông tin tựa sách 
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table maTheloai của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTheloai đã nhập có trùng với maTheloai của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.5.3 Xóa Thể loại
##### 3.2.5.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/ea6f54b0-6953-44cf-a366-6a76161f0831)
##### 3.2.5.3.2 Mô tả luồng dữ liệu
+ D1: maTheloai 
+ D2: Không có
+ D3: maTheloai 
+ D4: Xoá Theloai chứa maTheloai 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.5.3.3 Thuật toán
+ B1: Nhập maTheloai xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table Theloai của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maTheloai đã nhập có trùng với maTheloai của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.5.4 Tìm kiếm thể loại
##### 3.2.5.4.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/31cf6a14-8b9c-4885-aabc-f6f503caa724)
##### 3.2.4.4.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Thể loại cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.2.4.4.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B4: Trả về tất cả dữ liệu ở B3
+ B5: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc

### 3.2.6 Quản lý Phiếu nhập
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/4145cd56-e24c-4bd7-97d3-d3fa78d42453)
![image](https://github.com/pdt1804/CNPM/assets/92604333/97d8921c-1d32-4884-9538-ad0ccbdbdf95)
#### 3.2.6.1 Thêm Phiếu nhập sách (Một phần của chức năng thêm sách mới và thêm sách đã có; sau khi thêm sách => thêm phiếu nhập)
##### 3.2.6.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/ba0d3eb5-f761-446a-a903-b7e1261ad17d)
##### 3.2.6.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin sách (các trường thuộc tính của table sách)
+ D2: Không có
+ D3: maSach + maPhieunhap
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.2.6.1.3 Thuật toán
+ B1: Nhập thông tin sách (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu maSach của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem maSach có trùng với maSach của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B8
+ B5: Nếu không trùng thì lưu sách và phiếu nhập xuống database 
+ B6: Kiểm tra người dùng có muốn in phiếu, nếu không chuyển xuống B8
+ B7: Nếu có in phiếu nhập sách
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Thông báo thêm thành công/thất bại và kết thúc
#### 3.2.6.2 Tìm kiếm Phiếu nhập sách
##### 3.2.6.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/6dfe1973-52ea-4824-9858-5c942143dce9)
##### 3.2.6.2.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Phiếu nhập cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.2.6.2.3 Thuật toán 
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
#### 3.2.6.3 Xuất Phiếu nhập sách
##### 3.2.6.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/d3cbfc38-29df-4c20-9dd3-ac5010c420fe)
##### 3.2.6.3.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Phiếu nhập cần xuất
+ D2: Không có
+ D3: Truy xuất dữ liệu từ D1
+ D4: D3
+ D5: D4
+ D6: D5
##### 3.2.6.3.2 Thuật toán
+ B1: Chọn phiếu nhập cần xuất phiếu
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Thêm tất cả thông tin tìm được vào mẫu báo cáo
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
## 3.3 Quản lý người dùng
### 3.3.1 Quản lý người dùng
### Biểu mẫu và Sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/45c14d43-438c-4b55-baa3-6da412f116fe)
![image](https://github.com/pdt1804/CNPM/assets/92604333/2fcafe6b-a4f7-4168-81f2-9353fcc7e231)
![image](https://github.com/pdt1804/CNPM/assets/92604333/674400e5-9a1b-4470-a764-d0a548dbac38)
#### 3.3.1.1 Thêm người dùng
##### 3.3.1.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/27d3b2ce-f9a2-49f3-b51e-6bc2acec3322)
##### 3.3.1.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin người dùng (các trường thuộc tính của table ND)
+ D2: Không có
+ D3: idND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.1.1.3 Thuật toán
+ B1: Nhập thông tin người dùng (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idND có trùng với idND của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.3.1.2 Sửa thông tin người dùng
##### 3.3.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/0a4b45f3-942e-4018-aaa7-86f331cce849)
##### 3.3.1.2.2 Mô tả luồng dữ liệu:
+ D1: idND + thông tin chỉnh sửa
+ D2: Không có
+ D3: idND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.1.2.3 Thuật toán
+ B1: Nhập idND muốn chỉnh sửa và chỉnh sửa thông tin tài khoản (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table ND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idND đã nhập có trùng với idUser của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.3.1.3. Xoá người dùng
##### 3.3.1.3.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/f3d1a776-6070-4414-a9bd-667b66a1eb7e)
##### 3.3.1.3.2 Mô tả luồng dữ liệu:
+ D1: idND 
+ D2: Không có
+ D3: idND 
+ D4: Xoá ND chứa idND 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.1.3.3 Thuật toán
+ B1: Nhập idND xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table ND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idND đã nhập có trùng với idND của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.3.1.4 Tìm kiếm người dùng
##### 3.3.1.4.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/1dd48be3-8a12-4f5f-b1a3-247ff0287a79)
##### 3.3.1.4.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin ND cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.3.1.4.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc
### 3.3.2 Quản lý nhóm người dùng
### Biểu mẫu và Sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/30607660-1557-4e03-bdae-98723c6a5921)
![image](https://github.com/pdt1804/CNPM/assets/92604333/fb6f8ba9-4d5a-40ed-8e42-f0ab602ca9a9)
![image](https://github.com/pdt1804/CNPM/assets/92604333/c5c5bdfe-dd82-462b-8c46-b7113628864c)
#### 3.3.2.1 Thêm nhóm người dùng
##### 3.3.2.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/c77847f7-4f5e-4496-8943-68de01f84362)
##### 3.3.2.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin nhóm người dùng và chọn chức năng cho nhóm (các trường thuộc tính của table ND)
+ D2: Không có
+ D3: idNND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.2.1.3 Thuật toán
+ B1: Nhập thông tin nhóm người dùng và chức năng cho nhóm (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idNND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idNND có trùng với idNND của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

#### 3.3.2.2 Sửa nhóm người dùng
##### 3.3.2.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/89514436-3d44-4014-909a-32d943fcd134)
##### 3.3.2.2.2 Mô tả luồng dữ liệu
+ D1: idNND + thông tin chỉnh sửa
+ D2: Không có
+ D3: idNND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.2.2.3 Thuật toán
+ B1: Nhập idNND muốn chỉnh sửa và chỉnh sửa thông tin cần thiết (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table NND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idNND đã nhập có trùng với idNND của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì cập nhật lại thông tin và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.3.2.3 Xóa nhóm người dùng
##### 3.3.2.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/b5ffbbfe-1757-4512-aa31-e383325c0b98)
##### 3.3.2.3.2 Mô tả luồng dữ liệu
+ D1: idNND 
+ D2: Không có
+ D3: idNND 
+ D4: Xoá NND chứa idNND 
+ D5: Không có
+ D6: thông báo thành công hay không thành công
##### 3.3.2.3.3 Thuật toán
+ B1: Nhập idNND xoá từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table NND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idNND đã nhập có trùng với idNND của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc
#### 3.3.2.4 Tìm kiếm nhóm người dùng
##### 3.3.2.4.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/b46ee1b2-a70d-447c-b19d-8cf53ad4a77c)
##### 3.3.2.4.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin NND cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
##### 3.3.2.4.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc
#### 3.3.2.5 Phân quyền cho nhóm người dùng
##### 3.3.2.5.1 Phân quyền dựa trên nhóm người dùng có sẵn
###### 3.3.2.5.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/f2297a6a-95a2-4b6b-8dc3-6c2317b6e35a)
###### 3.3.2.5.1.2 Mô tả luồng dữ liệu
+ D1: Chọn nhóm người dùng và chức năng
+ D2: Không có
+ D3: idNND + idChucnang
+ D4: D3
+ D5: D4
+ D6: Không có
###### 3.3.2.5.1.3 Thuật toán
+ B1: Chọn nhóm người dùng có sẵn và chọn chức năng
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Phân quyền cho nhóm người dùng và lưu dữ liệu xuống database
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B6: Kết thúc
##### 3.3.2.5.2 Phân quyền dựa cho nhóm người dùng mới 
###### 3.3.2.5.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/931bcc16-a4dc-4cae-a434-a676005111f5)
###### 3.3.2.5.2.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin nhóm người dùng và chọn chức năng cho nhóm (các trường thuộc tính của table ND)
+ D2: Không có
+ D3: idNND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
###### 3.3.2.5.2.3 Thuật toán
+ B1: Nhập thông tin nhóm người dùng và chức năng cho nhóm (nhập đủ các trường thuộc tính) từ người dùng
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idNND của tất cả các thanh ghi trong table
+ B4: Kiểm tra tính đúng đắn của dữ liệu và xem idNND có trùng với idNND của các thanh ghi đã lấy trong database hay không, nếu trùng chuyển tới B6
+ B5: Nếu không trùng thì lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

## 3.4 Quản lý mượn trả sách
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/0cd65855-d001-4187-afcf-d82436bdab4d)
![image](https://github.com/pdt1804/CNPM/assets/92604333/2d8a5da9-8fe6-49d1-8424-20a901000409)
![image](https://github.com/pdt1804/CNPM/assets/92604333/77e2d61b-59ee-49db-b2f5-e3182667dcc7)
### 3.4.1 Cho mượn sách
#### 3.4.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/c0b3f878-0e00-4775-b31b-d73303d4d781)
#### 3.4.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin đơn mượn sách
+ D2: Không có
+ D3: Không có
+ D4: Thêm đơn mượn sách xuống cơ sở dữ liệu
+ D5: Không có
+ D6: Thông báo thêm thành công
#### 3.4.1.3 Thuật toán
+ B1: Thủ thư nhập thông tin đơn mượn sách, cập nhật trạng thái là đang mượn, tiền phạt của đơn là 0 đồng
+ B2: Mở kết nối cơ sơ dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu nếu sai chuyến đến B6
+ B5: Nếu đúng thêm đơn mượn sách vào cơ sở dữ liệu
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
### 3.4.2 Nhận trả sách (Tương ứng với Sửa phiếu mượn; Cập nhật trạng thái)
#### 3.4.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/20de552b-d95e-4316-a900-25467075ffa4)
#### 3.4.2.2 Mô tả luồng dữ liệu:
+ D1: id đơn mượn sách
+ D2: Không có
+ D3: Lấy dữ liệu đơn mượn sách theo id ở D1
+ D4: Cập nhật trạng thái cho đối tượng DonMuonSach ở D3
+ D5: Không có
+ D6: Thông báo trả sách thành công hoặc thất bại (do không tìm thấy id vừa nhập của đơn mượn sách trong cơ sở dữ liệu)
#### 3.4.2.3 Thuật toán
+ B1: Nhập id của đơn mượn sách muốn trả
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Lấy ra đơn mượn sách theo id ở B1, nếu id của đơn mượn sách không tồn tại chuyển tới B9
+ B4: Kiểm tra xem ngày trả hiện tại có trễ so với hạn trả hay không, nếu có cập nhật tiền phạt cho đơn mượn sách
+ B5: Thay đổi trạng thái của đơn mượn sách thành đã trả sách
+ B6: Cập nhật lại thông tin đơn mượn sách xuống cơ sở dữ liệu\
+ B7: Thông báo trả sách thành công
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Thông báo không tìm thấy đơn mượn sách với id ở B1
+ B10: Kết thúc
### 3.4.3 Tìm kiếm Phiếu mượn/trả sách
#### 3.4.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/8a730aa9-3da1-4b19-817e-1167df3ac511)
#### 3.4.3.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Phiếu mượn/trả cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
#### 3.4.3.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến bước 6
+ B4: Nếu đúng lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
### 3.4.4 Xuất Phiếu  mượn trả
#### 3.4.4.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/d3cbfc38-29df-4c20-9dd3-ac5010c420fe)
#### 3.4.4.2 Mô tả luồng dữ liệu
+ D1: Thông tin Phiếu mượn trả cần xuất
+ D2: Không có
+ D3: Truy xuất dữ liệu từ D1
+ D4: D3
+ D5: D4
+ D6: D5
#### 3.4.4.3 Thuật toán
+ B1: Chọn phiếu mượn trả cần xuất phiếu
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Thêm tất cả thông tin tìm được vào mẫu báo cáo
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

## 3.5 Quản lý tham số (Các tham số đã được setup mặc định và chỉ thực hiện chức năng chỉnh sửa)
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/062509ce-da32-4f97-b1a1-6e16f7a75a28)
![image](https://github.com/pdt1804/CNPM/assets/92604333/17932c00-03af-496e-9949-92ddb49e6e30)
### 3.5.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/68746bc3-6472-4dde-97dc-7d213867fb68)
#### 3.5.2 Mô tả luồng dữ liệu
+ D1: Tham sô cần chỉnh sửa.
+ D2: Không có.
+ D3: Danh sách tham số
+ D4: D1
+ D5: D4
+ D6: Không có
#### 3.5.3 Thuật toán
+ B1: Nhập thông tin tham số cần chỉnh sửa.
+ B2: Mở kết nối cơ sở dữ liệu.
+ B3: Kiểm tra tính đúng đắn của dữ liệu vừa nhập nếu sai chuyến đến B6
+ B5: Nếu đúng cập nhật thay đổi vừa nhập.
+ B5: Đóng kết nối cơ sở dữ liệu.
+ B6: Kết thúc.

## 3.6 Thu tiền phạt
### Biểu mẫu và Sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/00687773-1f25-4cac-9f33-1c085ad4c689)
![image](https://github.com/pdt1804/CNPM/assets/92604333/0c3184f2-51bc-4927-9426-945a1dba2b52)
![image](https://github.com/pdt1804/CNPM/assets/92604333/a2f0dbfe-c7bb-48d5-a7f7-1d2db7c71930)
### 3.6.1 Thêm phiếu thu
#### 3.6.1.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/b838d297-421b-4a56-b294-c189f557cb73)
#### 3.6.1.2 Mô tả luồng dữ liệu
+ D1: Mã độc giả, số tiền thu
+ D2: Không có
+ D3: Thông tin độc giả (Họ tên, tổng nợ hiện tại)
+ D4: D1 + Họ tên độc giả + Tổng nợ còn lại
+ D5: D4
+ D6: Không có 
#### 3.6.1.3 Thuật toán
+ B1: Nhận D1 từ người dùng
+ B2: Kết nối cơ sở dữ liệu
+ B3: Đọc D3 từ bộ nhớ phụ
+ B4: Nếu số tiền thu lớn hơn số tiền nợ hiện tại (D3), đến B8
+ B5: Tính tổng nợ còn lại
+ B6: Lưu D4 vào bộ nhớ
+ B7: Xuất D5 ra máy in nếu người dùng đồng ý, nếu không chuyển đến B8
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Kết thúc
### 3.6.2 Tìm kiếm phiếu thu
#### 3.6.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/ca3c5122-0f97-4b51-8cea-6ca1ef98fa80)
#### 3.6.2.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin Phiếu thu cần tìm
+ D2: Không có
+ D3: Các dữ liệu thoả D1
+ D4: Không có
+ D5: Không có
+ D6: D3
#### 3.6.2.3 Thuật toán
+ B1: Nhập thông tin cần tìm
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu vừa nhập, nếu sai chuyển đến B6
+ B4: Nếu đúng lấy tất cả dữ liệu thoả thông tin đã nhập
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
### 3.6.3 Xuất Phiếu thu
#### 3.6.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/d3cbfc38-29df-4c20-9dd3-ac5010c420fe)
#### 3.6.3.2 Mô tả luồng dữ liệu
+ D1: Thông tin Phiếu thu cần xuất
+ D2: Không có
+ D3: Truy xuất dữ liệu từ D1
+ D4: D3
+ D5: D4
+ D6: D5
#### 3.6.3.3 Thuật toán
+ B1: Chọn phiếu thu cần xuất phiếu
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Thêm tất cả thông tin tìm được vào mẫu báo cáo
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc
## 3.7 Thống kê báo cáo
### Báo cáo mượn theo thể loại (Thêm/Xóa) và Báo cáo sách trả trễ (Thêm)
### Biểu mẫu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/57cdcc3b-1864-42b9-9b24-42dea51a7d07)
#### Báo cáo lượt mượn theo thể loại
![image](https://github.com/pdt1804/CNPM/assets/92604333/db646f05-6643-4a9c-a9d2-6d01191bd722)
![image](https://github.com/pdt1804/CNPM/assets/92604333/236eb533-6572-43e5-b953-d7a0649f05f9)
#### Báo cáo sách trả trễ
![image](https://github.com/pdt1804/CNPM/assets/92604333/86c5e5ac-a53d-4adf-9a54-c24b51a1726a)
### 3.7.1 Tạo báo cáo
#### 3.7.1.1 Báo cáo lượt mượn theo thể loại
##### 3.7.1.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/88fd2b33-2110-466e-afe5-349dcef717d2)
##### 3.7.1.1.2 Mô tả luồng dữ liệu:
+ D1: Tháng + Năm
+ D2: Không có
+ D3: Danh sách các phiếu mượn có ngày mượn trong tháng (D1) 
+ D4: D1 + thông tin thống kê theo từng thể loại có lượt mượn trong tháng (tên thể loại, số lượt mượn, tỉ lệ mượn) + tổng số lượt mượn.
+ D5: D4
+ D6: D5
##### 3.7.1.1.3 Thuật toán
+ B1: Nhận D1 từ người dùng
+ B2: Kết nối cơ sở dữ liệu
+ B3: Đọc D3 từ bộ nhớ phụ
+ B4: Đếm số lượt mượn theo từng thể loại từ danh sách các phiếu mượn trong tháng (từ D3).
+ B5: Tính tổng số lượt mượn của tất cả các thể loại (≠ số phiếu mượn).
+ B6: Tính tỉ lệ mượn theo từng thể loại dựa vào số lượt mượn của từng thể loại và tổng số lượt mượn của tất cả các thể loại.
+ B7: Lưu D4 xuống bộ nhớ phụ
+ B8: Xuất D5 ra máy in
+ B9: Trả D6 cho người dùng
+ B10: Đóng kết nối cơ sở dữ liệu
+ B11: Kết thúc
#### 3.7.1.2 Báo cáo sách trả trễ
##### 3.7.1.2.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/88fd2b33-2110-466e-afe5-349dcef717d2)
##### 3.7.1.2.2 Mô tả luồng dữ liệu:
+ D1: Ngày báo cáo
+ D2: Không có
+ D3: Danh sách các phiếu mượn có ngày trả là NULL và ngày phải trả lớn hơn ngày báo cáo (D1) 
+ D4: D1 + thông tin thống kê tổng số lượng sách trả trễ (Tên sách, Ngày mượn, Số ngày trả trễ).
+ D5: D4
+ D6: D5
##### 3.7.1.2.3 Thuật toán
+ B1: Nhận D1 từ người dùng
+ B2: Kết nối cơ sở dữ liệu
+ B3: Đọc D3 từ bộ nhớ phụ
+ B4: Tìm các sách trả trễ (từ D3).
+ B5: Lưu D4 xuống bộ nhớ phụ
+ B6: Xuất D5 ra máy in
+ B7: Trả D6 cho người dùng
+ B8: Đóng kết nối cơ sở dữ liệu
+ B9: Kết thúc

### 3.7.2 Xóa báo cáo (Chỉ áp dụng với báo cáo mượn theo thể loại)
#### 3.7.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/24b1a97d-1ae9-480e-9b43-ba2c88b2760a)
#### 3.7.2.2 Mô tả dữ liệu
+ D1: idBC
+ D2: Không có
+ D3: idBC
+ D4: Xoá báo cáo chứa idBC
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.7.2.3 Thuật toán
+ B1: Chọn loại báo cáo và báo cáo cần xóa
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy tất cả các dữ liệu trong table Báo cáo của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem idBC có trùng với idBC của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì xoá thanh ghi và lưu xuống database
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

### 3.7.3 Xuất Phiếu báo cáo
#### 3.7.3.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/d3cbfc38-29df-4c20-9dd3-ac5010c420fe)
#### 3.7.3.2 Mô tả luồng dữ liệu
+ D1: Thông tin Phiếu báo cáo cần xuất
+ D2: Không có
+ D3: Truy xuất dữ liệu từ D1
+ D4: D3
+ D5: D4
+ D6: D5
#### 3.7.4.3 Thuật toán
+ B1: Chọn phiếu báo cáo cần xuất phiếu
+ B2: Mở kết nối cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Thêm tất cả thông tin tìm được vào mẫu báo cáo
+ B5: Trả về tất cả dữ liệu ở B4
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Kết thúc

## 3.8 Các chức năng chung
### 3.8.1 Đăng nhập vào phần mềm
#### 3.8.1.1 Sơ đồ luồng dữ liệu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/84c37a01-4711-48af-a036-ff68f4f3a6f1)
![image](https://github.com/pdt1804/CNPM/assets/92604333/892a7329-fc5f-4220-a92a-838dbfadece8)
#### 3.8.1.2 Mô tả luồng dữ liệu
+ D1: Nhập thông tin tài khoản
+ D2: Không có
+ D3: idND
+ D4: D1
+ D5: Màn hình tương ứng với tài khoản đăng nhập
+ D6: thông báo thành công hay không thành công
#### 3.8.1.3 Thuật toán
+ B1: Nhập thông tin tài khoản (username, password)
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idND của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem cặp (username, password) có trùng với cặp (username, password) của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B6
+ B5: Nếu trùng thì đăng nhập vào tài khoản người dùng và hiển thị màn hình trang chủ tương ứng vai trò người dùng.
+ B6: Đóng kết nối cơ sở dữ liệu
+ B7: Thông báo thêm thành công/thất bại và kết thúc

### 3.8.2 Đổi mật khẩu
#### 3.8.2.1 Sơ đồ luồng dữ liệu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/6bb3f570-2566-4abd-bff7-a8bf9c13b7a2)
![image](https://github.com/pdt1804/CNPM/assets/92604333/641b87dd-4912-4073-b7f6-b40adc8d0f5d)
![image](https://github.com/pdt1804/CNPM/assets/92604333/beb85c8d-5980-45ea-929f-132bfe7f6c71)
#### 3.8.2.2 Mô tả luồng dữ liệu
+ D1: idND + thông tin chỉnh sửa
+ D2: Không có
+ D3: idND
+ D4: D1
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.8.2.3 Thuật toán
+ B1: Nhập thông tin tài khoản (username, password)
+ B2: Thiết lập kết nối với cơ sở dữ liệu
+ B3: Lấy dữ liệu idND của tất cả các thanh ghi trong table
+ B4: Kiểm tra xem cặp (username, password) có trùng với cặp (username, password) của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B11
+ B5: Nếu trùng thì đăng nhập vào tài khoản người dùng và hiển thị màn hình trang chủ tương ứng vai trò người dùng.
+ B6: Chọn tính năng đổi mật khẩu
+ B7: Nhập mật khẩu cũ muốn thay đổi và mật khẩu mới từ người dùng
+ B8: Lấy tất cả các dữ liệu trong table ND của tất cả các thanh ghi trong table
+ B9: Kiểm tra tính đúng đắn của dữ liệu và xem mật khẩu cũ đã nhập có trùng với mật khẩu cũ của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B11
+ B10: Nếu trùng thì (đúng) cập nhật lại thông tin và lưu xuống database
+ B11: Đóng kết nối cơ sở dữ liệu
+ B12: Thông báo thêm thành công/thất bại và kết thúc

### 3.8.3 Quên mật khẩu
#### 3.8.3.1 Sơ đồ luồng dữ liệu và sơ đồ thuật toán
![image](https://github.com/pdt1804/CNPM/assets/92604333/1afcf69f-2167-4e64-90d6-4ac1ceec8558)
![image](https://github.com/pdt1804/CNPM/assets/92604333/66b98592-ae4c-40c0-b8cf-f816815dfec1)
![image](https://github.com/pdt1804/CNPM/assets/92604333/aa663535-8f89-4974-8861-1515d5472281)
#### 3.8.3.2 Mô tả luồng dữ liệu
+ D1: UserName + Gmail
+ D2: Không có
+ D3: idND + D1
+ D4: D3
+ D5: Không có
+ D6: thông báo thành công hay không thành công
#### 3.8.3.3 Thuật toán
+ B1: Chọn tính năng quên mật khẩu
+ B2: Nhập username và gmail
+ B3: Thiết lập kết nối với cơ sở dữ liệu
+ B4: Lấy tất cả các dữ liệu trong table ND của tất cả các thanh ghi trong table
+ B5: Kiểm tra xem cặp (username và gmail) đã nhập có trùng với cặp (username và gmail) của các thanh ghi đã lấy trong database hay không, nếu không trùng chuyển tới B10
+ B6: Nếu trùng thì gửi mã xác nhận đến gmail
+ B7: Nhập mật khẩu mới cho tài khoản
+ B8: Kiểm tra tính đúng đắn của dữ liệu vừa nhập nếu sai chuyển đến B10
+ B9: Nếu đúng cập nhật lại thông tin vào cơ sở dữ liệu
+ B10: Đóng kết nối cơ sở dữ liệu
+ B11: Thông báo thêm thành công/thất bại và kết thúc

## 3.9 Các nghiệp vụ dành riêng cho độc giả
### 3.9.1 Tra cứu sách
#### 3.9.1.1 Sơ đồ luồng dữ liệu:
![image](https://github.com/pdt1804/CNPM/assets/92604333/72d3d32c-fe46-4293-bf83-18d4b5593a5f)
#### 3.9.1.2 Mô tả luồng dữ liệu:
+ D1: Nhập thông tin sách cần tìm
+ D2: Không có
+ D3: D1
+ D4: Các thông tin thỏa D3
+ D5: D4
+ D6: D5
#### 3.9.1.2 Thuật toán
+ B1: Chọn loại thông tin cần tìm (Loại sách hay sách, tìm theo trường dữ liệu nào)
+ B2: Nhập thông tin cần tìm
+ B3: Mở kết nối cơ sở dữ liệu
+ B4: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B7
+ B5: Lấy tất cả dữ liệu thoả thông tin đã nhập
+ B6: Trả về tất cả dữ liệu ở B5
+ B7: Đóng kết nối cơ sở dữ liệu
+ B8: Kết thúc
### 3.9.2 Quản lý phiếu mượn cá nhân (Xem các phiếu mượn - yêu cầu hiển thị)
#### 3.9.2.1 Sơ đồ luồng dữ liệu
![image](https://github.com/pdt1804/CNPM/assets/92604333/53c1e8b6-1110-4a37-ab10-a497108260c6)
#### 3.9.2.2 Mô tả luồng dữ liệu
+ D1: idDG
+ D2: Không có
+ D3: danh sách phiếu mượn
+ D4: D3 + D1
+ D5: D4
+ D6: D5
#### 3.9.2.3 Thuật toán
+ B1: Nhập thông tin tài khoản
+ B2: Mở kết nối với cơ sở dữ liệu
+ B3: Kiểm tra tính đúng đắn của dữ liệu, nếu sai chuyển đến B6
+ B4: Đăng nhập vào hệ thống với vai trò độc giả
+ B5: Lấy ra tất cả các phiếu mượn của độc giả vừa đăng nhập
+ B6: Đóng kết nối với cơ sở dữ liệu
+ B7: Kết thúc

## 3.10 Một số quy định
Tài liệu cho chức năng thay đổi quy định của phần mềm 
|STT|Nội dung quy định|
|-|-|
|QĐ1|Tuổi độc giả từ 18 đến 55. Thẻ có giá trị 6 tháng|
|QĐ2|Chỉ nhận các sách xuất bản trong vòng 8 năm|
|QĐ3|Số sách mượn tối đa là 5, Số ngày mượn tối đa là 7|
|QĐ4|Đơn giá phạt 1000 vnd/ngày|
|QĐ5|Kiểm tra số tiền thu (Số tiền thu có nhiều hơn số tiền nợ?)|
|QĐ6|Thay đổi danh sách nhóm người dùng|
|QĐ7|Người dùng thuộc nhóm người dùng Quản lý có thể thêm, xóa chức năng cho phép của các nhóm người dùng|
