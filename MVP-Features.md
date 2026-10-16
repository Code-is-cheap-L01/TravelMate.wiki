# Tính Năng Bản Phát Hành Đầu Tiên và User Stories

Tài liệu này xác định phạm vi của bản phát hành đầu tiên cho TravelMate, phân loại mức độ ưu tiên bằng ma trận Tác động - Nỗ lực, giải trình tính khả thi trong một học kỳ và xây dựng hệ thống User Stories bắt nguồn từ các vấn đề thực tế.

---

## 1. Mục Tiêu của Bản Phát Hành Đầu Tiên

Mục tiêu lớn nhất của nhóm là giúp các bạn trẻ đi du lịch tự túc có thể **vận hành chuyến đi trơn tru, không bị lạc nhịp lịch trình, ghi nhận đầy đủ chi tiêu tại chỗ dưới 10 giây và chốt nợ dứt điểm trong 3 phút**.

### Luồng giá trị cốt lõi đi qua 5 bước:
$$\text{Tạo chuyến đi và Mời bạn} \longrightarrow \text{Xem lịch trình trực tiếp} \longrightarrow \text{Mở Google Maps dẫn đường 1 chạm} \longrightarrow \text{Ghi hóa đơn điền sẵn dưới 10 giây} \longrightarrow \text{Bù trừ nợ ròng và Quét mã VietQR}$$

---

## 2. Toàn Bộ Các Tính Năng Dự Kiến

| # | Tính năng | Mô tả ngắn |
| :-: | :--- | :--- |
| **1** | **Lịch Trình Cộng Tác** | Cả nhóm cùng tạo và kéo thả sắp xếp các chặng dừng theo từng ngày, dữ liệu tự đồng bộ ngay lập tức giữa các máy. |
| **2** | **Chế Độ Đi Đường Live Trip** | Màn hình tinh gọn khi đang di chuyển, tự hiển thị chặng kế tiếp và có nút mở thẳng Google Maps 1 chạm. |
| **3** | **Ghi Chi Phí Tại Chỗ và Quyết Toán Nợ** | Gợi ý ghi hóa đơn ngay khi rời điểm dừng, tự gán tên quán và danh sách người cùng chia; thuật toán bù trừ nợ ròng và xuất mã VietQR thanh toán. |
| **4** | **Dự Báo Thời Tiết** | Xem thời tiết tại điểm đến, cảnh báo mưa gió trước giờ xuất phát. |
| **5** | **Bảng Kiểm Đồ Dùng Chuẩn Bị** | Danh sách đồ cá nhân và đồ dùng chung của nhóm, phân công người mang và theo dõi tiến độ chuẩn bị. |
| **6** | **Gợi Ý Điểm Đến Bằng AI** | Trợ lý thông minh đề xuất quán ăn theo sở thích và ngân sách nhóm; tự sắp xếp lại thứ tự đường đi ngắn nhất. |

---

## 3. Ma Trận Tác Động - Nỗ Lực

```mermaid
quadrantChart
    title Ma Trận Tác Động - Nỗ Lực của TravelMate
    x-axis Nỗ lực thấp --> Nỗ lực cao
    y-axis Tác động thấp --> Tác động cao
    quadrant-1 Nhiệm vụ trọng tâm
    quadrant-2 Ưu tiên làm ngay
    quadrant-3 Làm khi rảnh
    quadrant-4 Tốn công ít lợi
    Lich Trinh Cong Tac: [0.45, 0.85]
    Chot So Chi Tieu: [0.5, 0.9]
    Live Trip Mode: [0.75, 0.8]
    Du Bao Thoi Tiet: [0.2, 0.4]
    Checklist Chuan Bi: [0.25, 0.45]
    Goi Y AI Thong Minh: [0.85, 0.45]
```

### Bảng đánh giá và phân loại tính năng

| Tính năng | Mức độ tác động | Nỗ lực thực hiện | Phân loại | Quyết định của nhóm |
| :--- | :--- | :--- | :--- | :---: |
| **Lịch Trình Cộng Tác** | Cao, giải quyết trực tiếp việc trôi lịch trình | Trung bình, tận dụng cơ sở dữ liệu thời gian thực | **Ưu tiên làm ngay** | **Làm ngay** |
| **Ghi Chi Phí và Quyết Toán Nợ** | Cao, giải quyết việc quên hóa đơn và ngại đòi nợ | Trung bình, dùng thuật toán nợ ròng và mã VietQR | **Ưu tiên làm ngay** | **Làm ngay** |
| **Chế Độ Đi Đường Live Trip** | Cao, tạo sự khác biệt rõ rệt trên di động | Cao, cần xử lý định vị và chạy ngoại tuyến | **Nhiệm vụ trọng tâm** | **Làm ngay** |
| **Dự Báo Thời Tiết** | Trung bình, chỉ là tiện ích phụ | Thấp, gọi API có sẵn | Làm khi rảnh | **Tạm hoãn** |
| **Bảng Kiểm Đồ Dùng** | Trung bình, chỉ dùng trước chuyến đi | Thấp, thao tác danh sách đơn giản | Làm khi rảnh | **Tạm hoãn** |
| **Gợi Ý Điểm Đến Bằng AI** | Chưa chắc chắn về giá trị thực tế | Cao, tốn chi phí và thuật toán phức tạp | Tốn công ít lợi | **Tạm hoãn** |

### Cách nhóm giải trình về sự lựa chọn:
- Tính năng *Lịch Trình Cộng Tác* và *Ghi Chi Phí và Quyết Toán Nợ* đánh trúng hai nỗi đau lớn nhất qua khảo sát là trôi tin nhắn và quên bill nhỏ. Mức độ nỗ lực vừa sức vì nhóm tận dụng các nền tảng thời gian thực như Supabase hoặc Firebase.
- Tính năng *Chế Độ Đi Đường Live Trip* dù tốn nhiều công sức lập trình nhưng bắt buộc phải là **Nhiệm vụ trọng tâm**, vì đây là điểm ăn tiền của sản phẩm trên di động, giúp phân biệt TravelMate với các bảng tính hay ghi chú thông thường.
- Ba tính năng còn lại gồm Thời tiết, Bảng kiểm đồ và Gợi ý AI được nhóm chủ động hoãn lại để tập trung làm thật tốt 3 tính năng cốt lõi trong thời gian một học kỳ.

---

## 4. Chi Tiết 3 Tính Năng Bắt Buộc Có Trong Bản Đầu Tiên

### 1. Lịch Trình Cộng Tác
- **Vấn đề giải quyết:** Tránh việc bàn lịch trình trên Zalo làm trôi tin nhắn và các thành viên hỏi đi hỏi lại đi đâu tiếp.
- **Giá trị mang lại:** Tạo ra một nguồn thông tin chuẩn xác duy nhất cho cả nhóm cùng xem và cập nhật theo thời gian thực.
- **Lý do bắt buộc phải có:** Đây là bộ khung dữ liệu cho toàn bộ hệ thống; không có lịch trình thì không có địa điểm để mở bản đồ hay gắn chi phí vào.

### 2. Chế Độ Đi Đường Live Trip
- **Vấn đề giải quyết:** Khắc phục sự bất tiện khi vừa chạy xe vừa phải tra cứu đường trên màn hình nhỏ lúc dừng đèn đỏ.
- **Giá trị mang lại:** Tự động đưa thẻ điểm đến tiếp theo lên giữa màn hình kèm nút bấm 1 chạm mở thẳng Google Maps có sẵn tọa độ đến.
- **Lý do bắt buộc phải có:** Đây là điểm khác biệt lớn nhất giữa TravelMate và các ứng dụng ghi chép tĩnh.

### 3. Ghi Chi Phí Tại Chỗ và Quyết Toán Nợ
- **Vấn đề giải quyết:** Loại bỏ thói quen lười ghi bill ngoài đường dẫn đến hụt tiền quỹ, đồng thời chấm dứt cảnh ngồi cộng trừ nợ nần đau đầu sau chuyến đi.
- **Giá trị mang lại:** Biểu mẫu tự điền sẵn tên quán và tên các bạn đi cùng, ghi nhận xong dưới 10 giây; cuối chuyến thuật toán tự triệt tiêu nợ lòng vòng và xuất mã VietQR để chuyển khoản dứt điểm.
- **Lý do bắt buộc phải có:** Giúp khép kín toàn bộ chu trình chuyến đi từ lịch trình đến tiền bạc, giải quyết triệt để rào cản ngại ngùng về tài chính giữa bạn bè.

---

## 5. Kế Hoạch Xử Lý Các Rủi Ro Lớn

1. **Rủi ro người dùng ngại tải app mới:**
   - *Thực tế:* Hơn 50% người được khảo sát ngại đổi app hoặc lười tải ứng dụng mới về máy.
   - *Cách xử lý của nhóm:* Làm thêm chế độ **Khách xem nhanh qua Web hoặc mã QR**. Thành viên phụ chỉ việc quét mã là xem được lịch trình trực tiếp và mã VietQR để trả tiền mà không bị ép phải tạo tài khoản rườm rà.
2. **Rủi ro mất sóng mạng khi đi đèo dốc:**
   - *Thực tế:* Gần 30% người dùng từng bị mất mạng làm gián đoạn chuyến đi.
   - *Cách xử lý của nhóm:* Ứng dụng lưu toàn bộ dữ liệu lịch trình ngay trên bộ nhớ máy. Khi ghi nhận tiền lúc mất mạng, app vẫn lưu tức thì mà không báo lỗi, sau đó tự động đồng bộ ngầm lên máy chủ ngay khi điện thoại bắt lại được sóng 4G.

---

## 6. Danh Sách User Stories và Nguồn Gốc Thực Tế

Mọi User Story đều được nhóm xây dựng dựa trên chuỗi liên kết:  
$$\textbf{Vấn đề thực tế} \longrightarrow \textbf{Nhu cầu} \longrightarrow \textbf{Yêu cầu tính năng} \longrightarrow \textbf{User Story}$$

### Câu chuyện 1: Lập lịch trình cộng tác
- **Nguồn gốc:** Hơn một nửa số người khảo sát bị phiền vì trôi lịch trình trên Zalo.
- **Nội dung:**  
  *Là một* Trưởng đoàn du lịch,  
  *Tôi muốn* cùng các thành viên kéo thả sắp xếp các điểm dừng theo từng ngày trên một màn hình chung có đồng bộ tức thì,  
  *Để* cả nhóm luôn thống nhất một lịch trình mới nhất mà không bị lẫn lộn giữa các phiên bản cũ và mới.
- **Tiêu chuẩn hoàn thành:**
  - Hỗ trợ chia danh sách theo từng ngày rõ ràng.
  - Kéo thả đổi thứ tự các chặng mượt mà.
  - Các máy khác trong nhóm tự cập nhật thay đổi dưới 1 giây khi có mạng.

### Câu chuyện 2: Dẫn đường 1 chạm ngoài thực địa
- **Nguồn gốc:** Gần một nửa số người dùng chỉ có dưới 30 giây để kiểm tra điện thoại khi dừng xe ngoài đường.
- **Nội dung:**  
  *Là một* người đang chạy xe máy ngoài đường,  
  *Tôi muốn* mở app thấy ngay chặng tiếp theo và bấm 1 nút để mở thẳng Google Maps với tọa độ đích có sẵn,  
  *Để* tôi có thể tiếp tục chạy xe ngay mà không cần tấp vào lề gõ lại tên quán.
- **Tiêu chuẩn hoàn thành:**
  - Thẻ chặng kế tiếp hiển thị to rõ tên quán, giờ hẹn và khoảng cách.
  - Bấm nút mở Google Maps phản hồi ngay dưới 1 giây.

### Câu chuyện 3: Ghi hóa đơn điền sẵn thông tin dưới 10 giây
- **Nguồn gốc:** Gần 58% người dùng hay quên hoặc bỏ qua các khoản tiền nhỏ dọc đường.
- **Nội dung:**  
  *Là một* thủ quỹ vừa thanh toán tiền ăn tại quán,  
  *Tôi muốn* mở biểu mẫu ghi chi phí đã được tự động điền sẵn tên quán vừa ghé và tích sẵn tên các thành viên đi cùng,  
  *Để* tôi chỉ cần gõ số tiền trên hóa đơn rồi bấm lưu trong vòng dưới 10 giây mà không lo bị sót bill.
- **Tiêu chuẩn hoàn thành:**
  - Tự động lấy tên quán từ chặng dừng vừa ghé thăm.
  - Mặc định chọn tất cả thành viên trong đoàn, cho phép bấm bỏ chọn nhanh nếu có ai vắng mặt.
  - Thao tác lưu xong dưới 10 giây và lưu được bình thường khi mất mạng.

### Câu chuyện 4: Quyết toán nợ ròng và quét mã VietQR
- **Nguồn gốc:** Hơn một phần ba người dùng thấy phiền khi phải nhắc nợ, và việc trả nợ thường kéo dài nhiều ngày sau chuyến đi.
- **Nội dung:**  
  *Là một* thành viên tham gia chuyến đi khi vừa về đến nhà,  
  *Tôi muốn* nhìn rõ số tiền mình cần chuyển cho ai kèm mã VietQR có sẵn số tiền và nội dung,  
  *Để* tôi quét mã trả nợ dứt điểm trong 30 giây mà không cần ngồi tính toán nợ chéo đau đầu.
- **Tiêu chuẩn hoàn thành:**
  - Thuật toán tự bù trừ nợ lòng vòng, chỉ hiện số lượng giao dịch ít nhất.
  - Bấm vào khoản nợ sẽ tạo ra mã VietQR chứa đúng số tài khoản, số tiền và nội dung chuyển khoản.
