## Giải pháp thiết kế và phân tách phiên chat

Giải pháp là thay thế hoàn toàn `InMemoryChatMemory` bằng `JdbcChatMemory`, trong đó lịch sử hội thoại được lưu tập trung trong MySQL thông qua `JdbcTemplate`.

Mỗi khách hàng được phân biệt bằng một `conversationId` duy nhất. Client có thể gửi `conversationId` ở mỗi request để tiếp tục đúng phiên hội thoại. Nếu đây là lượt chat đầu tiên và Client chưa cung cấp `conversationId`, Backend sẽ sinh một UUID ngẫu nhiên mới.

`conversationId` được truyền vào `ChatClient` thông qua thuộc tính `chat_memory_conversation_id`. `MessageChatMemoryAdvisor` sử dụng giá trị này để truy xuất và cập nhật đúng lịch sử của phiên tương ứng.

Kiến trúc tổng quát:

`Client → Load Balancer → Kubernetes Pod → ChatClient → MessageChatMemoryAdvisor → JdbcChatMemory → MySQL`

Do lịch sử không còn nằm trong RAM của từng Pod nên không cần sử dụng Sticky Session.

## Mã nguồn Java cấu hình và Controller

### 1. DatabaseChatMemoryConfig

```java
package com.rhotels.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.jdbc.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    @Bean
    public ChatMemory chatMemory(JdbcTemplate jdbcTemplate) {
        return JdbcChatMemory.builder(jdbcTemplate).build();
    }

    @Bean
    public MessageChatMemoryAdvisor chatMemoryAdvisor(ChatMemory chatMemory) {
        return MessageChatMemoryAdvisor.builder(chatMemory).build();
    }

    @Bean
    public ChatClient chatClient(
            ChatClient.Builder builder,
            MessageChatMemoryAdvisor chatMemoryAdvisor,
            BookingService bookingService) {

        return builder
                .defaultSystem("""
                        Bạn là AI Booking Agent của R-Hotels.
                        Hãy hỗ trợ khách hàng tra cứu và đặt phòng.
                        Sử dụng lịch sử hội thoại để duy trì ngữ cảnh.
                        """)
                .defaultAdvisors(chatMemoryAdvisor)
                .defaultTools(bookingService)
                .build();
    }
}
```

### 2. BookingController

```java
package com.rhotels.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.*;

import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    public BookingController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @GetMapping("/chat")
    public String chat(
            @RequestParam String message,
            @RequestParam(required = false) String conversationId) {

        // Nếu Client chưa có conversationId thì tạo Session ID mới
        if (conversationId == null || conversationId.isBlank()) {
            conversationId = UUID.randomUUID().toString();
        }

        return chatClient.prompt()
                .user(message)
                .advisors(advisor -> advisor
                        .param(
                                "chat_memory_conversation_id",
                                conversationId
                        )
                )
                .call()
                .content();
    }
}
```

### 3. Cấu hình MySQL

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/rhotels
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
```

Database phải được chuẩn bị schema dành cho `JdbcChatMemory` theo đúng phiên bản Spring AI đang sử dụng. Có thể sử dụng schema JDBC được Spring AI cung cấp thay vì tự thiết kế bảng khác tên hoặc khác cấu trúc.

## Thuyết minh kiến trúc đồng bộ dữ liệu

Với `InMemoryChatMemory`, lịch sử được lưu trong Heap/RAM của JVM. Ví dụ request đầu tiên được Load Balancer chuyển tới Pod A thì lịch sử nằm tại Pod A. Nếu request tiếp theo chuyển sang Pod B, Pod B không có dữ liệu nên AI không biết những gì đã trao đổi trước đó.

Với `JdbcChatMemory`, dữ liệu hội thoại được lưu vào MySQL dùng chung:

`Pod A ─┐`
`Pod B ─┼──→ MySQL`
`Pod C ─┘`

Khi request tới bất kỳ Pod nào, `MessageChatMemoryAdvisor` lấy `conversationId` từ `chat_memory_conversation_id`, sau đó truy vấn lịch sử tương ứng trong MySQL. Sau khi AI tạo phản hồi, các message mới tiếp tục được lưu vào database.

Ví dụ:

* Request 1: Client không gửi `conversationId`.
* Backend sinh UUID: `550e8400-e29b-41d4-a716-446655440000`.
* Lịch sử được lưu với ID này.
* Request 2 gửi lại cùng `conversationId`.
* Dù request được chuyển tới Pod khác, Pod đó vẫn truy vấn được lịch sử từ MySQL.
* AI tiếp tục cuộc hội thoại mà không bị mất ngữ cảnh.

Giải pháp này giải quyết đồng thời hai vấn đề của `InMemoryChatMemory`: **scale-out** và **restart**. Khi tăng số lượng Kubernetes Pods, tất cả instance đều sử dụng chung nguồn dữ liệu MySQL. Khi một Pod bị restart hoặc bị thay thế, lịch sử vẫn tồn tại trong database.

`conversationId` cũng tạo ra cơ chế phân tách session: mỗi cuộc hội thoại sử dụng một ID riêng nên lịch sử của khách hàng A không bị trộn với khách hàng B. Vì vậy, hệ thống có thể hoạt động ổn định trong môi trường nhiều instance mà không phụ thuộc vào Sticky Session của Load Balancer.

Trong môi trường Production, `conversationId` cần được quản lý như một dữ liệu định danh phiên và phải được xác thực quyền truy cập nếu hệ thống có thông tin đặt phòng nhạy cảm. Không nên chỉ dựa vào việc Client tự gửi UUID để đảm bảo cách ly dữ liệu giữa các tài khoản.
