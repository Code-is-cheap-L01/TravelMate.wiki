# User Flow Diagrams

Tài liệu mô tả luồng thao tác của người dùng (User Flow) cho các tính năng cốt lõi trong ứng dụng **TravelMate**.

---

## 1. Feature 1: Đăng nhập & Xác thực (Authentication)

### 🗺️ Sơ đồ luồng (User Flow Diagram)
```mermaid
graph TD
    classDef startEnd fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#bbf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ff9,stroke:#333,stroke-width:1px;

    A([Mở ứng dụng TravelMate]) --> B{Kiểm tra trạng thái phiên đăng nhập}:::decision
    B -->|Đã có Token hợp lệ| C([Chuyển thẳng đến màn hình Trang chủ Home]):::startEnd
    B -->|Chưa đăng nhập / Hết hạn| D[Hiển thị màn hình Chào mừng & Đăng nhập]:::process
    D --> E[Chọn phương thức: Email/Password, Google SSO hoặc Apple SSO]:::process
    E --> F{Xác thực thông tin hợp lệ?}:::decision
    F -->|Sai thông tin / Thất bại| D
    F -->|Thành công| G[(Lưu Token xác thực vào thiết bị)]:::process
    G --> C
```

📝 **Mô tả chi tiết các bước (Step-by-step):**
**Khởi động ứng dụng**: Người dùng mở app TravelMate, hệ thống tự động kiểm tra trạng thái token lưu trong bộ nhớ cục bộ.

**Kiểm tra phiên làm việc**:

Nếu token còn hạn, người dùng được đưa thẳng vào Trang chủ (Home).

Nếu chưa đăng nhập hoặc token hết hạn, hệ thống chuyển đến màn hình Đăng nhập / Đăng ký.

**Chọn phương thức xác thực**: Người dùng chọn đăng nhập bằng Email/Password truyền thống hoặc sử dụng tài khoản liên kết (Google SSO / Apple SSO).

**Xác thực & Lưu trữ**: Backend kiểm tra thông tin. Nếu hợp lệ, hệ thống cấp phát Token, lưu vào thiết bị và điều hướng người dùng vào màn hình chính.