### Prompt mới do bạn thiết kế

> Hãy đóng vai trò là một lập trình viên Java đang thực hiện bước Verify mã nguồn. Phân tích đoạn code dưới đây và tập trung kiểm tra các trường hợp biên liên quan đến nghiệp vụ tính thuế VAT. Đặc biệt, hãy xem xét điều gì xảy ra khi `amount <= 0` (bằng 0 hoặc số âm), xác định lỗi logic nếu có và sửa lại code Java để chỉ cho phép tính VAT với hóa đơn có giá trị dương. Nếu dữ liệu không hợp lệ, hãy xử lý bằng cách ném ra ngoại lệ phù hợp.

---

### Đoạn code Java đã được AI sửa đổi

```java
public class TaxCalculator {

    public static double calculateVAT(double amount) {

        if (amount <= 0) {
            throw new IllegalArgumentException(
                "Amount must be greater than 0."
            );
        }

        return amount * 0.1;
    }
}
```

**Giải thích ngắn gọn:**

- Nếu `amount <= 0`, hàm sẽ ném ra `IllegalArgumentException` để báo dữ liệu đầu vào không hợp lệ.
- Chỉ khi `amount > 0`, chương trình mới tính VAT bằng công thức `amount * 0.1` (10% giá trị hóa đơn).
- Cách xử lý này giúp ngăn lỗi nghiệp vụ như tính thuế cho hóa đơn âm hoặc bằng 0.
