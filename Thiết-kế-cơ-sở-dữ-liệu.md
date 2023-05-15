# 1. Sơ đồ lớp mức phân tích
## 1.1 Hình ảnh sơ đồ lớp mức phân tích
![346135176_218017060980373_6052556006811270155_n](https://github.com/ErikPham18/CNPM/assets/93442902/9bccf403-744e-4656-bed6-179b6f2b670b)
## 1.2 Các đối tượng và quan hệ
|STT|Tên lớp/Quan hệ|Ý nghĩa|
|---|---------------|-------|
|1|Sach|Sách|
|2|TheLoai|Thể loại|
|3|TacGia|Tác giả|
|4|DocGia|Đọc giả|
|5|LoaiDocGia|Loại đọc giả|
|6|PhieuMuon|Phiếu mượn|
|7|CTPhieuMuon|Chi tiết phiếu mượn|
|8|PhieuTra|Phiếu trả|
|9|CTPhieuTra|Chi tiết phiếu trả|
|10|BaoCaoTheoTheLoai|Báo cáo sách mượn theo thể loại|
|11|CTBaoCaoTheoTheLoai|Chi tiết báo cáo sách mượn theo thể loại|
|12|ReportMuonTheoTheLoai|Chi tiết báo cáo sách mượn theo thể loại để lập report|
|13|BaoCaoSachTraTre|Báo cáo sách trả trễ trong ngày|
|14|CTBaoCaoSTT|Chi tiết báo cáo sách trả trễ trong ngày|
|15|ReportSachTT|Chi tiết báo cáo sách trả trễ trong ngày để lập report|
|16|NhanVien|Nhân viên|
|17|Account|Tài khoản đăng nhập|
|18|ThamSo|Các quy định|

# 2. Thiết kế cơ sở dữ liệu
## 2.1 Bảng tbAccount
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-----------|
|1|**idAccount**|Mã tài khoản| Khóa chính |
|2|username|Tên đăng nhập||
|3|password|Mật khẩu||
|4|idper|Mã phân quyền ( Dùng cho chức năng phân quyền tài khoản )|Khóa ngoại|
## 2.2 Bảng tbPhanquyen
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|idper|Mã phân quyền|Khóa chính|
|2|name|Tên quyền||
|3|description|Mô tả||
## 2.3 Bảng tbAdmin
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|idAdmin|Mã admin|Khóa chính|
|2|idAccount|Mã account|Khóa ngoại|
|3|hoten|Họ tên||
|4|ngaysinh|Ngày sinh||
|6|email|Địa chỉ email||
|7|sdt|Số điện thoại||
## 2.4 Bảng tbLoaidocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maloaidocgia|Mã loại đọc giả|Khóa chính|
|2|tenloaidocgia|Tên loại đọc giả||
## 2.5 Bảng tbDocgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|madocgia|Mã đọc giả|Khóa chính|
|2|hoten|Họ tên đọc giả||
|3|maloaidocgia|Mã loại đọc giả|Khóa ngoại|
|4|idaccount|Mã tài khoản|Khóa ngoại|
|5|ngaysinh|Ngày sinh||
|6|sdt|Số điện thoại||
|7|diachi|Địa chỉ||
|8|email|Địa chỉ email||
|9|ngaylapthe|Ngày lập thẻ thư viện||
|10|ngayhethan|Ngày hết hạn thẻ thư viện||
|11|tongno|Tổng tiền nợ thông qua các lần phạt||
## 2.6 Bảng tbTacgia
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|matacgia|Mã tác giả|Khóa chính|
|2|tentacgia|Tên tác giả||
## 2.7 Bảng tbLoaisach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|mattheloai|Mã thể loại|Khóa chính|
|2|tentacgia|Tên thể loại||
## 2.8 Bảng tbSach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|masach|Mã sách|Khóa chính|
|2|tensach|Tên sách||
|3|matheloai|Mã thể loại sách|Khóa ngoại|
|4|matacgia|Mã tác giả sách|Khóa ngoại|
|5|namxb|Năm xuất bản||
|6|ngaynhap|Ngày nhập sách||
|7|trigia|Giá sách||
|8|tinhtrang|Tình trạng sách (được thuê hay chưa; còn hay hết sách)||
|9|anhbia|Ảnh của sách||
## 2.9 Bảng tbPhieumuon
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maphieumuon|Mã phiếu mượn sách|Khóa chính|
|2|madocgia|Mã đọc giả mượn sách|Khóa ngoại|
|3|ngaymuon|Ngày mượn sách||
|4|hantra|Ngày đến hạn trả sách||
|5|tinhtrang|Tình trạng của sách||
## 2.10 Bảng tbPhieutra
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maphieutra|Mã phiếu trả sách|Khóa chính|
|2|maphieumuon|Mã phiếu mượn sách|Khóa ngoại|
|3|madocgia|Mã đọc giả mượn sách|Khóa ngoại|
|4|hantra|Ngày đến hạn trả sách||
|5|tienphat|Tiền phạt nếu có||
## 2.11 Bảng tbPhieuphat
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maphieutphat|Mã phiếu phạt tiền|Khóa chính|
|2|madocgia|Mã đọc giả mượn sách||
|3|sotienthu|Số tiền đã thu||
|4|conlai|Số tiền còn lại||
|5|ngaythu|Ngày thu tiền||
## 2.12 Bảng tbBaocaosachtratre
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|mabcstt|Mã phiếu báo cáo sách trả trễ|Khóa chính|
|2|ngaybc|Ngày lập báo cáo||
## 2.13 Bảng tbCtBaocaosachtratre
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|mabcstt|Mã phiếu báo cáo sách trả trễ|Khóa chính|
|2|masach|Mã quyển sách|Khóa chính/Khóa ngoại bảng sach|
|3|tensach|Tên quyển sách||
|4|ngaymuon|Ngày mượn sách||
|5|songaytratre|Số ngày trả sách trễ||
## 2.14 Bảng tbBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|mabaocaotheloai|Mã phiếu báo cáo sách theo the loai|Khóa chính|
|2|thang|Báo cáo theo tháng||
|3|ngay|Báo cáo theo ngày||
|4|tongluotmuon|Tổng số lượt mượn của sách theo ngày/tháng||
## 2.15 Bảng tbCtBaocaosachtheotheloai
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|mabaocaotheloai|Mã phiếu báo cáo sách theo thể loai|Khóa chính|
|2|matheloai|Mã thể loại sách|Khóa chính/Khóa ngoại bảng theloaisach|
|3|tentheloai|Tên thể loai sách||
|4|soluotmuon|Số lượt mượn sách||
|5|tile|Tỉ lệ sách theo thể loại trên tổng số thể loại||
## 2.16 Bảng tbCtPhieumuonsach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maphieumuon|Mã phiếu mượn sách|Khóa chính|
|2|masach|Mã sách|Khóa chính/Khóa ngoại bảng sach|
## 2.17 Bảng tbCtPhieutrasach
|STT|Tên thuộc tính| Diễn giải|Ràng buộc|
|---|---------------|-------|-|
|1|maphieutra|Mã phiếu trả sách|Khóa chính|
|2|masach|Mã sách|Khóa chính/Khóa ngoại bảng sach|
|3|tinhtrang|Tình trạng sách (còn mới, hư hỏng, mất)||
|4|songaymuon|Số ngày đã mượn (bao gồm ngày quá hạn)||
|5|tienphat|Tiền phạt nếu có||
## 2.18 tbThamso
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|tuoitoida|Độ tuổi tối đa được lập thẻ mượn sách|
|2|tuoitoithieu|Độ tuổi tối thiểu được lập thẻ mượn sách|
|3|thoihanthe|Thời gian thẻ mượn sách còn hiệu lực|
|4|khoangcachxb|Nhận các sách xuất bản trong vòng khoangcachxb năm|
|5|namxb|Năm xuất bản|
|6|sosachmuontoida|Số sách cho phép mượn tối đa|
|7|songaymuontoida|Số ngày cho phép mượn tối đa|
|8|tienphatmoingay|Tiền phạt theo ngày mà đọc giả phải đóng nếu không trả sách đúng hạn|
|9|tienphatsachhong|Tiền phạt nếu gây ra hư hỏng của sách|
|10|QDKTTienthu| Có áp dụng quy định kiểm tra tiền thu không quá số nợ hay không|


