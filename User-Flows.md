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

📝 Mô tả chi tiết các bước (Step-by-step):
Khởi tạo: Người dùng mở ứng dụng TravelMate, tại màn hình Trang chủ (Home) nhấn vào nút + Tạo chuyến đi mới.

Nhập thông tin cơ bản: Điền tên chuyến đi, mô tả ngắn gọn, chọn ảnh nền (cover photo) và xác định thời gian (ngày bắt đầu - ngày kết thúc).

Thêm thành viên: Mời các thành viên khác trong nhóm cùng tham gia chuyến đi.

Xác thực & Lưu trữ: Hệ thống kiểm tra tính hợp lệ của dữ liệu. Nếu hợp lệ, thông tin được lưu trữ xuống cơ sở dữ liệu PostgreSQL Backend.

Hoàn tất: Ứng dụng tự động điều hướng người dùng chuyển thẳng vào màn hình Chi tiết Chuyến đi để bắt đầu lên kế hoạch.

2. Feature 2: Lập lịch trình (Itinerary Planning)
🗺️ Sơ đồ luồng (User Flow Diagram)

graph TD
    classDef startEnd fill:#f9f,stroke:#333,stroke-width:2px;
    classDef process fill:#bbf,stroke:#333,stroke-width:1px;
    classDef decision fill:#ff9,stroke:#333,stroke-width:1px;

    AA([Truy cập Chi tiết Chuyến đi]) -->|Chọn Tab Itinerary| BB[Hiển thị danh sách các Ngày trong chuyến đi]:::process
    BB --> CC[Chọn một ngày cụ thể: Day 1, Day 2,...]:::process
    CC --> DD{Lựa chọn thao tác của người dùng?}:::decision
    DD -->|Thêm hoạt động mới| EE[Nhập: Tên, Địa điểm, Thời gian, Chi phí, Ghi chú]:::process
    EE --> FF[Lưu vào cơ sở dữ liệu lịch trình]:::process
    DD --> GG[Sắp xếp lại thứ tự hoạt động]:::process
    GG --> HH[Kéo - thả Drag & Drop thay đổi mốc thời gian]:::process
    FF --> II([Đồng bộ Realtime hiển thị trực tiếp lên giao diện nhóm]):::startEnd
    HH --> II

📝 Mô tả chi tiết các bước (Step-by-step):
Truy cập lịch trình: Từ màn hình chi tiết chuyến đi, người dùng chuyển sang tab Itinerary.

Chọn ngày cụ thể: Hệ thống hiển thị danh sách các ngày theo timeline, người dùng chọn ngày cần lên lịch (Day 1, Day 2,...).

Thêm hoặc sắp xếp hoạt động:

Thêm mới: Nhập thông tin chi tiết bao gồm tên hoạt động, địa điểm, mốc thời gian, chi phí dự kiến và ghi chú.

Sắp xếp: Sử dụng tính năng kéo-thả (Drag & Drop) để thay đổi thứ tự các mốc thời gian trong ngày một cách trực quan.

Đồng bộ thời gian thực: Mọi thay đổi được hệ thống lưu lại và đồng bộ realtime tức thì đến thiết bị của toàn bộ các thành viên trong nhóm.