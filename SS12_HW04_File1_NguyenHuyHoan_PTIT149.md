FILE 01: DANH SÁCH PROMPT SỬ DỤNG (Text File)
Plaintext
Role: Bạn là một Senior QA Engineer kiêm Automation Test Developer chuyên nghiệp trong dự án Ngân hàng số.

Task: Dựa trên mã nguồn API và tài liệu nghiệp vụ eKYC ở các bài trước, hãy thực hiện 3 nhiệm vụ sau:

1. Sinh danh sách Test Case chi tiết cho 4 trường dữ liệu đầu vào (fullName, email, phone, citizenId) dưới dạng bảng Markdown. Phân loại rõ ràng: Positive, Negative, và Boundary Test Case.
2. Sinh 50 dòng dữ liệu kiểm thử giả lập (Mock Data) định dạng CSV, đảm bảo dữ liệu mang đặc trưng Việt Nam (Họ tên tiếng Việt, số điện thoại đầu số VN, CCCD đúng 12 số).
3. Viết một class JUnit 5 kết hợp Mockito hoàn chỉnh để thực hiện Unit Test cho tầng Service (AccountServiceImpl), bao phủ cả trường hợp tạo tài khoản thành công và trường hợp lỗi trùng lặp dữ liệu.

Yêu cầu trình bày sạch sẽ, scannable, không sử dụng khối
