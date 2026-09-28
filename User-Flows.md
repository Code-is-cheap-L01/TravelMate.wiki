# User Flow Diagrams

Tài liệu mô tả luồng thao tác của người dùng (User Flow) cho các tính năng cốt lõi trong ứng dụng **TravelMate**.

---

## 1. Feature 1: Tạo chuyến đi (Create Trip)

### 🗺️ Sơ đồ luồng (User Flow Diagram)
```mermaid
graph TD
    classDef startEnd fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#bbf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ff9,stroke:#333,stroke-width:1px;

    A([Mở App / Trang chủ Home]) -->|Nhấn nút [+ Tạo chuyến đi mới]| B[Màn hình nhập thông tin Trip]:::process
    B --> C[Nhập Tên chuyến đi, Mô tả & Chọn Ảnh Cover]:::process
    C --> D[Chọn Ngày bắt đầu & Ngày kết thúc]:::process
    D --> E[Thêm danh sách thành viên tham gia nhóm]:::process
    E --> F{Kiểm tra thông tin hợp lệ?}:::decision
    F -->|Thiếu / Sai thông tin| B
    F -->|Hợp lệ| G[Nhấn nút Lưu / Tạo chuyến đi]:::process
    G --> H[(Lưu dữ liệu vào PostgreSQL Backend)]:::process
    H --> I([Chuyển hướng đến màn hình Chi tiết Chuyến đi]):::startEnd