Phần 1 - Phân tích logic:

Nguyên nhân: Đoạn code cũ dùng request.setAttribute(). Trong cơ chế HTTP, một Request chỉ sống từ lúc trình duyệt gửi yêu cầu đến khi Server trả về kết quả.

Lỗi do lệnh Redirect: Khi dùng lệnh return "redirect:...", trình duyệt sẽ thực hiện một yêu cầu (Request) hoàn toàn mới. Dữ liệu cất trong Request cũ sẽ bị hủy bỏ ngay lập tức, dẫn đến giỏ hàng luôn trống ở trang checkout.
