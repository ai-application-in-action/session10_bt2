1. Nội dung Prompt tối ưu (Cấu trúc 5 thành phần + 3 Edge Cases)
Markdown
[Vai trò]
Bạn là một Business Analyst kiêm Solution Architect có nhiều năm kinh nghiệm thiết kế hệ thống phần mềm bảo mật cao.

[Bối cảnh]
Chúng tôi đang xây dựng Module Authentication cho dự án "Shop AI". Hệ thống áp dụng chuẩn bảo mật JWT (JSON Web Token) để xác thực và phân quyền RBAC (Role-Based Access Control) để ủy quyền người dùng.

[Mục tiêu]
Hãy viết tài liệu Đặc tả Yêu cầu Chức năng (Functional Requirements) cho tính năng "Đăng nhập" (Login) của dự án Shop AI. Tài liệu cần chi tiết, logic và đảm bảo tính bảo mật chặt chẽ.

[Ràng buộc & Kịch bản ngoại lệ (Edge Cases)]
Tài liệu bắt buộc phải đặc tả chi tiết và đưa ra giải pháp xử lý triệt để cho 3 trường hợp ngoại lệ sau:
1. Người dùng nhập sai mật khẩu quá 5 lần liên tiếp: Hệ thống khóa tài khoản tạm thời trong 15 phút, gửi email cảnh báo bảo mật, ghi nhận log và từ chối các lượt thử tiếp theo trong thời gian khóa.
2. Token JWT hết hạn (expired) trong lúc phiên làm việc đang diễn ra: Đặc tả cơ chế sử dụng Refresh Token để tự động cấp mới Access Token mà không làm gián đoạn trải nghiệm người dùng, hoặc điều hướng về trang đăng nhập kèm thông báo lỗi rõ ràng nếu cả Refresh Token cũng hết hạn.
3. Tài khoản người dùng ở trạng thái khóa (Inactive) nhưng cố tình đăng nhập: Hệ thống từ chối đăng nhập ngay lập tức, trả về thông báo lỗi thích hợp (không làm lộ lý do bảo mật cụ thể nếu cần, ví dụ: "Tài khoản hoặc mật khẩu không chính xác hoặc tài khoản đã bị vô hiệu hóa") và ghi nhận log hệ thống.

[Định dạng đầu ra]
Kết quả trả về định dạng Markdown chuyên nghiệp gồm các mục:
1. Tổng quan tính năng (Overview)
2. Luồng xử lý chính (Main Flow)
3. Luồng xử lý ngoại lệ (Exception Flows/Edge Cases cho 3 trường hợp trên)
4. Phản hồi API (API Response mẫu dưới dạng JSON)
2. Tài liệu Functional Requirements do AI sinh ra
Markdown
# ĐẶC TẢ YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)
## TÍNH NĂNG: ĐĂNG NHẬP (LOGIN MODULE) - DỰ ÁN SHOP AI

### 1. Tổng quan tính năng (Overview)
* **Mô tả:** Cho phép người dùng xác thực danh tính vào hệ thống Shop AI bằng Email và Mật khẩu. Hệ thống sẽ cấp quyền truy cập dựa trên JWT (Access Token & Refresh Token) và phân quyền chức năng theo vai trò người dùng (RBAC).
* **Đối tượng sử dụng:** Tất cả người dùng đã đăng ký tài khoản trên Shop AI.
* **Tiền điều kiện (Pre-conditions):** Người dùng đã có tài khoản tồn tại trong cơ sở dữ liệu.

---

### 2. Luồng xử lý chính (Main Flow)
1. Người dùng truy cập trang Đăng nhập và nhập thông tin gồm: `Email` và `Password`.
2. Hệ thống thực hiện kiểm tra tính hợp lệ của dữ liệu đầu vào (Validation):
   * Email đúng định dạng quy chuẩn.
   * Mật khẩu không được để trống.
3. Hệ thống tìm kiếm tài khoản theo Email:
   * Nếu tài khoản tồn tại và mật khẩu chính xác, hệ thống tiến hành kiểm tra trạng thái tài khoản (phải ở trạng thái `Active`).
4. Hệ thống tiến hành tạo cặp mã xác thực:
   * **Access Token (JWT):** Chứa thông tin User ID, Email, và danh sách Quyền/Vai trò (Roles/Permissions) theo mô hình RBAC. Thời gian hết hạn (TTL): 15 phút.
   * **Refresh Token:** Lưu trữ bảo mật ở HTTP-only Cookie hoặc Database phía Backend. Thời gian hết hạn: 7 ngày.
5. Hệ thống trả về trạng thái thành công HTTP 200 OK cùng cặp Token và điều hướng người dùng tới trang Dashboard tương ứng với vai trò của họ.

---

### 3. Luồng xử lý ngoại lệ (Exception Flows / Edge Cases)

#### EX-01: Người dùng nhập sai mật khẩu quá 5 lần liên tiếp (Brute Force Protection)
* **Kịch bản:** Người dùng nhập đúng Email nhưng sai mật khẩu.
* **Xử lý:**
  1. Mỗi lần đăng nhập thất bại, hệ thống tăng biến đếm `login_attempts` trong bộ nhớ đệm (Redis) thêm 1 đơn vị.
  2. Khi `login_attempts` đạt mức 5:
     * Trạng thái tài khoản chuyển sang tạm khóa trong vòng 15 phút.
     * Hệ thống gửi một email cảnh báo bảo mật đến hòm thư của người dùng thông báo về việc phát hiện hành vi đăng nhập bất thường kèm link hướng dẫn mở khóa thủ công (nếu có).
     * Hệ thống ghi log hệ thống (System Log) loại `SECURITY_WARN` chứa thông tin IP và User-Agent thực hiện yêu cầu.
     * Từ chối toàn bộ các yêu cầu đăng nhập tiếp theo của tài khoản này trong 15 phút tiếp theo và trả về mã lỗi HTTP 423 Locked.

#### EX-02: Token JWT hết hạn trong lúc phiên làm việc đang diễn ra (Token Expiration & Rotation)
* **Kịch bản:** Người dùng đang thao tác trên hệ thống thì Access Token (hạn 15 phút) hết hạn.
* **Xử lý:**
  1. Client gửi yêu cầu API kèm Access Token đã hết hạn. Hệ thống trả về lỗi HTTP 401 Unauthorized với mã lỗi nội bộ `TOKEN_EXPIRED`.
  2. Ứng dụng Client (Frontend Axios Interceptor) bắt được mã lỗi này và tự động gửi một yêu cầu ngầm (Silent Request) tới API `/api/v1/auth/refresh` mang theo `Refresh Token`.
  3. Hệ thống Backend kiểm tra tính hợp lệ của Refresh Token:
     * **Trường hợp hợp lệ:** Backend cấp lại một cặp Access Token và Refresh Token mới (áp dụng Refresh Token Rotation để đảm bảo an toàn). Client cập nhật token mới và tiếp tục thực hiện lại yêu cầu API bị gián đoạn trước đó mà không làm phiền người dùng.
     * **Trường hợp không hợp lệ/hết hạn:** Hệ thống xóa toàn bộ session, điều hướng người dùng về trang Login kèm thông báo: *"Phiên làm việc đã hết hạn. Vui lòng đăng nhập lại."*

#### EX-03: Tài khoản ở trạng thái khóa (Inactive) cố tình thực hiện đăng nhập
* **Kịch bản:** Tài khoản của người dùng đã bị quản trị viên khóa (Status: `Inactive` hoặc `Suspended`) nhưng người dùng vẫn nhập đúng Email và Mật khẩu để đăng nhập.
* **Xử lý:**
  1. Hệ thống kiểm tra thông tin Email và Mật khẩu trùng khớp thành công.
  2. Hệ thống kiểm tra trường trạng thái `status` trong Database của User. Nhận diện trạng thái là `Inactive`.
  3. Hệ thống ngay lập tức từ chối yêu cầu, không sinh JWT Token.
  4. Hệ thống trả về mã lỗi HTTP 403 Forbidden kèm thông điệp chung để bảo mật thông tin tài khoản: *"Tài khoản của bạn đã bị vô hiệu hóa. Vui lòng liên hệ quản trị viên để biết thêm chi tiết."*
  5. Ghi nhận log hệ thống loại `AUTH_FAILURE_INACTIVE` để theo dõi các truy cập cố tình từ tài khoản bị cấm.

---

### 4. Phản hồi API mẫu (API Responses)

#### Đăng nhập thành công (HTTP 200 OK)
```json
{
  "success": true,
  "message": "Đăng nhập thành công.",
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "expiresIn": 900,
    "user": {
      "id": 1024,
      "email": "user@shopai.vn",
      "roles": ["ROLE_CUSTOMER"]
    }
  }
}
Đăng nhập thất bại do tài khoản bị tạm khóa vì nhập sai > 5 lần (HTTP 423 Locked)
JSON
{
  "success": false,
  "errorCode": "ACCOUNT_TEMPORARILY_LOCKED",
  "message": "Tài khoản của bạn đã bị tạm khóa 15 phút do nhập sai mật khẩu quá 5 lần. Vui lòng kiểm tra email để biết thêm thông tin.",
  "retryAfterSeconds": 900
}
Đăng nhập thất bại do tài khoản ở trạng thái Inactive (HTTP 403 Forbidden)
JSON
{
  "success": false,
  "errorCode": "ACCOUNT_INACTIVE",
  "message": "Tài khoản của bạn đã bị vô hiệu hóa. Vui lòng liên hệ quản trị viên để hỗ trợ giải quyết."
}