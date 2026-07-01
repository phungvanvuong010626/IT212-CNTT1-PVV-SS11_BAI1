Bài 1: Phân Tích & Lựa Chọn Phương Án Tạo Mã Nguồn
Đáp án lựa chọn: Phương án B
Lý do lựa chọn

Phương án B là lựa chọn tối ưu vì đáp ứng đầy đủ cấu trúc 5 thành phần của Prompt:

Vai trò (Role):
Chỉ định AI đóng vai Senior Java Developer, giúp AI tạo mã nguồn theo chuẩn doanh nghiệp.
Mục tiêu (Task):
Viết class PaymentValidator để kiểm tra tính hợp lệ của số thẻ tín dụng bằng thuật toán Luhn.
Ngữ cảnh (Context):
Xác định rõ đây là hệ thống E-commerce, dùng để kiểm tra dữ liệu trước khi gọi API thanh toán.
Ràng buộc (Constraints):
Sử dụng Java 17.
Triển khai đúng thuật toán Luhn.
Ném IllegalArgumentException nếu số thẻ rỗng hoặc chứa ký tự chữ.
Giúp AI tránh bỏ sót các điều kiện nghiệp vụ.
Định dạng đầu ra (Output Format):
Chỉ trả về mã nguồn Java trong một code block, không giải thích.
Thuận tiện để đưa trực tiếp vào dự án.
Phân tích phương án A

Nhược điểm:

Không chỉ định vai trò của AI.
Không có ngữ cảnh dự án.
Không yêu cầu phiên bản Java.
Không quy định cách xử lý dữ liệu lỗi.
Cụm từ "Code ngắn gọn thôi nhé" có thể khiến AI lược bỏ các bước kiểm tra quan trọng.
Dễ sinh mã nguồn thiếu validation hoặc không phù hợp chuẩn dự án.
Phân tích phương án C

Nhược điểm:

Prompt bị lệch mục tiêu.
Ngoài yêu cầu viết PaymentValidator, còn yêu cầu:
sinh cơ sở dữ liệu SQL;
hướng dẫn cài đặt database;
kết nối JDBC.
AI dễ tạo quá nhiều nội dung không liên quan đến bài toán.
Làm tăng nguy cơ hallucination và sinh mã nguồn không đúng trọng tâm.
Khó kiểm soát đầu ra và không đáp ứng đúng yêu cầu của dự án.
