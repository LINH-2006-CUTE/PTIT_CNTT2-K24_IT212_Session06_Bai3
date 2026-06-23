1. Phân tích các lỗ hổng nghiêm trọng của đoạn code thô ban đầu.
Lỗi NullPointerException (Chí mạng): Lệnh inventoryRepository.findById(...).orElse(null) trả về null nếu không tìm thấy sản phẩm. Dòng tiếp theo gọi ngay product.getStock() sẽ lập tức làm sập luồng xử lý với lỗi NullPointerException
	Thiếu quản lý giao dịch (@Transactional): Đây là lỗi nặng nhất về mặt dữ liệu. Nếu trừ kho thành công, nhưng lệnh paymentGateway.charge() bị lỗi hoặc mất mạng, kho đã bị trừ nhưng khách chưa trả tiền và đơn hàng chưa được lưu. Dữ liệu rơi vào trạng thái bất đồng nhất
	Không có kiểm tra điều kiện biên (Validation): Không kiểm tra xem item.getQuantity() có bị âm không, có lớn hơn số lượng tồn kho thực tế (product.getStock()) hay không

2. Chi tiết nội dung 3 lượt Prompt tương ứng với 3 vòng cải tiến.
Vòng 1: 
Bạn là một Chuyên gia Rà soát Mã nguồn (Senior Code Reviewer). Hãy refactor phương thức `placeOrder` dưới đây để xử lý triệt để các rủi ro về dữ liệu:
1. Kiểm tra đầu vào (Validation): Kiểm tra nếu `order`, danh sách mặt hàng `items` bị null hoặc rỗng thì ném `IllegalArgumentException`.
2. Kiểm tra tồn kho: Nếu không tìm thấy sản phẩm hoặc số lượng tồn kho nhỏ hơn số lượng khách đặt, ném ngoại lệ tùy chỉnh `OutOfStockException(String message)`.
3. Xử lý lỗi bên thứ ba: Bọc lệnh gọi `paymentGateway.charge` trong khối try-catch. Nếu cổng thanh toán trả về lỗi hoặc ném RuntimeException, hãy chuyển đổi nó thành ngoại lệ tùy chỉnh `PaymentFailedException(String message)`.

Đoạn code gốc:
public class OrderPlacementService {
    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository
    public void placeOrder(Order order) {
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        // Lưu đơn hàng
        orderRepository.save(order);
    }
}

Vòng 2:
Dựa trên mã nguồn đã tối ưu ở Vòng 1, hãy tiếp tục nâng cấp hệ thống lên chuẩn Enterprise bằng cách:
1. Đảm bảo tính nguyên tử (Atomicity): Áp dụng Annotation `@Transactional` của Spring Framework lên phương thức/lớp để đảm bảo nếu có bất kỳ ngoại lệ (Runtime Exception) nào xảy ra ở bước thanh toán hoặc lưu đơn, toàn bộ quá trình trừ kho trước đó phải được Rollback hoàn toàn.
2. Quản lý mã nguồn sạch: Sử dụng các Annotation của thư viện Lombok như `@RequiredArgsConstructor` để thay thế cho việc viết Constructor thủ công.
3. Ghi log vận hành: Tích hợp `@Slf4j` của Lombok. Thực hiện ghi log ở cấp độ INFO khi bắt đầu đơn hàng, khi trừ kho thành công, khi thanh toán thành công. Ghi log cấp độ ERROR kèm theo StackTrace khi xảy ra ngoại lệ (`OutOfStockException`, `PaymentFailedException`) để đội Ops dễ dàng debug.

Vòng 3:
Đây là vòng hoàn thiện cuối cùng. Hãy tối ưu cấu trúc phản hồi của hệ thống và viết Unit Test:
1. Thay vì trả về kiểu `void`, hãy tạo và trả về một đối tượng `OrderPlacementResult` chứa các thông tin: `boolean success`, `String orderId`, `String message`, và `LocalDateTime timestamp`.
2. Viết một class JUnit 5 Test hoàn chỉnh đặt tên là `OrderPlacementServiceTest` sử dụng thư viện Mockito (`@Mock`, `@InjectMocks`).
3. Trong class Test, hãy viết cụ thể một test case kiểm thử kịch bản: Khách hàng đặt hàng thành công bước trừ kho, nhưng khi gọi sang `paymentGateway.charge` thì cổng thanh toán ném ra lỗi. Hãy cấu hình mock phản hồi lỗi và khẳng định (assert) rằng hệ thống sẽ ném ra `PaymentFailedException`.
4. Hãy giải thích chi tiết cho người mới học cách cơ chế `@Transactional` hoạt động để rollback dữ liệu khi gặp exception này.


3. Minh Chứng
Chào Linh, chúng ta đã đi đến vòng hoàn thiện cuối cùng để đóng gói logic này thành một sản phẩm Production-ready thực thụ.

Dưới đây là toàn bộ cấu trúc mã nguồn đã được nâng cấp để trả về kết quả rõ ràng, đi kèm bộ Unit Test độc lập và phần giải thích trực quan về cơ chế @Transactional giúp bạn nắm chắc bản chất vận hành.
1. Mã nguồn hoàn thiện: OrderPlacementResult & OrderPlacementService
Lớp dữ liệu trả về (DTO)
package com.enterprise.order.dto;

import lombok.Builder;
import lombok.Getter;
import java.time.LocalDateTime;

@Getter
@Builder // Giúp tạo đối tượng mượt mà theo dạng Fluent API
public class OrderPlacementResult {
    private final boolean success;
    private final String orderId;
    private final String message;
    private final LocalDateTime timestamp;
}

Lớp dịch vụ sau khi tối ưu
package com.enterprise.order.service;

import com.enterprise.order.dto.OrderPlacementResult;
import com.enterprise.order.exception.OutOfStockException;
import com.enterprise.order.exception.PaymentFailedException;
import com.enterprise.order.model.Order;
import com.enterprise.order.model.OrderItem;
import com.enterprise.order.model.Product;
import com.enterprise.order.repository.InventoryRepository;
import com.enterprise.order.repository.OrderRepository;
import com.enterprise.order.thirdparty.PaymentGateway;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;
import java.util.List;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Bắt đầu xử lý đơn hàng. OrderID: {}", order != null ? order.getId() : "null");

        // 1. Kiểm tra đầu vào
        if (order == null) {
            throw new IllegalArgumentException("Đơn hàng không được phép null.");
        }
        List<OrderItem> items = order.getItems();
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Danh sách mặt hàng không được rỗng.");
        }

        // 2. Kiểm tra và trừ kho
        for (OrderItem item : items) {
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> new OutOfStockException("Không tìm thấy sản phẩm ID: " + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Sản phẩm " + product.getName() + " không đủ hàng.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Đã trừ kho sản phẩm ID: {}. Còn lại: {}", product.getProductId(), product.getStock());
        }

        // 3. Xử lý thanh toán
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công cho đơn hàng: {}", order.getId());
        } catch (RuntimeException e) {
            log.error("Lỗi thanh toán tại Gateway cho đơn hàng: {}. Chi tiết: ", order.getId(), e);
            // Ném ngoại lệ để kích hoạt cơ chế Rollback dữ liệu kho của Spring
            throw new PaymentFailedException("Thanh toán thất bại: " + e.getMessage(), e);
        }

        // 4. Lưu đơn hàng
        orderRepository.save(order);
        log.info("Lưu đơn hàng thành công. OrderID: {}", order.getId());

        // 5. Trả về kết quả giàu thông tin
        return OrderPlacementResult.builder()
                .success(true)
                .orderId(order.getId())
                .message("Đặt hàng và thanh toán thành công.")
                .timestamp(LocalDateTime.now())
                .build();
    }
}
2. Kịch bản kiểm thử: OrderPlacementServiceTest (JUnit 5 & Mockito)
Để viết Unit Test chuẩn, chúng ta dùng Mockito nhằm giả lập (Mock) các tầng Repository và Gateway. Điều này giúp test chạy cực nhanh mà không cần bật Database thật lên.
package com.enterprise.order.service;

import com.enterprise.order.exception.PaymentFailedException;
import com.enterprise.order.model.Order;
import com.enterprise.order.model.OrderItem;
import com.enterprise.order.model.Product;
import com.enterprise.order.repository.InventoryRepository;
import com.enterprise.order.repository.OrderRepository;
import com.enterprise.order.thirdparty.PaymentGateway;

import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.Collections;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class) // Kích hoạt Mockito trong JUnit 5
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService; // Tự động tiêm 3 cái Mock ở trên vào đây

    private Order dummyOrder;
    private Product dummyProduct;

    @BeforeEach
    void setUp() {
        // Khởi tạo dữ liệu giả lập trước mỗi test case
        OrderItem item = new OrderItem("PROD-001", 2);
        
        dummyOrder = new Order();
        dummyOrder.setId("ORD-999");
        dummyOrder.setCustomerId("CUST-123");
        dummyOrder.setTotalAmount(500000.0);
        dummyOrder.setItems(Collections.singletonList(item));

        dummyProduct = new Product();
        dummyProduct.setProductId("PROD-001");
        dummyProduct.setName("Áo sơ mi Enterprise");
        dummyProduct.setStock(10); // Kho đang có 10, khách mua 2 -> Đủ điều kiện trừ kho
    }

    @Test
    @DisplayName("Kịch bản: Trừ kho thành công nhưng Thanh toán lỗi -> Phải ném PaymentFailedException")
    void givenValidStock_whenPaymentFails_thenThrowsPaymentFailedException() {
        // ARRANGE (Thiết lập hành vi giả lập cho các Mock Object)
        // 1. Khi tìm kiếm sản phẩm 'PROD-001', trả về sản phẩm dummy có sẵn trong kho
        when(inventoryRepository.findById("PROD-001")).thenReturn(Optional.of(dummyProduct));
        
        // 2. Giả lập: Khi gọi hàm charge thanh toán, cổng bên thứ ba ném ra lỗi RuntimeException (Ví dụ: Timeout)
        doThrow(new RuntimeException("Cổng thanh toán bị timeout!"))
                .when(paymentGateway).charge(dummyOrder.getCustomerId(), dummyOrder.getTotalAmount());

        // ACT & ASSERT (Hành động & Khẳng định kết quả)
        // Kiểm tra xem hệ thống có thực sự ném đúng ngoại lệ mong muốn hay không
        assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(dummyOrder);
        });

        // VERIFY (Xác minh luồng chạy)
        // Xác minh xem hàm lưu sản phẩm (trừ kho) đã từng được gọi hay chưa
        verify(inventoryRepository, times(1)).save(dummyProduct);
        // Xác minh chắc chắn rằng hàm lưu đơn hàng CHƯA từng được gọi (vì đã chết ở bước thanh toán)
        verify(orderRepository, never()).save(any(Order.class));
    }
}

