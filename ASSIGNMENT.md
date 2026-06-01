# Bài tập 4 - Quản lý người dùng thư viện: CustomUserDetailsService và PasswordEncoder

## Phần 1 - Phân tích logic

### 1) Vai trò của UserDetailsService
- **UserDetailsService** là điểm tích hợp chính giữa Spring Security và kho dữ liệu người dùng.
- Khi người dùng đăng nhập, Spring Security gọi `loadUserByUsername(username)` để lấy thông tin người dùng (username, password đã hash, danh sách vai trò).
- Nó chuyển dữ liệu từ database thành đối tượng `UserDetails` để Spring Security sử dụng trong quá trình xác thực và phân quyền.

### 2) Vai trò của PasswordEncoder
- **PasswordEncoder** chịu trách nhiệm mã hóa và so khớp mật khẩu.
- Khi đăng ký hoặc thay đổi mật khẩu: `encode(rawPassword)` để tạo hash an toàn lưu vào database.
- Khi đăng nhập: `matches(rawPassword, encodedPassword)` để so sánh mật khẩu người dùng nhập với hash lưu trữ.

### 3) Vì sao lưu mật khẩu plain text / dùng NoOpPasswordEncoder là cực kỳ nguy hiểm
- **Lộ toàn bộ mật khẩu khi bị rò rỉ dữ liệu**: chỉ cần lộ DB là lộ trực tiếp mật khẩu thật.
- **Tấn công credential stuffing**: người dùng thường tái sử dụng mật khẩu trên nhiều hệ thống; lộ ở đây có thể dẫn tới chiếm đoạt tài khoản ở nơi khác.
- **Không có lớp phòng vệ bổ sung**: bảo mật hạ tầng tốt vẫn không đủ nếu dữ liệu nhạy cảm lưu dưới dạng rõ ràng.
- **Không đáp ứng chuẩn tuân thủ**: nhiều tiêu chuẩn an toàn (PCI DSS, ISO 27001, OWASP) yêu cầu mật khẩu phải được hash an toàn.

### 4) Vì sao BCryptPasswordEncoder được khuyến nghị
- **Tự động salt**: mỗi mật khẩu có salt riêng, chống tấn công dùng bảng rainbow.
- **Adaptive cost**: có thể điều chỉnh độ khó (work factor) để theo kịp sức mạnh phần cứng.
- **Chống brute-force tốt hơn**: tính toán hash tốn thời gian giúp giảm hiệu quả bẻ khóa.
- **Phổ biến và đã được kiểm chứng**: được sử dụng rộng rãi trong các ứng dụng web hiện đại.

## Phần 2 - Kiến trúc và luồng xác thực

### Sơ đồ luồng (graph TD)

```mermaid
graph TD
    A[Client gửi request /login] --> B[Spring Security Filter Chain]
    B --> C[UsernamePasswordAuthenticationFilter]
    C --> D[AuthenticationManager]
    D --> E[DaoAuthenticationProvider]
    E --> F[CustomUserDetailsService.loadUserByUsername]
    F --> G[(Database: users, roles)]
    E --> H[PasswordEncoder.matches]
    H --> I[So sánh raw password với hash]
    I --> J{Hợp lệ?}
    J -- Yes --> K[Authentication Success]
    J -- No --> L[Authentication Failure]
```

### Thành phần chính trong luồng
- **Spring Security Filter Chain**: tiếp nhận và điều phối luồng xác thực.
- **UsernamePasswordAuthenticationFilter**: lấy username/password từ request.
- **AuthenticationManager**: định tuyến xác thực đến provider phù hợp.
- **DaoAuthenticationProvider**: dùng `UserDetailsService` và `PasswordEncoder` để xác thực.
- **CustomUserDetailsService**: truy xuất user/roles từ database.
- **PasswordEncoder (BCrypt)**: so khớp mật khẩu nhập với hash lưu trữ.

---

Nếu bạn muốn, mình có thể bổ sung phần cấu hình Spring Security mẫu (Java Config) và ví dụ entity `User`/`Role` để hoàn thiện bài nộp.

