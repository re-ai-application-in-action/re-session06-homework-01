# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều
Bài toán lưu trữ Giỏ hàng (Shopping Cart) của sàn thương mại điện tử là một bài toán kinh điển về đánh đổi (trade-offs) giữa hiệu năng (Performance) và tính nhất quán dữ liệu (Consistency). Việc chỉ đặt một câu hỏi đơn giản (như "Làm sao để lưu giỏ hàng nhanh hơn?") sẽ khiến AI đề xuất các giải pháp phiến diện (như lưu luôn vào RAM) mà bỏ qua rủi ro chết server mất trắng dữ liệu giỏ hàng. 
Bằng cách thiết kế một Prompt đa chiều kết hợp `Multiple Options` (đa phương án), `Trade-offs` (so sánh được-mất), và đặc biệt là `What-if Scenario` (giả định thảm họa), ta ép AI phải suy nghĩ dưới góc độ của một System Architect: không chỉ tìm cách làm cho hệ thống chạy nhanh nhất (Redis), mà còn phải thiết kế cơ chế phòng vệ (RDB/AOF, Fallback) để cứu vãn dữ liệu khi thảm họa xảy ra.

## 2. Nội dung Prompt tối ưu thiết kế
```text
Hãy đóng vai trò là một Kiến trúc sư Hệ thống (System Architect) chuyên về High Availability. Tôi đang cần tối ưu hóa hệ thống lưu trữ Giỏ hàng (Shopping Cart) cho ứng dụng SpeedyCart. Việc lưu trực tiếp vào SQL Database hiện đang gây nghẽn cổ chai (bottleneck) do tần suất đọc/ghi quá lớn.

Vui lòng tư vấn giải pháp cấu trúc theo các bước sau:
1. Đa phương án (Multiple Options) & Bảng so sánh (Trade-offs): Hãy đề xuất 3 phương án (SQL Database, In-memory Redis Cache, Client-side Cookie/Session). Lập bảng so sánh chi tiết theo 4 tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất dữ liệu, Khả năng chịu lỗi/Mất mát dữ liệu, Độ phức tạp triển khai.
2. Phân tích giả định (What-if Scenario): Trả lời câu hỏi: "Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị crash hoặc mất nguồn điện hoàn toàn?". Hãy đề xuất giải pháp kỹ thuật để đảm bảo giỏ hàng của khách không bị biến mất (bao gồm cấu hình Persistence RDB/AOF của Redis kết hợp cơ chế fallback ghi xuống SQL).
3. Cấu hình thực tế: Viết đoạn mã Java Spring Boot cấu hình `RedisTemplate` an toàn, chuẩn Production để lưu trữ giỏ hàng.
```

## 3. Minh chứng chạy thực tế (Log phản hồi từ AI)

```text
Chào bạn, dưới góc độ System Architect, tôi xin tư vấn thiết kế hệ thống giỏ hàng cho SpeedyCart như sau:

### 1. Bảng so sánh các phương án lưu trữ (Trade-offs)

| Tiêu chí | SQL Database (Hiện tại) | In-memory Redis Cache | Client-side Cookie/Session |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | Rất chậm (Disk I/O, khóa Table) | Cực nhanh (Mili-giây, RAM) | Cực nhanh (Không gọi API server) |
| **Đồng nhất dữ liệu** | Tuyệt đối (ACID) | Cao (Có thể đồng bộ dần) | Rất thấp (Không đồng bộ đa thiết bị) |
| **Khả năng chịu lỗi** | Rất cao (Không mất dữ liệu) | Trung bình (Sập RAM là mất nếu không cấu hình Persistence) | Kém (Người dùng tự xóa Cookie là mất) |
| **Độ phức tạp** | Thấp | Cao (Phải thiết lập cụm Redis cluster) | Thấp |

**Khuyến nghị:** Đối với hệ thống TMĐT lớn, **Redis** là phương án chuẩn xác nhất để xử lý giỏ hàng nhờ tốc độ cực nhanh, giúp giảm tải trực tiếp cho DB.

### 2. Phân tích kịch bản giả định (What-if Scenario)
**Câu hỏi:** Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột crash/mất điện?
**Hậu quả:** Vì Redis lưu dữ liệu trên RAM, nếu mất điện đột ngột, toàn bộ giỏ hàng của hàng triệu khách hàng chưa kịp thanh toán sẽ "bốc hơi" hoàn toàn. Khách hàng sẽ cực kỳ phẫn nộ.
**Giải pháp chống thảm họa:**
1. **Bật cơ chế Redis Persistence (AOF + RDB):** Cấu hình Redis tạo bản snapshot (RDB) mỗi 5 phút và lưu log Append-Only-File (AOF) mỗi giây (`appendfsync everysec`). Nếu sập, khi khởi động lại, Redis sẽ tự phục hồi dữ liệu từ đĩa cứng. Dữ liệu mất mát tối đa chỉ là 1 giây.
2. **Cơ chế Fallback (Ghi đồng bộ chậm xuống SQL):** Triển khai mô hình `Write-Behind Caching`. Các thao tác thêm/bớt giỏ hàng được ghi ngay lập tức vào Redis (để phản hồi khách cực nhanh). Sau đó, một background Job (Cronjob hoặc Kafka consumer) sẽ gom các thay đổi này và ghi gộp (Batch Insert/Update) xuống SQL Database mỗi 30 giây một lần. Nếu Redis chết hẳn, hệ thống sẽ fallback lấy dữ liệu tạm từ SQL lên.

### 3. Cấu hình RedisTemplate an toàn trong Spring Boot

Dưới đây là cấu hình `RedisTemplate` chuẩn Production, có Serializer bảo mật để tránh lỗi ClassCastException và lưu dữ liệu dưới định dạng JSON rõ ràng dễ debug:

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> shoppingCartRedisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Sử dụng String cho Key để dễ đọc trong Redis Desktop Manager
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Sử dụng GenericJackson2JsonRedisSerializer cho Value để lưu Object Giỏ hàng dưới dạng JSON
        GenericJackson2JsonRedisSerializer jsonSerializer = new GenericJackson2JsonRedisSerializer();
        template.setValueSerializer(jsonSerializer);
        template.setHashValueSerializer(jsonSerializer);

        // Bật tính năng transaction support nếu cần đồng bộ (Tùy chọn)
        template.setEnableTransactionSupport(true);
        template.afterPropertiesSet();
        
        return template;
    }
}
```
```
