# Bài 2: Tối Ưu Hóa Prompt Đặc Tả Yêu Cầu Chức Năng

## Mục tiêu

Thiết kế một prompt hoàn chỉnh theo cấu trúc 5 thành phần (Vai trò, Mục tiêu, Ngữ cảnh, Ràng buộc, Định dạng) để yêu cầu AI sinh tài liệu Functional Requirements cho module Authentication của dự án Shop AI, đồng thời xử lý đầy đủ các trường hợp ngoại lệ (Edge Cases).

---

## Lần chạy 1

### Prompt gửi cho AI

```text
Bạn là Senior Business Analyst (BA) và System Analyst (SA) với hơn 10 năm kinh nghiệm trong việc xây dựng tài liệu Software Requirements Specification (SRS) cho các hệ thống thương mại điện tử.

# Vai trò (Role)

Bạn là chuyên gia phân tích nghiệp vụ, chịu trách nhiệm xây dựng tài liệu Functional Requirements cho module Authentication của dự án Shop AI.

# Mục tiêu (Objective)

Hãy xây dựng tài liệu Functional Requirements hoàn chỉnh cho chức năng Đăng nhập (Login).

Tài liệu phải mô tả đầy đủ quy trình đăng nhập của hệ thống sử dụng:

- JWT Authentication
- Role-Based Access Control (RBAC)

# Ngữ cảnh (Context)

Shop AI là hệ thống thương mại điện tử.

Người dùng đăng nhập bằng Email và Password.

Sau khi đăng nhập thành công, hệ thống sẽ:

- Xác thực thông tin đăng nhập.
- Sinh Access Token (JWT).
- Sinh Refresh Token.
- Lấy Role của người dùng.
- Áp dụng cơ chế phân quyền RBAC.
- Cho phép người dùng sử dụng Access Token để truy cập các API được cấp quyền.

# Ràng buộc (Constraints)

Tài liệu phải bao gồm đầy đủ các mục sau:

- Functional Overview
- Actors
- Preconditions
- Trigger
- Main Flow
- Business Rules
- Validation Rules
- Security Requirements
- Exception Flows
- Postconditions

BẮT BUỘC mô tả chi tiết cách hệ thống xử lý các trường hợp sau:

1. Người dùng nhập sai mật khẩu quá 5 lần.
2. Token JWT hết hạn (Expired) trong khi người dùng vẫn đang sử dụng hệ thống.
3. Người dùng có tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.

Đối với mỗi trường hợp ngoại lệ phải mô tả đầy đủ:

- Điều kiện xảy ra.
- Hệ thống xử lý như thế nào.
- Thông báo trả về.
- HTTP Status Code.
- Hành động tiếp theo của người dùng.

Không được bỏ sót bất kỳ trường hợp nào.

# Định dạng (Output Format)

Xuất kết quả dưới dạng tài liệu Functional Requirements chuẩn SRS bằng Markdown với các tiêu đề rõ ràng, sử dụng danh sách gạch đầu dòng khi cần thiết.
```

### AI Response (Phản hồi của AI)

```text
# Functional Requirements – Authentication Module (Login)

## 1. Functional Overview

Chức năng Login cho phép người dùng xác thực tài khoản bằng Email và Password. Sau khi xác thực thành công, hệ thống cấp Access Token (JWT), Refresh Token và áp dụng cơ chế phân quyền RBAC để xác định quyền truy cập của người dùng đối với các chức năng trong hệ thống.

---

## 2. Actors

- Customer
- Admin
- Staff
- Authentication Service

---

## 3. Preconditions

- Người dùng đã đăng ký tài khoản.
- Tài khoản tồn tại trong cơ sở dữ liệu.
- Hệ thống Authentication hoạt động bình thường.
- Database và JWT Service hoạt động ổn định.

---

## 4. Trigger

Người dùng nhấn nút "Đăng nhập".

---

## 5. Main Flow

Bước 1:
Người dùng nhập Email và Password.

Bước 2:
Hệ thống kiểm tra dữ liệu đầu vào.

Bước 3:
Tìm kiếm tài khoản theo Email.

Bước 4:
Kiểm tra trạng thái tài khoản.

Bước 5:
Xác thực Password.

Bước 6:
Nếu thông tin hợp lệ:

- Sinh Access Token (JWT).
- Sinh Refresh Token.
- Lấy Role của người dùng.
- Gán quyền theo RBAC.

Bước 7:
Trả về thông tin người dùng cùng Access Token và Refresh Token.

---

## 6. Business Rules

- Email phải là duy nhất.
- Password được mã hóa bằng BCrypt.
- Access Token có thời gian hết hạn.
- Refresh Token được sử dụng để cấp Access Token mới.
- Người dùng chỉ được truy cập các chức năng đúng với Role của mình.
- Mọi yêu cầu truy cập API đều phải được xác thực bằng JWT.

---

## 7. Validation Rules

- Email không được để trống.
- Password không được để trống.
- Email phải đúng định dạng.
- Password phải khớp với dữ liệu đã mã hóa trong cơ sở dữ liệu.

---

## 8. Security Requirements

- Password được mã hóa bằng BCrypt.
- JWT được ký bằng Secret Key.
- JWT có thời gian hết hạn.
- Refresh Token được lưu và kiểm tra khi cấp lại Access Token.
- RBAC được kiểm tra trước khi truy cập tài nguyên.
- Ghi log các lần đăng nhập thất bại.

---

## 9. Exception Flows

### Exception 1: Người dùng nhập sai mật khẩu quá 5 lần

Điều kiện:

Người dùng nhập sai Password liên tiếp quá 5 lần.

Hệ thống xử lý:

- Tăng bộ đếm số lần đăng nhập sai.
- Khóa tạm thời tài khoản.
- Ghi log bảo mật.
- Không cho phép đăng nhập tiếp.

Thông báo:

"Tài khoản đã bị khóa tạm thời do đăng nhập sai quá 5 lần."

HTTP Status Code:

423 Locked

Hành động tiếp theo:

Người dùng chờ hết thời gian khóa hoặc liên hệ quản trị viên.

---

### Exception 2: JWT Token hết hạn

Điều kiện:

Access Token hết hạn trong khi người dùng vẫn đang sử dụng hệ thống.

Hệ thống xử lý:

- Từ chối Access Token hiện tại.
- Kiểm tra Refresh Token.
- Nếu Refresh Token còn hiệu lực thì cấp Access Token mới.
- Nếu Refresh Token cũng hết hạn thì yêu cầu người dùng đăng nhập lại.

Thông báo:

"JWT Token has expired."

HTTP Status Code:

401 Unauthorized

Hành động tiếp theo:

Người dùng sử dụng Refresh Token hoặc đăng nhập lại.

---

### Exception 3: Tài khoản ở trạng thái Inactive

Điều kiện:

Người dùng có tài khoản ở trạng thái Inactive.

Hệ thống xử lý:

- Từ chối đăng nhập.
- Không sinh Access Token.
- Không sinh Refresh Token.
- Ghi log bảo mật.

Thông báo:

"Tài khoản đã bị khóa hoặc chưa được kích hoạt."

HTTP Status Code:

403 Forbidden

Hành động tiếp theo:

Người dùng liên hệ quản trị viên để kích hoạt tài khoản.

---

## 10. Postconditions

### Đăng nhập thành công

- Người dùng nhận Access Token.
- Người dùng nhận Refresh Token.
- Hệ thống lưu thông tin đăng nhập.
- Người dùng được cấp quyền theo Role.

### Đăng nhập thất bại

- Không sinh Token.
- Không tạo Session.
- Ghi log nếu phát hiện hành vi bất thường.
```

---

## Kết luận

- Prompt đã được thiết kế theo đầy đủ 5 thành phần:
  - Vai trò (Role)
  - Mục tiêu (Objective)
  - Ngữ cảnh (Context)
  - Ràng buộc (Constraints)
  - Định dạng (Output Format)

- Prompt đã yêu cầu AI xử lý đầy đủ 3 trường hợp ngoại lệ:
  1. Người dùng nhập sai mật khẩu quá 5 lần.
  2. Token JWT hết hạn trong khi đang sử dụng hệ thống.
  3. Tài khoản ở trạng thái Inactive nhưng vẫn cố gắng đăng nhập.

- AI đã sinh tài liệu Functional Requirements theo đúng định dạng SRS và đáp ứng đầy đủ các yêu cầu của đề bài.