# BÀI 2: Thực hành Gỡ lỗi từ Stack Trace

## Nội dung Prompt gỡ lỗi
"Hãy đóng vai trò là một **Java Debugger chuyên nghiệp**. Tôi sẽ cung cấp cho bạn toàn bộ mã nguồn gây lỗi và Stack Trace thực tế.  
Nhiệm vụ của bạn:  
1. Giải nghĩa thông báo lỗi và chỉ ra nguyên nhân gốc rễ (Root Cause).  
2. Tối ưu lại hàm `saveTransaction`: bổ sung logic kiểm tra xem `userId` có tồn tại trong bảng `Users` trước khi thực hiện câu lệnh Insert.  
3. Nếu không tồn tại, ném ra ngoại lệ tùy chỉnh `UserNotFoundException` thay vì để CSDL ném lỗi sập hệ thống.  
4. Trình bày kết quả dưới dạng mã nguồn Java hoàn chỉnh."

---

## Minh chứng chạy thực tế (Log phản hồi của AI)

### Giải nghĩa nguyên nhân lỗi
- **Thông báo lỗi:**  
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: Referential integrity constraint violation: "CONSTRAINT_FOREIGN_KEY_USER: PUBLIC.TRANSACTIONS FOREIGN KEY(USER_ID) REFERENCES PUBLIC.USERS(ID) (99)"

Mã
- **Nguyên nhân gốc rễ (Root Cause):**  
Trong bảng `transactions`, cột `user_id` có ràng buộc khóa ngoại tham chiếu đến bảng `users`. Khi gọi `saveTransaction`, code không kiểm tra sự tồn tại của `userId`. Nếu `userId` không có trong bảng `users`, CSDL ném lỗi vi phạm khóa ngoại (`Foreign Key Constraint Violation`).

- **Hậu quả:**  
Ứng dụng bị sập do ngoại lệ không được xử lý, gây mất ổn định hệ thống.

- **Giải pháp:**  
Trước khi thực hiện `INSERT`, cần kiểm tra sự tồn tại của `userId`. Nếu không tồn tại, ném ngoại lệ tùy chỉnh `UserNotFoundException`.

---

### Mã nguồn Java đã sửa đổi an toàn

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

// Ngoại lệ tùy chỉnh
class UserNotFoundException extends Exception {
  public UserNotFoundException(Long userId) {
      super("User with ID " + userId + " not found in Users table.");
  }
}

public class TransactionRepository {

  private Connection connection;

  public TransactionRepository(Connection connection) {
      this.connection = connection;
  }

  public void saveTransaction(String transactionId, Long userId, double amount) throws Exception {
      if (transactionId == null || transactionId.isBlank()) {
          throw new IllegalArgumentException("Transaction ID cannot be null or empty");
      }
      if (userId == null) {
          throw new IllegalArgumentException("User ID cannot be null");
      }

      // Kiểm tra sự tồn tại của userId trong bảng Users
      if (!userExists(userId)) {
          throw new UserNotFoundException(userId);
      }

      String sql = "INSERT INTO transactions (id, user_id, amount) VALUES (?, ?, ?)";
      try (PreparedStatement ps = connection.prepareStatement(sql)) {
          ps.setString(1, transactionId);
          ps.setLong(2, userId);
          ps.setDouble(3, amount);
          ps.executeUpdate();
      }
  }

  private boolean userExists(Long userId) throws SQLException {
      String checkSql = "SELECT COUNT(*) FROM users WHERE id = ?";
      try (PreparedStatement ps = connection.prepareStatement(checkSql)) {
          ps.setLong(1, userId);
          try (ResultSet rs = ps.executeQuery()) {
              if (rs.next()) {
                  return rs.getInt(1) > 0;
              }
          }
      }
      return false;
  }
}
