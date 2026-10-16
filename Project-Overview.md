# Project Overview

## 1. Tên dự án

> **TravelMate**

## 2. Slogan

> *"Lịch trình liền mạch - Chi tiêu minh bạch - Trọn vẹn chuyến đi"*

## 3. Mục đích và mục tiêu dự án

### Mục đích

- **Giải quyết sự đứt gãy thông tin trong du lịch nhóm tự túc**: Hiện nay, các nhóm bạn trẻ (từ 3–8 người) khi đi du lịch phải dùng song song 3 ứng dụng riêng rẽ (App chat, Google Maps và App tính tiền). Việc này dẫn đến hiện tượng trôi tin nhắn lịch trình, phải nhập liệu gõ lại thông tin địa điểm nhiều lần và lãng quên các khoản chi nhỏ phát sinh
- **Tối ưu hóa cho môi trường thực địa di động**: TravelMate ra đời nhằm cung cấp giải pháp **"All-in-one Contextual Loop"** - một hệ thống điều hành chuyến đi thời gian thực khép kín, kết nối liền mạch giữa **Lịch trình**, **Ngữ cảnh vị trí thực địa** và **Quyết toán chi phí**
- **Thiết kế tương tác nhanh chóng**: Ứng dụng giúp người dùng thao tác 1-chạm cực nhanh bằng một tay khi đang di chuyển ngoài đường, đồng thời vận hành ổn định ngay cả trong điều kiện kết nối 4G/5G chập chờn nhờ kiến trúc **Offline-First**

### Mục tiêu dự án

- **Mục tiêu 1 (Mô-đun Lịch trình cộng tác)**: Xây dựng bộ công cụ lập lịch trình nhóm theo thời gian thực (Collaborative Itinerary Engine), cho phép các thành viên cùng kéo-thả sắp xếp chặng dừng và đồng bộ dữ liệu tức thì giữa các thiết bị
- **Mục tiêu 2 (Mô-đun Dẫn dắt thông minh - Live Trip Mode)**: Tự động chuyển đổi giao diện khi chuyến đi bắt đầu, hiển thị tập trung thẻ điểm đến tiếp theo (Next Stop) và tích hợp phím tắt điều hướng 1-chạm mở trực tiếp Google Maps với tọa độ đính kèm
- **Mục tiêu 3 (Mô-đun Chi tiêu ngữ cảnh &amp; Quyết toán)**: Tự động gợi ý điền sẵn tên địa điểm vừa ghé thăm và danh sách thành viên tham gia để ghi nhận chi phí dưới 10 giây; áp dụng thuật toán tối ưu hóa công nợ để triệt tiêu nợ chéo và xuất mã VietQR thanh toán nhanh cuối chuyến
- **Mục tiêu 4 (Khả năng vận hành ngoại tuyến)**: Đảm bảo toàn bộ tính năng cốt lõi (xem lộ trình, ghi chi tiêu) hoạt động thông suốt khi mất sóng mạng thông qua cơ sở dữ liệu cục bộ và tự động đồng bộ ngầm khi có Internet trở lại

## 4. Lý Do Chọn Nền Tảng Di Động (Mobile-Native Product Rationale)

TravelMate tận dụng tối đa các cảm biến phần cứng và năng lực cốt lõi của hệ điều hành di động mà nền tảng Web/Desktop không thể đáp ứng trong bối cảnh thực địa:

- **GPS & Định vị ngữ cảnh (Geofencing & Location Awareness):** Tự động phát hiện khi nhóm đến/rời khỏi tọa độ điểm hẹn, lập tức đưa chặng tiếp theo (*Next Activity*) lên tâm điểm giao diện.
- **Tương tác chạm một bước (One-Tap Interaction under 10s):** Tận dụng cử chỉ (*gestures*) và thông báo tương tác nhanh. Chỉ với một lần chạm để xác nhận "Đã đến" hoặc "Rời điểm", ứng dụng tự động mở *bottom sheet* điền sẵn tên quán ăn và danh sách thành viên hiện diện.
- **Thông báo đẩy thời gian thực (Reactive Push Notifications):** Nhắc nhở lịch trình trước 15 phút, phát thông báo khẩn khi có sự thay đổi đột xuất trong lịch trình.
- **Kiến trúc ngoại tuyến (Offline-First Architecture):** Sử dụng Local Database (Room DB/SQLite) cho phép truy cập toàn bộ lộ trình và ghi nhận chi phí ngay cả khi mất sóng giữa đèo, tự động đồng bộ ngầm khi tái kết nối Internet.

---

## 5. Các Giả Định Cốt Lõi (Critical Assumptions)

### 5.1. Danh sách giả định quan trọng

1. **Giả định 1 (Hành vi ghi chép chi phí):** Người dùng sẽ sẵn sàng ghi nhận khoản chi ngay tại điểm dừng nếu thao tác dưới 10 giây và thông tin địa điểm, thành viên đã được điền sẵn (*pre-filled*).

2. **Giả định 2 (Tính tham gia của nhóm):** Tất cả các thành viên trong nhóm bạn đều sẵn lòng tải app và mở app khi có thông báo để xem lịch trình/tiền nợ.

3. **Giả định 3 (Giảm áp lực cho Trưởng đoàn):** Việc tự động hiển thị thẻ *Next Stop* kèm nút gọi Google Maps chỉ với một lần chạm (*1-tap*) sẽ giảm trên 70% số câu hỏi "Bây giờ đi đâu tiếp?" từ các thành viên.

### 5.2. Giả định trọng tâm cần kiểm chứng (Primary Critical Assumption)

- **Giả định sinh tử:** "Người dùng sẵn lòng ghi nhận khoản chi ngay tại chỗ nếu biểu mẫu nhập liệu tự động điền sẵn ngữ cảnh và có thể hoàn thành trong dưới 10 giây."

- **Lý do chọn:** Nếu người dùng vẫn trì hoãn ghi sổ đến cuối ngày, chu trình khép kín (*Contextual Loop*) sẽ bị gián đoạn, dẫn đến thất thoát dữ liệu như các phương pháp cũ.
