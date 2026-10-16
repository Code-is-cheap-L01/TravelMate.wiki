# Tổng Quan Dự Án TravelMate

## 1. Tên Dự Án và Slogan

- **Tên dự án:** TravelMate
- **Slogan:** *Lịch trình liền mạch - Chi tiêu minh bạch - Trọn vẹn chuyến đi*
- **Nhóm thực hiện:** Code is cheap - L01

---

## 2. Định Hướng Dự Án

### 2.1. Vấn đề thực tế
Khi đi du lịch tự túc ngắn ngày từ 2 đến 4 ngày, các nhóm bạn trẻ luôn gặp tình trạng thông tin chuyến đi bị xé vụn do phải dùng cùng lúc ba ứng dụng tách biệt:
- **Ứng dụng chat:** Dùng Zalo hoặc Messenger để bàn bạc và gửi link quán ăn. Tin nhắn trôi rất nhanh, bài ghim không cập nhật theo thời gian thực khiến lịch trình bị loạn phiên bản và thành viên liên tục hỏi trưởng đoàn câu muôn thuở: *Bây giờ đi đâu tiếp?*
- **Ứng dụng bản đồ:** Dùng Google Maps để tìm đường và ghim điểm đến. Dữ liệu bản đồ tách rời hoàn toàn với thời gian và chi phí, khiến người đi phải copy hoặc gõ lại tên quán nhiều lần khi đang chạy xe ngoài đường.
- **Ứng dụng tính tiền:** Dùng Splitwise hoặc Excel để ghi chép. Việc nhập liệu phải làm thủ công từ đầu và không gắn với địa điểm vừa ghé, nên người chi tiền rất ngại ghi sổ lúc đang ăn uống, dẫn đến quên các khoản chi nhỏ.

### 2.2. Người dùng mục tiêu
- **Quy mô nhóm:** Nhóm bạn bè, sinh viên hoặc đồng nghiệp trẻ từ 3 đến 8 người.
- **Phân vai thực tế trong nhóm:**
  - **Trưởng đoàn và Thủ quỹ:** Thường là 1 đến 2 người đứng ra lên lịch, dẫn đường và ứng tiền trước. Đây là người chịu nhiều áp lực nhất và hay bị thâm hụt tiền túi do sót hóa đơn nhỏ.
  - **Thành viên đi cùng:** Thường chỉ đi theo lịch có sẵn, hay bị trôi thông tin và ngại việc tính toán nợ nần dây dưa sau chuyến đi.

### 2.3. Bối cảnh sử dụng thực địa
TravelMate phục vụ người dùng trong điều kiện di chuyển thực tế ngoài đường:
- Người dùng đang lái xe máy, ngồi sau xe hoặc tay xách đồ đạc dưới trời nắng.
- **Cửa sổ thao tác chỉ từ 10 đến 15 giây:** Khi dừng đèn đỏ, ghé trạm xăng hay vừa ngồi vào bàn ăn, người dùng chỉ có thể mở điện thoại thao tác nhanh bằng một tay. Mọi quy trình nhập liệu nhiều bước đều khiến họ bỏ cuộc ngay.
- Sóng 3G và 4G thường chập chờn khi đi qua đèo dốc hoặc các điểm du lịch xa trung tâm.

### 2.4. Cách người dùng đang đối phó tạm thời
- Gom tiền lập quỹ chung trước chuyến đi để một người cầm chi tiêu.
- Chụp ảnh hóa đơn rồi gửi vào nhóm chat với dự định tối về phòng mới ghi sổ.
- Ghim lịch trình dạng bài viết trên nhóm chat hoặc chia sẻ link Google Docs.
- **Hệ quả:** Vẫn thất thoát tiền vì quên hóa đơn vé xe, nước uống; mất nhiều tiếng cuối chuyến ngồi cộng trừ nợ nần; thành viên vẫn bị lạc đường do không nắm được lộ trình mới nhất.

### 2.5. Giải pháp của TravelMate
TravelMate gom toàn bộ quy trình vận hành chuyến đi vào một vòng lặp khép kín:
$$\text{Lịch trình cộng tác} \longrightarrow \text{Dẫn đường 1 chạm Google Maps} \longrightarrow \text{Ghi chi phí điền sẵn dưới 10 giây} \longrightarrow \text{Quyết toán nợ ròng qua VietQR}$$

---

## 3. Mục Đích và Mục Tiêu Cụ Thể

### 3.1. Mục đích
- Tạo ra một nơi lưu trữ dữ liệu duy nhất cho cả nhóm, kết nối xuyên suốt giữa lịch trình, vị trí thực tế, hóa đơn chi tiêu và người cùng chia.
- Tối ưu thao tác kiểm tra đường và ghi nhận chi phí xuống dưới 15 giây bằng một tay.
- Đảm bảo app chạy mượt mà ngay cả khi mất sóng Internet nhờ cơ chế lưu dữ liệu nội bộ.

### 3.2. Mục tiêu kỹ thuật và tính năng
1. **Lịch trình cộng tác:** Cả nhóm cùng tạo và kéo thả sắp xếp các chặng dừng theo từng ngày, dữ liệu tự đồng bộ ngay lập tức giữa các máy.
2. **Chế độ Live Trip:** Tự động hiển thị chặng tiếp theo dựa vào thời gian thực tế, tích hợp nút bấm 1 chạm mở thẳng Google Maps với tọa độ đích có sẵn.
3. **Chi tiêu ngữ cảnh và Quyết toán nợ:** Tự động điền sẵn tên quán và danh sách thành viên khi vừa rời điểm đến để ghi hóa đơn dưới 10 giây. Tự động bù trừ nợ ròng để giảm tối đa số lần chuyển khoản và xuất mã VietQR thanh toán dứt điểm.
4. **Vận hành ngoại tuyến:** Toàn bộ lịch trình và chức năng ghi chi tiêu vẫn hoạt động bình thường khi mất mạng, sau đó tự đồng bộ ngầm khi thiết bị có Internet.

---

## 4. Lý Do Phải Phát Triển Trên Nền Tảng Di Động

Sản phẩm này bắt buộc phải là ứng dụng di động vì gắn liền với việc di chuyển ngoài thực địa, nơi máy tính hay trang web thông thường không thể đáp ứng:

| Khả năng của di động | Bối cảnh sử dụng ngoài thực tế | Lý do web hoặc máy tính không làm được |
| :--- | :--- | :--- |
| **Tính cơ động cao** | Thao tác bằng một tay khi dừng xe ngoài đường trong 10 đến 15 giây. | Không ai mở laptop ngoài đường. Web di động thường tải chậm và thao tác một tay kém mượt mà. |
| **Định vị vị trí** | Nhận biết nhóm đã đến điểm hẹn và tự đẩy hoạt động tiếp theo lên màn hình. | Máy tính không có GPS thực địa. Trình duyệt web bị giới hạn truy cập vị trí chạy ngầm. |
| **Tương tác 1 chạm liên kết app** | Bấm 1 nút mở thẳng ứng dụng Google Maps đã có sẵn tọa độ đến. | Trình duyệt web phải mở thêm tab mới, hỏi quyền điều hướng phiền phức và dễ giật lag. |
| **Thông báo đẩy trực tiếp** | Báo thức trước giờ xuất phát 15 phút, báo ngay khi lịch trình có thay đổi. | Máy tính hoặc web không thể gửi thông báo tức thì khi điện thoại đang tắt màn hình trong túi. |
| **Lưu trữ dữ liệu ngoại tuyến** | Xem lộ trình và ghi hóa đơn bình thường khi đi qua cung đường đèo núi mất sóng. | Trang web thông thường mất mạng là báo lỗi không tải được trang. |

### Các giới hạn di động nhóm cần tối ưu
- **Màn hình nhỏ:** Thiết kế giao diện tối giản, chỉ đưa đúng thông tin hành động cần thiết lên màn hình chính lúc đang đi đường.
- **Tiết kiệm pin:** Không bật GPS chạy ngầm liên tục; chỉ lấy vị trí khi mở app hoặc khi chuyển chặng.
- **An toàn khi đi đường:** Nút bấm làm to, hạn chế tối đa việc phải gõ bàn phím chữ.

---

## 5. Các Giả Định Quan Trọng Cần Kiểm Chứng

### 5.1. Danh sách giả định
1. **Về nỗi đau:** Người dùng thực sự thấy khó chịu khi phải copy qua lại giữa nhiều app và ngán ngẩm cảnh ngồi cộng trừ nợ nần sau chuyến đi.
2. **Về hành vi nhập liệu:** Người chi tiền sẽ chịu mở app ghi nhận chi phí ngay tại quán nếu form đã điền sẵn tên quán, tên người chia và làm xong trong 10 giây.
3. **Về rào cản cài app:** Nếu bắt cả nhóm ai cũng phải tải app và đăng ký tài khoản thì họ sẽ từ chối dùng.
4. **Về giá trị mang lại:** Việc đưa chặng kế tiếp lên đầu kèm nút mở Google Maps sẽ giảm được phần lớn câu hỏi lạc đường trong nhóm.

### 5.2. Giả định sinh tử cần kiểm chứng đầu tiên
> **Giả định then chốt:** *Thủ quỹ sẽ chịu nhập hóa đơn ngay tại quán nếu giao diện tự điền sẵn tên quán và danh sách người cùng chia, hoàn thành dưới 10 giây.*

- **Lý do chọn:** Đây là mắt xích quyết định sự sống còn của TravelMate. Nếu thủ quỹ vẫn giữ thói quen chờ về phòng mới ghi sổ thì chu trình khép kín bị gãy, app sẽ lại rơi vào tình trạng thất thoát số liệu như cách làm cũ.
- **Tác động đến hướng đi của dự án:** Nếu kiểm chứng thấy người dùng kiên quyết không muốn mở app lúc ăn uống, nhóm sẽ phải chuyển sang phương án chụp ảnh hóa đơn để quét tự động hoặc ghi âm nhanh để xử lý sau.
