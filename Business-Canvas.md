# Business Model Canvas & UVP

## 1. Business Model Canvas (BMC)

| <div align="center"><strong>Problem</strong></div> | <div align="center"><strong>Solution</strong></div> | <div align="center"><strong>Value</strong></div> |
|---|---|---|
| - Dùng phân mảnh nhiều app<br>- Tin nhắn bị trôi, gõ lại địa điểm nhiều lần<br>- Quên ghi chi phí nhỏ, ngại đòi nợ, cãi vã | - Chu trình "All-in-one Contextual Loop"<br>- Lịch trình real-time & Live Trip Mode 1-chạm<br>- Ghi chi phí ngữ cảnh & quyết toán | - UVP: Điều hành chuyến đi khép kín liền mạch<br>- Thao tác 10–15s ngoài đường, quyết toán < 3 phút<br>- Triệt tiêu thất thoát quỹ, giảm áp lực trưởng đoàn |
| <div align="center"><strong>Customer/User</strong></div> | <div align="center"><strong>Advantage</strong></div> | <div align="center"><strong>Metrics</strong></div> |
| - Nhóm 3–8 bạn trẻ du lịch tự túc 2–4 ngày<br>- Bối cảnh di chuyển ngoài đường, thao tác 1 tay<br>- Trưởng đoàn và toàn bộ các thành viên | - Dữ liệu tập trung 1 Data Entity duy nhất<br>- Tận dụng GPS/Geofence & kiến trúc Offline-First<br>- Thuật toán tối ưu nợ ròng khó sao chép | - Nhập chi phí < 10s, quyết toán dứt điểm < 3 phút<br>- Tỷ lệ hoàn thành chặng > 90%, ghi chi phí > 80%<br>- Phản hồi Offline 0ms, đồng bộ real-time < 1s |
| <div align="center"><strong>Channels</strong></div> | <div align="center"><strong>Cost</strong></div> | <div align="center"><strong>Revenue</strong></div> |
| - Mobile App (.apk / .ipa)<br>- App Store / Google Play<br>- Cộng đồng sinh viên<br>- Social Media / Mạng xã hội | - Chi phí phát triển & bảo trì phần mềm<br>- Hạ tầng Server, Database & Realtime Sync<br>- Chi phí tích hợp API<br>- Cloud Storage | - Mô hình Freemium<br>- Gói Premium <br>- Hoa hồng Partnership |

---

## 2. Mối Liên Kết Giữa Các Khối Trong Bảng

Bảng mô hình của TravelMate liên kết chặt chẽ qua 3 trục chính:

### 2.1. Problem - Customer - Channels
Sự phân mảnh công cụ và nỗi sợ quên tiền, ngại đòi nợ xuất phát từ các nhóm bạn trẻ đi chơi chung từ 3 đến 8 người. Vì đi theo nhóm nên cách tiếp cận tốt nhất là lan truyền tự nhiên: Trưởng đoàn tạo chuyến đi rồi gửi link hoặc mã QR cho các bạn cùng phòng vào xem lịch trình và chia tiền. Nhờ đó app tiếp cận được ngay các thành viên mới mà không tốn tiền quảng cáo.

### 2.2. Solution - Advantage - Cost
Để giải quyết bài toán thao tác dưới 10 giây ngoài đường, TravelMate tận dụng tối đa phần cứng di động với định vị, liên kết mở app bản đồ 1 chạm và bộ nhớ nội bộ chạy ngoại tuyến. Việc tính toán bù trừ nợ và lưu hóa đơn được xử lý trực tiếp ngay trên điện thoại của người dùng, giúp giảm tải tối đa cho máy chủ backend và giữ chi phí vận hành ở mức rất thấp, hoàn toàn vừa vặn với nguồn lực của nhóm sinh viên.

### 2.3. Value - Metrics - Revenue
Giá trị lớn nhất của TravelMate là tiết kiệm thời gian ngoài thực địa và giải quyết dứt điểm nợ nần trong 3 phút. Các chỉ số đo lường tập trung chứng minh hai cam kết này: trên 80% khoản chi được ghi tại chỗ và thời gian chốt nợ dưới 3 phút. Khi app làm hài lòng người dùng và tạo được thói quen sử dụng, việc kiếm doanh thu sau này từ hoa hồng dịch vụ du lịch hoặc tính năng nâng cao mới thực sự khả thi.

---

## 3. Giá Trị Cốt Lõi Khác Biệt

> **TravelMate gom trọn chuyến đi nhóm vào một ứng dụng: Lịch trình liền mạch - Chi tiêu minh bạch - Quyết toán tức thì.**

### 4 điểm khác biệt rõ ràng nhất
1. **Một màn hình chung duy nhất:** Cả nhóm cùng nhìn vào một lịch trình trực tiếp, xóa bỏ hoàn toàn cảnh hỏi đi hỏi lại đi đâu tiếp.
2. **Dẫn đường 1 chạm ngoài đường:** Bấm một nút mở thẳng tọa độ quán trên Google Maps, không phải tấp xe vào lề gõ lại tên quán khi đang chạy xe.
3. **Ghi hóa đơn điền sẵn dưới 10 giây:** Vừa rời quán là app tự lấy tên quán và tên người ăn, thủ quỹ chỉ việc gõ số tiền rồi bấm lưu.
4. **Quyết toán nợ bằng mã VietQR:** Tự động triệt tiêu các khoản nợ lòng vòng, bấm vào là hiện ngay mã QR ngân hàng chuẩn số tiền để quét trả nợ trong vài giây.