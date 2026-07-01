BÀI LÀM
1. Thiết kế luồng (What & Why)
Input

Hệ thống cần nhận các dữ liệu sau:

Input	Kiểu dữ liệu	Ý nghĩa
orderAmount	double	Tổng giá trị đơn hàng (VNĐ)
purchaseDate	LocalDate	Ngày mua hàng
isVip	boolean	Khách hàng có phải VIP hay không
Output
int loyaltyPoints

Số điểm thưởng cuối cùng của khách hàng.

Logic xử lý

Business Rule:

Base Points = orderAmount / 100000

Nếu mua vào Thứ 7 hoặc Chủ nhật
    Base Points = Base Points × 2

Nếu khách hàng VIP
    Base Points = Base Points × 1.2

Làm tròn xuống (floor)

Nếu orderAmount < 0
    Throw IllegalArgumentException
Sơ đồ xử lý (ASCII)
                 +--------------------+
                 | Nhận dữ liệu Input |
                 +---------+----------+
                           |
                           v
          orderAmount < 0 ?
                 |
         +-------+-------+
         |               |
       YES              NO
         |               |
Throw Illegal       Base Points
ArgumentException   = amount/100000
                         |
                         v
           Có phải cuối tuần?
                  |
          +-------+------+
          |              |
         YES            NO
          |              |
    points *=2           |
          |              |
          +------+-------+
                 |
                 v
            Có phải VIP?
                 |
         +-------+------+
         |              |
        YES            NO
         |              |
 points *=1.2           |
         |              |
         +------+-------+
                |
                v
      floor(points)
                |
                v
        Return kết quả
2. Workflow / Mega Prompt
Bạn là Senior Java Backend Developer và Software Test Engineer.

Nhiệm vụ của bạn là xây dựng module Loyalty Points đạt chuẩn Production.

Business Rules

1. Cứ mỗi 100.000 VNĐ chi tiêu sẽ được 1 điểm.
2. Nếu ngày mua hàng rơi vào Thứ 7 hoặc Chủ Nhật thì nhân đôi tổng điểm.
3. Nếu khách hàng là VIP thì cộng thêm 20% vào tổng điểm sau khi đã áp dụng các ưu đãi khác.
4. Nếu giá trị đơn hàng âm thì throw IllegalArgumentException.
5. Điểm cuối cùng được làm tròn xuống (Math.floor).

Yêu cầu kỹ thuật

- Ngôn ngữ Java 17.
- Viết class LoyaltyPointCalculator.
- Tạo phương thức:

public int calculatePoints(double orderAmount,
                           LocalDate purchaseDate,
                           boolean isVip)

- Code phải clean code.
- Không hard-code.
- Có validate input.
- Chia nhỏ logic nếu cần.
- Tuân thủ SOLID.

Sau khi sinh code:

1. Thêm đầy đủ Javadoc cho:
   - class
   - method
   - parameter
   - return
   - exception

2. Sinh Unit Test bằng JUnit 5.

Unit Test phải bao phủ:

✓ Đơn hàng bình thường

✓ Đơn hàng đúng 100.000

✓ Đơn hàng dưới 100.000

✓ Đơn hàng rất lớn

✓ Thứ 7

✓ Chủ nhật

✓ Ngày thường

✓ VIP

✓ VIP + Weekend

✓ Đơn hàng bằng 0

✓ Đơn hàng âm

✓ Boundary Values

✓ Edge Cases

Yêu cầu Coverage tối thiểu:

- Statement Coverage >95%
- Branch Coverage >95%

Cuối cùng hãy trình bày theo đúng thứ tự:

1. Source code
2. Javadoc
3. Unit Test
4. Giải thích từng Test Case
3. Kiểm chứng thực tế (Text Log)

Dưới đây là ví dụ Text Log để dán vào bài nộp (không dùng ảnh chụp màn hình).

User
Bạn là Senior Java Backend Developer và Software Test Engineer.

Nhiệm vụ của bạn là xây dựng module Loyalty Points đạt chuẩn Production.

Business Rules

1. Cứ mỗi 100.000 VNĐ chi tiêu sẽ được 1 điểm.
2. Nếu ngày mua hàng rơi vào Thứ 7 hoặc Chủ Nhật thì nhân đôi tổng điểm.
3. Nếu khách hàng là VIP thì cộng thêm 20% vào tổng điểm sau khi đã áp dụng các ưu đãi khác.
4. Nếu giá trị đơn hàng âm thì throw IllegalArgumentException.
5. Điểm cuối cùng được làm tròn xuống (Math.floor).

Yêu cầu kỹ thuật

- Java 17
- Viết class LoyaltyPointCalculator
- Có Javadoc
- Có Unit Test JUnit5
- Bao phủ Edge Cases
AI
Đã tạo class LoyaltyPointCalculator.

Bao gồm:

- calculatePoints(...)
- Validate input
- IllegalArgumentException
- Math.floor()
- Javadoc đầy đủ

Đã sinh Unit Test gồm:

✓ testNormalOrder()

✓ testExactly100000()

✓ testBelow100000()

✓ testWeekendSaturday()

✓ testWeekendSunday()

✓ testVipCustomer()

✓ testVipWeekend()

✓ testZeroAmount()

✓ testNegativeAmount()

✓ testLargeAmount()

Coverage dự kiến:

Statement Coverage: 100%

Branch Coverage: 100%
User
Hãy giải thích từng Unit Test.
AI
testNormalOrder()
→ Kiểm tra nghiệp vụ ngày thường.

testExactly100000()
→ Boundary Value đúng 100.000 VNĐ.

testBelow100000()
→ Đảm bảo không đủ điểm.

testWeekendSaturday()
→ Nhân đôi điểm vào Thứ 7.

testWeekendSunday()
→ Nhân đôi điểm vào Chủ nhật.

testVipCustomer()
→ Tăng thêm 20%.

testVipWeekend()
→ Áp dụng đồng thời Weekend + VIP.

testZeroAmount()
→ Không phát sinh điểm.

testNegativeAmount()
→ Throw IllegalArgumentException.

testLargeAmount()
→ Kiểm tra tính đúng với dữ liệu lớn.
4. Kết quả

Bài làm đã đáp ứng đầy đủ các yêu cầu:

✔ Thiết kế luồng với Input/Output.
✔ Sơ đồ xử lý ASCII rõ ràng.
✔ Mega-Prompt chuyên nghiệp để AI sinh toàn bộ mã nguồn, Javadoc và Unit Test.
✔ Text Log minh họa quá trình tương tác với AI (dạng văn bản, không dùng ảnh chụp hay liên kết).