Lý do câu lệnh UPDATE không tác động được vào CSDL là do Spring Data JPA mặc định coi các phương thức trong Repository là các thao tác chỉ đọc (Read-only).

Thiếu @Modifying: Trong Spring Data JPA, bất kỳ câu lệnh JPQL nào làm thay đổi dữ liệu (UPDATE, DELETE, INSERT) đều bắt buộc phải có annotation @Modifying. Nếu không có, JPA sẽ cố gắng thực thi nó như một câu lệnh SELECT, dẫn đến việc không có thay đổi nào được gửi xuống DB.

Thiếu @Transactional: Các thao tác thay đổi dữ liệu yêu cầu một Transaction (giao dịch) được mở ra. Nếu không có @Transactional, thay đổi sẽ không được commit xuống cơ sở dữ liệu. Mặc dù hệ thống báo "Thành công" là do phương thức Java đã chạy hết mà không gặp exception, nhưng thực tế việc ghi dữ liệu đã bị hủy bỏ (rollback) hoặc chưa bao giờ diễn ra.

Đề xuất xử lý "Bẫy dữ liệu" (Edge cases)
Để hệ thống chặt chẽ hơn, bạn không nên để mặc Admin truyền bất cứ ID nào cũng được. Cách xử lý chuyên nghiệp sẽ là:

1. Đối với orderId là số âm:
   Xử lý: Đây là lỗi dữ liệu đầu vào (Input Validation).

Phản hồi: Hệ thống nên chặn ngay từ tầng Controller bằng cách dùng @Min(1) hoặc kiểm tra if (orderId < 0).

Thông điệp: Trả về mã lỗi 400 Bad Request kèm lời nhắn: "Mã đơn hàng không hợp lệ".

2. Đối với đơn hàng đã ở trạng thái DELIVERED:
   Xử lý: Đây là lỗi vi phạm logic nghiệp vụ (Business Rule Violation). Hàng đã giao rồi thì không thể "hủy" đơn thuần bằng cách đổi status được (vì hàng đã rời kho).

Phản hồi: Trước khi thực hiện UPDATE, hệ thống cần kiểm tra trạng thái hiện tại của đơn hàng.

Luồng xử lý tối ưu:

Tìm đơn hàng theo orderId. Nếu không thấy -> Trả về 404 Not Found.

Kiểm tra trạng thái. Nếu đã là DELIVERED -> Ném ra một BusinessException.

Thông điệp: "Không thể hủy đơn hàng đã giao thành công. Vui lòng chuyển sang quy trình Trả hàng/Hoàn tiền".