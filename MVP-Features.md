# MVP Features

## 1. Mục tiêu

Lập danh sách toàn bộ tính năng dự kiến của TravelMate, ưu tiên hóa bằng Ma trận Tác động - Nỗ lực (Impact-Effort Matrix), từ đó lựa chọn và giải trình các tính năng cho bản phát hành đầu tiên (MVP).

Bối cảnh sản phẩm: TravelMate giải quyết sự **đứt gãy thông tin** giữa 3 công cụ rời rạc (Chat, Google Maps, Splitwise) mà nhóm bạn trẻ/sinh viên (3–8 người) đang dùng khi đi du lịch ngắn ngày (2–4 ngày). Người dùng thao tác trong bối cảnh thực địa khắc nghiệt: đang di chuyển, mạng 4G chập chờn, chỉ có 10–15 giây để nhập liệu tại mỗi điểm dừng.

---

## 2. Danh sách toàn bộ tính năng dự kiến

| #   | Tính năng                                  | Mô tả ngắn                                                                                                                                                      |
| --- | ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Lịch Trình Cộng Tác**                    | Cả nhóm cùng thêm/kéo-thả lịch trình theo ngày, đồng bộ tức thì giữa các thiết bị.                                                                              |
| 2   | **Live Trip Mode**                         | Màn hình thu nhỏ dành cho lúc di chuyển, tự động hiển thị hoạt động kế tiếp (Next Activity) dựa trên GPS + thời gian, có nút mở Google Maps 1 chạm.             |
| 3   | **Ghi Chi Phí Tại Chỗ & Chốt Sổ Chi Tiêu** | Popup gợi ý ghi chi phí ngay khi rời điểm dừng, tự động gán địa điểm + người chia; thuật toán bù trừ công nợ ròng để tối thiểu số lần chuyển khoản cuối chuyến. |
| 4   | Dự Báo Thời Tiết                           | Cập nhật thời tiết thời gian thực tại điểm đến, cảnh báo thời tiết xấu, gợi ý trang phục.                                                                       |
| 5   | Checklist Chuẩn Bị                         | Danh sách đồ dùng chung, phân công phụ trách, theo dõi tiến độ chuẩn bị real-time.                                                                              |
| 6   | Gợi Ý AI Thông Minh                        | Trợ lý AI đề xuất địa điểm ăn uống/vui chơi cá nhân hóa, tối ưu lộ trình theo ngân sách.                                                                        |

---

## 3. Ma trận Impact – Effort

```mermaid
quadrantChart
    title Impact-Effort Matrix - TravelMate
    x-axis Low Effort --> High Effort
    y-axis Low Impact --> High Impact
    quadrant-1 Task trọng điểm
    quadrant-2 Ưu tiên làm ngay
    quadrant-3 Tốn công ít lợi
    quadrant-4 Làm khi rảnh
    Lich Trinh Cong Tac: [0.45, 0.85]
    Chot So Chi Tieu: [0.5, 0.9]
    Live Trip Mode: [0.75, 0.8]
    Du Bao Thoi Tiet: [0.2, 0.4]
    Checklist Chuan Bi: [0.25, 0.45]
    Goi Y AI Thong Minh: [0.85, 0.55]
```

| Tính năng                              | Impact                          | Effort     | Phân loại            |
| -------------------------------------- | ------------------------------- | ---------- | -------------------- |
| Lịch Trình Cộng Tác                    | Cao                             | Trung bình | **Ưu tiên làm ngay** |
| Ghi Chi Phí Tại Chỗ & Chốt Sổ Chi Tiêu | Cao                             | Trung bình | **Ưu tiên làm ngay** |
| Live Trip Mode                         | Cao                             | Cao        | **Task trọng điểm**  |
| Dự Báo Thời Tiết                       | Trung bình                      | Thấp       | Làm khi rảnh         |
| Checklist Chuẩn Bị                     | Trung bình                      | Thấp       | Làm khi rảnh         |
| Gợi Ý AI Thông Minh                    | Trung bình–Cao (chưa chắc chắn) | Cao        | Tốn công, ít lợi     |

> **Ghi chú cách xếp loại:**
>
> - _Lịch Trình Cộng Tác_ và _Ghi Chi Phí & Chốt Sổ Chi Tiêu_ có tác động cao vì trực tiếp giải quyết 2 trong 3 "nút thắt" chính (hỏi lịch trình liên tục, ngại ghi tiền/nợ chéo), nhưng effort ở mức trung bình vì có thể tận dụng các nền tảng đồng bộ real-time (VD: Firebase) và thuật toán bù trừ nợ (debt simplification) đã được chứng minh, phù hợp năng lực nhóm trong một học kỳ.
> - _Live Trip Mode_ có tác động cao (là lợi thế độc bản trên di động, không thể thay thế bằng combo Chat+Maps) nhưng effort cao vì cần xử lý GPS, geofencing và thông báo nền — được xếp là **Task trọng điểm**: khó, tốn công, nhưng bắt buộc phải làm vì là điểm khác biệt cốt lõi của sản phẩm.
> - _Dự Báo Thời Tiết_ và _Checklist Chuẩn Bị_ là các tính năng hỗ trợ, dễ làm nhưng không giải quyết trực tiếp bài toán lõi → đẩy sang giai đoạn sau.
> - _Gợi Ý AI Thông Minh_ effort cao (cần tích hợp AI, dữ liệu huấn luyện/gợi ý) và tác động chưa được kiểm chứng ở giai đoạn MVP → tạm hoãn.

---

## 4. Danh sách tính năng chọn cho MVP

| Ưu tiên | Tính năng MVP                          |
| ------- | -------------------------------------- |
| 1       | Lịch Trình Cộng Tác                    |
| 2       | Live Trip Mode                         |
| 3       | Ghi Chi Phí Tại Chỗ & Chốt Sổ Chi Tiêu |

---

## 5. Giải trình chi tiết (Justification)

### 5.1. Lịch Trình Cộng Tác

- **Vấn đề giải quyết:** Hiện tại lịch trình được bàn trên chat (Zalo/Messenger) nên thông tin trôi nhanh, dẫn đến tình trạng "Bây giờ đi đâu tiếp?", "Ai đang giữ lịch mới nhất?".
- **Giá trị MVP:** Tạo ra **một nguồn thông tin duy nhất (Single Source of Truth)** cho lịch trình, đồng bộ tức thì giữa các thiết bị mà không cần thoát/vào lại app.
- **Vì sao bắt buộc có ở bản đầu tiên:** Đây là nền tảng dữ liệu (data backbone) mà 2 tính năng còn lại (Live Trip Mode, Chốt Sổ Chi Tiêu) phụ thuộc vào — không có lịch trình thì không có "địa điểm" và "hoạt động" để gắn chi phí hay điều hướng.

### 5.2. Live Trip Mode

- **Vấn đề giải quyết:** Người dùng đang di chuyển ngoài đường (tay xách nách mang/lái xe), mạng 4G chập chờn, chỉ có 10–15 giây thao tác — không thể lướt tìm thông tin như dùng Maps hay Chat thông thường.
- **Giá trị MVP:** Tận dụng lợi thế độc bản của thiết bị di động (GPS + thời gian thực) để tự động đẩy hoạt động kế tiếp (Next Activity) lên đầu màn hình, tích hợp nút mở Google Maps 1 chạm và push notification cảnh báo trễ lịch.
- **Vì sao bắt buộc có ở bản đầu tiên:** Đây chính là điểm khác biệt cốt lõi (USP) giữa TravelMate và combo Chat+Maps+Splitwise hiện tại — nếu bỏ tính năng này, sản phẩm chỉ còn là một app lịch trình thông thường, không giải quyết được bài toán "ngữ cảnh thực địa" đã đặt ra trong Bối cảnh & Đối tượng mục tiêu.

### 5.3. Ghi Chi Phí Tại Chỗ & Chốt Sổ Chi Tiêu

- **Vấn đề giải quyết:** Người dùng ngại mở app tính tiền giữa chừng chuyến đi → cuối chuyến quên bill hoặc thất thoát tiền; mất hàng giờ đối chiếu nợ chéo, gây tâm lý ngại ngùng về tài chính giữa bạn bè.
- **Giá trị MVP:** Popup gợi ý ghi chi phí ngay khi rời điểm dừng (tự động điền sẵn tên địa điểm và người cùng chia), kết hợp thuật toán bù trừ công nợ ròng giúp giảm tối đa số lần chuyển khoản cần thực hiện khi cả nhóm chốt sổ.
- **Vì sao bắt buộc có ở bản đầu tiên:** Đây là bước hoàn thiện "chu trình khép kín" (Lịch trình → Địa điểm → Chi phí → Người thụ hưởng) mà slogan dự án hướng tới; nếu thiếu tính năng này, sản phẩm chỉ giải quyết được 1/2 bài toán (điều hướng) mà bỏ ngỏ nút thắt tài chính — vốn là nguyên nhân gây mâu thuẫn nhóm lớn nhất theo khảo sát vấn đề.

---

## 6. Tính năng cho giai đoạn sau (Backlog)

| Tính năng           | Lý do hoãn                                                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| Dự Báo Thời Tiết    | Impact thấp hơn 3 nút thắt chính; có thể tích hợp API thời tiết đơn giản ở phase 2.                                         |
| Checklist Chuẩn Bị  | Hỗ trợ tốt nhưng không phải bài toán lõi; ưu tiên thấp hơn.                                                                 |
| Gợi Ý AI Thông Minh | Effort cao, cần dữ liệu người dùng thực tế để huấn luyện/tinh chỉnh gợi ý — chỉ khả thi sau khi có MVP và dữ liệu kiểm thử. |

---

_Trang này được cập nhật dựa trên tài liệu TravelMate 5-Minute Quick Pitch — nhóm "Code is cheap"._
