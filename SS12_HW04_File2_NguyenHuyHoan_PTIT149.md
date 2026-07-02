FILE 02: BẢNG DANH SÁCH TEST CASE (Markdown)

1. Kịch bản kiểm thử hợp lệ (Positive Test Cases)
   TC ID
   Component
   Field / Luồng nghiệp vụ
   Input Data
   Expected Result
   TC_POS_01
   Controller / Validator
   Tất cả các trường hợp lệ
   fullName: "Nguyen Van A"

phone: "0912345678"

email: "vana@gmail.com"

citizenId: "001096012345"
Dữ liệu hợp lệ, Validator không báo lỗi, chuyển tiếp sang Service.
TC_POS_02
Service / Database
Đăng ký tài khoản mới
Thông tin hợp lệ + Chưa từng tồn tại trong hệ thống.
Trả về HTTP Status 201 (Created), sinh mã accountId và accountNumber ngẫu nhiên, status là "PENDING".

2. Kịch bản kiểm thử lỗi dữ liệu (Negative Test Cases)
   TC ID
   Component
   Field / Luồng nghiệp vụ
   Input Data
   Expected Result
   TC_NEG_01
   Validator
   fullName chứa ký tự số
   fullName: "Nguyen Van 123"
   Báo lỗi: "Tên không được chứa số hoặc ký tự đặc biệt".
   TC_NEG_02
   Validator
   phone sai định dạng nhà mạng
   phone: "0123456789" (Đầu số cũ)
   Báo lỗi: "Số điện thoại không đúng định dạng Việt Nam".
   TC_NEG_03
   Validator
   email thiếu ký tự @
   email: "vuanhgmail.com"
   Báo lỗi: "Email không đúng định dạng".
   TC_NEG_04
   Validator
   citizenId chứa ký tự chữ
   citizenId: "001096ABC123"
   Báo lỗi: "Số CCCD phải bao gồm đúng 12 ký tự số".
   TC_NEG_05
   Service / Biz Rules
   Trùng Số CCCD (CitizenId)
   citizenId đã tồn tại trong DB.
   Hệ thống ném ra RuntimeException với thông báo: "Số CCCD này đã được sử dụng...".
   TC_NEG_06
   Service / Biz Rules
   Trùng Số điện thoại (Phone)
   phone đã tồn tại trong DB.
   Hệ thống ném ra RuntimeException với thông báo: "Số điện thoại này đã gắn liền...".

3. Kịch bản kiểm thử giá trị biên (Boundary Test Cases)
   TC ID
   Component
   Field / Luồng nghiệp vụ
   Input Data
   Expected Result
   TC_BOU_01
   Validator
   citizenId ngắn hơn 12 số
   citizenId: "001096123" (9 số)
   Báo lỗi định dạng (Yêu cầu đúng 12 số).
   TC_BOU_02
   Validator
   citizenId dài hơn 12 số
   citizenId: "0010961234567" (13 số)
   Báo lỗi định dạng (Yêu cầu đúng 12 số).
   TC_BOU_03
   Validator
   Để trống dữ liệu bắt buộc
