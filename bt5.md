1.Bối cảnh 
Hệ thống LMS quản lý dữ liệu nhạy cảm bao gồm thông tin cá nhân , điểm số , tài liệu học thuật . Với 4 nhóm (Student,Teacher,Training Manager,Admin),hệ thống cần áp dụng nguyên tắc Đặc quyền tối thiểu (Least Privilege) và xác thực đa lớp (Defense in Depth)


2. Đề xuất Chính sách Xác thực và Bảo mật 
2.1 Chính sách mật khẩu (Password Policy)
Mật khẩu là chốt chặn đầu tiên , cần tuân thủ các quy tắc sau : 
Độ dài tối thiểu: 8 ký tự đối với Sinh viên/ Giảng viên ; 12 ký tự đối với quản lý/Admin 
Độ phức tạp : Phải chứa ít nhất 1 chữ hoa , 1 chữ thường , 1 chữ thường,1 chữ số và 1 ký tự đặc biệt 
Lịch sử mật khẩu : Không cho phép sử dụng lại 3 mật khẩu gần nhất để tránh tình trạng đổi mật khẩu xoay v
2.2 Chính sách Access Token (JWT Policy). 
JWT là cơ chế xác thực phi trạng thái (stateless),do đó cần quy định chặt chẽ: 

Thời gian tồn tại : Access Token chỉ có thời gian hạn ngắn (15-30 phút) để giam thiểu rủi ro nếu bị lộ . Sử dụng thêm refresh token (thời gian 7 ngày ) để cấp lại access token mới mà không bắt người dùng đăng nhập lại liên tục . 

Payload (Thông tin được lưu): Chỉ lưu các thông tin dùng để để định danh và phân quyền : user_id,role,email,exp(thời gian hết hạn)và jti(JWT ID - mã định danh duy nhất  Token)
Payload (Tuyệt đối KHÔNG lưu): Mật khẩu (plaintext hay hash), số điện thoại, căn cước công dân, hoặc bất kỳ dữ liệu nhạy cảm (PII) nào khác.Xử lý khi Access Token hết hạn: Client sẽ tự động dùng Refresh Token gọi API /auth/refresh để lấy Access Token mới. Nếu Refresh Token cũng hết hạn, hệ thống yêu cầu đăng nhập lại.Xử lý khi tài khoản bị khóa nhưng Token còn hạn:Sử dụng cơ chế Token Blacklist (Danh sách đen) kết hợp với Redis. Khi tài khoản bị khóa hoặc đăng xuất, hệ thống sẽ đẩy jti (JWT ID) của token đó vào Redis.Mỗi lần có request đến, Middleware sẽ kiểm tra nhanh xem token này có nằm trong Blacklist hay không trước khi cho phép truy cập.2.3. Chính sách đăng nhậpLịch sử đăng nhập: Lưu lại toàn bộ nhật ký (Log) bao gồm: IP, Trình duyệt/Thiết bị (User-Agent), thời gian, và kết quả (Thành công/Thất bại).Cảnh báo thiết bị lạ (Yêu cầu sáng tạo): Nếu phát hiện đăng nhập từ một địa chỉ IP hoặc thiết bị chưa từng được sử dụng, hệ thống sẽ gửi Email cảnh báo cho người dùng kèm nút "Khóa tài khoản khẩn cấp".Xác thực 2 lớp (2FA - Yêu cầu sáng tạo): Bắt buộc kích hoạt 2FA (qua Email hoặc Google Authenticator) đối với các tài khoản có đặc quyền cao như Admin và Training Manager.3. Chính sách phân quyền (Role-Based Access Control)Chức năngStudentTeacherTraining ManagerAdminXem thông tin cá nhânCóCóCóCóXem điểm cá nhânCóKhôngCóCóNhập điểm / Sửa điểmKhôngCó (Chỉ lớp mình dạy)CóCóQuản lý tài khoảnKhôngKhôngHạn chế (Chỉ SV/GV)Có (Toàn quyền)Quản lý khóa họcKhôngKhôngCóCóXem nhật ký bảo mậtKhôngKhôngKhôngCóLưu ý: Giảng viên (Teacher) không có nhu cầu xem điểm cá nhân của chính họ trên hệ thống LMS (vì họ là người dạy), họ chỉ xem và nhập điểm cho sinh viên của lớp mình phụ trách.4. Sơ đồ luồng xác thực an toànDưới đây là luồng xử lý đăng nhập, có kết hợp các tính năng bảo mật nâng cao (CAPTCHA, Blacklist):Plaintext[Client] Người dùng nhập Email & Mật khẩu
        ↓
[Server] Kiểm tra số lần đăng nhập sai (Nếu > 3 lần -> Bắt buộc giải CAPTCHA)
        ↓
[Server] Truy vấn CSDL tìm kiếm Email
        ↓
[Server] Kiểm tra trạng thái tài khoản (Có đang bị khóa không?)
        ↓
[Server] Kiểm tra mật khẩu bằng Bcrypt (bcrypt.checkpw)
        ↓
[Server] (Optional) Nếu là Admin/Manager -> Yêu cầu nhập mã OTP (2FA)
        ↓
[Server] Sinh Access Token (15 phút) & Refresh Token (7 ngày)
        ↓
[Server] Ghi Log đăng nhập (IP, Thiết bị) -> Gửi Email nếu là thiết bị lạ
        ↓
[Client] Lưu Access Token vào RAM/Memory, lưu Refresh Token vào HttpOnly Cookie
        ↓
[Client] Gửi Access Token trong Header (Authorization: Bearer <token>) cho các Request sau
        ↓
[Server] Middleware: Xác thực chữ ký JWT + Kiểm tra Token có nằm trong Blacklist (Redis) không?
        ↓
[Server] Cho phép hoặc từ chối truy cập API
