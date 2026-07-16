# Bài 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

## 1. Thiết kế luồng (What & Why)

**1.1. Dữ liệu đầu vào (Input):**
- `orderAmount` (kiểu `double`): Tổng giá trị hóa đơn (VNĐ).
- `purchaseDate` (kiểu `LocalDate`): Ngày thực hiện giao dịch (để xác định xem có phải là cuối tuần hay không).
- `isVip` (kiểu `boolean`): Trạng thái hạng thành viên của khách hàng (True nếu là VIP, False nếu là hạng thường).

**1.2. Kết quả trả về (Output):**
- `loyaltyPoints` (kiểu `int`): Số điểm thưởng cuối cùng mà khách hàng nhận được.

**1.3. Sơ đồ xử lý logic (ASCII Diagram):**

```text
       [BẮT ĐẦU]
           |
           v
    [Nhận Input Data] (orderAmount, purchaseDate, isVip)
           |
           v
    [Kiểm tra tính hợp lệ] --- (orderAmount < 0) ---> [Ném Exception]
           |
           | (orderAmount >= 0)
           v
    [Tính Base Points]
    base = floor(orderAmount / 100,000)
           |
           v
    [Kiểm tra Cuối tuần ?] --- (Thứ 7, CN) ---> [Nhân đôi điểm] (base = base * 2)
           |
           | (Ngày thường)
           v
    [Kiểm tra Khách VIP ?] --- (Là VIP) -----> [Cộng 20% điểm] (final = base + base * 0.2)
           |
           | (Không phải VIP)
           v
    [Làm tròn điểm] (Ép kiểu về int)
           |
           v
    [Trả về finalPoints]
           |
           v
       [KẾT THÚC]
```

## 2. Xây dựng Workflow/Mega-Prompt

Dưới đây là Mega-Prompt được thiết kế chuyên nghiệp và tối ưu hóa nhằm yêu cầu AI tạo mã nguồn hoàn chỉnh với đầy đủ Javadoc và Unit Test bao phủ các Edge Cases.

**[Nội dung Mega-Prompt]:**

> Đóng vai trò là một Chuyên gia Kỹ sư Phần mềm (Senior Java Developer), hãy giúp tôi viết mã nguồn cho tính năng "Tính điểm thưởng (Loyalty Points)" của hệ thống e-commerce TechShop.
> 
> **Yêu cầu nghiệp vụ:**
> 1. Cứ tiêu 100.000 VNĐ thì được 1 điểm thưởng (Ví dụ: 150.000 VNĐ -> 1 điểm, 90.000 VNĐ -> 0 điểm).
> 2. Nếu ngày mua hàng rơi vào cuối tuần (Thứ 7, Chủ Nhật) thì tổng số điểm được nhân đôi.
> 3. Khách hàng thuộc hạng VIP luôn được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các ưu đãi khác) và làm tròn xuống.
> 
> **Yêu cầu kỹ thuật:**
> 1. Viết một class `LoyaltyService` có phương thức `calculatePoints(double orderAmount, LocalDate purchaseDate, boolean isVip)` trả về kiểu `int`.
> 2. Thêm Javadoc đầy đủ, chuyên nghiệp giải thích ý nghĩa các tham số, giá trị trả về và luồng logic bên trong.
> 3. Xử lý các trường hợp dị biệt (Edge Cases): nếu orderAmount âm thì throw `IllegalArgumentException`.
> 4. Viết một class Unit Test `LoyaltyServiceTest` sử dụng JUnit 5. Bắt buộc phải bao phủ ít nhất các test cases sau:
>    - Đơn hàng < 100.000 VNĐ (trả về 0).
>    - Đơn hàng thường, ngày thường, không VIP.
>    - Mua hàng vào ngày cuối tuần (điểm x2).
>    - Khách VIP mua vào ngày thường (+20%).
>    - Khách VIP mua vào ngày cuối tuần (Điểm = x2 sau đó +20%).
>    - Giá trị đơn hàng âm (Kiểm tra xem Exception có được throw không).
> 
> Hãy trả về toàn bộ mã nguồn Java cho file `LoyaltyService.java` và `LoyaltyServiceTest.java`. Không cần giải thích thêm lan man.


## 3. Kiểm chứng thực tế (Text Log)

*Dưới đây là bản sao chép toàn bộ text hội thoại thực tế khi chạy Mega-Prompt trên mô hình AI (ChatGPT 4o).*

**User:** (Nhập nội dung Mega-Prompt ở phần 2)

**AI Assistant:**

Dưới đây là mã nguồn cho tính năng "Tính điểm thưởng" bao gồm cả file Implementation và file Unit Test.

**`LoyaltyService.java`**
```java
import java.time.DayOfWeek;
import java.time.LocalDate;

/**
 * Service xử lý các nghiệp vụ liên quan đến điểm thưởng (Loyalty Points) của TechShop.
 */
public class LoyaltyService {

    private static final double POINTS_RATE = 100000.0;
    private static final double VIP_BONUS_MULTIPLIER = 1.2;

    /**
     * Tính toán số điểm thưởng mà khách hàng nhận được dựa trên giá trị đơn hàng,
     * thời gian mua bán và trạng thái thành viên.
     *
     * @param orderAmount  Giá trị đơn hàng (VNĐ). Phải lớn hơn hoặc bằng 0.
     * @param purchaseDate Ngày thực hiện mua hàng, dùng để xác định ưu đãi cuối tuần.
     * @param isVip        Trạng thái thành viên của khách hàng (true nếu là VIP).
     * @return Số điểm thưởng mà khách hàng nhận được (đã được làm tròn xuống).
     * @throws IllegalArgumentException Nếu giá trị đơn hàng (orderAmount) nhỏ hơn 0.
     */
    public int calculatePoints(double orderAmount, LocalDate purchaseDate, boolean isVip) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Giá trị đơn hàng không được là số âm.");
        }

        // 1. Tính điểm cơ bản (Cứ 100.000 VNĐ = 1 điểm, làm tròn xuống bằng cách cast về int)
        int basePoints = (int) (orderAmount / POINTS_RATE);

        // 2. Nhân đôi điểm nếu vào cuối tuần (Thứ 7, Chủ Nhật)
        DayOfWeek day = purchaseDate.getDayOfWeek();
        if (day == DayOfWeek.SATURDAY || day == DayOfWeek.SUNDAY) {
            basePoints *= 2;
        }

        // 3. Cộng thêm 20% cho khách hàng VIP và làm tròn xuống
        if (isVip) {
            basePoints = (int) (basePoints * VIP_BONUS_MULTIPLIER);
        }

        return basePoints;
    }
}
```

**`LoyaltyServiceTest.java`**
```java
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
import java.time.LocalDate;
import static org.junit.jupiter.api.Assertions.*;

public class LoyaltyServiceTest {

    private LoyaltyService loyaltyService;

    // Thứ Hai: 14-08-2023 (Ngày thường)
    private static final LocalDate WEEKDAY = LocalDate.of(2023, 8, 14);
    // Thứ Bảy: 19-08-2023 (Cuối tuần)
    private static final LocalDate WEEKEND = LocalDate.of(2023, 8, 19);

    @BeforeEach
    void setUp() {
        loyaltyService = new LoyaltyService();
    }

    @Test
    void testOrderAmountLessThan100k() {
        // 90.000 VNĐ, ngày thường, không VIP -> 0 điểm
        int points = loyaltyService.calculatePoints(90000, WEEKDAY, false);
        assertEquals(0, points);
    }

    @Test
    void testNormalOrderNormalDayNotVip() {
        // 250.000 VNĐ (2 điểm cơ bản), ngày thường, không VIP -> 2 điểm
        int points = loyaltyService.calculatePoints(250000, WEEKDAY, false);
        assertEquals(2, points);
    }

    @Test
    void testWeekendMultiplier() {
        // 250.000 VNĐ (2 điểm cơ bản), cuối tuần (x2), không VIP -> 4 điểm
        int points = loyaltyService.calculatePoints(250000, WEEKEND, false);
        assertEquals(4, points);
    }

    @Test
    void testVipBonusOnNormalDay() {
        // 550.000 VNĐ (5 điểm), ngày thường, VIP (+20% = 6 điểm) -> 6 điểm
        int points = loyaltyService.calculatePoints(550000, WEEKDAY, true);
        assertEquals(6, points);
    }

    @Test
    void testWeekendAndVipBonus() {
        // 550.000 VNĐ (5 điểm)
        // Cuối tuần -> 5 * 2 = 10 điểm
        // VIP -> 10 * 1.2 = 12 điểm
        int points = loyaltyService.calculatePoints(550000, WEEKEND, true);
        assertEquals(12, points);
    }

    @Test
    void testNegativeOrderAmountThrowsException() {
        // Đơn hàng -50.000 VNĐ -> ném IllegalArgumentException
        IllegalArgumentException exception = assertThrows(IllegalArgumentException.class, () -> {
            loyaltyService.calculatePoints(-50000, WEEKDAY, false);
        });
        assertEquals("Giá trị đơn hàng không được là số âm.", exception.getMessage());
    }
}
```
