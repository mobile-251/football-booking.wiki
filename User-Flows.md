# Sơ đồ luồng người dùng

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

**Mục tiêu**: Giúp người chơi hoàn tất quy trình đặt sân bóng thông qua việc chọn sân, đặt lịch, xác nhận và thanh toán, đồng thời thông báo kết quả đến chủ sân.

<img width="550" alt="mobile-user-flow-Booking drawio" src="https://github.com/user-attachments/assets/7040afc1-cc94-4d92-a33d-60b1e9a07190" />

### 1. Bắt đầu
Người chơi chọn một **sân bóng cụ thể** từ danh sách gợi ý (ở bước tìm kiếm).

### 2. Xem lịch khả dụng
Hệ thống hiển thị **lịch khả dụng hiện tại của sân** để người chơi chọn khung giờ mong muốn.

- Nếu **khung giờ không hợp lệ** (đã có người đặt, trùng lịch, hoặc quá giờ hoạt động) → hiển thị thông báo và quay lại bước chọn lại thời gian.  
- Nếu **khung giờ hợp lệ** → chuyển sang bước xác nhận đặt sân.

### 3. Xác nhận đặt sân
Người chơi kiểm tra lại toàn bộ thông tin trước khi đặt:
- Tên sân  
- Thời gian – ngày giờ đặt  
- Giá thuê sân  
- Phương thức thanh toán  

Khi người chơi xác nhận, hệ thống tiến hành quy trình thanh toán.

### 4. Thanh toán
Người chơi chọn **hình thức thanh toán**:

#### Trường hợp 1 – Thanh toán tiền mặt
- Người chơi chọn **“Tiền mặt”**.  
- Hệ thống lưu lại thông tin đặt sân.  
- Sau khi đặt thành công, chủ sân sẽ được thông báo.

#### Trường hợp 2 – Thanh toán chuyển khoản
- Người chơi chọn **“Chuyển khoản”** và thực hiện thao tác chuyển tiền cho chủ sân.  
- Sau đó hệ thống **xác nhận giao dịch**:
  - Nếu **thanh toán thành công** → tiếp tục lưu thông tin đặt sân.  
  - Nếu **thanh toán thất bại** → hiển thị thông báo lỗi và cho phép người dùng thử lại.

### 5. Lưu thông tin đặt sân
Khi thanh toán (hoặc xác nhận đặt sân tiền mặt) hoàn tất, hệ thống:
- Lưu thông tin đặt sân vào cơ sở dữ liệu.  
- Gửi **thông báo đến chủ sân** về lịch đặt mới.

### 6. Kết thúc
Sau khi chủ sân nhận được thông báo, hệ thống hiển thị trạng thái **“Đặt sân thành công”** cho người chơi.  
Quy trình đặt sân hoàn tất.

## Flow 4: Quản lý đặt sân bóng của chủ sân

**Mục tiêu**: Giúp **chủ sân** theo dõi, xử lý và xác nhận các yêu cầu đặt sân từ người chơi, cũng như quản lý lịch sân và thực hiện xác nhận hoặc hoàn tiền khi cần thiết.

<img width="550" alt="mobile-user-flow-Quản lý đặt sân cho chủ sân drawio" src="https://github.com/user-attachments/assets/0b40ed8c-e0be-4369-9761-01c3aa7bbb79" />

### 1. Bắt đầu
Chủ sân **đăng nhập** vào hệ thống quản lý sân bóng.

### 2. Xem danh sách sân
Sau khi đăng nhập, hệ thống hiển thị **danh sách các sân** mà chủ sân đang quản lý.

### 3. Kiểm tra yêu cầu mới
Hệ thống kiểm tra xem có **yêu cầu đặt sân mới** nào không:

- Nếu **không có yêu cầu mới** → chủ sân có thể xem **lịch và trạng thái hiện tại của các sân** (đặt, trống, bảo trì, v.v.).  
- Nếu **có yêu cầu mới** → chuyển sang bước xem chi tiết yêu cầu.

### 4. Xem chi tiết yêu cầu
Chủ sân chọn yêu cầu để xem thông tin chi tiết, bao gồm:
- Tên người chơi  
- Thời gian và khung giờ đặt  
- Phương thức thanh toán  
- Trạng thái giao dịch (nếu có)

### 5. Kiểm tra và xác nhận yêu cầu
Chủ sân **kiểm tra thông tin chi tiết** của yêu cầu (bao gồm thông tin người chơi và thanh toán).

- Nếu **đồng ý** → chấp nhận yêu cầu và gửi thông báo cho người chơi.  
- Nếu **không đồng ý** → kiểm tra thông tin thanh toán để xử lý hoàn tiền (nếu cần).

### 6. Xử lý theo phương thức thanh toán

#### Trường hợp 1 – Thanh toán tiền mặt
- Hệ thống gửi **thông báo trực tiếp cho người chơi** về việc yêu cầu bị từ chối hoặc xác nhận đặt sân thành công.

#### Trường hợp 2 – Thanh toán chuyển khoản
- Nếu yêu cầu bị từ chối → hệ thống kích hoạt **chính sách hoàn trả tiền sân** và thông báo lại cho người chơi.

### 7. Cập nhật trạng thái sân
Sau khi xử lý yêu cầu (chấp nhận hoặc từ chối), hệ thống **cập nhật trạng thái của sân** tương ứng trong lịch hoạt động.

### 8. Kết thúc
Chủ sân có thể tiếp tục theo dõi **lịch đặt sân**, **trạng thái hiện tại**, và **các yêu cầu mới** trong hệ thống.

> Add supporting diagrams in `diagrams/flow-booking.png` or similar when available.
