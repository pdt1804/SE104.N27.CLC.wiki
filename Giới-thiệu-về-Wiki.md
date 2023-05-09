Khái quát về các trang wiki:

- Tổng quan: trình bày về đề tài, lý do chọn đề tài, ứng dụng đề tài vào thực tiễn cuộc sống, tiềm năng của đề tài (dự án) để mở rộng cũng như tối đa hoá lợi nhuận trong kinh doanh, công nghệ để làm sản phẩm (framework + database).

- Yêu cầu phần mềm: yêu cầu về các tính chất (đúng đắn, mở rộng, bảo mật,...) mà khách hàng yêu cầu, các yêu cầu cần có trong sản phẩm của khách hàng (thống kê sản phẩm, thêm xoá sửa loại sản phẩm,...).

- Mô hình hoá cách xử lí các yêu cầu: sơ đồ xử lí yêu cầu khách hàng (DFD, xử lí trong cửa số giao diện nào, tham số mà người dùng nhập, khi đã nhận tất cả thông tin đã nhập luồng đi của dữ liệu sẽ xử lí như thế nào) đối với tất cả các yêu cầu

- Thiết kế giao diện: trình bày ra tất cả giao diện trong phần mềm (giao diện đăng nhập, ...), với mỗi giao diện trình bày các controls trong giao diện và nếu có liên kết giữa 2 giao diện thì trình bày controls thực hiện điều đó (Bấm vào nút đăng nhập trong giao diện đăng nhập nếu tài khoản và mật khẩu đúng sẽ chuyển qua giao diện màn hình chính cho tài khoản).

- Thiết kế hệ thống: trình bày mô hình được sử dụng để tạo ra sản phẩm (MVC, MVVM, ...) trình bày ở từng tầng có tất cả những phần nào và thực hiện cho chức năng gì. Ví dụ: kiến trúc MVC Model: User, View: giao diện đăng nhập, Controller: để xử lí xác nhận tài khoản mật khẩu nhập vào có đúng hay không, nếu đúng thì đăng nhập vào màn hình chính, nếu sai sẽ thông báo lỗi.

- Thiết kế cơ sở dữ liệu: trình bày diagram sơ đồ cơ sở dữ liệu, chức năng của từng table, từng trường dữ liệu chứa giá trị với mục đích gì, khoá chính và khoá ngoại, trigger nếu có. Nếu được thì minh hoạ luồng đi của chương trình trong phần chức năng table. Ví dụ: chức năng tạo user, khi đã nhập đủ thông tin cần thiết và ấn vào button đăng ký tài khoản, controller sẽ xử lý khởi tạo đối tượng của table và lưu trữ đối tượng đó trong table của database.

- Milestones hoàn thành công việc: chứa mốc thời gian hoàn thành từng phần công việc (phân chia công việc) để hoàn thành từng tính năng của phần mềm.