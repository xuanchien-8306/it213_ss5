**Phương án lựa chọn: Phương án B**

**Phân tích phương án chọn:**

Phương án B là phương án tối ưu vì mô tả rõ ràng mục đích nghiệp vụ của từng Tool, đồng thời cung cấp đầy đủ thông tin về các tham số đầu vào và điều kiện sử dụng. Trong cơ chế Function Calling của Spring AI, LLM dựa vào metadata như tên Tool, description và schema của tham số để xác định Tool nào phù hợp với yêu cầu của người dùng và tạo arguments tương ứng.

Đối với `getRoomAvailability`, mô tả đã phân biệt rõ chức năng là **kiểm tra phòng trống**, đồng thời chỉ ra ba tham số quan trọng là `checkInDate`, `checkOutDate` và `roomType`. Việc chỉ rõ định dạng ngày `yyyy-MM-dd` và đưa ra ví dụ về loại phòng như `Deluxe`, `Standard` giúp LLM trích xuất và truyền tham số chính xác hơn.

Đối với `calculateTotalPrice`, mô tả xác định rõ chức năng là **tính tổng chi phí lưu trú**, sử dụng `roomType` và `numberOfDays`. Điều kiện `numberOfDays` phải lớn hơn 0 cũng giúp hạn chế việc LLM tạo arguments không hợp lệ. Đặc biệt, việc nêu rõ Tool này được gọi sau khi đã xác định loại phòng và số ngày lưu trú giúp LLM hiểu được ngữ cảnh và thứ tự nghiệp vụ giữa hai Tool.

Nhờ description có tính **nghiệp vụ, cụ thể và không trùng lặp**, LLM có khả năng phân biệt tốt giữa hai hành động: một Tool dùng để kiểm tra khả năng đặt phòng, Tool còn lại dùng để tính chi phí. Điều này làm giảm nguy cơ gọi nhầm Tool hoặc truyền thiếu tham số bắt buộc.

**Phân tích các phương án loại trừ:**

**Phương án A:** Mô tả quá ngắn và thiếu thông tin về tham số. Cả hai Tool đều chỉ được mô tả bằng mục đích tổng quát là kiểm tra phòng hoặc tính giá. LLM có thể hiểu được chức năng cơ bản nhưng khó biết chính xác cần sử dụng những dữ liệu nào, đặc biệt là định dạng ngày, loại phòng và điều kiện của số ngày lưu trú. Điều này làm tăng nguy cơ sinh arguments thiếu hoặc sai kiểu dữ liệu khi Function Calling.

**Phương án C:** Mô tả tập trung quá nhiều vào chi tiết kỹ thuật nội bộ như `BookingService`, JPA, MySQL, bảng `room_status` và cách thực hiện câu lệnh truy vấn. Đây không phải là thông tin cần thiết để LLM lựa chọn Tool. LLM cần biết **Tool làm gì, khi nào sử dụng và cần những tham số nào**, thay vì biết Tool được triển khai bằng JPA hay truy cập bảng nào trong database. Ngoài ra, mô tả `calculateTotalPrice` chỉ nhấn mạnh việc nhận `String`, `int` và thực hiện phép nhân, nhưng chưa mô tả rõ ngữ cảnh nghiệp vụ và điều kiện sử dụng. Vì vậy, phương án C có thể làm tăng nhiễu thông tin và không tối ưu cho việc định tuyến Tool.

**Kết luận:** Phương án B phù hợp nhất vì metadata mô tả theo hướng **rõ mục đích nghiệp vụ, đầy đủ tham số, có ràng buộc dữ liệu và phân biệt rõ ngữ cảnh sử dụng của từng Tool**. Đây là cách giúp Spring AI cung cấp thông tin hiệu quả cho LLM trong quá trình Function Calling, từ đó tăng độ chính xác khi lựa chọn Tool và sinh tham số đầu vào.
