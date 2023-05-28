## I. USER STORY

### Quản lý (chủ cửa hàng và thử thư).
* Là quản lý thư viện, tôi muốn có chức năng thêm sách vào hệ thống để đáp ứng nhu cầu của các độc giả.
* Là quản lý thư viện, tôi muốn có chức năng xóa sách trong hệ thống để đáp ứng nhu cầu của các độc giả.(vì những lý do như: sách là bản giới hạn được nhiều người săn đón, có giá trị liên thành cao; sách không phù hợp với độc giả(sách [Giết con chim nhại] của [Harper Lee], I Know Why The Caged Bird Sings của [Maya Angelou],......)
* Là quản lý thư viện, tôi muốn có chức năng chỉnh sửa sách trong hệ thống để đáp ứng nhu cầu của các độc giả.
* Là quản lý thư viện, tôi muốn có chức năng tìm kiếm sách vào hệ thống để đáp ứng nhu cầu của các độc giả.
* Là quản lý thư viện, tôi muốn có chức năng đặt giới hạn thời gian cho việc mượn sách để tránh các trường hợp sách quá hạn.
* Là quản lý thư viện, tôi muốn có chức năng kiểm tra số lượng sách hiện có để đảm bảo rằng không có quá nhiều độc giả mượn cùng một cuốn sách.
* Là quản lý thư viện, tôi muốn có chức năng xem các sách đang được mượn để kiểm tra trạng thái và tránh tình trạng sách bị mất hoặc quá hạn.
* Là quản lý thư viện, tôi muốn có chức năng gửi thông báo cho người dùng về việc trả sách hoặc các thông tin quan trọng khác.
* Là quản lý thư viện, tôi muốn có chức năng xác thực tài khoản của người dùng để đảm bảo tính bảo mật và tránh các trường hợp lạm dụng.
* Là quản lý thư viện, tôi muốn có chức năng quản lý thông tin của các độc giả để tiện việc xác nhận thông tin
* Là quản lý thư viện, tôi muốn có chức năng quản lý số lượng thẻ thư viện để đảm bảo tính đồng bộ và tránh tình trạng quá tải.
* Là quản lý thư viện, tôi muốn có chức năng quản lý thông tin về các tác giả, nhà xuất bản và các cuốn sách để cập nhật thông tin và giúp người dùng dễ dàng tìm kiếm sách.
* Là quản lý thư viện, tôi muốn có chức năng gửi thông báo đến người dùng qua email hoặc tin nhắn SMS để thông báo về các sự kiện, chương trình hoặc các tin tức mới nhất của thư viện.
* Là quản lý thư viện, tôi muốn có chức năng xem lịch sử mượn sách của người dùng để giúp quản lý các cuốn sách và tránh các trường hợp sách bị mất hoặc quá hạn.
* Là quản lý thư viện, tôi muốn có chức năng theo dõi các cuốn sách đang được mượn để đảm bảo tính đồng bộ và tránh tình trạng sách bị mất hoặc quá hạn.
* Là quản lý thư viện, tôi muốn có chức năng theo dõi đánh giá sách của người dùng để cải thiện dịch vụ và cập nhật thông tin sách.
* Là quản lý thư viện, tôi muốn có chức năng quản lý các chủ đề và thể loại sách để giúp người dùng tìm kiếm sách dễ dàng hơn.
* Là quản lý thư viện, tôi muốn có chức năng quản lý thông tin tác giả để giúp người dùng tìm kiếm sách dễ dàng hơn.
* Là quản lý thư viện, tôi muốn có chức năng cập nhật thông tin chi tiết về sách để giúp người dùng tìm kiếm sách dễ dàng hơn.
* Là quản lý thư viện, tôi muốn có chức năng theo dõi các danh sách đọc sau của người dùng để đáp ứng nhu cầu đọc sách của họ.
* Là quản lý thư viện, tôi muốn có chức năng theo dõi các danh sách đọc sau của người dùng để đáp ứng nhu cầu đọc sách của họ.
* Là quản lý thư viện, tôi muốn có chức năng theo dõi danh sách đặt trước để đảm bảo đáp ứng nhu cầu mượn sách của người dùng.

## II. SƠ ĐỒ USECASE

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

#### 7.2 Xóa
| Mô tả | Cho phép người dùng xóa một đối tượng nhân viên | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Chọn  đối tượng cần xóa <br> 3. Hệ thống hiển thị hộp thoại xác nhận xóa. <br> 4. Chọn nút "xóa". <br> 5. Thông báo thành công khi xác nhận xóa.| 
| Dòng sự kiện phụ | Nếu xác nhận không xóa thì quay lại dòng sự kiện 3. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo xóa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 7.3 Sửa
| Mô tả | Cho phép người dùng chỉnh sửa một đối tượng nhân viên | 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Chọn  đối tượng cần sửa <br> 3. Thay đổi thông tin đối tượng. <br> 4. Hệ thống kiểm tra tính đúng đắn của đối tượng. <br> 5. Thông báo thành công khi xác nhận sửa.| 
| Dòng sự kiện phụ | Chọn “Hủy” để chấm dứt thao tác sửa trở về dòng sự kiện 3. Nếu thông tin không hợp lý thông báo lỗi yêu cầu nhập lại. Nếu không chọn đối tượng nào để sửa thì Hệ thống hiện cảnh báo cho người dùng.| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Thông báo sửa thành công / thất bại.|
| Điểm mở rộng | Không có |

#### 7.4 Tìm kiếm
| Mô tả | Cho phép người dùng chỉnh tìm kiếm một đối tượng nhân viên| 
| --------------- | --------------- | 
| Dòng sự kiện chính| 1. Vào chức năng Quản lý nhân viên <br> 2. Nhập vào khung tìm kiếm đối tượng mong muốn <br> 3. Hệ thống thực hiện tra cứu thông tin tương ứng. <br> 4. Hiển thị kết quả lên giao diện.| 
| Dòng sự kiện phụ | Không có| 
| Các yêu cầu đặc biệt | Không có |
| Pre-condition| Người dùng là quản lý đã đăng nhập vào hệ thống | 
| Post-condition | Không có |
| Điểm mở rộng | Không có |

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




