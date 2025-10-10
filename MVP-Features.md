# Tính năng MVP

## 1. Danh sách tính năng & Ma trận Impact–Effort

| **Tính năng** | **Impact** | **Effort** | **Mức ưu tiên** | **Giải thích ngắn** |
|----------------|-------------|-------------|------------------|----------------------|
| Đăng ký/Đăng nhập người dùng | Rất cao | Trung bình | Cao | Cần để quản lý người chơi, lịch sử đặt sân, thanh toán. |
| Tìm kiếm và xem danh sách sân | Cao | Thấp | Cao | Giúp người dùng tìm sân theo khu vực, thời gian, giá. |
| Đặt sân & xác nhận đặt sân | Rất cao | Trung bình | Cao | Tính năng cốt lõi – lý do chính để người dùng tải app. |
| Thanh toán (online hoặc tại sân) | Trung bình | Cao | Trung bình | Có thể thêm sau nếu muốn ra MVP nhanh. |
| Quản lý sân của chủ sân | Cao | Trung bình | Trung bình | Nên có để liên kết dịch vụ giữa chủ sân và người chơi. |
| Xem lịch sử & đánh giá - phản hồi sân | Trung bình | Thấp | Trung bình | Tăng tính tin cậy và trải nghiệm. |
| Thông báo (xác nhận, nhắc giờ) | Trung bình | Trung bình | Trung bình | Nâng cao trải nghiệm cho người dùng. |
|Hủy hoặc dời lịch đặt sân|Trung bình|Trung bình|Trung bình|Nâng cao trải nghiệm đặt sân(tiện lợi, minh bạch).|
|Tìm đối thủ|Trung bình|Cao|Trung bình|Nên có sau khi ứng dụng đã ổn định và có số lượng người dùng ở mức trung bình.|
|Quản lý người dùng(quản trị viên)|Cao|Cao|Trung bình|Nên có khi đưa sản phẩm ra thị trường.|

---

Dựa trên bảng liệt kê ta có thể thấy:

- **Quick wins:** Tìm kiếm và xem danh sách sân  
- **Major projects:** Đăng ký/Đăng nhập người dùng, Đặt sân & xác nhận đặt sân, Quản lý sân của chủ sân, Quản lý người dùng(quản trị viên)
- **Fill-ins:** Thông báo (xác nhận, nhắc giờ), Thanh toán (online hoặc tại sân), Xem lịch sử & đánh giá - phản hồi sân, Tìm đối thủ, Hủy hoặc dời lịch đặt sân

Từ ma trận Impact–Effort và phân tích các tính năng cốt lõi của ứng dụng đặt sân bóng đá online → Các tính năng được chọn cho MVP gồm: **Đăng ký/Đăng nhập**, **Tìm kiếm và xem danh sách sân**, **Đặt sân & xác nhận**, **Quản lý sân của chủ sân**.

---

## 2. Giải thích lý do chọn các tính năng cho MVP

### 1. Đăng ký / Đăng nhập

**Lý do:**  
Đây là tính năng nền tảng cho toàn bộ hệ thống, giúp phân biệt rõ giữa người chơi và chủ sân, đồng thời cho phép quản lý thông tin cá nhân, lịch sử đặt sân, và hành vi sử dụng.  
Thông qua cơ chế xác thực (authentication), hệ thống đảm bảo người dùng được xác minh danh tính hợp lệ trước khi thực hiện các hành động như đặt sân hoặc quản lý sân.  
Ngoài ra, việc có tài khoản riêng giúp người dùng nhận thông báo, theo dõi lịch đặt sân, và hưởng các ưu đãi trong tương lai.

**Tác động:**
- Về kỹ thuật: xây dựng nền tảng bảo mật cho toàn hệ thống thông qua **JWT Authentication**, hỗ trợ đăng nhập bằng **Email/Password** hoặc **OAuth2 (Google, Facebook)**.  
- Về UX: cá nhân hóa nội dung (hiển thị sân gần vị trí người dùng, lịch sử đặt sân, gợi ý thời gian phù hợp,...).  
- Về kinh doanh: phân tích dữ liệu về sau nhằm tăng khả năng **giữ chân người dùng (user retention)**, thu thập dữ liệu phục vụ cho các **chiến dịch khuyến mãi** sau này.

---

### 2. Tìm kiếm & xem danh sách sân

**Lý do:**  
Người dùng khi mở ứng dụng thường có mục tiêu: tìm một sân trống gần mình, giá hợp lý, và phù hợp về thời gian.  
Vậy nên việc hiển thị danh sách sân kèm thông tin như **địa điểm, giá sân, khoảng thời gian trống** sẽ giúp người dùng ra quyết định.  
Đây là chức năng cơ bản và có giá trị cao trong hành trình trải nghiệm của người dùng.

**Tác động:**
- Về trải nghiệm người dùng: giúp người dùng nhanh chóng lọc và lựa chọn sân phù hợp mà không cần liên hệ thủ công.  
- Về mặt kỹ thuật: có thể triển khai sớm nhờ dữ liệu mẫu trong cơ sở dữ liệu, kết hợp với chức năng **lọc theo vị trí, giá, khung giờ**.

---

### 3. Đặt sân & xác nhận

**Lý do:**  
Đây là tính năng cốt lõi nhất và là mục tiêu chính của người dùng khi sử dụng ứng dụng.  
Hệ thống cần cho phép người dùng:
- Chọn sân mong muốn  
- Xem lịch trống theo ngày/giờ thực tế  
- Chọn thời gian cụ thể để đặt sân  
- Nhận xác nhận đặt sân thành công (qua giao diện hoặc thông báo)  

Tính năng này yêu cầu xử lý đồng bộ dữ liệu giữa người dùng và chủ sân, tránh trường hợp **double booking (trùng lịch)**.

**Tác động:**
- Về kỹ thuật: xác định logic nghiệp vụ quan trọng như **kiểm tra trùng khung giờ**, **cập nhật trạng thái sân theo thời gian thực**, và **lưu thông tin đặt sân vào cơ sở dữ liệu**.  
- Về trải nghiệm: giúp người dùng cảm nhận quy trình **liền mạch, đáng tin cậy** — từ chọn sân đến khi nhận xác nhận.  
- Về kinh doanh: đây là điểm tạo **doanh thu trực tiếp** cho ứng dụng và là **thước đo đầu tiên** đánh giá mức độ thành công của MVP.  
- Về mở rộng: là nền tảng để phát triển thêm **thanh toán online**, **chính sách hoàn hủy**, và **thông báo tự động** trong các phiên bản kế tiếp.

---

### 4. Quản lý sân của **chủ sân**

**Lý do:**  
Tính năng này giúp **chủ sân có thể xem, xác nhận hoặc từ chối các yêu cầu đặt sân** từ người chơi, đồng thời **quản lý tình trạng sân (trống, đã đặt, bảo trì)** một cách trực quan.  
Đây là yếu tố quan trọng để hệ thống hoạt động **hai chiều hiệu quả** — không chỉ phục vụ người đặt sân mà còn hỗ trợ chủ sân vận hành và kiểm soát lịch đặt một cách chủ động, tránh sai sót trong quá trình quản lý thực tế.

**Tác động:**  
- **Về kỹ thuật:** yêu cầu triển khai **phân quyền người dùng rõ ràng (role-based access)** để tách biệt chức năng giữa chủ sân và người chơi, đồng thời tích hợp **đồng bộ dữ liệu thời gian thực (real-time)** để cập nhật trạng thái sân khi có thay đổi.  
- **Về trải nghiệm:** giúp chủ sân dễ dàng theo dõi danh sách đặt sân trong ngày, hạn chế trùng lịch hoặc bỏ sót yêu cầu, đồng thời tạo cảm giác **chuyên nghiệp và đáng tin cậy** cho cả hai phía.  
- **Về kinh doanh:** duy trì **mối liên kết giữa người chơi và chủ sân**, hình thành mô hình **two-sided platform**, giúp mở rộng quy mô hệ thống và thu hút thêm nhiều sân tham gia nền tảng.




