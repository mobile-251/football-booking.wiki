# User Flows

## Flow 1: Đăng nhập/Đăng kí

**Mục tiêu**: Giúp người dùng (chủ sân hoặc người chơi) truy cập vào hệ thống bằng cách đăng nhập hoặc đăng ký tài khoản mới để sử dụng các tính năng quản lý và đặt sân bóng.

<img width="550" alt="mobile-user-flow-SignIn_SignUp drawio (1)" src="https://github.com/user-attachments/assets/e5783b99-2f92-4df1-bc2b-9c98f34b408e" />

### 1. Bắt đầu
Người dùng mở ứng dụng **Đặt sân bóng đá** trên thiết bị của mình.

### 2. Kiểm tra tài khoản hiện có
Hệ thống hiển thị câu hỏi: **"Bạn đã có tài khoản chưa?"**

- Nếu **đã có tài khoản** → chuyển sang bước **Đăng nhập**.  
- Nếu **chưa có tài khoản** → chuyển sang bước **Đăng ký**.

### 3. Trường hợp 1 – Đăng nhập
1. Người dùng nhập **tên đăng nhập** và **mật khẩu**.  
2. Hệ thống **xác thực thông tin đăng nhập**:
   - Nếu **thông tin sai** → hiển thị thông báo lỗi và yêu cầu nhập lại.  
   - Nếu **thông tin đúng** → chuyển sang bước xác định vai trò người dùng.
3. **Xác định vai trò người dùng:**
   - Nếu là **Chủ sân** → đến **màn hình quản lý sân bóng** (xem lịch đặt, tạo sân, quản lý thông tin sân, v.v.).  
   - Nếu là **Người chơi** → đến **màn hình trang chủ đặt sân bóng** (tìm sân, xem giá, đặt sân, v.v.).

### 4. Trường hợp 2 – Đăng ký tài khoản
1. Người dùng chọn vai trò muốn đăng ký:
   - **Chủ sân** hoặc **Người chơi**.  
2. Hệ thống hiển thị form đăng ký gồm:
   - Tên tài khoản  
   - Mật khẩu  
   - Thông tin cá nhân (email, số điện thoại, v.v.)
   - ...
3. Người dùng điền thông tin và gửi yêu cầu đăng ký.
4. **Kiểm tra thông tin đăng ký:**
   - Nếu **thông tin hợp lệ** → Đăng ký thành công → chuyển sang **màn hình tương ứng** theo vai trò:
     - Chủ sân → Màn hình quản lý sân  
     - Người chơi → Trang chủ đặt sân  
   - Nếu **thông tin lỗi hoặc trùng lặp** → hiển thị thông báo lỗi và yêu cầu sửa lại.  
5. Trong một số trường hợp đặc biệt, hệ thống có thể yêu cầu **liên hệ với quản trị viên** để xác minh thông tin.
### 5. Kết thúc
Sau khi đăng nhập hoặc đăng ký thành công, người dùng được chuyển đến **giao diện chính phù hợp với vai trò** của mình và có thể bắt đầu sử dụng các chức năng của ứng dụng.


## Flow 2: Tìm kiếm sân

**Mục tiêu**: Giúp người chơi dễ dàng tìm kiếm sân bóng phù hợp theo vị trí, từ khóa hoặc bộ lọc, sau đó chọn sân để bắt đầu quá trình đặt sân.

<img width="550" alt="mobile-user-flow-Search drawio" src="https://github.com/user-attachments/assets/38271aa5-6d97-484f-8132-e327673ca83b" />

### 1. Bắt đầu
Người dùng mở **trang chủ đặt sân** sau khi đăng nhập vào ứng dụng.

### 2. Chọn phương thức tìm kiếm
Người dùng lựa chọn một trong ba phương thức tìm kiếm:
- **Theo vị trí:** tìm các sân gần khu vực của mình.
- **Theo từ khóa:** tìm sân theo tên, khu vực, hoặc loại sân mong muốn.
- **Theo bộ lọc:** lọc sân theo tiêu chí cụ thể (giá, khung giờ trống, loại sân, v.v.).

### 3. Trường hợp 1 – Tìm theo vị trí
1. Người dùng chọn mục **“Sân gần bạn”**.  
2. Ứng dụng truy cập vị trí hiện tại (hoặc khu vực được chọn) để hiển thị danh sách các sân bóng gần đó.

### 4. Trường hợp 2 – Tìm theo từ khóa
1. Người dùng nhập **từ khóa** (ví dụ: tên sân, địa chỉ, quận/huyện) vào ô tìm kiếm.  
2. Hệ thống xử lý và hiển thị **danh sách sân phù hợp** với từ khóa đã nhập.

### 5. Trường hợp 3 – Tìm bằng bộ lọc
1. Người dùng chọn mục **Bộ lọc**.  
2. Chọn các tiêu chí như:
   - Khoảng giá  
   - Loại sân (5 người, 7 người, 11 người)  
   - Thời gian trống  
   - Khu vực hoặc tiện ích bổ sung (bãi xe, phòng thay đồ, v.v.)
3. Ứng dụng trả về danh sách sân bóng phù hợp với các điều kiện lọc.

### 6. Kết quả tìm kiếm
Sau khi chọn phương thức tìm kiếm (vị trí, từ khóa hoặc bộ lọc), hệ thống hiển thị **danh sách sân bóng được đề xuất**.

### 7. Chọn sân và bắt đầu đặt sân
Người dùng chọn một sân trong danh sách hiển thị để **bắt đầu quá trình đặt sân** (chọn ngày, giờ, và xác nhận thanh toán).

### 8. Kết thúc
Quy trình tìm kiếm hoàn tất khi người dùng chọn được sân mong muốn và chuyển sang luồng **Đặt sân**.


## Flow 3: Đặt sân bóng 
<img width="550" alt="mobile-user-flow-Booking drawio" src="https://github.com/user-attachments/assets/7040afc1-cc94-4d92-a33d-60b1e9a07190" />

## Flow 4: Quản lý đặt sân bóng của chủ sân
<img width="550" alt="mobile-user-flow-Quản lý đặt sân cho chủ sân drawio" src="https://github.com/user-attachments/assets/0b40ed8c-e0be-4369-9761-01c3aa7bbb79" />

> Add supporting diagrams in `diagrams/flow-booking.png` or similar when available.
