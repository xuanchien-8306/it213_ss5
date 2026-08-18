## Phân tích các lỗi logic và điểm yếu

Đoạn mã nguồn ban đầu có nhiều điểm yếu khi sử dụng làm Tool cho AI Agent. Thứ nhất, phương thức nhận trực tiếp ba tham số `String` (`checkIn`, `checkOut`, `roomType`) nên không có cấu trúc dữ liệu rõ ràng để Spring AI sinh schema cho LLM. Điều này làm tăng nguy cơ LLM truyền thiếu hoặc sai tham số.

Thứ hai, code gọi trực tiếp `LocalDate.parse(checkIn)` và `LocalDate.parse(checkOut)` mà không kiểm tra `null` hoặc định dạng trước. Nếu LLM truyền `null` hoặc ngày sai định dạng như `15-07-2026`, ứng dụng có thể phát sinh `NullPointerException` hoặc `DateTimeParseException`.

Thứ ba, điều kiện `start.isAfter(end)` chỉ kiểm tra một phần logic nghiệp vụ và vẫn sử dụng `throw new IllegalArgumentException(...)`. Việc ném Exception từ Tool có thể làm gián đoạn chuỗi xử lý Function Calling, khiến AI Agent không nhận được một kết quả nghiệp vụ có cấu trúc để tiếp tục hội thoại.

Thứ tư, logic `"Deluxe".equalsIgnoreCase(roomType)` được thực hiện khi chưa kiểm tra `roomType`. Dữ liệu đầu vào không hợp lệ có thể gây lỗi và không cung cấp được thông tin hữu ích cho AI.

Cuối cùng, phương thức chỉ trả về một `String` như `"Còn phòng trống"` hoặc `"Hết phòng"`, không có các trường dữ liệu có cấu trúc để AI và hệ thống phía client phân biệt rõ trạng thái thành công, tình trạng phòng, giá phòng và nguyên nhân lỗi.

## Giải trình giải pháp validate dữ liệu phòng thủ

Giải pháp refactor áp dụng nguyên tắc **Defensive Programming**: không tin tưởng dữ liệu đầu vào do LLM sinh ra và phải kiểm tra dữ liệu trước khi thực hiện nghiệp vụ.

Đầu tiên, sử dụng `RoomCheckRequest` dưới dạng Java Record để đóng gói toàn bộ tham số. Spring AI có thể sử dụng cấu trúc này để mô tả Tool và sinh schema rõ ràng hơn cho Function Calling.

Tiếp theo, kiểm tra `null` và chuỗi rỗng trước khi xử lý. Với ngày tháng, thực hiện Regex kiểm tra đúng định dạng `yyyy-MM-dd` trước khi gọi `LocalDate.parse()`. Sau đó tiếp tục kiểm tra quy tắc nghiệp vụ: ngày nhận phòng phải trước ngày trả phòng.

Đối với mọi dữ liệu không hợp lệ, Tool không ném Exception mà trả về `RoomCheckResponse` với `isSuccess = false` và `message` mô tả chính xác lỗi. Nhờ vậy, AI Agent có thể đọc kết quả Tool, thông báo cho khách hàng và yêu cầu bổ sung hoặc sửa lại thông tin thay vì làm gián đoạn toàn bộ hội thoại.

Kết quả thành công cũng được trả về dưới dạng Record có cấu trúc, bao gồm trạng thái, tình trạng phòng, giá mỗi đêm và thông báo. Đây là cách tiếp cận an toàn hơn khi Tool được gọi trực tiếp bởi LLM.

## Mã nguồn Java sau khi refactor thành công

```java
package com.rhotels.service;

import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

@Service
public class BookingService {

    private static final Pattern DATE_PATTERN =
            Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");

    @Tool(description = """
            Kiểm tra tình trạng phòng trống của khách sạn.
            Nhận ngày nhận phòng và ngày trả phòng theo định dạng yyyy-MM-dd
            cùng loại phòng. Nếu dữ liệu không hợp lệ, trả về isSuccess=false
            và message mô tả lỗi để AI yêu cầu khách hàng cung cấp lại thông tin.
            """)
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {

        // 1. Kiểm tra request
        if (request == null) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Thông tin đặt phòng bị thiếu. Vui lòng cung cấp ngày nhận phòng, ngày trả phòng và loại phòng."
            );
        }

        // 2. Kiểm tra checkIn
        if (isBlank(request.checkIn())) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Thiếu ngày nhận phòng (checkIn). Vui lòng cung cấp ngày theo định dạng yyyy-MM-dd."
            );
        }

        // 3. Kiểm tra checkOut
        if (isBlank(request.checkOut())) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Thiếu ngày trả phòng (checkOut). Vui lòng cung cấp ngày theo định dạng yyyy-MM-dd."
            );
        }

        // 4. Kiểm tra roomType
        if (isBlank(request.roomType())) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Thiếu loại phòng (roomType). Vui lòng cung cấp loại phòng, ví dụ Deluxe hoặc Standard."
            );
        }

        // 5. Kiểm tra định dạng ngày bằng Regex
        if (!DATE_PATTERN.matcher(request.checkIn()).matches()) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Ngày nhận phòng không đúng định dạng. Vui lòng sử dụng yyyy-MM-dd, ví dụ 2026-08-20."
            );
        }

        if (!DATE_PATTERN.matcher(request.checkOut()).matches()) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Ngày trả phòng không đúng định dạng. Vui lòng sử dụng yyyy-MM-dd, ví dụ 2026-08-22."
            );
        }

        // 6. Parse ngày an toàn
        LocalDate start;
        LocalDate end;

        try {
            start = LocalDate.parse(request.checkIn());
            end = LocalDate.parse(request.checkOut());
        } catch (DateTimeParseException ex) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Ngày nhận phòng hoặc ngày trả phòng không tồn tại. Vui lòng kiểm tra lại ngày tháng."
            );
        }

        // 7. Kiểm tra logic nghiệp vụ
        if (!start.isBefore(end)) {
            return new RoomCheckResponse(
                    false,
                    false,
                    0.0,
                    "Ngày nhận phòng phải trước ngày trả phòng. Vui lòng kiểm tra và cung cấp lại khoảng thời gian lưu trú."
            );
        }

        // 8. Chuẩn hóa loại phòng
        String roomType = request.roomType().trim();

        // 9. Logic kiểm tra phòng
        if ("Deluxe".equalsIgnoreCase(roomType)) {

            double pricePerNight = 1_500_000.0;

            return new RoomCheckResponse(
                    true,
                    true,
                    pricePerNight,
                    "Phòng Deluxe còn phòng trống trong khoảng thời gian yêu cầu."
            );
        }

        if ("Standard".equalsIgnoreCase(roomType)) {

            double pricePerNight = 900_000.0;

            return new RoomCheckResponse(
                    true,
                    true,
                    pricePerNight,
                    "Phòng Standard còn phòng trống trong khoảng thời gian yêu cầu."
            );
        }

        return new RoomCheckResponse(
                true,
                false,
                0.0,
                "Hiện không có phòng trống phù hợp với loại phòng: " + roomType
        );
    }

    private boolean isBlank(String value) {
        return value == null || value.trim().isEmpty();
    }

    public record RoomCheckRequest(
            String checkIn,
            String checkOut,
            String roomType
    ) {
    }

    public record RoomCheckResponse(
            boolean isSuccess,
            boolean isAvailable,
            double pricePerNight,
            String message
    ) {
    }
}
```

Thiết kế này bảo đảm Tool luôn trả về một kết quả có cấu trúc thay vì để dữ liệu lỗi làm phát sinh Exception. Khi `isSuccess=false`, AI có thể đọc trường `message` để xác định chính xác tham số nào sai hoặc còn thiếu và yêu cầu người dùng đính chính. Khi `isSuccess=true`, AI sử dụng `isAvailable` và `pricePerNight` để tiếp tục xử lý nghiệp vụ đặt phòng.

Do đó, bản refactor chuyển trách nhiệm kiểm tra dữ liệu từ việc “tin tưởng LLM” sang mô hình **LLM sinh dữ liệu → Tool validation → xử lý nghiệp vụ → trả kết quả có cấu trúc**, giúp tăng độ tin cậy và khả năng phục hồi của AI Agent.
