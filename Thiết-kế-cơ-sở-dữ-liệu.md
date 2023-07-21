### Kết luận:
Từ việc phân tích nghiệp vụ, yêu cầu cũng như xét đến nền tảng sử dụng của phần mềm. Kiến trúc hệ thống phụ hợp cho phần mềm là **Kiến trúc ba lớp**.

## III. Kiến trúc ba lớp
### 1. Sơ lược về kiến trúc ba lớp (Three-layer)

![image](https://github.com/ErikPham18/CNPM/assets/92604333/ee4c1d4e-92ea-4763-8fc2-831347669dcf)
- Presentation Layer: Lớp này làm nhiệm vụ giao tiếp với người dùng cuối để thu thập dữ liệu và hiển thị kết quả/dữ liệu thông qua các thành phần trong giao diện người sử dụng.
- Business Logic Layer: Đây là layer xử lý chính các dữ liệu trước khi được đưa lên hiển thị trên màn hình hoặc xử lý các dữ liệu trước khi chuyển xuống Data Access Layer để lưu dữ liệu xuống cơ sở dữ liệu. Đây cũng là nơi đê kiểm tra ràng buộc, các yêu cầu nghiệp vụ, tính toán, xử lý các yêu cầu và lựa chọn kết quả trả về cho Presentation Layers.
- Data Access Layer: Lớp này thực hiện các nghiệp vụ liên quan đến lưu trữ và truy xuất dữ liệu của ứng dụng như đọc, lưu, cập nhật cơ sở dữ liệu.
### 2. Các thành phần trong hệ thống
|STT|Thành phần|Diễn giải|
|-|-|-|
|1|GUI|Lớp này thực hiện các công việc như nhận yêu cầu của người dùng, nhập liệu, hiển thị dữ liệu, kiểm tra tính đúng đắn của dữ liệu trước khi gọi lớp bên dưới là lớp Business Logic,…|
|2|BLL|Lớp này có nhiệm vụ kiểm tra các ràng buộc, tính đúng đắn và toàn vẹn của dữ liệu, dùng nguồn dữ liệu truy vấn từ lớp Data Access để thực hiện tính toán và xử lý các yêu cầu nghiệp vụ rồi trả kết quả về cho lớp GUI.|
|3|DAL|Lớp này thực hiện các công việc như truy vấn (tìm kiếm, thêm, xóa, sửa, …) và lưu trữ.|
|4|DTO|(Data Tranfer Object) Chứa những dữ liệu được xây dựng dưới dạng lớp đối tượng.Lớp này làm nhiệm vụ đóng gói data (từ dạng data set, data table thành một class) |


# 1. Sơ đồ lớp mức phân tích
## 1.1 Hình ảnh sơ đồ lớp mức phân tích
![image](https://github.com/pdt1804/CNPM/assets/92604333/411d190f-32fb-43aa-92be-3ca84346e854)
## 1.2 Các đối tượng và quan hệ
|STT|Tên lớp/Quan hệ|Ý nghĩa|
|---|---------------|-------|
|1|ChucNang|Chức năng|
|2|NhomNguoiDung|Nhóm người dung|
|3|NguoiDung|Người dùng|
|4|PhieuMuonTra|Phiếu mượn trả sách|
|5|TacGia|Tác giả|
|6|DocGia|Đọc giả|
|7|LoaiDocGia|Loại đọc giả|
|8|TuaSach|Tựa sách|
|9|CuonSach|Cuốn sách|
|10|Sach|Sách|
|11|TheLoaiSach|Thể loại sách|
|12|BaoCaoMuonTheoTheLoai|Báo cáo sách mượn theo thể loại|
|13|CTBaoCaoTheoTheLoai|Chi tiết báo cáo sách mượn theo thể loại|
|14|BaoCaoSachTraTre|Báo cáo sách trả trễ trong|
|15|PhieuNhapSach|Phiếu nhập sách|
|16|CTPhieuNhapSach|Chi tiết phiếu nhập sách|
|17|PhieuThuTienPhat|Phiếu thu tiền phạt
|18|ThamSo|Tham số|
# 2. Thiết kế cơ sở dữ liệu
## 2.1 Bảng tbChucNang
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-----------|
|1|**MaChucNang**|Mã chức năng| Khóa chính |
|2|TenChucNang|Tên chức năng||
|3|TenManHinh|Tên màn hình được load||
## 2.2 Bảng tbNhomNguoiDung
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**MaNhomNguoiDung**|Mã nhóm người dùng|Khóa chính|
|2|TenNhomNguoiDung|Tên nhóm người dùng||
## 2.3 Bảng tbNguoiDung
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**MaNguoiDung**|Mã người dùng|Khóa chính|
|2|TenNguoiDung|Tên người dùng||
|3|ChucVu|Chức vụ||
|4|ngaysinh|Ngày sinh||
|6|TenDangNhap|Tên đăng nhập||
|7|MatKhau|Mật khẩu||
|8|MaNhom|Mã nhóm người dùng|Khóa ngoại|
|9|Email|Email||
## 2.4 Bảng tbLoaidocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**maloaidocgia**|Mã loại đọc giả|Khóa chính|
|2|tenloaidocgia|Tên loại đọc giả||
## 2.5 Bảng tbDocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**madocgia**|Mã đọc giả|Khóa chính|
|2|hoten|Họ tên đọc giả||
|3|maloaidocgia|Mã loại đọc giả|Khóa ngoại|
|4|manguoidung|Mã người dùng|Khóa ngoại|
|5|ngaysinh|Ngày sinh||
|6|diachi|Địa chỉ||
|7|ngaylapthe|Ngày lập thẻ thư viện||
|8|ngayhethan|Ngày hết hạn thẻ thư viện||
|9|tongno|Tổng tiền nợ thông qua các lần phạt||
## 2.6 Bảng tbTacgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**matacgia**|Mã tác giả|Khóa chính|
|2|tentacgia|Tên tác giả||
## 2.7 Bảng tbLoaisach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**mattheloa**i|Mã thể loại|Khóa chính|
|2|tentacgia|Tên thể loại||
## 2.8 Bảng tbSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**masach**|Mã sách|Khóa chính|
|2|soluong|Số lượng||
|3|mattuasach|Mã tựa sách|Khóa ngoại|
|4|soluongconlai|Số lượng còn lại||
|5|namxb|Năm xuất bản||
|6|ngayxb|Ngày xuất bản||
|7|trigia|Giá sách||
|8|daan|Tình trạng sách (ẩn hay chưa)||
## 2.9 Bảng tbPhieumuon
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**maphieumuon**|Mã phiếu mượn sách|Khóa chính|
|2|madocgia|Mã đọc giả mượn sách|Khóa ngoại|
|3|ngaymuon|Ngày mượn sách||
|4|hantra|Ngày đến hạn trả sách|Không nhỏ hơn ngày mượn|
|5|ngaytra|Ngày trả sách|Không nhỏ hơn ngày mượn|
|6|tienphat|Tiền phạt|Không âm|
|7|macuonsach|Mã cuốn sách|Khóa ngoại|
## 2.10 Bảng tbTuaSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**MaTuaSach**|Mã tựa sách|Khóa chính|
|2|tentuasach|Tên tựa sách||
|3|matheloai|Mã thể loại|Khóa ngoại|
|4|DaAn|Tình trạng sách (ẩn hay chưa)||
## 2.11 Bảng tbPhieuthu
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**maphieuthu**|Mã phiếu thu|Khóa chính|
|2|madocgia|Mã đọc giả mượn sách||
|3|sotienthu|Số tiền đã thu||
|4|ngaythu|Ngày thu tiền||
## 2.12 Bảng tbBaocaosachtratre
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**ngaybc**|Ngày lập báo cáo|Khóa chính|
|2|MaCuonSach|Mã cuốn sách|Khóa ngoại|
|3|NgayMuon|Ngày mượn sách||
|4|SoNgayTre|Số ngày trễ hạn||
## 2.13 Bảng tbCuonSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**macuonsach**|Mã cuốn sách|Khóa chính|
|2|masach|Mã sách|Khóa chính/Khóa ngoại bảng sach|
|3|tinhtrang|Tình trạng sách  sách||
|4|DaAn|Tình trạng sách (ẩn hay chưa)||
## 2.14 Bảng tbBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**mabaocaotheloai**|Mã phiếu báo cáo sách theo the loai|Khóa chính|
|2|thang|Báo cáo theo tháng||
|3|ngay|Báo cáo theo ngày||
|4|tongluotmuon|Tổng số lượt mượn của sách theo ngày/tháng||
## 2.15 Bảng tbCtBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**mabaocaotheloa**i|Mã phiếu báo cáo sách theo thể loai|Khóa chính|
|2|**matheloai**|Mã thể loại sách|Khóa chính/Khóa ngoại bảng theloaisach|
|3|soluotmuon|Số lượt mượn sách||
|4|tile|Tỉ lệ sách theo thể loại trên tổng số thể loại||
## 2.16 Bảng tbPhieuNhap
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**maphieunhap**|Mã phiếu nhập|Khóa chính|
|2|TongTien|Tổng tiền nhập||
|3|NgayNhap|Ngày nhập sách||
## 2.17 Bảng tbCtPhieuNhap
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|**maphieunhap**|Mã phiếu nhập|Khóa chính|
|2|**masach**|Mã sách|Khóa chính/Khóa ngoại bảng sach|
|3|soluong|Số lượng nhập||
|4|dongia|Đơn giá nhập||
|5|thanhtien|Tổng cộng|thanhtien = dongia * soluong|
## 2.18 tbThamso
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|tuoitoida|Độ tuổi tối đa được lập thẻ mượn sách|
|2|tuoitoithieu|Độ tuổi tối thiểu được lập thẻ mượn sách|
|3|thoihanthe|Thời gian thẻ mượn sách còn hiệu lực|
|4|khoangcachxb|Nhận các sách xuất bản trong vòng khoangcachxb năm|
|5|sosachmuontoida|Số sách cho phép mượn tối đa|
|6|songaymuontoida|Số ngày cho phép mượn tối đa|
|7|tienphat|Tiền phạt mà đọc giả phải đóng nếu không trả sách đúng hạn|
|8|QDKTTienthu| Có áp dụng quy định kiểm tra tiền thu không quá số nợ hay không|

## 3. Phân tích một số vấn đề của cơ sở dữ liệu có thể gây khó hiểu
### 3.1 Các bảng "Tựa sách", "Cuốn sách", "Sách"
- Bảng "Tựa sách" sẽ đại diện cho nhan đề của sách
  + Ví dụ: Muôn kiếp nhân sinh
- Bảng "Sách" là các Tựa sách đã được thêm + thời gian xuất bản + tập mấy (nếu có). Bảng "Sách" sẽ giải quyết vấn đề với một Tựa sách có nhiều tập, thời gian tái bản khác nhau.
  + Ví dụ: Với tựa sách "Muôn kiếp nhân sinh" thời gian xuất bản có thể là 2022 hoặc 2023; tập 1 hoặc tập 2.
- Bảng "Cuốn sách". Vấn đề đặt ra khi tạo bảng "Sách" là số lượng. Khi nhập "Sách" với số lượng 20 quyển. Cùng một tên tựa sách, tên sách sẽ có 20 bản ghi được lưu trong "Cuốn sách". Điều này sẽ giải quyết vấn đề khi cho Mượn cập nhật tình trạng cho mượn 1 quyển mà cả 20 quyển đều bị cập nhật tình trạng "đang mượn".


