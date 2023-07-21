# I. Thiết kế hệ thống
## 1. Kiến trúc hệ thống
- Sử dụng kiến trúc kiến trúc ba lớp (Three-layer): Ứng dụng được chia ra làm 3 thành phần chính:

![image](https://github.com/ErikPham18/CNPM/assets/92604333/ee4c1d4e-92ea-4763-8fc2-831347669dcf)
- Presentation Layer: Lớp này làm nhiệm vụ giao tiếp với người dùng cuối để thu thập dữ liệu và hiển thị kết quả/dữ liệu thông qua các thành phần trong giao diện người sử dụng.
- Business Logic Layer: Đây là layer xử lý chính các dữ liệu trước khi được đưa lên hiển thị trên màn hình hoặc xử lý các dữ liệu trước khi chuyển xuống Data Access Layer để lưu dữ liệu xuống cơ sở dữ liệu. Đây cũng là nơi đê kiểm tra ràng buộc, các yêu cầu nghiệp vụ, tính toán, xử lý các yêu cầu và lựa chọn kết quả trả về cho Presentation Layers.
- Data Access Layer: Lớp này thực hiện các nghiệp vụ liên quan đến lưu trữ và truy xuất dữ liệu của ứng dụng như đọc, lưu, cập nhật cơ sở dữ liệu.
## 2. Các thành phần trong hệ thống
|STT|Thành phần|Diễn giải|
|-|-|-|
|1|GUI|Lớp này thực hiện các công việc như nhận yêu cầu của người dùng, nhập liệu, hiển thị dữ liệu, kiểm tra tính đúng đắn của dữ liệu trước khi gọi lớp bên dưới là lớp Business Logic,…|
|2|BLL|Lớp này có nhiệm vụ kiểm tra các ràng buộc, tính đúng đắn và toàn vẹn của dữ liệu, dùng nguồn dữ liệu truy vấn từ lớp Data Access để thực hiện tính toán và xử lý các yêu cầu nghiệp vụ rồi trả kết quả về cho lớp GUI.|
|3|DAL|Lớp này thực hiện các công việc như truy vấn (tìm kiếm, thêm, xóa, sửa, …) và lưu trữ.|
|4|DTO|(Data Tranfer Object) Chứa những dữ liệu được xây dựng dưới dạng lớp đối tượng.Lớp này làm nhiệm vụ đóng gói data (từ dạng data set, data table thành một class) |

# II. Thiết kế cơ sở dữ liệu
## 1. Thuật toán lập sơ đồ logic
**Dựa trên các yêu cầu phần mềm đặt ra tiến hành thiết kế dữ liệu**
### 1.1 Xét yêu cầu quản lý độc giả
#### 1.1.1 Thiết kế dữ liệu dựa trên tính đúng đắn 
- Biểu mẫu và sơ đồ luồng dữ liệu có liên quan: Trong đặc tả yêu cầu quản lý độc giả
- Các thuộc tính mới: TenDocGia, MaLoaiDocGia, NgaySinh, DiaChi, NgayLapThe.
- Dữ liệu: Tb DOCGIA
- Thuộc tính trừu tượng: MaDocGia
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/c360707d-769c-40a5-b127-1e0f06e73a2c)
#### 1.1.2 Thiết kế dữ liệu với tính tiến hóa
- Sơ đồ luồng dữ liệu: Sơ đồ thay đổi quy định
- Các thuộc tính mới: TenLoaiDocGia, TuoiToiDa, TuoiToiThieu, ThoiHanThe, NgayHetHan
- Thiết kế dữ liệu: Tb LOAIDOCGIA, Tb THAMSO
- Các thuộc tính trừu tượng: MaLoaiDocGia
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/6bfd4db2-d4b9-42a4-8d6c-14819cee9f7e)

### 1.2 Xét yêu cầu nghiệp vụ quản lý sách
#### 1.2.1 Thiết kế dữ liệu dữ trên tính đúng đắn
- Biểu mẫu và sơ đồ luồng dữ liệu có liên quan: Phần mô hình hóa nghiệp vụ quản lý sách
- Các thuộc tính mới: NhaXB, DonGia, NgayNhap, SoLuong, SoLuongConLai, TenTuaSach, NamXB, TacGia, TheLoai, SoLuongNhap, ThanhTien, TongTien
- Thiết kế dữ liệu: Table PHIEUNHAPSACH, CT_PHIEUNHAP, TUASACH, SACH
- Các thuộc tính trừu tượng: SoPhieuNhap, MaSach, MaTuaSach.
- Sơ đồ logic: 

![image](https://github.com/pdt1804/CNPM/assets/92604333/994f22e3-390b-416a-bd14-a5273b3f3d33)

#### 1.2.2 Thiết kế dữ liệu dựa trên tính tiến hóa
- Các thuộc tính mới: TenTheLoai, TenTacGia, ThoiHanNhanSach
- Thiết kế dữ liệu: Table TACGIA, Table THELOAI, Table CT_TACGIA, Table THAMSO
- Các thuộc tính trừu tượng: MaTacGia, MaTheLoai
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/044fe8d4-b4d7-4ec7-a65f-ec9808538052)

### 1.3 Xét yêu cầu nghiệp vụ Quản lý mượn/trả sách
#### 1.3.1 Yêu cầu mượn sách
##### 1.3.1.1 Thiết kế dữ liệu dựa trên tính đúng đắn
- Sơ đồ luồng dữ liệu: Sơ đồ luồng dữ liệu công việc Cho mượn sách
- Các thuộc tính mới: NgayMuon, HanTra, TongNo, SoTienPhat, NgayTra, TinhTrang
- Thiết kế dữ liệu: Table PHIEUMUONTRA, Table DOCGIA, Table CUONSACH
- Các thuộc tính trừu tượng: SoPhieuMuonTra, MaCuonSach
- Sơ đồ logic: 

![image](https://github.com/pdt1804/CNPM/assets/92604333/1d78c38c-bd90-4b34-8299-7b5d0196c3ca)
##### 1.3.1.2 Thiết kế dữ liệu dựa trên tính tiến hóa
- Các thuộc tính mới:  SoSachMuonToiDa, SoNgayMuonToiDa
- Thiết kế dữ liệu: Table THAMSO
- Các thuộc tính trừu tượng: 
- Sơ đồ dữ liệu:

![image](https://github.com/pdt1804/CNPM/assets/92604333/de783d63-8004-47d0-a456-8b5f4bed34e8)
#### 1.3.2 Yêu cầu trả sách
##### 1.3.2.1 Thiết kế dựa trên tính tiến hóa
- Các thuộc tính mới: DonGiaPhat
- Thiết kế dữ liệu: Table THAMSO
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/cff44bab-b1c0-4f59-8c49-566fe86fd2ff)

### 1.4 Xét yêu cầu nghiệp vụ Quản lý phiếu thu
#### 1.4.1 Thiết kế dữ liệu dựa trên tính đúng đán
- Các thuộc tính mới: SoTienThu, NgayLap
- Thiết kế dữ liệu: Table PHIEUTHU
- Các thuộc tính trừu tượng: SoPhieuThu
- Sơ đồ logic: 

![image](https://github.com/pdt1804/CNPM/assets/92604333/7d480a85-daed-4baf-9913-f3c64cd04b31)
#### 1.4.2 Thiết kế dữ liệu dựa trên tính tiến hóa
- Các thuộc tính mới: KiemTraSoTienThu
- Thiết kế dữ liệu: Table THAMSO
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/2d3d3672-3fe9-4d90-ba41-b614ad671ab7)

### 1.5 Xét yêu cầu Quản lý báo cáo
#### 1.5.1 Thiết kế dữ liệu dựa trên tính đúng đắn
- Các thuộc tính mới: SoLuotMuon, TiLe, Ngay, NgayMuon, SoNgayTraTre, Thang, Nam, TongSoLuotMuon.
- Thiết kế dữ liệu: Table BCLUOTMUONTHEOTHELOAI, CT_BCLUOTMUONTHEOTHELOAI, BCSACHTRATRE 
- Sơ đồ logic:

![image](https://github.com/pdt1804/CNPM/assets/92604333/2d7693c8-fc3f-45fe-aa54-68699e57b8c7)

### 1.6 Xét yêu cầu Quản lý người dùng - phân quyền
#### 1.6.1 Thiết kế dữ liệu dựa trên tính bảo mật
- Các thuộc tính mới: TenNguoiDung, NgaySinh, ChucVu, TenDangNhap, MatKhau, MaNhomNguoiDung, TenNhomNguoiDung, TenChucNang, TenManHinh
- Thiết kế dữ liệu: Table PHANQUYEN, Table CHUCNANG, Table NGUOIDUNG, Table NHOMNGUOIDUNG
- Các thuộc tính trừu tượng: MaNhomNguoiDung, MaNguoiDung, MaChucNang
- Sơ đồ logic: 

![image](https://github.com/pdt1804/CNPM/assets/92604333/2d82b243-ab79-4d7e-b3ec-088a2a91b611)
#### 1.6.2 Thiết kế dữ liệu dựa trên tính tiến hóa
- Các thuộc tính mới: MaNguoiDung
- Thiết kế dữ liệu: Table DocGia
- Các thuộc tính trừu tượng: 
- Sơ đồ logic: 

![image](https://github.com/pdt1804/CNPM/assets/92604333/3b2136a0-3092-4845-9652-13e672c42134)

## 2. Sơ đồ hoàn chỉnh

![image](https://github.com/pdt1804/CNPM/assets/92604333/5127c227-1f66-4c53-9454-45821e40c664)

**Lưu ý:** Trong dự án một số bảng có thêm thuộc tính "DaAn" nhằm ẩn dữ liệu cần thiết thay cho thuộc tính xóa. Nhưng do tính khả thi kém đã lược bỏ trong phần thiết kế. (Giữ lại trong Project do chưa xóa kịp @_@)

## 3. Danh sách các bảng dữ liệu có trong sơ đồ
|STT|Tên lớp/Quan hệ|Ý nghĩa|
|---|---------------|-------|
|1|ChucNang|Chức thông tin Chức năng|
|2|NhomNguoiDung|Chức thông tin Nhóm người dùng|
|3|NguoiDung|Chức thông tin Người dùng|
|4|PhieuMuonTra|Một bộ thuộc PHIEUMUONTRA chứa thông tin một phiếu mượn trả của một cuốn sách|
|5|TacGia|Chức thông tin Tác giả|
|6|DocGia|Chức thông tin Đọc giả|
|7|LoaiDocGia|Chức thông tin Loại đọc giả|
|8|TuaSach|Chức thông tin Tựa sách|
|9|CuonSach|Chức thông tin Cuốn sách|
|10|Sach|Chức thông tin Sách|
|11|TheLoaiSach|Chức thông tin Thể loại sách|
|12|BaoCaoMuonTheoTheLoai|Chứa thông tin các báo cáo lượt mượn theo thể loại trong tháng|
|13|CTBaoCaoTheoTheLoai|Chứa thông tin chi tiết các báo cáo lượt mượn theo thể loại trong tháng|
|14|BaoCaoSachTraTre|Chứa thông tin chi tiết các sách trả trễ theo ngày|
|15|PhieuNhapSach|Chứa thông tin các đợt nhập sách|
|16|CTPhieuNhapSach|Chứa thông tin chi tiết của phiếu nhập sách|
|17|PhieuThu|Chứa thông tin các phiếu thu|
|18|ThamSo|Chức thông tin Tham số|
|19|CT_TacGia|Một bộ thuộc CT_TACGIA chứa thông tin một tác giả của một tựa sách|
|20|PhanQuyen|Mỗi bộ thuộc bảng QUYEN chứa thông tin về một nhóm người dùng được sử dụng một chức năng nào đó|

## 4. Mô tả từng bảng dữ liệu
### 4.1 Bảng tbChucNang
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-----------|
|1|**MaChucNang**|Mã chức năng| Khóa chính |
|2|TenChucNang|Tên chức năng||
|3|TenManHinh|Tên màn hình được load||
### 4.2 Bảng tbNhomNguoiDung
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**MaNhomNguoiDung**|Mã nhóm người dùng|Khóa chính|
|2|TenNhomNguoiDung|Tên nhóm người dùng||
### 4.3 Bảng tbNguoiDung
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**MaNguoiDung**|Mã người dùng|Khóa chính|Int|
|2|TenNguoiDung|Tên người dùng||Varchar|
|3|ChucVu|Chức vụ||Varchar|
|4|ngaysinh|Ngày sinh||Datetime|
|6|TenDangNhap|Tên đăng nhập||Varchar|
|7|MatKhau|Mật khẩu||Varchar|
|8|MaNhom|Mã nhóm người dùng|Khóa ngoại|Int|
|9|Email|Email||Varchar|
### 4.4 Bảng tbLoaidocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**maloaidocgia**|Mã loại đọc giả|Khóa chính|int|
|2|tenloaidocgia|Tên loại đọc giả||varchar|
### 4.5 Bảng tbDocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**madocgia**|Mã đọc giả|Khóa chính|int|
|2|hoten|Họ tên đọc giả||varchar|
|3|maloaidocgia|Mã loại đọc giả|Khóa ngoại|int|
|4|manguoidung|Mã người dùng|Khóa ngoại|int|
|5|ngaysinh|Ngày sinh||datetime|
|6|diachi|Địa chỉ||varchar|
|7|ngaylapthe|Ngày lập thẻ thư viện||datetime|
|8|ngayhethan|Ngày hết hạn thẻ thư viện||datetime|
|9|tongno|Tổng tiền nợ thông qua các lần phạt||int|
### 4.6 Bảng tbTacgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**matacgia**|Mã tác giả|Khóa chính|int|
|2|tentacgia|Tên tác giả||varchar|
### 4.7 Bảng tbLoaisach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**mattheloa**i|Mã thể loại|Khóa chính|int|
|2|tentacgia|Tên thể loại||varchar|
### 4.8 Bảng tbSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**masach**|Mã sách|Khóa chính|int|
|2|soluong|Số lượng||int|
|3|mattuasach|Mã tựa sách|Khóa ngoại|int|
|4|soluongconlai|Số lượng còn lại||int|
|5|namxb|Năm xuất bản||int|
|6|nhaxb|Nhà xuất bản||varchar|
|7|trigia|Giá sách||int|
|8|daan|Tình trạng sách (ẩn hay chưa)|||
### 4.9 Bảng tbPhieumuon
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**maphieumuon**|Mã phiếu mượn sách|Khóa chính|int|
|2|madocgia|Mã đọc giả mượn sách|Khóa ngoại|int|
|3|ngaymuon|Ngày mượn sách||datetime|
|4|hantra|Ngày đến hạn trả sách|Không nhỏ hơn ngày mượn|datetime|
|5|ngaytra|Ngày trả sách|Không nhỏ hơn ngày mượn|datetime|
|6|tienphat|Tiền phạt|Không âm|int|
|7|macuonsach|Mã cuốn sách|Khóa ngoại|int|
### 4.10 Bảng tbTuaSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**MaTuaSach**|Mã tựa sách|Khóa chính|int|
|2|tentuasach|Tên tựa sách||varchar|
|3|matheloai|Mã thể loại|Khóa ngoại|int|
|4|DaAn|Tình trạng sách (ẩn hay chưa)|||
### 4.11 Bảng tbPhieuthu
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**maphieuthu**|Mã phiếu thu|Khóa chính|int|
|2|madocgia|Mã đọc giả mượn sách||int|
|3|sotienthu|Số tiền đã thu||int|
|4|ngaythu|Ngày thu tiền||datetime|
### 4.12 Bảng tbBaocaosachtratre
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**ngaybc**|Ngày lập báo cáo|Khóa chính|datetime|
|2|MaCuonSach|Mã cuốn sách|Khóa ngoại|int|
|3|NgayMuon|Ngày mượn sách||datetime|
|4|SoNgayTre|Số ngày trễ hạn||int|
### 4.13 Bảng tbCuonSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**macuonsach**|Mã cuốn sách|Khóa chính|int|
|2|masach|Mã sách|Khóa chính/Khóa ngoại bảng sach|int|
|3|tinhtrang|Tình trạng sách  sách||bool|
|4|DaAn|Tình trạng sách (ẩn hay chưa)|||
### 4.14 Bảng tbBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**mabaocaotheloai**|Mã phiếu báo cáo sách theo the loai|Khóa chính|int|
|2|thang|Báo cáo theo tháng||int|
|3|nam|Báo cáo theo năm||int|
|4|tongluotmuon|Tổng số lượt mượn của sách theo ngày/tháng||int|
### 4.15 Bảng tbCtBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**mabaocaotheloai**|Mã phiếu báo cáo sách theo thể loai|Khóa chính|int|
|2|**matheloai**|Mã thể loại sách|Khóa chính/Khóa ngoại bảng theloaisach|int|
|3|soluotmuon|Số lượt mượn sách||int|
|4|tile|Tỉ lệ sách mượn theo thể loại này||Numeric (4, 2)|
### 4.16 Bảng tbPhieuNhap
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**maphieunhap**|Mã phiếu nhập|Khóa chính|int|
|2|TongTien|Tổng tiền nhập||int|
|3|NgayNhap|Ngày nhập sách||datetime|
### 4.17 Bảng tbCtPhieuNhap
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**maphieunhap**|Mã phiếu nhập|Khóa chính|int|
|2|**masach**|Mã sách|Khóa chính/Khóa ngoại bảng sach|int|
|3|soluong|Số lượng nhập||int|
|4|dongia|Đơn giá nhập||int|
|5|thanhtien|Tổng cộng|thanhtien = dongia * soluong|int|
### 4.18 tbThamso
|STT|Tên thuộc tính| Diễn giải|Giá trị mặc định
|---|---------------|-------|-|
|1|tuoitoida|Độ tuổi tối đa được lập thẻ mượn sách|55|
|2|tuoitoithieu|Độ tuổi tối thiểu được lập thẻ mượn sách|18|
|3|thoihanthe|Thời gian thẻ mượn sách còn hiệu lực(tính bằng tháng)|6|
|4|khoangcachxb|Nhận các sách xuất bản trong vòng khoangcachxb năm|8|
|5|sosachmuontoida|Số sách cho phép mượn tối đa|5|
|6|songaymuontoida|Số ngày cho phép mượn tối đa|7|
|7|tienphat|Tiền phạt mà đọc giả phải đóng nếu không trả sách đúng hạn(vnd/ngay)|1000|
|8|QDKTTienthu| Có áp dụng quy định kiểm tra tiền thu không quá số nợ hay không(0: không, 1: có)|1|
### 4.19 tbCT_TacGia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**matacgia**|Mã tác giả|Khóa chính|int|
|2|**matuasach**|Mã tựa sách|Khóa chính|int|
### 4.20 tbPhanQuyen
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|Kiểu dữ liệu|
|---|---------------|-------|-|-|
|1|**manhomnguoidung**|Mã nhóm người dùng|Khóa chính|int|
|2|machucnang|Mã chức năng||int|
|3|tenmanhinh|Tên màn hình||varchar|

![image](https://github.com/pdt1804/CNPM/assets/92604333/b7535689-9d17-4617-b39d-1f5d339fc683)

## File .SQL được lưu: [Tại đây](https://drive.google.com/drive/u/0/folders/1bAieXH0-j2Yae1rSxwUT1Ej3WJBFb5sz)

## 5. Phân tích một số vấn đề của cơ sở dữ liệu có thể gây khó hiểu
### 5.1 Các bảng "Tựa sách", "Cuốn sách", "Sách"
- Bảng "Tựa sách" sẽ đại diện cho nhan đề của sách
  + Ví dụ: Muôn kiếp nhân sinh
- Bảng "Sách" là các Tựa sách đã được thêm + thời gian xuất bản + tập mấy (nếu có). Bảng "Sách" sẽ giải quyết vấn đề với một Tựa sách có nhiều tập, thời gian tái bản khác nhau.
  + Ví dụ: Với tựa sách "Muôn kiếp nhân sinh" thời gian xuất bản có thể là 2022 hoặc 2023; tập 1 hoặc tập 2.
- Bảng "Cuốn sách". Vấn đề đặt ra khi tạo bảng "Sách" là số lượng. Khi nhập "Sách" với số lượng 20 quyển. Cùng một tên tựa sách, tên sách sẽ có 20 bản ghi được lưu trong "Cuốn sách". Điều này sẽ giải quyết vấn đề khi cho Mượn cập nhật tình trạng cho mượn 1 quyển mà cả 20 quyển đều bị cập nhật tình trạng "đang mượn".


