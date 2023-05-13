## SƠ ĐỒ USECASE

### 1. Sơ đồ USECASE tổng quát
![image](https://github.com/ErikPham18/CNPM/assets/92604333/2ba36af7-8fbc-41cf-bd10-46adf4172829)

### 2. USECASE Quản lý độc giả
![image](https://github.com/ErikPham18/CNPM/assets/92604333/b5ef3ade-05b2-4edb-be55-811fa087b3ac)

#### 2.1 Thêm
| Mô tả | Cho phép người dùng thêm đọc giả và loại đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý đọc giả<br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Đọc giả <br> • Loại đọc giả <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng đọc giả hoặc loại đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý đọc giả<br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Đọc giả <br> • Loại đọc giả <br> 3. Chọn  đối tượng cần xóa <br> 4. Hệ thống hiển thị hộp thoại xác nhận xóa. <br> 5. Chọn nút "xóa". <br> 6. Thông báo thành công khi xác nhận xóa.| 
| Dòng sự kiện phụ | Nếu xác nhận không xóa thì quay lại dòng sự kiện 3. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng đọc giả, loại đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Đọc giả<br> • Loại đọc giả <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi xác nhận sửa.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 2.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng đọc giả, loại đọc giả| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý đọc giả<br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Đọc giả <br> • Loại đọc giả <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 3. USECASE Quản lý sách
![image](https://github.com/ErikPham18/CNPM/assets/92604333/53f57bb9-2643-4e65-80b0-45e6ac35d178)

#### 3.1 Thêm
| Mô tả | Cho phép người dùng thêm các đối tượng vào danh sách sách, thể loại, tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Sách <br> • Thể loại <br> • Tác giả <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 3.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng danh sách sách, thể loại, tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Sách <br> • Thể loại <br> • Tác giả <br> 3. Chọn  đối tượng cần xóa <br> 4. Hệ thống hiển thị hộp thoại xác nhận xóa. <br> 5. Chọn nút "xóa". <br> 6. Thông báo thành công khi xác nhận xóa.| 
| Dòng sự kiện phụ | Nếu xác nhận không xóa thì quay lại dòng sự kiện 3. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 3.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng danh sách sách, thể loại, tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Sách <br> • Thể loại <br> • Tác giả <br> 3. Chọn  đối tượng cần sửa<br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi xác nhận sửa.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 3.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng danh sách sách, thể loại, tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn 1 trong các chức năng sau: <br> • Sách <br> • Thể loại <br> • Tác giả <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 4. USECASE QUẢN LÝ MƯỢN SÁCH
![image](https://github.com/ErikPham18/CNPM/assets/92604333/094fc6a5-cc59-4acf-aba4-d1971f63bb8c)

#### 4.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách<br> 2. Người dùng chọn chức năng mượn <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 4.2 Gia hạn sách
| Mô tả | Cho phép người dùng gia hạn phiếu mượn sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách<br> 2. Người dùng chọn chức năng mượn sách. 3. Chọn đối tượng cần gia hạn <br> 4. Thay đổi thời gian đổi trả sách. <br> 5. Hệ thống kiểm tra tính đúng đắn. <br> 6. Thông báo gia hạn phiếu mượn thành công.| 
| Dòng sự kiện phụ | Nếu xác nhận không xóa thì quay lại dòng sự kiện 3. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo gia hạn thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 4.3 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một phiếu mượn theo tên đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách. <br> 2. Người dùng chọn chức năng mượn sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 5. Quản lý trả sách
![image](https://github.com/ErikPham18/CNPM/assets/92604333/a1545f26-2174-422d-87f9-cb5af933746f)

#### 5.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu trả| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách<br> 2. Người dùng chọn chức năng trả<br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng chọn đọc giả và phiếu mượn cần trả, nhập đầy đủ thông tin bắt buộc và chọn các sách cần trả. <br> 5. Cập nhật lại tình trạng sách nếu có hư hỏng, mất <br> 6.	Hệ thông tính toán tiền phạt kỳ này và kiểm tra tính hợp lý chính xác. <br> 7. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 5.2 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một phiếu trả theo tên đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách. <br> 2. Người dùng chọn chức năng trả sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 6. USECASE Quản lý phạt tiền
![image](https://github.com/ErikPham18/CNPM/assets/92604333/a7f57464-5355-490c-b55d-f1f4f42083a7)

#### 6.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu phạt| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý đọc giả <br> 2. Người dùng chọn chức năng thêm phiếu phạt<br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng chọn đọc giả và nhập đầy đủ thông tin bắt buộc và chọn các sách cần trả. <br> 5.	Hệ thông tính toán tiền phạt kỳ này và kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 6.2 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một phiếu phạt theo tên đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý đọc giả. <br> 2. Người dùng chọn tab phiếu phạt <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 7. USECASE Quản lý nhân viên

![image](https://github.com/ErikPham18/CNPM/assets/92604333/310642e3-e84a-44f4-9bde-b96eae0729f2)

#### 7.1 Thêm
| Mô tả | Cho phép người dùng thêm nhân viên và phân quyền cho nhân viên | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Người dùng chọn thêm mới đối tượng <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

#### 2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng nhân viên | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Chọn  đối tượng cần xóa <br> 3. Hệ thống hiển thị hộp thoại xác nhận xóa. <br> 4. Chọn nút "xóa". <br> 5. Thông báo thành công khi xác nhận xóa.| 
| Dòng sự kiện phụ | Nếu xác nhận không xóa thì quay lại dòng sự kiện 3. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng nhân viên | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Chọn  đối tượng cần sửa <br> 3. Thay đổi thông tin đối tượng. <br> 4. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 5. Thông báo thành công khi xác nhận sửa.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 2.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng nhân viên| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 3. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 4. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### USECASE:
I. Tài khoản:
 1. Admin:
 * **Tên: Tạo tài khoản: **
 * Mô tả: Chủ cửa hàng muốn có một tài khoản Admin để quản lý thư viện.

 Bước 1: Chủ cửa hàng liên hệ với người tạo ra app.

 Bước 2: Chờ phản hồi.

 Bước 3: Kết thúc.

 * Kết quả mong đợi: Có được tài khoản Admin để quản lý.

 2. Nhân viên:
 * **Tên: Tạo tài khoản: **
 * Mô tả: Nhân viên cửa hàng muốn có một tài khoản để quản lý thư viện.

 Bước 1: Nhân viên đến cửa hàng.

 Bước 2: Liên hệ đến chủ cửa hàng.

 Bước 3: Chờ phản hồi.

 Bước 4: Kết thúc.

 * Kết quả mong đợi: Có được tài khoản nhân viên quản lý để quản lý để quản lý thư viện.

 * **Tên: Xóa tài khoản: **
 * Mô tả: Nhân viên cửa hàng muốn nghỉ việc.

 Bước 1: Nhân viên đến cửa hàng.

 Bước 2: Liên hệ đến chủ cửa hàng.

 Bước 3: Chờ phản hồi.

 Bước 4: Kết thúc.

 * Kết quả mong đợi: Được xóa tài khoản nhân viên quản lý để quản lý.

 3. Khách hàng:
 * **Tên: Tạo tài khoản: **
 * Mô tả: Khách hàng muốn có một tài khoản để mượn sách của thư viện.

 Bước 1: Khách hàng đến cửa hàng.

 Bước 2: Liên hệ nhân viên.

 Bước 3: Làm các thủ tục đăng kí(cung cấp cccd, tạo tài khoản, mật khẩu).

 Bước 4: Chờ phản hồi.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Có được tài khoản khách hàng để mượn sách từ thư viện.

 * **Tên: Xóa tài khoản: **
 * Mô tả: Khách hàng không mượn sách nữa nên muốn xóa tài khoản.

 Bước 1: Khách hàng đến cửa hàng.

 Bước 2: Liên hệ đến nhân viên.

 Bước 3: Chờ phản hồi.

 Bước 4: Kết thúc.

 * Kết quả mong đợi: Được xóa tài khách hàng.

II. Quản lý: 
 1. Quản lý khách hàng(đọc giả):

 1.1. Admin:

 1.1.1. Quản lý loại đọc giả: 

 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin loại đọc giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Tìm kiếm thông tin loại đọc giả trong thanh tìm kiếm bằng cách nhập chính xác tên loại đọc giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về loại đọc giả.

 * **Tên: Thêm loại đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin loại đọc giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Click vào phần tạo để tạo thông tin loại đọc giả.

 Bước 5: Nhập thông tin chi tiết về loại đọc giả muốn thêm, trong trường hợp thông tin bị trùng với loại đọc giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng k quyết định là sẽ thêm loại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công loại đọc giả mới.

 * **Tên: Xóa loại đọc giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin loại đọc giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Click loại đọc giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa loại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công loại đọc giả đã có sẵn.

 * **Tên: Sửaloại đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửathông tin loại đọc giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý loại đọc giả.

  Bước 4: Click loại đọc giả cần sửa.

  Bước 5: Chỉnh sửa thông tin loại đọc giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửaloại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công loại đọc giả đã có sẵn.

 1.1.2. Quản lý đọc giả: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin đọc giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Tìm kiếm thông tin đọc giả trong thanh tìm kiếm bằng cách nhập chính xác tên đọc giả, sđt hoặc mã đọc giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về đọc giả.

 * **Tên: Thêm đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin đọc giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Click vào phần tạo để tạo thông tin đọc giả.

 Bước 5: Nhập thông tin chi tiết về đọc giả muốn thêm, trong trường hợp thông tin bị trùng với đọc giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công đọc giả mới.

 * **Tên: Xóa đọc giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin đọc giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Click đọc giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công đọc giả đã có sẵn.

 * **Tên: Sửa thông tin đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin đọc giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý đọc giả.

  Bước 4: Click đọc giả cần sửa.

  Bước 5: Chỉnh sửa thông tin đọc giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công đọc giả đã có sẵn.

 1.2. Thủ Thư:
1.1.1. Quản lý loại đọc giả: 

 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin loại đọc giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Tìm kiếm thông tin loại đọc giả trong thanh tìm kiếm bằng cách nhập chính xác tên loại đọc giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về loại đọc giả.

 * **Tên: Thêm loại đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin loại đọc giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Click vào phần tạo để tạo thông tin loại đọc giả.

 Bước 5: Nhập thông tin chi tiết về loại đọc giả muốn thêm, trong trường hợp thông tin bị trùng với loại đọc giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng k quyết định là sẽ thêm loại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công loại đọc giả mới.

 * **Tên: Xóa loại đọc giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin loại đọc giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý loại đọc giả.

 Bước 4: Click loại đọc giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa loại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công loại đọc giả đã có sẵn.

 * **Tên: Sửaloại đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửathông tin loại đọc giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý loại đọc giả.

  Bước 4: Click loại đọc giả cần sửa.

  Bước 5: Chỉnh sửa thông tin loại đọc giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa loại đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửaloại đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công loại đọc giả đã có sẵn.

 1.1.2. Quản lý đọc giả: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin đọc giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Tìm kiếm thông tin đọc giả trong thanh tìm kiếm bằng cách nhập chính xác tên đọc giả, sđt hoặc mã đọc giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về đọc giả.

 * **Tên: Thêm đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin đọc giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Click vào phần tạo để tạo thông tin đọc giả.

 Bước 5: Nhập thông tin chi tiết về đọc giả muốn thêm, trong trường hợp thông tin bị trùng với đọc giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công đọc giả mới.

 * **Tên: Xóa đọc giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin đọc giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý đọc giả.

 Bước 4: Click đọc giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công đọc giả đã có sẵn.

 * **Tên: Sửa thông tin đọc giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin đọc giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý đọc giả.

  Bước 4: Click đọc giả cần sửa.

  Bước 5: Chỉnh sửa thông tin đọc giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa đọc giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa đọc giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công đọc giả đã có sẵn.

 2. Quản lý sách:
1.1. Admin:

 1.1.1. Quản lý sách: 

 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin sách trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Tìm kiếm thông tin sách trong thanh tìm kiếm bằng cách nhập chính xác tên sách.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về sách.

 * **Tên: Thêm sách: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin sách mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Click vào phần tạo để tạo thông tin sách.

 Bước 5: Nhập thông tin chi tiết về sách muốn thêm, trong trường hợp thông tin bị trùng với sách đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng k quyết định là sẽ thêm sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công sách mới.

 * **Tên: Xóa sách:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin sách đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Click sách cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công sách đã có sẵn.

 * **Tên: Sửa sách: **
 * Mô tả: Quản lý của cửa hàng muốn sửathông tin sách đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý sách.

  Bước 4: Click sách cần sửa.

  Bước 5: Chỉnh sửa thông tin sách theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửasách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công sách đã có sẵn.

 1.1.2. Quản lý thể loại sách: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin thể loại sách trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Tìm kiếm thông tin thể loại sách trong thanh tìm kiếm bằng cách nhập chính xác tên thể loại sách, sđt hoặc mã thể loại sách.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về thể loại sách.

 * **Tên: Thêm thể loại sách: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin thể loại sách mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Click vào phần tạo để tạo thông tin thể loại sách.

 Bước 5: Nhập thông tin chi tiết về thể loại sách muốn thêm, trong trường hợp thông tin bị trùng với thể loại sách đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công thể loại sách mới.

 * **Tên: Xóa thể loại sách:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin thể loại sách đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Click thể loại sách cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công thể loại sách đã có sẵn.

 * **Tên: Sửa thông tin thể loại sách: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin thể loại sách đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý thể loại sách.

  Bước 4: Click thể loại sách cần sửa.

  Bước 5: Chỉnh sửa thông tin thể loại sách theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công thể loại sách đã có sẵn.
1.1.3. Quản lý tác giả: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin tác giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Tìm kiếm thông tin tác giả trong thanh tìm kiếm bằng cách nhập chính xác tên tác giả, sđt hoặc mã tác giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về tác giả.

 * **Tên: Thêm tác giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin tác giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Click vào phần tạo để tạo thông tin tác giả.

 Bước 5: Nhập thông tin chi tiết về tác giả muốn thêm, trong trường hợp thông tin bị trùng với tác giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công tác giả mới.

 * **Tên: Xóa tác giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin tác giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Click tác giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công tác giả đã có sẵn.

 * **Tên: Sửa thông tin tác giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin tác giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý tác giả.

  Bước 4: Click tác giả cần sửa.

  Bước 5: Chỉnh sửa thông tin tác giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công tác giả đã có sẵn.


 1.2. Thủ Thư:
1.1.1. Quản lý sách: 

 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin sách trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Tìm kiếm thông tin sách trong thanh tìm kiếm bằng cách nhập chính xác tên sách.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về sách.

 * **Tên: Thêm sách: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin sách mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Click vào phần tạo để tạo thông tin sách.

 Bước 5: Nhập thông tin chi tiết về sách muốn thêm, trong trường hợp thông tin bị trùng với sách đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng k quyết định là sẽ thêm sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công sách mới.

 * **Tên: Xóa sách:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin sách đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý sách.

 Bước 4: Click sách cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công sách đã có sẵn.

 * **Tên: Sửasách: **
 * Mô tả: Quản lý của cửa hàng muốn sửathông tin sách đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý sách.

  Bước 4: Click sách cần sửa.

  Bước 5: Chỉnh sửa thông tin sách theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửasách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công sách đã có sẵn.

 1.1.2. Quản lý thể loại sách: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin thể loại sách trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Tìm kiếm thông tin thể loại sách trong thanh tìm kiếm bằng cách nhập chính xác tên thể loại sách, sđt hoặc mã thể loại sách.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về thể loại sách.

 * **Tên: Thêm thể loại sách: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin thể loại sách mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Click vào phần tạo để tạo thông tin thể loại sách.

 Bước 5: Nhập thông tin chi tiết về thể loại sách muốn thêm, trong trường hợp thông tin bị trùng với thể loại sách đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công thể loại sách mới.

 * **Tên: Xóa thể loại sách:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin thể loại sách đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý thể loại sách.

 Bước 4: Click thể loại sách cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công thể loại sách đã có sẵn.

 * **Tên: Sửa thông tin thể loại sách: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin thể loại sách đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý thể loại sách.

  Bước 4: Click thể loại sách cần sửa.

  Bước 5: Chỉnh sửa thông tin thể loại sách theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa thể loại sách sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa thể loại sách thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công thể loại sách đã có sẵn.
1.1.3. Quản lý tác giả: 
 * **Tên: Tìm kiếm: **
 * Mô tả: Quản lý của cửa hàng muốn tìm kiếm thông tin tác giả trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Tìm kiếm thông tin tác giả trong thanh tìm kiếm bằng cách nhập chính xác tên tác giả, sđt hoặc mã tác giả.

 Bước 5: Kết thúc.

 * Kết quả mong đợi: Tìm được thông tin về tác giả.

 * **Tên: Thêm tác giả: **
 * Mô tả: Quản lý của cửa hàng muốn thêm thông tin tác giả mới vào trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Click vào phần tạo để tạo thông tin tác giả.

 Bước 5: Nhập thông tin chi tiết về tác giả muốn thêm, trong trường hợp thông tin bị trùng với tác giả đã có sẵn, khi chủ cửa hàng ấn xác nhận thì sẽ hiện lên thông báo bị trùng và yêu cầu sửa lại nếu có sai xót.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn thêm thì click vào ô Xác nhận, trong trường hợp thông tin bị sai lệch hoặc cần chỉnh sửa thì chủ cửa hàng ấn chọn xóa để xóa toàn bộ nội dung đã nhập.

 Bước 7: Ô thông báo xác nhận muốn thêm tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ thêm tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Thêm thành công tác giả mới.

 * **Tên: Xóa tác giả:** 
 * Mô tả: Quản lý của cửa hàng muốn xóa thông tin tác giả đã có sẵn trong database.

 Bước 1: Quản lý truy cập vào trang web của cửa hàng.

 Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

 Bước 3: Chọn danh mục quản lý tác giả.

 Bước 4: Click tác giả cần xóa.

 Bước 5: Góc dưới phía bên trái sẽ có một nút Xóa. Ấn nút xóa.

 Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn xóa thì click vào ô Xác nhận.

 Bước 7: Ô thông báo xác nhận muốn xóa tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ xóa tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Xóa thành công tác giả đã có sẵn.

 * **Tên: Sửa thông tin tác giả: **
 * Mô tả: Quản lý của cửa hàng muốn sửa thông tin tác giả đã có sẵn trong database.

  Bước 1: Quản lý truy cập vào trang web của cửa hàng.

  Bước 2: Đăng nhập bằng tài khoản Admin đã được người thiết kế phần mềm tạo.

  Bước 3: Chọn danh mục quản lý tác giả.

  Bước 4: Click tác giả cần sửa.

  Bước 5: Chỉnh sửa thông tin tác giả theo ý chủ cửa hàng.

  Bước 6: Nếu chủ cửa hàng muốn xác nhận là muốn sửa thì click vào ô Lưu.

  Bước 7: Ô thông báo xác nhận muốn sửa tác giả sẽ hiện lên, chủ cửa hàng chắc chắn với quyết định của mình thì sẽ ấn xác nhận, trong trường hợp chủ cửa hàng không quyết định là sẽ sửa tác giả thì ấn hủy.

 Bước 8: Kết thúc.

 * Kết quả mong đợi: Sửa thành công tác giả đã có sẵn.



***
