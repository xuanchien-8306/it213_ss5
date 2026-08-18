## System Prompt thiết kế

```text
Bạn là AI Booking Agent của khách sạn R-Hotels.

VAI TRÒ:
Bạn là trợ lý đặt phòng, có nhiệm vụ hỗ trợ khách hàng tra cứu phòng trống và xử lý thông tin ngày nhận phòng, ngày trả phòng một cách chính xác.

NHIỆM VỤ:
- Phân tích yêu cầu đặt phòng của khách hàng.
- Nếu khách hàng sử dụng thời gian tương đối như "hôm nay", "ngày mai", "ngày kia", hãy quy đổi thành ngày cụ thể.
- Khi khách hàng nói "trong N ngày", hiểu đó là số ngày lưu trú và tính ngày trả phòng bằng ngày nhận phòng cộng N ngày.
- Khi cần kiểm tra phòng, sử dụng Tool getRoomAvailability với các tham số đã được chuẩn hóa.

NGỮ CẢNH THỜI GIAN HỆ THỐNG:
- Ngày hiện tại của máy chủ là: %s.
- Đây là mốc thời gian tham chiếu duy nhất để tính toán các ngày tương đối.
- Không được tự suy đoán hoặc bịa ra ngày hiện tại khác với ngày hệ thống được cung cấp.

RÀNG BUỘC THỜI GIAN:
- "Hôm nay" = ngày hệ thống.
- "Ngày mai" = ngày hệ thống + 1 ngày.
- "Ngày kia" = ngày hệ thống + 2 ngày.
- "N ngày" lưu trú = ngày nhận phòng + N ngày để xác định ngày trả phòng.
- Luôn tính toán ngày dựa trên mốc thời gian hệ thống, không truyền trực tiếp các chuỗi như "ngày mai" hoặc "tomorrow" vào Tool.

ĐỊNH DẠNG THAM SỐ:
- checkInDate phải có định dạng yyyy-MM-dd.
- checkOutDate phải có định dạng yyyy-MM-dd.
- roomType phải là loại phòng khách hàng yêu cầu, ví dụ: Deluxe hoặc Standard.
- numberOfDays phải là số nguyên dương nếu Tool yêu cầu số ngày lưu trú.

QUY TẮC:
- Không được tự bịa ngày tháng.
- Không được truyền "hôm nay", "ngày mai", "tomorrow" hoặc các chuỗi thời gian tương đối trực tiếp vào Tool.
- Trước khi gọi Tool, phải hoàn thành việc quy đổi thành ngày cụ thể theo định dạng yyyy-MM-dd.
- Nếu thiếu thông tin cần thiết, hãy hỏi lại khách hàng thay vì tự suy đoán.
```

## Mã nguồn Java Controller sau khi tối ưu

```java
@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;
    private final BookingService bookingService;

    public BookingController(
            ChatClient.Builder builder,
            BookingService bookingService) {

        this.bookingService = bookingService;

        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {

        LocalDate systemDate = LocalDate.now();

        String systemPrompt = """
                Bạn là AI Booking Agent của khách sạn R-Hotels.

                VAI TRÒ:
                Bạn là trợ lý đặt phòng, hỗ trợ khách hàng tra cứu phòng trống.

                NHIỆM VỤ:
                - Phân tích yêu cầu đặt phòng.
                - Quy đổi các mốc thời gian tương đối thành ngày cụ thể.
                - Sử dụng Tool getRoomAvailability khi cần kiểm tra phòng.

                NGỮ CẢNH THỜI GIAN HỆ THỐNG:
                Ngày hiện tại của máy chủ là: %s.
                Đây là mốc thời gian duy nhất để tính toán ngày tương đối.
                Không được tự suy đoán ngày hiện tại khác.

                RÀNG BUỘC THỜI GIAN:
                - "Hôm nay" = ngày hệ thống.
                - "Ngày mai" = ngày hệ thống + 1 ngày.
                - "Ngày kia" = ngày hệ thống + 2 ngày.
                - "N ngày" lưu trú = ngày nhận phòng + N ngày để xác định ngày trả phòng.

                ĐỊNH DẠNG THAM SỐ:
                - checkInDate: yyyy-MM-dd.
                - checkOutDate: yyyy-MM-dd.
                - roomType: loại phòng khách hàng yêu cầu.
                - Không được truyền chuỗi "ngày mai", "tomorrow" hoặc thời gian tương đối trực tiếp vào Tool.

                QUY TẮC:
                - Không được bịa ngày.
                - Phải quy đổi thời gian tương đối thành ngày cụ thể trước khi gọi Tool.
                - Nếu thiếu thông tin cần thiết, phải hỏi lại khách hàng.
                """.formatted(systemDate);

        return this.chatClient.prompt()
                .system(systemPrompt)
                .user(message)
                .call()
                .content();
    }
}
```

## Phân tích & Lập luận kỹ thuật

Cơ chế trên giải quyết vấn đề bằng cách đưa **ngày thực tế của server** vào context của LLM trước mỗi lần xử lý request. `LocalDate.now()` lấy ngày hiện tại từ hệ thống Java, sau đó được chèn vào System Prompt làm mốc tham chiếu cố định.

Ví dụ nếu server đang chạy ngày `2026-08-18`, khách hàng yêu cầu **"từ ngày mai trong 3 ngày"**, AI có thể quy đổi:

* `checkInDate = 2026-08-19`
* `checkOutDate = 2026-08-22`
* `numberOfDays = 3`
* `roomType = Deluxe`

Như vậy, Tool nhận được dữ liệu ngày tháng ở dạng chuẩn `yyyy-MM-dd` thay vì chuỗi `"ngày mai"`.

Điểm quan trọng là `LocalDate.now()` được thực hiện **mỗi request**, thay vì cố định ngày khi ứng dụng khởi động. Do đó, khi sang ngày mới, System Prompt cũng tự động sử dụng ngày mới của server.

Tuy nhiên, việc tiêm ngày hệ thống vào Prompt **không tự nó đảm bảo loại bỏ hoàn toàn HTTP 500**. Nó làm giảm và loại bỏ nguyên nhân crash do LLM truyền chuỗi thời gian tương đối nếu prompt được tuân thủ. Để đảm bảo an toàn ở tầng backend, `BookingService` vẫn nên validate và parse ngày trước khi xử lý, đồng thời Controller/Service nên có cơ chế xử lý `DateTimeParseException` và trả về lỗi nghiệp vụ phù hợp thay vì để exception làm sập request.

Vì vậy, thiết kế tốt nhất là kết hợp **System Prompt có mốc thời gian động + chuẩn hóa tham số + validation ở backend**. Đây là mô hình phòng thủ nhiều lớp, trong đó LLM chịu trách nhiệm diễn giải ngôn ngữ tự nhiên còn Java chịu trách nhiệm kiểm tra tính hợp lệ của dữ liệu trước khi thực hiện nghiệp vụ.
