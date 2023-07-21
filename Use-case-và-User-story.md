## I. USER STORY

Là 1 thủ thư tôi muốn nhập thêm vào kho nhiều loại sách mới để đáp ứng tính đa dạng thể loại sách nhằm phục vụ nhu cầu đọc giả.

Là 1 thủ thư tôi muốn thay đổi thông tin các thể loại sách đã nhập nhầm hoặc có sai xót trong quá trình nhập sách để đáp ứng nhu cầu tìm kiếm đúng loại sách đọc giả cần.

Là 1 thủ thư tôi muốn bỏ các thể loại sách không phù hợp với đọc giả nhằm tạo ra môi trường thân thiện giúp thu hút nhiều đọc giả hơn.

Là 1 thủ thư tôi muốn nhập 1 lô sách vào kho nhằm đáp ứng tính đa dạng của sách để phục vụ nhu cầu đọc giả, nếu sách đã có trong kho thì tăng số lượng lên.

Là 1 thủ thư tôi muốn loại bỏ các sách làm ảnh hưởng đến đọc giả ví dụ một số nội dung liên quan đến vấn đề phân biệt chủng tộc nhằm tạo nên một môi trường hòa bình không xung đột cho đọc giả.

Là 1 thủ thư tôi muốn thay đổi thông tin một số cuốn sách vì lý do nhập sai tên sách hoặc thể loại sách nhằm đáp ứng nhu cầu tìm kiếm sách của đọc giả.

Là 1 thủ thư tôi muốn làm một tài khoản mượn sách cho đọc giả để quản lý thông tin cũng như sách mà đọc giả đã mượn.

Là 1 thủ thư tôi muốn thay đổi thông tin của đọc giả nhằm cập nhật thông tin mới nhất của đọc giả đó để có thể liên hệ với đọc giả khi tới hạn mượn sách.

Là 1 thủ thư tôi muốn xóa tài khoản của một đọc giả vì đọc giả đã quá lâu không mượn sách để tránh làm lãng phí dung lượng quản lý tài khoản đọc giả.

Là 1 thủ thư tôi muốn tìm kiếm thông tin của sách mà đọc giả yêu cầu một cách nhanh chóng nhất tránh việc phải để đọc giả chờ đợi lâu.

Là 1 thủ thư tôi muốn xử lý nhanh gọn lẹ yêu cầu mượn sách từ đọc giả tránh để đọc giả phải chờ đợi lâu.

Là 1 thủ thư tôi cần thống kê chi tiết các thông tin về sách đã cho đọc giả mượn, sách còn trong kho cũng như doanh số theo ngày, tuần, tháng; sách được đọc giả mượn nhiều nhất phân theo thể loại sách cũng như doanh thu của thư viện hàng tháng.

## II. SƠ ĐỒ USECASE

### 1. Sơ đồ USECASE tổng quát
![image](https://github.com/pdt1804/CNPM/assets/128351905/d8ebfca1-0853-44b9-bb8f-aa159123c684)

### 2. USECASE Quản lý độc giả
![image](https://github.com/ErikPham18/CNPM/assets/92604333/b5ef3ade-05b2-4edb-be55-811fa087b3ac)

### 2.1 Độc giả

##### 2.1.1 Thêm
| Mô tả | Cho phép người dùng thêm độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Độc giả <br> 3. Chọn thêm mới 1 đối tượng độc giả <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (bấm vào button huỷ) thì tắt đi form thêm mới hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm, thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 2.1.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Độc giả <br> 3. Chọn  đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công, nếu không thành công thông báo thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 2.1.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả <br> 2. Người dùng chọn chức năng sau: • Độc giả <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 2.1.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Độc giả <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 2.2 Loại độc giả

##### 2.2.1 Thêm
| Mô tả | Cho phép người dùng thêm loại độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Loại độc giả <br> 3. Chọn thêm mới 1 đối tượng loại độc giả <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (bấm vào button huỷ) thì tắt đi form thêm mới hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm, thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 2.2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng loại độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Loại độc giả <br> 3. Chọn  đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công, nếu không thành công thông báo thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 2.2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng loại độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Loại độc giả <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 2.2.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng loại độc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý độc giả<br> 2. Người dùng chọn chức năng sau: • Loại độc giả <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

### 3. USECASE Quản lý sách
**Thủ thư và Quản lí**

![image](https://github.com/pdt1804/CNPM/assets/128351905/f913f099-b268-4b2e-9ec6-2e8f461898f3)

**Độc giả**

![image](https://github.com/pdt1804/CNPM/assets/128351905/b3405ffd-7e80-4592-badb-a9355531f968)

#### 3.1 Tựa sách

##### 3.1.1 Thêm
| Mô tả | Cho phép người dùng thêm các đối tượng tựa sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tựa Sách <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 3.1.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng tựa sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tựa Sách <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.1.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng tựa sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tựa Sách <br> 3. Chọn  đối tượng cần sửa<br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.1.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng tựa sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tựa Sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.2 Sách

##### 3.2.1 Thêm
| Mô tả | Cho phép người dùng thêm các đối tượng Sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Sách <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính.| 
| Các yêu cầu đặc biệt | Nếu thêm thành công, sẽ dựa trên số lượng sách đã nhập để tự động thêm cuốn sách với số lượng tương ứng và cũng tự động thêm phiếu nhập sách với tổng tiền tương ứng |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 3.2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Sách <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Sách <br> 3. Chọn  đối tượng cần sửa<br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.2.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.3 Cuốn sách

##### 3.3.1 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng cuốn sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Cuốn Sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.4 Tác giả

##### 3.4.1 Thêm
| Mô tả | Cho phép người dùng thêm các đối tượng tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tác giả <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 3.4.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tác giả <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.4.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tác giả <br> 3. Chọn  đối tượng cần sửa<br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.4.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng tác giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Tác giả <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.5 Thể loại

##### 3.5.1 Thêm
| Mô tả | Cho phép người dùng thêm các đối tượng thể loại | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Thể loại <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 3.5.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng thể loại | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Thể loại <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.5.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng thể loại | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Thể loại <br> 3. Chọn  đối tượng cần sửa<br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 3.5.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng thể loại | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Thể loại <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 3.6 Phiếu nhập sách

##### 3.6.1 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng phiếu nhập sách | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý sách <br> 2. Người dùng chọn chức năng sau: • Phiếu nhập sách <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 4. USECASE Quản lý mượn trả sách
![quản lý phiếu mượn trả](https://github.com/pdt1804/CNPM/assets/93442902/f73d52d8-3868-4b2c-8697-d09bc640f696)

![quản lý phiếu mượn trả_nguoidung](https://github.com/pdt1804/CNPM/assets/93442902/b1af5547-35b8-41c5-bdcb-6eb28b7ed7b8)

### 4.1 Phiếu mượn
##### 4.1.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả sách<br> 2. Người dùng chọn chức năng • Phiếu mượn <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 4.1.2 Sửa trạng thái phiếu

| Mô tả | Cho phép người dùng chỉnh sửa một trạng thái phiếu mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả <br> 2. Người dùng chọn chức năng sau: • Phiếu mượn <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 4.1.3 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng phiếu mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả <br> 2. Người dùng chọn chức năng sau: • Phiếu mượn <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 4.2 Phiếu trả

##### 4.2.1 Sửa trạng thái phiếu

| Mô tả | Cho phép người dùng chỉnh sửa một trạng thái phiếu trả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý mượn trả <br> 2. Người dùng chọn chức năng sau: • Phiếu trả <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

### 4.3 Phiếu thu
##### 4.3.1 Thêm
| Mô tả | Cho phép người dùng thêm phiếu thu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu <br> 2. Chọn thêm mới 1 đối tượng <br> 3. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 4. Hệ thông kiểm tra tính hợp lý chính xác. <br> 5. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy hoặc thêm thất bại thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thao tác thêm thoát và bắt đầu lại dòng 2 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 4.3.2 In phiếu

| Mô tả | Cho phép người dùng in phiếu thu | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu <br> 2. Chọn  đối tượng cần in phiếu thu <br> 3. Xác nhận in phiếu thu. <br> 4. Hệ thống đưa ra phương án in đối tượng. <br> 5. Thông báo thành công khi in thành công hoặc thất bại khi in thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 2. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo in thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 4.3.3 Tìm kiếm phiếu thu
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một phiếu phạt theo tên đọc giả | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý phiếu thu. <br> 2. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 3. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 4. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |


### 5. USECASE Quản lý báo cáo

![quản lý báo cáo](https://github.com/pdt1804/CNPM/assets/93442902/411207b7-9543-460b-a906-50bc345d71b2)

#### 5.1 Báo cáo sách trả trễ

##### 5.1.1 Thêm

| Mô tả | Cho phép người dùng thêm báo cáo sách trả trễ | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Sách trả trễ <br> 3. Chọn tạo báo cáo. | 
| Dòng sự kiện phụ | Không có |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.1.2 In

| Mô tả | Cho phép người dùng in báo cáo sách trả trễ | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Sách trả trễ <br> 3. Chọn tạo báo cáo. <br> 4. Xác nhận in báo cáo. <br> 5. Hệ thống đưa ra phương án in báo cáo. <br> 6. Thông báo thành công khi in thành công hoặc thất bại khi in báo cáo thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 3. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |


#### 5.2 Báo cáo sách mượn theo thể loại
##### 5.2.1 Thêm

| Mô tả | Cho phép người dùng thêm báo cáo sách mượn theo thể loại dựa theo ngày mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn tạo báo cáo. | 
| Dòng sự kiện phụ | Không có |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.2.2 In

| Mô tả | Cho phép người dùng in báo cáo sách mượn theo thể loại dựa theo ngày mượn | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn tạo báo cáo. <br> 4. Xác nhận in báo cáo. <br> 5. Hệ thống đưa ra phương án in báo cáo. <br> 6. Thông báo thành công khi in thành công hoặc thất bại khi in báo cáo thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác in trở về dòng sự kiện 3. |
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

##### 5.2.3 Xóa
| Mô tả | Cho phép người dùng xóa báo cáo sách mượn theo thể loại. | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Báo cáo thống kê <br> 2. Người dùng chọn chức năng sau: • Mượn theo thể loại <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

### 6. USECASE Quản lý người dùng

![quản lý người dùng](https://github.com/pdt1804/CNPM/assets/93442902/5e72cbe7-1b39-4c65-a5ef-c982733eee9e)

#### 6.1 Người dùng

##### 6.1.1 Thêm

| Mô tả | Cho phép người dùng thêm các người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Chọn  đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.1.4 Tìm kiếm

| Mô tả | Cho phép người dùng tìm kiếm một đối tượng người dùng khác | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Người dùng <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

#### 6.2 Nhóm người dùng

##### 6.2.1 Thêm

| Mô tả | Cho phép người dùng thêm các nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn thêm mới 1 đối tượng <br> 4. Người dùng nhập đầy đủ thông tin bắt buộc. <br> 5. Hệ thông kiểm tra tính hợp lý chính xác. <br> 6. Thông báo thành công khi được ghi vào CSDL, ngược lại nếu xác nhận hủy (Click vào button huỷ trong form thêm mới) thì tắt form thêm hoặc thêm thất bại thì thông báo lỗi và yêu cầu nhập lại.| 
| Dòng sự kiện phụ | Nếu User chọn “Hủy” thì thao tác thêm bị thoát đi và bắt đầu lại dòng 3 sự kiện chính | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo ghi thành công/ thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn đối tượng cần xóa và click vào button xoá <br> 4. Thông báo thành công khi xóa thành công hoặc thất bại khi xoá thất bại.| 
| Dòng sự kiện phụ | Không có | 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Chọn đối tượng cần sửa <br> 4. Thay đổi thông tin đối tượng. <br> 5. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 6. Thông báo thành công khi sửa thành công hoặc thất bại khi sửa thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

##### 6.2.4 Tìm kiếm

| Mô tả | Cho phép người dùng tìm kiếm một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 4. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 5. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

##### 6.2.5 Phân quyền
| Mô tả | Cho phép người dùng phân quyền cho một đối tượng nhóm người dùng | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý người dùng <br> 2. Người dùng chọn chức năng sau: • Nhóm người dùng <br> 3. Click vào button edit của đối tượng mong muốn phân quyền <br> 4. Thay đổi thông tin quyền hạn của đối tượng đó. <br> 5. Xác nhận lưu quyền hạn của đối tượng. <br> 6. Hiển thị thông báo thành công lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý hoặc thủ thư đã được cấp quyền hạn trước đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 7. USECASE Quản lý quy định thư viện
![image](https://github.com/pdt1804/CNPM/assets/128351905/0f75c9fb-92ba-4da3-85d8-ca92b2122a97)

| Mô tả | Cho phép người dùng thay đổi quy định của thư viện | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Thay đổi quy định <br> 2. Thay đổi quy định theo yêu cầu của người dùng <br> 3. Click vào button Lưu <br> 4. Hiển thị thông báo thành công lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có.|
| Điểm mở rộng | Không có |

### 8. USECASE Quản lí thông tin tài khoản
![image](https://github.com/pdt1804/CNPM/assets/128351905/1fe5bdd0-2bc5-4a25-8e6c-ac82586bf925)

#### 8.1 Đổi mật khẩu
| Mô tả | Cho phép người dùng chỉnh sửa mật khẩu của tài khoản | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng tài khoản <br> 2. Người dùng chọn chức năng sau: • Đổi mật khẩu <br> 3. Nhập thông tin yêu cầu (mật khẩu hiện tại, mật khẩu mới và xác nhận lại mật khẩu mới) <br> 4. Bấm vào button Lưu thay đổi. <br> 5. Hệ thống kiểm tra thông tin nhập vào, mật khẩu hiện tại đúng hay không, mật khẩu mới và xác nhận lại mật khẩu mới có giống nhau không <br> 6. Thông báo thành công khi đổi thành công hoặc thất bại khi đổi thất bại.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác đổi mật khẩu và trả về màn hình giao diện thông tin tài khoản. Nếu thông tin không đúng thì thông báo lỗi và yêu cầu nhập lại.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là độc giả, quản lý hoặc thủ thư đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo đổi mật khẩu thành công / thất bại.|
| Điểm mở rộng | Không có |





