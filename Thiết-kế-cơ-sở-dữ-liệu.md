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
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|idAccount|Mã tài khoản|
|2|username|Tên đăng nhập|
|3|password|Mật khẩu|
|4|idper|Mã phân quyền ( Dùng cho chức năng phân quyền tài khoản )|
## 2.2 Bảng tbPhanquyen
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|idper|Mã phân quyền|
|2|name|Tên quyền|
|3|description|Mô tả|
## 2.3 Bảng tbAdmin
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|idAdmin|Mã admin|
|2|idAccount|Mã account|
|3|hoten|Họ tên|
|4|ngaysinh|Ngày sinh|
|5|diachi|Địa chỉ|
|6|email|Địa chỉ email|
|7|sdt|Số điện thoại|
## 2.4 Bảng tbLoaidocgia

## 2.5 Bảng tbDocgia
|STT|Tên thuộc tính| Diễn giải|
|---|---------------|-------|
|1|madocgia|Mã đọc giả|
|2|hoten|Họ tên đọc giả|
|3|maloaidocgia|Mã loại đọc giả|
|4|idaccount|Mã tài khoản|
|5|ngaysinh|Ngày sinh|
|6|sdt|Số điện thoại|
|7|diachi|Địa chỉ|
|8|email|Địa chỉ email|
|9|ngaylapthe|Ngày lập thẻ thư viện|
|10|ngayhethan|Ngày hết hạn thẻ thư viện|
|11|tongno|Tổng tiền nợ thông qua các lần phạt|




