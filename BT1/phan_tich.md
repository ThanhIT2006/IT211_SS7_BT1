Trong hệ thống hiện tại, việc đo thời gian thực thi được chèn thủ công bằng System.currentTimeMillis()
vào từng phương thức. Cách làm này dẫn đến:

- Vi phạm nguyên tắc Separation of Concerns (Phân tách mối quan tâm): Logic nghiệp vụ (xử lý giao dịch) bị trộn lẫn với logic kỹ thuật (ghi log thời gian).

- Code Tangling & Code Scattering: Mã đo thời gian bị lặp lại ở nhiều nơi, gây rối rắm và khó bảo trì.

- Khó mở rộng: Nếu muốn thay đổi cách đo hoặc định dạng log, phải chỉnh sửa toàn bộ các phương thức liên quan.

Giải pháp đúng đắn là áp dụng Aspect-Oriented Programming (AOP) với @Around Advice.
Nhờ đó, việc ghi log hiệu năng được tách riêng thành một Aspect, tự động áp dụng cho tất cả phương
thức trong gói com.bank.digital.transaction.service. Điều này giúp mã nguồn gọn gàng, dễ
bảo trì và tuân thủ nguyên tắc thiết kế phần mềm.