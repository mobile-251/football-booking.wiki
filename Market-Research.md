# Nghiên cứu thị trường
## Khảo sát

### Phân tích chi tiết khảo sát người dùng

#### I. Tổng quan khảo sát

Khảo sát gồm **166 mẫu hợp lệ**, tập trung vào hành vi đặt sân bóng đá và kỳ vọng đối với ứng dụng đặt sân online. Các nhóm câu hỏi chính bao gồm: nhân khẩu học, hành vi đặt sân, khó khăn trong quy trình hiện tại, mức độ quan trọng của các tính năng, và kỳ vọng về sản phẩm.

#### II. Phân tích hành vi người dùng

1. **Độ tuổi và tần suất chơi:**
   Nhóm tuổi chủ yếu nằm trong khoảng **18–30 tuổi**, tương ứng với nhóm có tần suất chơi cao (từ 2–4 lần/tuần). Đây là đối tượng năng động, có thói quen sử dụng smartphone thường xuyên — phù hợp cho ứng dụng đặt sân online.

2. **Vai trò và cách đặt sân:**
<p align="center">
  <img src="images/2.Hanh-vi_Vai-tro.png"><br><br>
  <em>Hình 1: Vai trò</em>
</p>

<p align="center">
  <img src="images/2.Hanh-vi_Hinh-thuc-dat-san.png"><br>
  <em>Hình 2: Cách đặt sân</em>
</p>

   Phần lớn người tham gia đóng vai trò **"người chơi" hoặc "người đặt sân cho đội"**.
   Hình thức đặt sân phổ biến nhất hiện nay là **liên hệ trực tiếp** hoặc **thông qua bạn bè**, cho thấy thị trường còn thiếu nền tảng trung gian đáng tin cậy.

3. **Thời điểm đặt sân:**
<p align="center">
  <img src="images/2.Hanh-vi_Thoi-gian-dat-san.png"><br>
  <em>Hình 3: Thời điểm đặt sân</em>
</p>

   Đa số người dùng **đặt sân trong khoảng 3–7 ngày trước trận**. Điều này thể hiện nhu cầu dự báo lịch và khả năng điều chỉnh linh hoạt, là cơ hội để app cung cấp tính năng **"xem lịch trống theo thời gian thực"** hoặc **"đổi/hủy nhanh"**.

#### III. Khó khăn và trải nghiệm hiện tại

1. **Khó khăn chính:**
<p align="center">
  <img src="images/3.Kho-khan_pareto.png"><br><br>
  <em>Hình 4: Tỷ trọng và mức ảnh hưởng của các khó khăn trong đặt sân</em>
</p>

<p align="center">
  <img src="images/3.Kho-khan_khong-hai-long.png"><br>
  <em>Hình 5: Trải nghiệm không hài lòng khi đặt </em>
</p>

   Các vấn đề thường gặp gồm:

   * **Giá sân không minh bạch hoặc thay đổi theo khung giờ.**
   * **Khó tìm sân trống hoặc bị trùng lịch.**
   * **Liên hệ chủ sân chậm hoặc không phản hồi.**
   * **Thiếu chính sách hủy/hoàn tiền rõ ràng.**

2. **Trải nghiệm tiêu cực:**
   Phân tích từ khóa tự do cho thấy các cụm "trùng lịch", "chủ sân không phản hồi", "thanh toán rắc rối" xuất hiện với tần suất cao. Đây là các điểm nghẽn chính trong hành trình người dùng cần được giải quyết trong giai đoạn MVP.

#### IV. Mức độ quan trọng của các tính năng
<p align="center">
  <img src="images/4.Tinh-nang_Do-quan-trong.png"><br>
  <em>Hình 6: Điểm quan trọng của từng tính năng</em>
</p>

<p align="center"> 
<img src="images/4.Tinh-nang_Do-quan-trong-by-fea.png"><br> 
<em>Hình 7: Thứ tự quan trọng của từng tính năng</em>
</p>

<p align="center">
  <img src="images/4.Tinh-nang_mong-muon.png"><br>
  <em>Hình 8: Tính năng mong muốn có trong ứng dụng đặt sân</em>
</p>

Người dùng đánh giá cao nhất các tính năng **giúp việc đặt sân trở nên nhanh, minh bạch và thuận tiện**. Dữ liệu cho thấy các tính năng liên quan đến **lịch đặt sân, vị trí sân và thanh toán** chiếm tỷ lệ **Top2Box (mức 4–5)** cao nhất, đồng thời cũng xuất hiện thường xuyên nhất trong câu hỏi mở về “tính năng mong muốn”.

| **Tính năng**                                                          | **Ý nghĩa hành vi**                                                             | **Nhận định và ưu tiên phát triển**                                                                                               |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Đặt sân theo khung giờ có sẵn / Xem lịch trống theo thời gian thực** | Giúp người chơi dễ dàng xem sân trống, tránh trùng lịch, giảm thời gian liên hệ | **Cốt lõi (Must-have)** — là yếu tố được đánh giá cao nhất cả về điểm trung bình (~4.4) lẫn tần suất chọn (trên 75%)              |
| **Thanh toán online an toàn**                                          | Tạo sự tin cậy và tiện lợi trong quá trình giữ sân                              | **Bắt buộc (Must-have)** — thuộc nhóm tính năng nền tảng, được hơn 70% người dùng đánh giá là quan trọng hoặc rất quan trọng      |
| **Tìm sân gần vị trí hiện tại**                                        | Hỗ trợ người dùng linh hoạt khi di chuyển, tìm sân nhanh theo khu vực           | **Quan trọng (Experience enhancer)** — mang lại lợi ích rõ ràng về tiện ích và trải nghiệm                                        |
| **Giá rõ ràng, niêm yết**                                              | Đảm bảo tính minh bạch và giảm rủi ro khi thỏa thuận                            | **Niềm tin và minh bạch (Trust builder)** — được xếp thứ hai về tần suất mong muốn (≈ 58%)                                        |
| **Ưu đãi/khuyến mãi đội bóng**                                         | Tạo động lực quay lại, tăng mức độ trung thành                                  | **Chiến lược tăng trưởng (Retention lever)** — tác động đến tần suất sử dụng, nhưng không phải yếu tố quyết định lựa chọn ban đầu |
| **Nhận thông báo khi gần giờ đá / Nhắc lịch tự động**                  | Hỗ trợ quản lý thời gian, giảm bỏ lỡ lịch                                       | **Bổ trợ (Nice-to-have)** — giá trị phụ trợ, nên triển khai ở giai đoạn sau                                                       |


**Tổng kết:**
Người dùng tập trung vào **ba trụ cột cốt lõi** của sản phẩm:

1. **Đặt sân nhanh và chính xác (real-time scheduling)**
2. **Thanh toán và giá minh bạch (trust & convenience)**
3. **Tìm sân thuận tiện theo vị trí (location-based search)**

Các tính năng khuyến khích như **ưu đãi**, **nhắc lịch**, hay **chia sẻ cho đội** nên được phát triển ở giai đoạn mở rộng nhằm tăng **tỷ lệ quay lại và mức độ gắn bó với ứng dụng**.


#### V. Mức độ sẵn sàng sử dụng ứng dụng
<p align="center">
  <img src="images/6.Muc-do-san-sang.png"><br>
  <em>Hình 9: Mức độ sẵn sàng sử dụng ứng dụng</em>
</p>

Khoảng **trên 70% người được hỏi** đánh giá **mức độ sẵn sàng từ 4–5/5**, cho thấy thái độ tích cực đối với việc chuyển đổi sang nền tảng số. Tuy nhiên, nhóm còn lại tỏ ra e ngại về độ tin cậy và quy trình thanh toán — đây là rào cản cần truyền thông mạnh mẽ.

#### VII. Đánh giá giả định ban đầu

| Giả định ban đầu                                          | Kết quả kiểm chứng                                        | Đánh giá          |
| --------------------------------------------------------- | --------------------------------------------------------- | ----------------- |
| Người dùng gặp khó khi tìm sân trống và xác nhận nhanh    | Có, "trùng lịch" và "liên hệ chậm" chiếm tỷ trọng cao     | **Được xác nhận** |
| Người dùng ưu tiên đổi/hủy linh hoạt và thanh toán online | Cả hai nằm trong nhóm tính năng điểm cao nhất             | **Được xác nhận** |
| Người chơi đặt sân sát ngày                               | Đa số đặt trong 3–7 ngày hoặc ít hơn                      | **Được xác nhận** |
| Giá chưa minh bạch là vấn đề chính                        | Từ khóa "giá", "hết sân", "không rõ ràng" xuất hiện nhiều | **Được xác nhận** |

#### VIII. Insight & Cơ hội phát triển sản phẩm

1. **Tối ưu trải nghiệm đặt sân:**
   Cung cấp **lịch trống real-time**, xác nhận nhanh, và tự động thông báo thay đổi.

2. **Tăng độ tin cậy:**
   Tích hợp **CSKH online**, **đánh giá sân thực tế**, và **xếp hạng chủ sân**.

3. **Chính sách minh bạch:**
   Đưa ra **quy trình đổi/hủy rõ ràng**, **hoàn tiền tự động**, và **bảng giá công khai**.

4. **Gia tăng giá trị cộng đồng:**
   Cho phép **chia sẻ lịch cho đội**, **tính năng nhắc giờ**, và **ưu đãi nhóm thân thiết**.

5. **Chiến lược tăng trưởng:**
   Giai đoạn đầu tập trung nhóm **người chơi 18–30 tuổi**, tạo lòng tin qua **ưu đãi và tốc độ đặt nhanh**, sau đó mở rộng sang **chủ sân và đội nghiệp dư**.

## So sánh sản phẩm (>=5) 
| # | Sản phẩm | Link | Tính năng nổi bật |       Ghi chú      | 
|---|----------|------|-------------------|--------------------|
| 1 | Alobo | [Alobo](https://app.alobo.vn/) | Nền tảng đặt sân đa môn thể thao, cho phép người dùng dễ dàng tìm kiếm và đặt sân cho nhiều môn, bao gồm bóng đá. Quy trình thao tác đơn giản, tiện lợi:<br>• Tìm địa điểm → chọn sân → chọn ngày giờ → nhập thông tin → thanh toán. | Tính năng tìm kiếm theo khu vực chưa được tối ưu. Dù có thể lọc theo vị trí, ứng dụng không hiển thị danh sách tỉnh/thành. Sau khi có thay đổi hành chính, hệ thống vẫn sử dụng đơn vị quận/phường cũ, chưa cập nhật tên xã hoặc khu vực mới. Không cung cấp dịch vụ đặt trọng tài. |
| 2 | HiSport | [HiSport](https://play.google.com/store/apps/details?id=vn.vietcas.hisport&hl=en) | Nền tảng đặt sân đa môn thể thao, hỗ trợ nhiều loại hình như bóng đá, cầu lông, tennis,... Ứng dụng có hệ thống sân phong phú và chức năng tìm kiếm – lọc theo khu vực hoạt động hiệu quả, giúp người dùng dễ dàng tìm và đặt sân phù hợp nhu cầu. Quy trình thao tác đơn giản, thân thiện: <br>• Chọn địa điểm → Chọn sân → Chọn thời gian → Nhập thông tin → Thanh toán. | Tồn tại lỗi UI trong bộ lọc khoảng cách: khi chọn các tùy chọn như “dưới 1 km”, “dưới 3 km”, “dưới 5 km”,... thì kết quả không hiển thị ngay trên giao diện. Chỉ khi nhấn “Áp dụng” và quay lại bộ lọc, người dùng mới thấy thay đổi được cập nhật. Có thể là do lỗi two-way binding chưa đồng bộ trong phần xử lý giao diện. |
| 3 | Thế Giới Thể Thao | [Thế giới thể thao](https://thegioithethao.vn/san-the-thao) | <br>• Hỗ trợ đa môn thể thao, trong đó có bóng đá. <br>• Hỗ trợ đặt sân. <br>• Tìm đối thủ <br>• Tìm kiếm địa điểm theo khu vực. | Tương tự các nền tảng khác, hệ thống chưa cập nhật ranh giới hành chính sau khi sáp nhập tỉnh/huyện. Ngoài ra, không hỗ trợ đặt trọng tài. Bộ lọc giá chỉ bao gồm các mức 500K–1M VND, 1M–2M VND, 2M–3M VND, 3M–4M VND, trong khi hầu hết sân bóng tại Việt Nam có giá khoảng 300K–400K, khiến bộ lọc này thiếu tính thực tế. Không cung cấp dịch vụ đặt trọng tài. |
| 4 | Đặt Sân 247 | [Đặt sân 247](https://datsan247.com/) | Hỗ trợ đặt sân thể thao trên toàn quốc, bao gồm nhiều môn thể thao khác nhau, với giá cả minh bạch và tích hợp thanh toán trực tuyến. | Chưa bao phủ đầy đủ các khu vực nhỏ (ví dụ: không có sân tại khu vực Biên Hòa, Đồng Nai). Bộ lọc vị trí chưa được tối ưu — người dùng không thể tìm theo tỉnh/thành, mà phải chọn trực tiếp tọa độ bản đồ (ví dụ: “XWG5+H49, Tân Hòa, Biên Hòa, Đồng Nai”), gây bất tiện khi sử dụng. Ngoài ra, hệ thống vẫn sử dụng ranh giới hành chính cũ sau khi sáp nhập quận/huyện, khiến trải nghiệm tìm kiếm vị trí kém trực quan. Không cung cấp dịch vụ đặt trọng tài. |
| 5 | Sân Bóng Totti | [Sân Bóng Totti](https://sanbongtotti.vn/book-pitch/book/) | • Hệ thống đặt sân cho chuỗi sân bóng Totti. <br>• Cho phép người dùng xem các khung giờ trống. <br>• Chọn khoảng thời gian và xác nhận đặt sân trực tiếp trên website. | Chỉ giới hạn trong mạng lưới sân của Totti, nên không phải khu vực nào cũng có sân trống. Trải nghiệm người dùng còn bất tiện: khi chọn giờ bắt đầu, hệ thống không tự động lọc các giờ kết thúc sớm hơn giờ bắt đầu. Ngoài ra, khi chọn 5:00 sáng, hệ thống yêu cầu bắt đầu từ 5:30 sáng nhưng lại không cho phép người dùng chọn trực tiếp “5:30” làm giờ bắt đầu. Không cung cấp dịch vụ đặt trọng tài. |
| 6 | Sporta | [Sporta](https://play.google.com/store/apps/details?id=vn.sporta.sportaandroid) | Ứng dụng tập trung vào kết nối và quản lý cộng đồng người chơi bóng đá, cho phép người dùng tạo – quản lý đội bóng, tìm đối thủ phù hợp và tham gia các trận đấu một cách linh hoạt. Ngoài ra, người dùng có thể:<br>• Theo dõi và cập nhật thành tích đội bóng.<br>• Đánh giá, xếp hạng và tham gia các thử thách theo mùa.<br>• Xây dựng hồ sơ cá nhân với điểm phong độ và danh hiệu.<br>• Giao diện hiện đại, trải nghiệm mang tính cạnh tranh cao. | Ứng dụng thiên về tính năng gamification và quản lý đội bóng, thay vì tập trung vào đặt sân. Việc hỗ trợ đặt sân còn hạn chế, chủ yếu phụ thuộc vào đối tác liên kết trong từng khu vực. |

# Bảng tổng hợp so sánh theo tiêu chí 
| # | Sản phẩm | Dễ sử dụng | Mức độ phù hợp với sinh viên | Ghi chú | 
|---|----------|------------|------------------------------|---------| 
| 1 | Alobo | 4 | Cao | Ứng dụng thân thiện, thao tác đặt sân nhanh chóng, hỗ trợ đa môn thể thao. |
| 2 | Hisport | 4 | Cao | Giao diện trực quan, nhiều sân thể thao, lọc tìm kiếm hiệu quả. |
| 3 | Thế Giới Thể Thao | 4 | Cao | Hỗ trợ nhiều loại sân, phù hợp người dùng mới bắt đầu đặt sân online. |
| 4 | Đặt Sân 247 | 3 | Trung Bình | Có nhiều sân nhưng chức năng tìm kiếm chưa tối ưu, làm giảm trải nghiệm người dùng. |
| 5 | Sân Bóng Totti | 3 | Trung Bình | Phù hợp người chơi tại khu vực cụ thể, ít sân hơn so với các nền tảng khác. |
| 6 | Sporta | 1 | Thấp | Phù hợp với việc quản lý đội bóng và kết nối người chơi hơn là đặt sân. |

# Danh sách hình ảnh minh chứng sử dụng app/web.
<br>• **Ảnh minh chứng sử dụng mobile app Alobo.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/6334f604-5ada-4005-a61c-75d22ae356c1" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 10. Giao diện mobile app Alobo .</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/bc0030b8-857c-43a6-a323-86e2fdbb9745" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 11. Tính năng tìm sân bóng theo tên.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ce1124ef-af6a-47b8-a7f2-6abfe3e56840" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 12. Chi tiết sân bóng.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/dc78ee8f-13eb-4aae-a938-867be48fbfe1" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 13. Xem thời gian trống và chọn thời gian thích hợp.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/88cd7a9c-4d29-49a0-a723-8d5ae4552a1b" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 14. Nhập thông tin và thanh toán.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/85d6b22c-7c24-41b7-9070-36db5ab7592f" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 15. Tìm sân còn trống theo môn thể thao, ngày, giờ, khu vực, khoảng cách,... .</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/78a0ac88-21a6-4cb8-b27d-5eb1c749bfc5" alt="Ảnh minh chứng Alobo"><br>
  <em>Hình 16. Tìm đối thủ theo môn thể thao, ngày, giờ, khu vực, khoảng cách,... .</em>
</p>

<br>• **Ảnh minh chứng sử dụng mobile app HiSport.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/c7ff499e-ee44-43fb-9358-d2a8643797c4" alt="Ảnh minh chứng HiSport"><br>
  <em>Hình 17. Giao diện mobile app HiSport.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/7d9d73e0-9b37-4dbe-b38c-f62b4020c597" alt="Ảnh minh chứng HiSport"><br>
  <em>Hình 18. Tìm kiếm sân bóng theo tên.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/48629e56-4911-4507-b60c-14e10f6b8a9b" alt="Ảnh minh chứng HiSport"><br>
  <em>Hình 19. Xem chi tiết sân bóng.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/012eada4-3699-42f4-a514-0dd63debddd8" alt="Ảnh minh chứng HiSport"><br>
  <em>Hình 20. Chọn ngày, giờ, loại sân(sân 5, sân 7,...), vị trí sân(sân 1, sân 2,...) và tiến hành đặt sân.</em>
</p>

<br>• **Ảnh minh chứng sử dụng web app Thế giới thể thao.**
<p align="center">
  <img src="https://github.com/user-attachments/assets/6f24554e-00d2-46a0-8b97-406ab81ddfa9" alt="Ảnh minh chứng Thế Giới Thể Thao"><br>
  <em>Hình 21. Giao diện web Thế Giới Thể Thao.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3a6040be-6f23-4d0c-96d3-b470c44f625a" alt="Ảnh minh chứng Thế Giới Thể Thao"><br>
  <em>Hình 22. Tính năng tìm sân bóng theo tên.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ef197b3a-2c78-4def-a932-b368c07077e1" alt="Ảnh minh chứng Thế Giới Thể Thao"><br>
  <em><strong>Hình 23.</strong> Tính năng tìm kiếm sân bóng theo vị trí.</em><br>
  <small><em>Ghi chú: Chưa thực hiện sáp nhập tỉnh thành.</em></small>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/54748d9e-5874-4515-b4d4-1f1331a76411" alt="Ảnh minh chứng Thế Giới Thể Thao"><br>
  <em><strong>Hình 24.</strong> Tính năng tìm sân bóng theo giá tiền.</em><br>
  <small><em>Ghi chú: Chỉ cho tìm theo các sân với giá tiền &gt; 500 trong khi các sân phần lớn có giá từ 300 - 400.</em></small>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/77bf99a1-d16f-447d-a6c9-ae4857003027" alt="Ảnh minh chứng Thế Giới Thể Thao"><br>
  <em>Hình 25. Đặt sân bóng theo yêu cầu hoặc theo các khung giờ cố định.</em>
</p>

<br>• **Ảnh minh chứng sử dụng web app Đặt Sân 247.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/376fb4d4-bae3-443d-a321-54af6cbe7f49" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 26. Giao diện Web Đặt sân 247.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/c6b82113-2354-41ce-887c-a2d14b50fef1" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 27. Tính năng tìm sân bóng theo tên.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/dbcf9bd5-85bc-44a1-9cfb-580610635fb7" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 28. Tính năng tìm sân bóng theo tên(Result).</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/99b71547-4741-4e18-8979-dca1c7c8e2ea" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em><strong>Hình 29. Tính năng tìm kiếm sân bóng theo vị trí. </strong> </em><br>
  <small><em>Ghi chú: Tính năng tìm kiếm sân bóng theo vị trí bị lỗi. </em></small>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/640b7066-8b36-4ab7-becf-ca088252c36f" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 30. Xem chi tiết sân bóng.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/1258bc48-8e64-4b06-87ea-60fcc9fd0f1c" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 31. Chọn khung giờ và đặt sân.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/26e7fed4-1ab5-4c60-ad5f-191ad7bd5d48" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 32. Nhập thông tin và thanh toán.</em>
</p>

<br>• **Ảnh minh chứng sử dụng mobile app Đặt Sân 247.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/a9eaed91-56da-4926-a178-b02cd485d9b9" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 33. Giao diện Web Đặt sân 247.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f10dccaf-3a23-44db-a474-0aadcfd81f46" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 34. Tính năng tìm sân bóng theo tên.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/f083e370-afea-440f-b881-feaa3214f38e" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em><strong>Hình 35. Tính năng tìm kiếm sân bóng theo vị trí. </strong> </em><br>
  <small><em>Ghi chú: Chỉ cho phép tìm theo tọa độ trực tiếp trên bản đồ. </em></small>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/ab4f4528-277b-4b9f-ae96-f4d37339e126" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 36. Xem chi tiết sân bóng.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/af46c0b4-6ed5-448c-95bd-125d92337d99" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 37. Chọn khung giờ và đặt sân.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/3c45f992-c8f9-4f1b-9d89-4f39b0e32816" alt="Ảnh minh chứng Đặt sân 247"><br>
  <em>Hình 38. Nhập thông tin và thanh toán.</em>
</p>

<br>• **Ảnh minh chứng sử dụng web app Sân Bóng Totti.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/71898987-3036-4aeb-b774-f3eda4698cb7" alt="Ảnh minh chứng Sân bóng Totti"><br>
  <em>Hình 39. Giao diện Web Sân bóng Totti.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e3ad9d3f-a816-412d-8126-aaf882d72eaa" alt="Ảnh minh chứng Sân bóng Totti"><br>
  <em>Hình 40. Xem lịch trống.</em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/be7559ee-fc0d-4fc4-8025-d3e84c4f6f62" alt="Ảnh minh chứng Sân bóng Totti"><br>
  <em>Hình 41. Điền thông tin và giờ đặt sân. </em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/2e27b65e-c489-4a09-8403-3833f378c829" alt="Ảnh minh chứng Sân bóng Totti"><br>
  <em>Hình 42. Kiểm tra và tiến hành đặt sân nếu thời gian hợp lệ. </em> <br>
  <small><em>Ghi chú: Trải nghiệm khá tệ, không xác thực SĐT, không tự lọc thời gian đã qua trong ngày. </em></small>
</p>

<br>• **Ảnh minh chứng sử dụng mobile app Sporta.**

<p align="center">
  <img src="https://github.com/user-attachments/assets/ae12197b-3b1a-42fd-acaf-31a46e2e6c2c" alt="Ảnh minh chứng Sporta"><br>
  <em>Hình 43. Giao diện mobile app Sporta, xem các bài đăng(chia sẻ về bóng đá, tìm đối thủ,...) </em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/113f17ef-8837-4061-bd96-0cc28d12af67" alt="Ảnh minh chứng Sporta"><br>
  <em>Hình 44. Thống kê các người chơi, câu lạc bộ trong khu vực và các trận đấu. </em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/af9536e3-ab41-4f05-8bd2-33d4ada7c406" alt="Ảnh minh chứng Sporta"><br>
  <em>Hình 45. Các chức năng như tạo trận đấu, tìm sân bóng, chia sẻ thông tin sân, tạo câu lạc bộ, đăng bài viết, ... </em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/59f6f23d-3760-4b2f-a920-2098c869644f" alt="Ảnh minh chứng Sporta"><br>
  <em>Hình 46. Mời người chơi để cùng tham gia tranh tài. </em>
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/636120f3-e245-4eb2-863c-fa29464992d4" alt="Ảnh minh chứng Sporta"><br>
  <em>Hình 47. Thông kê số trận thắng/hòa/thua, thống kê về mặt thể lực, để đánh giá xem đội bóng mạnh/trung bình/yếu. </em>
</p>

# 🧩 Insights
## ⚽ Insight 1 — Góc nhìn người chơi

Người chơi bóng đá phong trào rất coi trọng việc hiển thị thời gian trống theo thời gian thực, giá thuê minh bạch, và trải nghiệm đặt sân mượt mà.
Phần lớn người dùng mong muốn xem ngay khung giờ trống mà không cần gọi cho quản lý sân hay dựa vào lịch thủ công lỗi thời.
Quy trình thanh toán nhanh chóng và rõ ràng là yếu tố quan trọng giúp duy trì niềm tin và sự tiện lợi, đặc biệt đối với những người đặt sân gấp hoặc trong khung giờ cao điểm.

## 🏟️ Insight 2 — Góc nhìn chủ sân

Các chủ sân bóng thường gặp khó khăn trong việc quản lý lịch hoạt động hiệu quả và cập nhật tình trạng sân kịp thời.
Nhiều người vẫn sử dụng công cụ thủ công như bảng tính Excel hoặc tin nhắn, dẫn đến trùng lịch và thiếu đồng bộ.
Họ đang tìm kiếm các công cụ tự động hóa giúp:

⚙️ Tối ưu hóa việc sử dụng sân, giảm thời gian sân trống.

💬 Đơn giản hóa giao tiếp và quản lý khách hàng.

📈 Tăng tỷ lệ đặt sân mà không cần thêm nhiều công việc hành chính.

# 💡 Khoảng trống & Cơ hội

Mặc dù thị trường Việt Nam đã có nhiều ứng dụng đặt sân, chưa nền tảng nào thực sự kết nối toàn diện cả hai phía — người chơi và chủ sân.
Hầu hết các giải pháp hiện nay chỉ tập trung vào trải nghiệm người dùng hoặc công cụ quản lý sân, hiếm khi kết hợp cả hai trong cùng một hệ sinh thái.

👉 Đây chính là cơ hội rõ ràng để xây dựng một nền tảng “tất cả trong một” (all-in-one), kết hợp:

📅 Lịch sân trực tiếp với giá thuê minh bạch và cập nhật theo thời gian thực.

🤝 Tính năng ghép đội và tìm đối thủ cho người chơi phong trào hoặc thi đấu giao hữu.

📊 Công cụ quản lý sân tích hợp: theo dõi đặt chỗ, thanh toán và dữ liệu khách hàng.

🌍 Tầm nhìn & Mở rộng

Bằng cách kết hợp hai góc nhìn này, nền tảng có thể tạo ra hiệu ứng mạng lưới mạnh mẽ. Người chơi tìm sân nhanh hơn, còn chủ sân tăng khả năng hiển thị và hiệu suất khai thác.

📍 Ngắn hạn: Tập trung phục vụ cộng đồng địa phương tại phường Hố Nai, xây dựng nền tảng người dùng tích cực và hệ thống sân uy tín.

🚀 Dài hạn: Mở rộng toàn quốc, hướng tới trở thành nền tảng đặt sân bóng hàng đầu Việt Nam, phục vụ hệ sinh thái thể thao phong trào đang ngày càng phát triển.

